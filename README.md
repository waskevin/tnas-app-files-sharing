# Files Sharing for TerraMaster TOS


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

- 运行证据：`precheck-screenshots/files-sharing/x86_64/reprecheck.png`
