# 部署说明

推荐演示部署：

- 前端：Vercel
- 后端：Render 或 Railway
- Redis：部署平台托管 Redis 或云 Redis

## 1. GitHub

仓库地址：

```text
https://github.com/yan123419/shenxue-ai.git
```

推送前确认不要提交 `.env`、`node_modules`、`python-v3117.tar`、运行时生成的图片、压缩包和缓存文件。

## 2. 前端部署到 Vercel

在 Vercel 新建项目，选择 GitHub 仓库。

推荐配置：

| 配置项 | 值 |
| --- | --- |
| Root Directory | `shenxue_frontend` |
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

环境变量：

```env
VITE_TITLE=深学 AI
VITE_API_BASE=https://your-backend-domain.com
```

注意：`VITE_API_BASE` 要填写后端部署后的公网地址。

## 3. 后端部署建议

后端包含 `answer-service`、`viz-service`、Redis 三部分。本地 Docker Compose 通过共享静态目录让 answer-service 访问可视化图片。如果云平台把 answer-service 和 viz-service 分开部署，需要进一步把图片上传到 OSS/S3，或让前端直接访问 viz-service 的图片公网地址。

面试演示建议优先选择云服务器 Docker Compose 或 Railway 多服务方式部署，链路更接近本地。

### 云服务器 Docker Compose

```bash
git clone https://github.com/yan123419/shenxue-ai.git
cd shenxue-ai/shenxue_backend/shenxue-ai
cp env.example .env
```

编辑 `.env`：

```env
DASHSCOPE_API_KEY=你的 DashScope Key
VIZ_SERVICE_BASE_URL=https://你的后端域名
```

启动：

```bash
docker compose up -d --build
```

确认：

```text
https://你的后端域名/health
https://你的后端域名/docs
```

### Render / Railway

如果使用 Render 或 Railway，请分别创建：

- Redis 服务
- viz-service 后端服务
- answer-service 后端服务

`answer-service` 环境变量：

```env
DASHSCOPE_API_KEY=你的 DashScope Key
REDIS_URL=Redis 连接地址
VIZ_SERVICE_URL=viz-service 的内部或公网地址
VIZ_SERVICE_BASE_URL=answer-service 的公网地址
LOG_LEVEL=INFO
```

`viz-service` 环境变量：

```env
REDIS_URL=Redis 连接地址
STATIC_FILES_PATH=/app/static
LOG_LEVEL=INFO
```
