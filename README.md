# API 连通性测试 & 模型获取

单文件静态网页：输入 **Base URL** 和 **API Key**，发送 `GET {base}/models` 验证连通性并列出可用模型。

在线地址：<https://badamu666.github.io/api-connect-test/>

## 特性

- **零依赖、零构建**：CSS / JS 全部内联，无任何外部脚本、样式、图片或 CDN 引用，直接 `git push` 即由 GitHub Pages 发布
- **Key 不落盘**：只保留在页面内存中，通过 `Authorization` 头发往你自己填写的 Base URL；`localStorage` 只记住 Base URL，不存 Key
- **响应结构兼容**：标准 `{ "data": [...] }` 与直接数组两种都认
- 支持把模型 ID 列表一键复制；原始响应可折叠查看

## 使用

1. 打开在线地址
2. Base URL 一般以 `/v1` 结尾，例如 `https://apihub.agnes-ai.com/v1`
3. 填入 API Key，点「测试并获取模型」

## 已知限制：跨域（CORS）

页面在浏览器里**直接**请求目标 API，是否成功取决于**对方服务是否下发 CORS 响应头**，与本站怎么部署无关（本地双击打开也一样）。若报「网络或 CORS 错误」，把请求 URL 贴到浏览器新标签直接打开，看响应头里有没有 `Access-Control-Allow-Origin`；没有就得走自建转发层。

已实测（2026-11-27）：

| 目标 API | 预检 OPTIONS | 关键 CORS 头 | 结论 |
|---|---|---|---|
| `apihub.agnes-ai.com/v1/models` | 204 | `Access-Control-Allow-Origin: *`、`Allow-Headers: *` | 可用 |
| `openrouter.ai/api/v1/models` | 204 | `Access-Control-Allow-Origin: *`、`Allow-Headers` 含 `Authorization` | 可用 |

换用其他中转 / 自建网关时，请自行用同样方法验证。

## 部署说明

纯静态托管，`index.html` + 空的 `.nojekyll`（跳过 Jekyll 处理）两个文件即可。
GitHub Pages 免费版只对**公开仓库**开放；仓库级站点不占用账号的个人站点名额。

## 注意

本页面会收集使用者输入的 API Key。若要公开分发，注意被 fork 的副本可能被改动默认 Base URL 来收集误输入的 Key——使用者请认准官方地址。
