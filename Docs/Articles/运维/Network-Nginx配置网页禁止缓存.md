---
tags:
  - 运维
---
# Network-Nginx配置网页禁止缓存

## 一、问题背景

在 `Vue`、`React`、`UniApp H5` 等单页应用（`SPA`）中，前端发布后，有些用户从微信聊天记录重新打开原链接，看到的仍是旧按钮。此时如果后端接口已经发生不兼容的变化，旧页面就可能调用失败。

一个常见原因是浏览器复用了旧的 `index.html`。即使新版 `JS` 已经上传，旧 `HTML` 引用的仍是旧文件名。可以通过 `Nginx` 的 `HTTP` 响应头分别控制入口和静态资源的缓存。

## 二、缓存策略设计

典型的构建产物如下。

```text
dist/
├── index.html
├── appBuildInfo.json
└── static/
    ├── js/
    │   ├── app.8a7b3c.js
    │   └── chunk-vendors.a123bc.js
    ├── css/
    │   └── app.123abc.css
    └── images/
```

| 资源 | 推荐策略 | 原因 |
| --- | --- | --- |
| `index.html` | `no-store` | 正常加载时重新获取入口 |
| `appBuildInfo.json`（可选） | `no-store` | 读取最新版本信息 |
| 文件名带内容 `Hash` 的 `JS`、`CSS`、图片、字体 | 长期缓存 | 内容变化后文件名也会变化 |
| 固定名称的静态资源 | 按更新频率设置 | 同一 `URL` 可能对应不同内容 |

对于公开且带内容 `Hash` 的静态资源，可设置 `Cache-Control: public, max-age=31536000, immutable`。下文的配置只处理入口和版本文件，保留静态资源原有策略。

## 三、分析实际访问地址

以部署在子目录的 `H5` 应用为例。

```text
https://example.com/dist/#/pages/login/login
```

| 组成部分 | 内容 |
| --- | --- |
| 协议 | `https` |
| 域名 | `example.com` |
| 部署路径 | `/dist/` |
| `Hash` 路由 | `#/pages/login/login` |

浏览器不会把 `#` 及其后面的片段发送给服务器。`Nginx` 收到的请求通常为

```http
GET /dist/ HTTP/1.1
```

如果默认首页是 `index.html`，`Nginx` 会内部跳转到 `/dist/index.html`。因此可以同时匹配目录和首页，无须逐个配置 `Hash` 路由。

## 四、`Nginx` 配置

### 1. 在 `http` 中定义 `map`

如果 `conf.d/*.conf` 已经在 `http` 中引入，可以把下面的规则直接写在对应配置文件的 `server` 上方。

```nginx
map $uri $frontend_cache_control {
    default                 "";
    /dist/                  no-store;
    /dist/index.html        no-store;
    /dist/appBuildInfo.json no-store;
}
```

### 2. 在对应的 `server` 中增加响应头

```nginx
add_header Cache-Control $frontend_cache_control always;
```

已有站点应保留原有的 `HTTPS`、代理、`root`、`alias` 和 `location` 配置。没有版本描述文件时，可删除对应的匹配行。

### 3. 完整站点示例

以下示例放在由 `http` 引入的站点配置文件中，假设入口文件位于 `/var/www/dist/index.html`。

```nginx
map $uri $frontend_cache_control {
    default                 "";
    /dist/                  no-store;
    /dist/index.html        no-store;
    /dist/appBuildInfo.json no-store;
}

server {
    listen 80;
    server_name example.com;
    root /var/www;

    add_header Cache-Control $frontend_cache_control always;

    location /dist/ {
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

`Hash` 路由只请求入口，因此示例让不存在的资源返回 404。使用 `History` 路由时，需要为前端页面配置回退到 `/dist/index.html` 的规则，同时避免把缺失的 `JS`、`CSS` 请求也回退到 `HTML`。

### 4. 配置说明

| 配置项 | 作用 |
| --- | --- |
| `map` | 根据请求路径生成变量值 |
| `$uri` | 当前 `URI`，可能因内部跳转而改变，不含查询参数 |
| `$frontend_cache_control` | 自定义缓存策略变量 |
| `default ""` | 未匹配时，这条 `add_header` 不额外输出响应头 |
| `no-store` | 禁止缓存存储本次响应 |
| `always` | 让该指令也适用于错误响应等状态码 |

因此 `/dist/?v=123` 和 `/dist/index.html?t=123` 也能命中规则。

> 注意 `Nginx` 默认的响应头继承规则。某一层定义了自己的 `add_header` 后，通常不会继续继承上层的 `add_header`。检查从 `http` 到 `server` 再到 `location` 的配置，确认安全响应头仍然存在，并排查 `expires` 或上游返回的重复缓存策略。

## 五、其他项目如何复用

按部署路径选择下面一种规则，替换前文的 `map`，保留对应的 `add_header`。

### 场景一：部署在域名根目录

访问地址为 `https://example.com/#/login`。

