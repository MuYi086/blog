---
tags:
  - 后端
---
# Java-mise安装和使用

## 介绍
项目用 `JDK 21`。用 `mise` 管理后，切换项目目录就能自动切换 `JDK` 和 `JAVA_HOME`。

## 安装

### `Windows`
在 `PowerShell` 中执行，激活配置只需追加一次。

```powershell
irm https://mise.run/powershell | iex
```

### `macOS` 和 `Linux`
执行 `echo $SHELL` 查看当前登录用的 `Shell`，选择对应的命令安装并激活。

```shell
# macOS/Linux
curl -fsSL https://mise.run/bash | sh
```

## 使用
重新打开终端，以下命令三个系统通用。

```shell
# 验证安装
mise --version

# 安装并设置全局默认版本
mise use -g java@temurin-21

# 在老项目根目录执行，配置会写入 mise.toml
mise use java@temurin-17

# 查看当前版本
mise ls
```

在老项目里应显示 `17`，离开项目后，若没有其他配置覆盖，则恢复为 `21`。

### 已有项目
拉取代码后，进入项目根目录。首次使用时，确认配置可信后执行 `mise trust`。

如果只有 `mise.toml`，执行 `mise install`。

如果同时有 `mise.toml` 和 `mise.lock`，按锁定版本安装。以项目使用 `JDK` 和 `Maven` 为例：

```shell
mise --version

# 检查锁文件，通过后再安装
mise lock --check
mise install --locked

# 在项目环境中验证版本
mise exec -- java -version
mise exec -- javac -version
mise exec -- mvn -v
```

### 常用命令
按需选择执行。`mise install` 只安装，`mise use` 会切换版本，缺少时自动安装。

```shell
# 查看可安装和已安装的版本
mise ls-remote java temurin-21
mise ls java

# 安装新版本
mise install java@temurin-21

# 临时使用，只对本次命令生效
mise exec java@temurin-21 -- java -version

# 切换当前项目或全局默认版本
mise use java@temurin-21
mise use -g java@temurin-21

# 移除项目或全局配置，保留已安装的 JDK
mise use --remove java
mise use -g --remove java

# 确认其他项目不再使用后，预览并卸载
mise uninstall java@temurin-17 --dry-run
mise uninstall java@temurin-17
```

::: warning 下载超时
从 `GitHub Releases` 下载 `JDK` 时，如果出现 `HTTP timed out` 或 `os error 10060`，可以在 `Git Bash` 中临时使用本地代理重试。

先启动代理，将 `10809` 换成实际的 `HTTP` 代理端口。以下设置仅对本次安装生效。

```bash
export HTTP_PROXY=http://127.0.0.1:10809
export HTTPS_PROXY=http://127.0.0.1:10809

mise install --locked
```
:::

## 参考
- [mise安装及使用指南](https://www.choudalao.com/article/349)
- [mise官方安装文档](https://mise.jdx.dev/installing-mise.html#windows-script)
- [mise管理Java版本](https://mise.jdx.dev/lang/java.html)
