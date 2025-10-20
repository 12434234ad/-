SearXNG 在 Windows 10 使用 Docker 部署（逐步指南）

概述
- 目标：在 Windows 10 上用 Docker Desktop 快速跑起 SearXNG 搜索引擎
- 适合：已安装 Git、Python、Node（可选）、Cursor、Docker Desktop
- 方式：Docker Compose（推荐）。无需本地编译 Python 依赖，跨平台最稳。

一、前置检查（Windows 10）
- 已安装并开启 Docker Desktop（建议使用 WSL2 后端）
- 终端（PowerShell 或 cmd）中检查：
  - docker --version
  - docker compose version
  - python --version
- 若 docker compose version 正常输出，继续下一步。

二、准备工作目录与配置
- 新建一个空文件夹作为部署目录（例如 C:\searxng）
- 在该目录内准备两个文件：
  1) docker-compose.yml（本仓库已提供范例）
  2) .env（从 .env.example 复制生成）
- 使用本仓库：
  - 克隆或下载当前仓库到本地
  - 进入仓库目录
  - 复制环境文件
    - PowerShell: cp .env.example .env
    - 或: copy .env.example .env
- 生成并填写 SEARXNG_SECRET（务必替换为随机值）：
  - PowerShell: python -c "import secrets; print(secrets.token_urlsafe(64))"
  - 将输出粘贴到 .env 中的 SEARXNG_SECRET= 后面
- 如需更换端口，修改 .env 中 SEARXNG_PORT（默认 8080）
- 如需对外访问，设置 SEARXNG_BASE_URL，例如 https://search.example.com/

三、一键启动
- 在部署目录（含 docker-compose.yml 的目录）执行：
  - docker compose up -d
- 查看实时日志（可选）：
  - docker compose logs -f searxng
- 首次启动完成后访问：
  - 本机: http://localhost:8080
  - 局域网其他设备（如开启端口转发/防火墙放行）: http://<你的电脑IP>:8080

四、自定义配置（可选）
- 默认镜像自带合理的默认配置，开箱可用。
- 如需深度自定义（搜索引擎源、界面、隐私参数等）：
  1) 在部署目录新建文件夹 searxng
  2) 在 searxng 目录内创建 settings.yml（可从官方文档复制示例并按需修改）
  3) 编辑 docker-compose.yml，增加卷挂载（取消注释以下两行）：
     - volumes:
     -   - ./searxng:/etc/searxng:ro
  4) 重启服务：
     - docker compose up -d
- 提示：若仅为 UI 名称、时区、基础访问地址等基础项，.env 环境变量即可满足。

五、升级与维护
- 拉取最新镜像并重启：
  - docker compose pull
  - docker compose up -d
- 查看状态/日志：
  - docker compose ps
  - docker compose logs -f searxng
- 停止与移除容器（不删配置）：
  - docker compose down
- 完全清理（包含匿名数据卷）：
  - docker compose down --volumes

六、上线到域名 + HTTPS（进阶）
- 步骤概览：
  1) 购买域名并将域名 A 记录指向部署主机公网 IP
  2) 选择一个反向代理（Nginx、Caddy、Traefik 或 Nginx Proxy Manager）
  3) 在反代中把 80/443 的流量转发到 SearXNG 容器的 8080 端口
  4) 使用 ACME 自动申请/续期证书（Let’s Encrypt）
- 小贴士：本地 .env 中将 SEARXNG_BASE_URL 设置为你的 HTTPS 域名（注意以 / 结尾），能让某些跳转与链接更一致。

七、常见问题排查
- docker compose up -d 报端口被占用
  - 修改 .env 里的 SEARXNG_PORT（例如 8888），然后重新启动
- 启动后 30 秒仍无法访问
  - 查看日志：docker compose logs -f searxng
  - 确认 SEARXNG_SECRET 已设置为随机值
  - 确认 Docker Desktop 正在运行且 WSL2 后端已启用
- Windows 防火墙拦截
  - 本机访问 localhost:端口 一般无需额外设置；若需局域网访问，请放行该端口的入站规则

文件说明（本仓库）
- docker-compose.yml：SearXNG 容器编排文件（默认映射 8080）
- .env.example：环境变量模板，复制为 .env 使用
- .gitignore：忽略 .env、临时文件等

不使用 Docker 的方式（不推荐在 Windows 原生环境）
- 建议在 WSL2 的 Ubuntu 子系统中按官方文档从源码部署，因其依赖较多的 C 扩展和系统库；Windows 原生环境安装和编译依赖较繁琐。

参考
- 官方项目：https://github.com/searxng/searxng
- 官方文档（安装/配置/环境变量）：https://docs.searxng.org/