```nginx
map $uri $frontend_cache_control {
    default     "";
    /           no-store;
    /index.html no-store;
}
```

### 场景二：部署在子目录

访问地址为 `https://example.com/admin/#/login`。

```nginx
map $uri $frontend_cache_control {
    default           "";
    /admin/           no-store;
    /admin/index.html no-store;
}
```

### 场景三：同一个域名部署多个前端项目

```nginx
map $uri $frontend_cache_control {
    default           "";
    /admin/           no-store;
    /admin/index.html no-store;
    /h5/              no-store;
    /h5/index.html    no-store;
    /dist/            no-store;
    /dist/index.html  no-store;
}
```

### 场景四：禁止缓存所有以 `.html` 或 `.htm` 结尾的页面

```nginx
map $uri $frontend_cache_control {
    default     "";
    ~*\.html?$  no-store;
}
```

这条规则只匹配最终 `URI` 的扩展名。动态渲染页面、无扩展名入口和反向代理返回的 `HTML`，需要根据实际路由配置。

## 六、常见 `HTTP` 缓存控制属性

| 属性 | 说明 |
| --- | --- |
| `no-store` | 禁止浏览器和共享缓存存储本次响应 |
| `no-cache` | 允许存储，再次使用前必须向服务器验证 |
| `max-age=0` | 缓存立即过期 |
| `must-revalidate` | 缓存过期后必须成功验证才能复用 |
| `public` | 允许共享缓存存储 |
| `private` | 仅允许私有缓存存储 |
| `max-age=31536000` | 缓存有效期为一年 |
| `immutable` | 有效期内资源内容不会变化 |

如果希望每次正常加载都重新获取入口，可选择 `no-store`。如果希望减少 `HTML` 传输量，且服务器能可靠更新 `ETag` 或 `Last-Modified`，可选择 `no-cache`。文件未变化时，服务器可以返回 `304 Not Modified`，浏览器继续使用已验证的本地副本。

## 七、重新加载 `Nginx`

先检查配置，检查通过后平滑重载。

```bash
nginx -t && nginx -s reload
```

使用 `systemd` 管理 `Nginx` 时，也可以执行

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 八、验证配置是否生效

### 使用浏览器 `Network`

1. 打开 `Chrome DevTools`，切换到 `Network`，保持 **`Disable cache` 未勾选**。
2. 打开实际访问链接，选择类型为 `document` 的请求。如果发生重定向，查看最终返回 `HTML` 的请求。
3. 在 **`Headers` → `Response Headers`** 中确认存在以下响应头。

```http
HTTP/1.1 200 OK
Content-Type: text/html
Cache-Control: no-store
```

4. 关闭页面后重新打开相同链接，确认入口有实际网络请求，`Size` 列没有显示 `(disk cache)` 或 `(memory cache)`。带 `Hash` 的 `JS`、`CSS` 仍可命中缓存。
5. 发布新版后，用同一条微信链接再次打开，对比入口引用的 `JS` 文件名或页面版本号，确认已运行新版。

### 使用 `curl`

```bash
curl -I https://example.com/dist/
curl -I https://example.com/dist/index.html
curl -I https://example.com/dist/appBuildInfo.json
```

确认资源存在、状态码正常，并且响应头包含 `Cache-Control: no-store`。配置了 `always` 后，404 响应也可能带有这个头。

## 九、已经存在的旧缓存如何处理

新配置无法主动清除用户设备中已有的缓存。如果浏览器仍直接使用旧入口，可以在首次切换时给链接增加一个新的查询参数。

```text
原地址    https://example.com/dist/#/pages/login/login
新地址    https://example.com/dist/?v=20261218#/pages/login/login
```

版本参数应放在 `#` 前面。写成 `/dist/#/pages/login/login?v=20261218` 只会改变前端路由，服务器收到的仍然是 `/dist/`。

确认新的缓存策略生效后，后续发布通常可以继续使用同一条链接。

## 十、总结

入口 `HTML` 和版本描述文件使用 `no-store`，带内容 `Hash` 的资源可长期缓存。发布时先上传新静态资源，再更新入口，最后更新版本描述文件。短期保留旧资源，避免已打开的页面按需加载旧文件时出现 404。

`HTTP` 缓存策略无法强制刷新正在运行的页面。微信直接恢复旧 `WebView` 时，可能根本没有发起入口请求。需要覆盖这类场景的应用，可以在切回前台时主动比较版本，并在用户完成关键操作后提示更新。

## 参考资料

- [`MDN` — `HTTP` 缓存](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Caching)
- [`MDN` — `Cache-Control`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [`Nginx` — `ngx_http_map_module`](https://nginx.org/en/docs/http/ngx_http_map_module.html)
- [`Nginx` — `ngx_http_headers_module`](https://nginx.org/en/docs/http/ngx_http_headers_module.html)
