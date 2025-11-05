参考：https://mp.weixin.qq.com/s/JkA0cOu8xJnoY_3LC5oXNw
# 4. 配置 API 密钥（⚠️ 重要：必须配置，否则无法使用 AI 分析功能）
# 复制.env.example为.env并配置环境变量
nano .env
# 或使用 vim 编辑：vim .env

# ⚠️ 请在打开的编辑器中配置以下内容（至少配置一个）：
#
# 阿里百炼（推荐，国内速度快）：
#   找到 DASHSCOPE_API_KEY= 这一行
#   将等号后面改为你的 API Key，例如：DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxx
#
# DeepSeek（推荐，性价比高）：
#   找到 DEEPSEEK_API_KEY= 这一行
#   将等号后面改为你的 API Key，例如：DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxx
#
# 其他可选配置：
#   - TUSHARE_TOKEN=你的Tushare Token（可选，用于获取更全面的股票数据，注册地址：https://tushare.pro/register?reg=tacn）
#   - OPENAI_API_KEY=你的OpenAI Key（可选）
#
# 配置完成后保存并退出编辑器（nano: Ctrl+X, Y, Enter；vim: :wq）

# 6. 拉取 Docker 镜像（首次部署需要下载，需要 2-5 分钟）
docker-compose -f docker-compose.hub.nginx.arm.yml pull

# 7. 启动所有服务（使用 ARM 版本）
docker-compose -f docker-compose.hub.nginx.arm.yml up -d

# 8. 检查服务状态（等待所有服务变为 healthy，约 30-60 秒）
docker-compose -f docker-compose.hub.nginx.arm.yml ps

# 9. 导入初始配置（⚠️ 重要：首次部署必须执行，否则无法登录）
docker exec -it tradingagents-backend python scripts/import_config_and_create_user.py

# 10. 访问系统
# 浏览器打开: http://localhost
# 默认账号: admin / admin123

# 11. 清理容器
# docker-compose -f docker-compose.hub.nginx.arm.yml down -v 


============================================================
# Gemini 调试后最终部署流程 (本地开发版)
# Author: Gemini
# Date: 2025-11-04
============================================================

# 核心思路：
# 放弃使用预构建的 Docker Hub 镜像，因为它们存在无法解决的健康检查和代理问题。
# 我们将使用 `docker-compose.v1.0.0.yml` 文件，它从本地源代码构建所有服务，
# 并通过引入 NGINX 作为反向代理来解决所有前后端通信问题，创建一个稳定、可靠、
# 且适合本地开发的完整环境。

# --- 步骤 1: 准备配置文件 ---

# (已由 Gemini 自动完成) 确保 `docker-compose.v1.0.0.yml` 已被重构，引入了 nginx 服务。
# (已由 Gemini 自动完成) 确保 `nginx/nginx.conf` 使用了正确的、经过验证的配置。
# (已由 Gemini 自动完成) 确保 `app/core/config.py` 中的数据库连接配置是正确的。
# (已由 Gemini 自动完成) 确保 `frontend/vite.config.ts` 的代理配置是正确的。

# --- 步骤 2: 配置环境变量 ---

# 复制 .env.example 文件为 .env
# (如果 .env 文件已存在，请确保其中的 API 密钥等配置是正确的)
cp .env.example .env

# 编辑 .env 文件，至少配置一个 AI 模型的 API Key
# 例如：DASHSCOPE_API_KEY=sk-xxxxxxxx
nano .env

# --- 步骤 3: 彻底清理旧环境 ---

# 停止并删除所有可能在运行的 Docker 容器，并删除关联的数据卷，确保一个完全干净的开始。
# (注意：-v 参数会删除数据库数据，对于全新部署是安全的)
docker-compose -f docker-compose.v1.0.0.yml down -v
docker-compose -f docker-compose.hub.nginx.arm.yml down -v
docker stop $(docker ps -aq) && docker rm $(docker ps -aq)

# --- 步骤 4: 构建并启动所有服务 ---

# 使用我们最终修复的 `v1.0.0` 配置文件，从本地代码构建并后台启动所有服务。
# `--build` 会强制重新构建镜像，确保所有代码修改都生效。
# `--force-recreate` 会强制重新创建容器。
# `--remove-orphans` 会清理掉任何不相关的旧容器。
docker-compose -f docker-compose.v1.0.0.yml up -d --build --force-recreate --remove-orphans

# 日常启动版（tradingagents和app目录下的代码变更会自动生效）
docker-compose -f docker-compose.v1.0.0.yml up -d

# --- 步骤 5: 检查服务状态 ---

# 等待约 30-60 秒，让所有服务完成启动和健康检查。
# 最终应该看到所有服务的状态都是 `healthy` 或 `Up`。
docker-compose -f docker-compose.v1.0.0.yml ps

# --- 步骤 6: 初始化数据库和用户 ---

# 这是首次部署必须执行的关键步骤！
# 它会在 `backend` 容器内部运行一个脚本，来创建数据库表、
# 导入初始系统配置，并创建默认的 `admin` 用户。(首次部署需要)
docker exec -it tradingagents-backend python scripts/import_config_and_create_user.py

# --- 步骤 7: 访问系统 ---

# 所有服务现在都通过 NGINX 统一对外提供服务。
# 浏览器打开以下地址:
# http://localhost

# 使用默认凭据登录:
# 用户名: admin
# 密码: admin123

# 容器关闭
docker-compose -f docker-compose.v1.0.0.yml down

# --- 恭喜！部署完成！ ---