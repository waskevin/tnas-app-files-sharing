# Files Sharing for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://github.com/axeloz/filesharing
- Docker 镜像：`axeloz/filesharing:latest`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name files-sharing --restart unless-stopped \
  -p 8080:80 -v ./data:/app/storage/content -e TZ=Asia/Shanghai axeloz/filesharing:latest
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备；NAS x86_64 预检返回 HTTP 200 并进入 Laravel Authentication 页面。
- 运行证据：`precheck-screenshots/files-sharing/x86_64/reprecheck.png`
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
