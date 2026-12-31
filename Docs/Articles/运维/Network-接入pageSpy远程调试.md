---
tags:
  - 运维
---
# `Network`-接入`PageSpy`远程调试

## 介绍
[`PageSpy`](https://www.pagespy.org/) 让你在电脑上查看手机端的 `Network` 请求、响应和 `Console` 日志。

实时调试时，两端连接同一台 `PageSpy` 服务。难以复现的问题可提前开启离线日志，事后回放。

## 安装
`PageSpy` 服务自带调试面板，选择 `npm` 或 `Docker` 启动即可。本机测试时访问 [`http://127.0.0.1:6752`](http://127.0.0.1:6752)，服务器部署后使用配置好的调试地址。

### `npm`
```bash
npm install -g @huolala-tech/page-spy-api@latest
page-spy-api
```

在独立目录运行，避免 `config.json` 和 `data/data.db` 混入业务仓库。切换到 `Docker` 前按 `Ctrl+C` 停服并备份数据。

### `Docker`

以下采用单实例、`SQLite` 和本地存储。已有容器请先看「已有容器迁移」，避免覆盖配置。

#### 目录结构与配置文件

启动前将以下内容保存为 `UTF-8` 编码的 `config.json`，**把密码占位符换成自己的强密码**。挂载路径见对应系统的 `docker run` 命令。

```json
{
  "port": "6752",
  "maxLogFileSizeOfMB": 20,
  "maxLogLifeTimeOfHour": 168,
  "maxRoomNumber": 20,
  "authConfig": {
    "password": "<替换为登录密码>"
  }
}
```

回放日志单文件上限为 `20 MB`，保留 7 天。所有项目共用 20 个房间。按峰值内存和磁盘占用调整限额，单文件限制无法控制日志总量。其他字段见[服务端配置](https://www.pagespy.org/#/docs/server-configuration)。

仅更改宿主机端口时，修改 `-p` 左侧端口即可。配置文件只读挂载，宿主机上必须先有该文件。不要挂载整个 `/app`，否则会遮住启动程序。

#### 开启调试面板密码登录

已有配置只需合并 `authConfig.password`，留空会关闭登录保护。限制配置和备份的读取权限。`Docker` 修改后重启容器，`npm` 部署则在原目录重启 `page-spy-api`。

面板用共享密码登录，无需用户名。未指定 `jwtSecret` 时，[服务端自动生成签名密钥](https://github.com/HuolalaTech/page-spy-api/blob/679b3fe36498a698f75061029bb38382b6b90570/serve/middleware/jwt.go)。登录默认有效 24 小时，重启后需重新登录。登录过期不会关闭设备端调试。

<details>
<summary>上线前验证未登录的请求是否被拒绝</summary>

部署后分别检查本机和代理地址。独立域名去掉 `/pageSpy` 前缀。

```bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:6752/api/v1/room/list
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' https://inner.example.com/pageSpy/api/v1/room/list
```

- 未登录时两端都应返回 `401`。若网关另有认证，先通过网关再检查 `PageSpy` 的响应。
- 本机返回 `200` 时先暂停对外开放，检查服务版本、配置挂载和密码。仅代理返回 `200` 时，检查是否误返回首页、指向其他实例或命中缓存。
- 用无痕窗口验证错误密码被拒绝、正确密码能查看房间列表。

</details>

**面板密码不保护房间连接。** [建房和加入房间的接口](https://github.com/HuolalaTech/page-spy-api/blob/679b3fe36498a698f75061029bb38382b6b90570/serve/route/route.go)不校验面板登录状态。浏览器端可设置 `useSecret: true`，验证无密钥时无法加入房间。不要分享带密钥的链接。

#### `Windows` 本机部署

在 `Docker Desktop` + `Git Bash` 下创建目录，再将配置保存到 `D:/docker/pagespy/config.json`。

```bash
mkdir -p /d/docker/pagespy/{log,data}
```

`MSYS_NO_PATHCONV=1` 可防止 `Git Bash` 改写容器路径。

```bash
MSYS_NO_PATHCONV=1 docker run -d \
  --name pageSpy --restart=always \
  --memory=96m --memory-swap=96m \
  --mount type=bind,source=D:/docker/pagespy/config.json,target=/app/config.json,readonly \
  -v D:/docker/pagespy/log:/app/log \
  -v D:/docker/pagespy/data:/app/data \
  -p 127.0.0.1:6752:6752 \
  ghcr.io/huolalatech/page-spy-web:latest
```

#### `Linux` 服务器部署

以下假设 `Nginx` 直接运行在同一台宿主机上。

```bash
sudo mkdir -p /opt/pagespy/{log,data}
sudoedit /opt/pagespy/config.json
sudo chmod 600 /opt/pagespy/config.json
```

```bash
sudo docker run -d \
  --name pageSpy --restart=always \
  --memory=96m --memory-swap=96m \
  --mount type=bind,source=/opt/pagespy/config.json,target=/app/config.json,readonly \
  -v /opt/pagespy/log:/app/log \
  -v /opt/pagespy/data:/app/data \
  -p 127.0.0.1:6752:6752 \
  ghcr.io/huolalatech/page-spy-web:latest
```

#### 已有容器迁移

新增挂载需要重建容器。先核对挂载目录、镜像和重启策略。`Linux` 下按需加 `sudo`。

```bash
docker inspect -f '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' pageSpy
docker inspect -f '{{.Image}} {{.HostConfig.RestartPolicy.Name}}' pageSpy
```

以下脚本假设 `data` 和 `log` 已按上文挂载、重启策略为 `always`，且 `pageSpy-old` 未被占用。

- 数据仅在容器内时，先停服，用 `docker cp` 导出 `/app/data` 和 `/app/log` 并核对完整性。禁止两个容器同时写同一份 `SQLite` 数据库。
- 若缺少 `/app/config.json`，跳过两条复制配置的命令，在宿主机手动创建。

<details>
<summary>

`Windows` `Git Bash`：导出配置、停服备份并保留旧容器

</summary>

```bash
(
  set -e
  cd /d/docker/pagespy
  backup="backup-$(date +%Y%m%d-%H%M%S)"
  mkdir "$backup"
  MSYS_NO_PATHCONV=1 docker cp pageSpy:/app/config.json "$backup/config.json"
  docker stop pageSpy
  cp -a data log "$backup/"
  cp -n "$backup/config.json" ./config.json
  docker update --restart=no pageSpy
  docker rename pageSpy pageSpy-old
)
```

</details>

<details>
<summary>

`Linux` `Bash`：导出配置、停服备份并保留旧容器

</summary>

```bash
(
  set -e
  cd /opt/pagespy
  backup="backup-$(date +%Y%m%d-%H%M%S)"
  sudo mkdir -m 700 "$backup"
  sudo docker cp pageSpy:/app/config.json "$backup/config.json"
  sudo docker stop pageSpy
  sudo cp -a data log "$backup/"
  sudo cp -n "$backup/config.json" ./config.json
  sudo chmod 600 config.json
  sudo docker update --restart=no pageSpy
  sudo docker rename pageSpy pageSpy-old
)
```

</details>

合并宿主机配置后，用原镜像 `ID` 替换 `docker run` 中的镜像名，避免同时升级。确认旧数据可用、匿名访问被拒绝后，再决定是否执行 `docker rm pageSpy-old`。

回滚时先禁用新容器的自动重启并停服改名。若新容器未创建，跳过前三条。若升级改变了数据格式，先停服恢复兼容的备份。

```bash
docker update --restart=no pageSpy
docker stop pageSpy
docker rename pageSpy pageSpy-failed
docker update --restart=always pageSpy-old
docker rename pageSpy-old pageSpy
docker start pageSpy
```

#### 修改配置与验证

修改前备份宿主机配置，保存后执行 `docker restart pageSpy`。重启会中断调试。

```bash
docker inspect -f '{{range .Mounts}}{{println .Destination "writable:" .RW}}{{end}}' pageSpy
docker port pageSpy 6752/tcp
docker logs --tail 50 pageSpy
curl -fsS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:6752/
docker stats --no-stream pageSpy
```

| 现象 | 检查方法 |
| --- | --- |
| 找不到挂载源或提示目录类型错误 | 确认宿主机的 `config.json` 是普通文件，检查绝对路径和 `Docker Desktop` 文件共享权限 |
| 启动失败或反复重启 | 先查容器日志，检查 `JSON` 语法、文件读取权限和端口占用 |
| 修改后没有生效 | 确认 `/app/config.json` 显示 `writable: false`，核对挂载源。编辑器替换文件后若仍读取旧内容，按迁移步骤重建挂载 |
| 面板返回 200 但无法调试 | 继续检查实际建房和 `WebSocket` 请求。迁移后还应确认原有数据可用 |

### 配置调试地址
手机上的 `localhost` 指向手机自身。用 `Nginx` 通过 `HTTPS` 转发请求，无需对外开放 `6752` 端口。

| 部署方式 | 调试面板地址 | 适用场景 |
| --- | --- | --- |
| 独立域名 | `https://debug.example.com/` | 调试面板与业务页面分属不同的源，便于隔离浏览器存储 |
| 已有站点的子目录 | `https://inner.example.com/pageSpy/` | 复用现有测试站点的域名、证书和访问限制 |

如果 `Nginx` 也运行在容器里，将两者加入同一自定义网络，把上游地址换成 `pageSpy:6752`。

<details>
<summary>独立域名的反向代理配置</summary>

在同机 `Nginx` 已配置证书和访问限制的 `HTTPS` 站点中加入以下配置，整站转发控制台、`API` 和 `WebSocket`。

```nginx
location / {
    proxy_pass http://127.0.0.1:6752;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

</details>

<details>
<summary>

已有站点下配置 `/pageSpy/` 子目录

</summary>

在 `http` 块中定义一次 `map`，已有 `$pigx_connection_upgrade` 时直接复用。

```nginx
map $http_upgrade $pigx_connection_upgrade {
    default upgrade;
    ''      close;
}
```

在 `inner.example.com` 的 `server` 块中增加下面两个 `location`，保留原来的业务路由。

```nginx
location = /pageSpy {
    absolute_redirect off;
    return 301 /pageSpy/$is_args$args;
}

# 3. 代理pageSpy: 调试面板、静态资源、HTTP API 和 WebSocket
location ^~ /pageSpy/ {
    proxy_pass http://127.0.0.1:6752/;
    proxy_http_version 1.1;
    # 转发请求信息
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    # WebSocket 升级，复用已有 map
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $pigx_connection_upgrade;
    # 支持长连接
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

- `absolute_redirect off` 避免暴露内部端口。访问 `/pageSpy?from=h5` 应返回 `301`，跳转到 `/pageSpy/?from=h5`。
- 入口末尾的 `/` 让相对资源从 `/pageSpy/assets/` 加载。`^~` 可避免站点的静态资源正则拦截请求。
- `proxy_pass` 末尾的 `/` 会去掉代理前缀，例如 `/pageSpy/api/v1/room/create` 转发为 `/api/v1/room/create`。

</details>

检查配置并重新加载。

```bash
sudo nginx -t && sudo nginx -s reload
```

手机与电脑分别访问调试地址，确认能打开控制台且证书受信任。使用子目录时，业务页面与调试面板如果同源，会共享 `localStorage`。建议限制整个 `/pageSpy/` 路径的访问范围，包括接口和 `WebSocket`，并确认调试设备也能通过访问控制。

## 使用

### 开启与断开

四个项目均已接入 `PageSpy`。在下表对应位置 **5 秒内点击版本号 7 次**，按需加载 `SDK` 并创建房间。

| 项目 | 版本号位置 | 如何断开 |
| --- | --- | --- |
| `huabing-ui-uniapp` | 微信、支付宝小程序「我的」 | 「其他功能 → 断开调试」 |
| `huabing_uniapp_shangliao` | `H5`「工作台」 | 「扫餐盒码」后的「关闭调试」 |
| `operation-assistant-admin` | 登录后的头像菜单 | 原版本号变为「关闭调试」 |
| `pos-ui` | 「设置 → 关于快鳄收银」 | 版本号下方的「关闭调试」 |

在电脑上登录同一环境的调试面板，按 `project` 和 `title` 选择房间。在设备上执行一次查询，在 `Network` 查看请求和响应，在 `Console` 查看日志。

建房期间就能断开，关闭按钮只表示实例已创建。调试结束后在设备端断开，关闭电脑标签页不会停止采集。

**小程序仅限开发版和体验版**（`develop`、`trial`）。建房成功后自动打开调试菜单，再次连击可重显菜单。建房超过 5 秒会清理实例，可重新连击。

### 调试地址与房间标识

两个 `uni-app` 项目看 `NODE_ENV`，后台和收银端看 `import.meta.env.MODE`。值为 `development` 时连接 `http://127.0.0.1:6752/`，其他情况按下表选择地址。

| 项目 | 远程调试地址 | `project` | `title` |
| --- | --- | --- | --- |
| `huabing-ui-uniapp` | `config.apiUrl` 后追加 `/pageSpy/` | `huabing_ui_uniapp` | `config.env` |
| `huabing_uniapp_shangliao` | `config.apiUrl` 后追加 `/pageSpy/` | `config.appName` | `VITE_API_ENV` |
| `operation-assistant-admin` | `VITE_ADMIN_PROXY_PATH` 后追加 `/pageSpy/`，未配置时用同源 `/pageSpy/` | `VITE_GLOBAL_TITLE`，默认 `operation-assistant-admin` | `MODE` |
| `pos-ui` | `VITE_CLOUD_API_URL` 所在站点根目录下的 `/pageSpy/` | `VITE_GLOBAL_TITLE` | `MODE` |

例如，后台和收银端的 `devDefault` 连本机，`devInner` 连 `inner` 环境。真机上的 `127.0.0.1` 指向手机自身，预览时应使用手机可访问的地址。小程序还需配置 `HTTPS` 请求和 `WSS` 连接域名，域名不带 `/pageSpy/` 路径。

### 接入要点

- 小程序使用 `@huolala-tech/page-spy-uniapp`，其余三个项目使用 `@huolala-tech/page-spy-browser`。子目录部署时，`api` 和浏览器端的 `clientOrigin` 都要保留 `/pageSpy` 前缀。
- 两个 `uni-app` 项目通过 `Vuex` 同步实例状态，后台和收银端用 `Pinia`。同一会话跨页面复用实例，断开后忽略迟到的建房响应。升级 `SDK` 时需复核重写的初始化和建房逻辑。
- 慢网下建房后立即断开，检查旧响应不会重新连接，再次连击能新建房间。小程序还要检查断开后切回前台不会重连。

### 排障：微信能连，支付宝报 `Request create room failed`

::: warning

在 `Windows` 上，支付宝开发者工具同时提示 `HTTP` 不安全和建房失败。查看本地日志，发现连接被拒绝。

```text
ECONNREFUSED ::1:6752
```

`::1` 是 `IPv6` 回环地址。上面的 `Docker` 命令只把端口映射到 `IPv4` 的 `127.0.0.1`。这次支付宝工具把 `localhost` 解析到了 `::1`，请求在到达容器前就被拒绝了。可以在 `PowerShell` 中分别测试两个地址。

```powershell
docker port pageSpy 6752/tcp
[System.Net.Dns]::GetHostAddresses('localhost')
curl.exe --noproxy "*" -sS -o NUL -w "%{http_code}" http://127.0.0.1:6752/
curl.exe --noproxy "*" -sS -o NUL -w "%{http_code}" "http://[::1]:6752/"
```

| 检查结果 | 下一步 |
| --- | --- |
| `IPv4` 返回 200，`IPv6` 拒绝连接，工具日志出现 `::1:6752` | 两端本地开发地址都写成 `http://127.0.0.1:6752/`，重新编译并检查实际请求地址。无需修改 `hosts` 或对外开放端口 |
| 两个地址都连不上 | 用 `docker ps -a` 确认容器状态，已停止时执行 `docker start pageSpy`，再用 `docker logs --tail 50 pageSpy` 检查启动错误 |
| 面板能打开，建房仍失败 | 查看 `POST /api/v1/room/create` 的实际请求地址、状态码和响应中的 `data.address`。子目录部署时还要检查 `/pageSpy/` 前缀 |
| 有房间号，电脑端仍看不到设备 | 检查 `/api/v1/ws/room/join` 的 `WebSocket` 握手、域名配置和代理升级头 |

改用 `IPv4` 后建房成功。`HTTP` 安全警告需单独处理，关闭域名校验无法解决连接被拒绝。

:::

### 生产环境注意事项
- **限制权限**。面板可执行 `JS`。建议按终端授权并设置有效期。连击仅控制入口，服务端仍需鉴权，并通过 `VPN`、白名单或网关限制访问。
- **先脱敏再采集**。如另行启用离线日志，`DataHarbor` 默认关注网络、日志和存储等数据。过滤 `Token`、请求头和敏感业务字段。`RRWeb` 的输入遮蔽无法覆盖页面正文，会员信息、支付码等区域需单独屏蔽。上线前检查导出的 `JSON` 和回放画面。
- **控制开销**。先验证有限缓存的离线日志，操作回放仅在需要时短期开启。用目标设备对比长时间运行的内存、`CPU` 和日志增长量，验证断网、关闭调试及服务不可用时业务仍正常。

## 参考

- [`PageSpy` 服务端配置](https://www.pagespy.org/#/docs/server-configuration)
- [`PageSpy` 服务端密码认证与环境变量](https://github.com/HuolalaTech/page-spy-api#basic-configuration)
- [`PageSpy` 登录认证中间件](https://github.com/HuolalaTech/page-spy-api/blob/679b3fe36498a698f75061029bb38382b6b90570/serve/middleware/auth.go)
- [`PageSpy` 房间密钥校验](https://github.com/HuolalaTech/page-spy-api/blob/679b3fe36498a698f75061029bb38382b6b90570/room/local_room.go)
- [`uni-app` 小程序版本判断](https://uniapp.dcloud.net.cn/api/other/getAccountInfoSync.html)
- [`PageSpy` 服务部署](https://github.com/HuolalaTech/page-spy-web#readme)
- [浏览器 `ESM` 接入](https://www.pagespy.org/#/docs/browser#esm-usage)
- [小程序接入](https://www.pagespy.org/#/docs/miniprogram)
- [离线日志回放](https://www.pagespy.org/#/docs/offline-log)
- [`rrweb` 录制配置](https://github.com/rrweb-io/rrweb/blob/master/guide.md)
- [`PageSpy` 面板部署路径处理](https://github.com/HuolalaTech/page-spy-web/blob/main/index.html)
- [`Nginx` 的 `proxy_pass` 路径替换规则](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)
- [`Nginx` `WebSocket` 代理](https://nginx.org/en/docs/http/websocket.html)
