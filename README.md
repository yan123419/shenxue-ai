# 深学 AI - 教育问答与数学可视化助手

深学 AI 是一个面向教育场景的大模型应用原型。用户可以输入文字问题或上传题目图片，系统通过大模型生成结构化解答，并在数学题场景下自动判断是否需要生成函数图像、几何图形或坐标辅助图。

## 项目亮点

- AI 问答：基于 DashScope 大模型 API 生成学科化回答。
- 流式输出：后端通过 SSE 返回回答片段，前端逐段展示，接近 ChatGPT 体验。
- 图片输入：支持上传或粘贴题目图片，后端转为多模态请求。
- 数学公式：前端支持 Markdown 与 KaTeX 渲染。
- 数学可视化：后端根据题目类型调用 Matplotlib 生成 PNG 图形。
- 缓存优化：Redis 缓存成功回答，降低重复调用成本。
- 服务化架构：FastAPI 拆分问答服务、可视化服务和共享模型层，支持 Docker Compose 本地运行。

## 技术栈

前端：React 18、TypeScript、Vite、Ant Design、Axios、React Router、Markdown/KaTeX、SCSS/CSS Modules。

后端：Python 3.11、FastAPI、Pydantic、Redis、Docker Compose、Matplotlib、NumPy、DashScope API。

## 目录结构

```text
.
├── shenxue_frontend/                 # React 前端
│   ├── src/
│   ├── package.json
│   └── vercel.json
├── shenxue_backend/
│   └── shenxue-ai/
│       ├── answer-service/           # 问答服务
│       ├── viz-service/              # 数学可视化服务
│       ├── shared/                   # 共享请求/响应模型与工具
│       ├── docker-compose.yml
│       └── env.example
├── docs/
│   ├── API.md
│   ├── ARCHITECTURE.md
│   └── DEPLOYMENT.md
└── README.md
```

## 本地运行

### 1. 启动后端

```bash
cd shenxue_backend/shenxue-ai
copy env.example .env
```

编辑 `.env`，填入你的 DashScope Key：

```env
DASHSCOPE_API_KEY=sk-your_dashscope_api_key_here
```

启动后端服务：

```bash
docker compose up -d --build
```

后端入口：

- API: `http://localhost:8000/v1`
- 文档: `http://localhost:8000/docs`
- 健康检查: `http://localhost:8000/health`

### 2. 启动前端

```bash
cd shenxue_frontend
npm install
copy .env.example .env
npm run dev
```

前端默认访问：`http://localhost:5181`

## 核心接口

- `POST /v1/ask`：提交问题，支持文字、图片、学科参数，返回 SSE 流式回答。
- `GET /v1/subjects`：获取支持的学科列表。
- `POST /v1/ask/sync`：非流式问答接口。
- `GET /health`：服务健康检查。

更多接口说明见 [docs/API.md](docs/API.md)。

## 演示部署

推荐演示部署方式：

- 前端：Vercel
- 后端：Render 或 Railway
- Redis：Render/Railway Redis 或云 Redis

部署说明见 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)。

## 面试说明

这个项目适合用于展示 AI 产品从需求到交互的设计能力、大模型应用服务化能力、前后端接口联调能力、SSE 流式响应理解、Prompt Engineering 与学科化输出设计，以及大模型应用中的缓存、可视化和异常兜底思路。
