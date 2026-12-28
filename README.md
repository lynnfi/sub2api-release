# mumulake-api 部署

mumulake-api 是一个 AI API 网关，用 Docker 部署（入口 nginx + 网关 + PostgreSQL + Redis）。
升级采用蓝绿发布：新版本健康检查通过后才接流量，旧版本处理完在途请求再退出，升级期间服务不中断。
基于开源项目 sub2api 定制，容器名、日志和后台里会看到 sub2api 字样。

用 AI agent 部署时，把本页链接和服务器的 SSH 信息交给它即可。

## 当前版本

**`0.2.32-xm.8`**

只使用这里写的版本号。Releases 页里的其他版本不一定有对应的 Docker 镜像。

## 服务器要求

- Linux x86_64 或 arm64，建议 2 核 4G、磁盘 40G 以上
- Docker Engine 24+，带 `docker compose` 插件
- 能访问 `registry.cn-hangzhou.aliyuncs.com`（镜像仓库公开，不需要账号）；postgres、redis、nginx 默认从 Docker Hub 拉取，拉不到时见「常见问题」
- 安全组 / 防火墙放行 8080（前面有 HTTPS 反向代理时只放行 80/443）和 8866（Claude Code 指纹采集端口，需直连，不经过反向代理 / CDN）

内存 2G 以下且没有 swap 时，先加 swap，否则首次初始化数据库时可能内存不足：

```bash
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
sysctl -w vm.swappiness=10 && echo vm.swappiness=10 > /etc/sysctl.d/99-swappiness.conf
```

## 安装

以 root 执行。

1. 安装 Docker（已有 Docker 24+ 和 `docker compose` 的跳过）：

   ```bash
   curl -fsSL https://get.docker.com | sh                        # 海外服务器
   curl -fsSL https://get.docker.com | sh -s -- --mirror Aliyun  # 国内服务器
   systemctl enable --now docker
   ```

2. 从镜像取出部署文件并安装：

   ```bash
   VER=0.2.32-xm.8
   IMG=registry.cn-hangzhou.aliyuncs.com/mumulake/mumulake-api
   mkdir -p /opt/mumulake-api && cd /opt/mumulake-api
   docker pull $IMG:$VER
   cid=$(docker create $IMG:$VER) && docker cp $cid:/app/deploy/. . && docker rm $cid
   IMAGE_TAG=$VER ./install.sh
   ```

   `install.sh` 会生成数据库密码、密钥和管理员账号（写入 `.env`），启动容器并等待健康检查通过，
   最后打印后台地址和管理员账号。首次启动要初始化数据库，一般 1–4 分钟。

3. 验证：

   ```bash
   ./install.sh status                       # 在线：sub2api-blue（healthy）；edge：运行中，转发正常
   curl -fsS http://127.0.0.1:8080/health    # 返回 {"status":"ok"}
   ```

   浏览器打开 `http://<服务器IP>:8080`，用管理员账号登录。

## 安装之后

- **备份 `/opt/mumulake-api/.env`**。里面的密钥和数据库绑定，上线后不能修改，丢失无法恢复。
- 完整说明在部署目录的 **`/opt/mumulake-api/SKILL.md`**：配置项、HTTPS 反向代理、升级回滚、数据库备份、问题排查。
  **在后台添加上游账号之前先阅读其中「上线 Claude OAuth 账号前必须知道」一节**，否则新账号不会接流量。

## 升级 / 回滚

本页版本号更新后，在部署目录执行（先备份数据库，命令见 SKILL.md）：

```bash
cd /opt/mumulake-api && IMAGE_TAG=<新版本号> ./install.sh
```

蓝绿切换，升级期间服务不中断；新版本起不来时不会切换，旧版本继续服务。回滚同样执行这一条，换成旧版本号。
数据在 Docker 卷里，更换版本不会丢失；`.env` 不会被改动。

从单容器部署（之前的网关容器名叫 `sub2api`）第一次升级到蓝绿版本时，端口要从旧容器转到 edge，会中断约 1 秒，
之后每次升级都不中断。改配置、重启也用 `./install.sh`，不要用 `docker compose up` / `restart` 操作网关容器。

## 常见问题

| 现象 | 处理 |
|---|---|
| `manifest unknown` / `not found` | 版本号写错了，使用本页「当前版本」 |
| postgres / redis / nginx 拉取超时 | 服务器访问不了 Docker Hub。在 `.env` 里把 `POSTGRES_IMAGE` / `REDIS_IMAGE` / `EDGE_IMAGE` 改成可访问的镜像地址，或给 Docker 配置 registry-mirrors，再执行 `./install.sh` |
| 「没有通过健康检查，已撤下」 | 新版本没起来，旧版本仍在服务。看脚本输出的日志，更多见 SKILL.md「排查」 |
| 访问 8080 返回 502 / 504 | `./install.sh status` 查看在线的网关容器；提示没有接入 edge 网络时执行 `./install.sh` |

## 给执行部署的 agent

1. 先确认目标服务器和 SSH 登录方式，缺少就询问用户。版本号使用本页「当前版本」，不要使用 `latest`。
2. 安装前检查 `uname -m`、`free -m`（2G 以下且没有 swap 时先加 swap）、`docker version`、`docker compose version`、
   8080 端口是否被占用（`ss -ltnp | grep 8080`），记下同一台机器上已有的服务。
3. 部署目录已有 `.env` 时不要覆盖或删除它；这种情况属于升级，按「升级 / 回滚」执行。
   `docker ps` 能看到名为 `sub2api` 的容器（单容器部署）时，这次升级会中断约 1 秒，先告诉用户。
4. `docker compose down -v`、数据库恢复等会删除数据的操作，必须先得到用户明确同意。
5. 结束时报告：版本号、`./install.sh status` 的输出、健康检查结果、后台地址和管理员账号；提醒用户备份 `.env`，
   并转述 SKILL.md 中「上线 Claude OAuth 账号前必须知道」一节的操作步骤；确认同机原有服务仍在运行。
