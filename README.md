# 味忆录（CookNote）应用内更新源

本仓库存放味忆录 App 的版本清单 `version.json` 与安装包（Release 附件）。

App 启动时会通过服务器 `https://www.240909.ccwu.cc/api/v1/app/latest` 读取这里的版本信息，
发现新版本后提示更新，并优先使用 GitHub 下载镜像加速。
