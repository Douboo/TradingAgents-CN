# TradingAgents-CN 源码部署指南

本文档记录了通过 Docker 进行源码部署的完整流程，以及后续代码更新的部署方法。

## 首次部署

首次部署需要执行以下完整步骤，以确保环境的正确初始化。

### 步骤 1: 准备配置文件

确保 `docker-compose.yml` 文件中已经包含了 `nginx` 服务，并且 `backend` 和 `frontend` 服务的 `volumes` 配置正确，以实现源码挂载。

### 步骤 2: 配置环境变量

复制 `.env.example` 文件为 `.env`，并根据需要修改其中的配置，例如 API 密钥等。

```bash
cp .env.example .env
```

### 步骤 3: 清理旧环境（可选）

如果是首次部署，或者希望在一个完全干净的环境中进行，可以执行以下命令清理旧的 Docker 容器和数据卷。

```bash
docker-compose -f docker-compose.yml down -v
```

### 步骤 4: 构建并启动所有服务

执行以下命令，从本地源码构建并以后台模式启动所有服务。

```bash
docker-compose -f docker-compose.yml up -d --build
```

### 步骤 5: 初始化数据库和用户

在服务启动后，执行以下命令初始化数据库并创建默认的管理员用户。

```bash
docker exec -it tradingagents-backend python scripts/import_config_and_create_user.py
```

### 步骤 6: 访问系统

部署完成后，您可以通过浏览器访问 `http://localhost` 来访问您的应用程序。

默认的登录凭据是：
*   **用户名:** `admin`
*   **密码:** `admin123`

## 后续代码修改部署

在首次部署完成后，如果您修改了本地的 `app` 或 `frontend` 目录下的代码，由于我们已经配置了源码挂载，您无需重新构建镜像。对于大多数后端 Python 代码的修改，`uvicorn` 会自动重新加载，您只需刷新浏览器即可看到效果。

对于前端代码的修改，或者一些需要重启服务的后端代码修改，您可以使用以下命令来重启服务：

```bash
docker-compose -f docker-compose.yml restart
```

如果您修改了 `Dockerfile` 或者 `pyproject.toml` 等项目依赖相关的配置，那么您需要重新构建镜像并重启服务：

```bash
docker-compose -f docker-compose.yml up -d --build
```
