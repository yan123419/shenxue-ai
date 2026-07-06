# API 说明

后端主服务为 `answer-service`，默认端口为 `8000`，API 前缀为 `/v1`。

## POST /v1/ask

提交用户问题，并通过 SSE 流式返回模型回答。

### 请求方式

`multipart/form-data`

### 请求字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 否 | 用户问题文本。text、image、image_url 至少提供一个 |
| subject | string | 否 | 学科类型，支持 general、math、chinese、english |
| image | file | 否 | 上传的题目图片 |
| image_url | string | 否 | 图片 URL |
| stream | boolean | 否 | 是否流式返回，默认 true |

### SSE 返回格式

每个事件以 `data:` 开头，内容为 JSON 字符串：

```json
{
  "type": "text",
  "content": "这里是回答片段",
  "metadata": {}
}
```

常见 `type`：

| type | 说明 |
| --- | --- |
| start | 开始处理 |
| text | 文本回答片段 |
| image | 可视化图片 URL |
| warning | 非致命警告 |
| error | 错误信息 |
| done | 回答结束 |

## POST /v1/ask/sync

非流式问答接口，适合调试或自动化测试。

### 请求示例

```json
{
  "subject": "math",
  "text": "画出 y=x^2 的函数图像，并解释顶点和开口方向",
  "stream": false
}
```

## GET /v1/subjects

获取支持的学科列表。

## GET /health

后端健康检查接口，用于部署平台探活。
