# 架构说明

## 总体链路

```text
用户
  ↓
React 前端
  ↓ POST /v1/ask
FastAPI answer-service
  ↓
AnswerOrchestrator
  ├─ Redis 缓存查询
  ├─ DashScope 大模型调用
  └─ viz-service 可视化服务
        ├─ NeedChecker 判断是否需要画图
        └─ VisualizationEngine 使用 Matplotlib 生成图片
  ↓
SSE 流式返回 text/image/done
  ↓
前端逐段渲染 Markdown、KaTeX 和可视化图片
```

## 前端职责

- 首页输入问题并创建会话。
- 聊天页展示用户消息和 AI 回答。
- 支持图片上传与粘贴。
- 通过 Axios 调用后端接口。
- 解析 SSE 流式数据。
- 使用 Markdown 和 KaTeX 渲染大模型返回内容。
- 展示后端生成的数学可视化图片。

## 后端职责

### answer-service

- 接收前端文字、图片、学科参数。
- 校验请求参数与图片文件。
- 构建统一 `QuestionRequest`。
- 调用 DashScope 大模型。
- 通过 SSE 返回回答片段。
- 调用 Redis 缓存成功回答。
- 根据学科和题目内容调用可视化服务。

### viz-service

- 判断题目是否需要可视化。
- 根据关键词和数学表达式选择图形类型。
- 使用 Matplotlib 生成函数图像、几何图形或坐标图。
- 保存图片并返回图片地址。

### shared

- 存放请求模型、响应模型、学科枚举与公共工具。
- 保持多个后端服务之间的数据结构一致。

## Agent 化说明

当前项目更准确地说是一个 AI Chat 应用或大模型应用原型。它具备部分 Agent 化基础，例如可以在回答之外调用可视化工具。

如果升级为 Agent，需要增加意图识别、任务拆解、工具选择、工具调用结果观察、多轮规划、用户学习记录与长期记忆，以及题库、知识库、批改、推荐等工具层。
