# API 连通性测试 & 模型获取

单文件静态网页：选择或输入 **Base URL** 和 **API Key**，发送 `GET {base}/models` 验证连通性并列出可用模型。

在线地址：<https://badamu666.github.io/api-connect-test/>

## 特性

- **零依赖、零构建**：CSS / JS 全部内联，无任何外部脚本、样式、图片或 CDN 引用，直接 `git push` 即由 GitHub Pages 发布
- **无硬编码默认地址**：Base URL 默认为空，点上方预设标签一键填入，或手动输入任意自定义地址
- **29 个内置预设**：国际厂商 / 国内厂商 / 本地推理三组 + 自定义，每条带**实测 CORS 状态**标记
- **按厂商适配鉴权头**：OpenAI 兼容走 `Authorization: Bearer`；Anthropic 走 `x-api-key` + `anthropic-version`；Gemini 走 `x-goog-api-key`
- **Key 不落盘**：只保留在页面内存中；`localStorage` 仅记住你自己上次用的 Base URL，不存 Key
- 响应结构兼容 `{ "data": [...] }` 与直接数组；支持一键复制模型 ID、折叠查看原始响应

## 预设的 CORS 标记含义

| 标记 | 含义 |
|---|---|
| 🟢 绿点 | 实测该端点下发 CORS 头，浏览器可直接调用 |
| 🔴 红点 | 实测端点可达但**不返回 CORS 头**，浏览器直连必然被拦 → 需填你自己的反代地址 |
| 🟡 黄点 | 本机网络无法直连该域名（直连与代理均失败），**CORS 未核实** |
| 🟣 紫点 | 本地推理服务（Ollama / LM Studio），需本机已启动 |

实测方式：对 `{base}/models` 发带 `Origin` 头的请求，检查响应里的 `Access-Control-Allow-Origin`，并用 `OPTIONS` 预检验证是否放行 `Authorization` 请求头。

### 实测结论（2026-11-27）

| 厂商 | Base URL | CORS | 备注 |
|---|---|---|---|
| OpenRouter | `https://openrouter.ai/api/v1` | 🟢 `*` | 无鉴权即可列出 477 个模型 |
| xAI Grok | `https://api.x.ai/v1` | 🟢 `*` | |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta` | 🟢 回显 | 鉴权用 `x-goog-api-key`，页面已适配 |
| Fireworks AI | `https://api.fireworks.ai/inference/v1` | 🟢 `*` | |
| DeepSeek | `https://api.deepseek.com/v1` | 🟢 回显 | |
| 硅基流动 | `https://api.siliconflow.cn/v1` | 🟢 `*` | |
| 阿里云百炼 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | 🟢 `*` | |
| 百炼国际站 | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` | 🟢 `*` | |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | 🟢 回显 | |
| Kimi 国内 / 国际 | `https://api.moonshot.cn/v1` / `https://api.moonshot.ai/v1` | 🟢 回显 | |
| MiniMax | `https://api.minimaxi.com/v1` / `https://api.minimax.io/v1` / `https://api.minimax.chat/v1` | 🟢 回显 | 旧域名 `minimax.chat` 仍可用 |
| 腾讯混元 | `https://api.hunyuan.cloud.tencent.com/v1` | 🟢 回显 | |
| 阶跃星辰 | `https://api.stepfun.com/v1` | 🟢 回显 | |
| 百度千帆 | `https://qianfan.baidubce.com/v2` | 🟢 `*` | 无鉴权返 403 属正常 |
| Anthropic | `https://api.anthropic.com/v1` | 🔴 | 需 `x-api-key`；直连必被拦 |
| Groq | `https://api.groq.com/openai/v1` | 🔴 | |
| Together AI | `https://api.together.xyz/v1` | 🔴 | |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` | 🔴 | 端点可达但不返回 CORS 头 |
| Cohere | `https://api.cohere.com/v2` | 🔴 | |
| 火山方舟 豆包 | `https://ark.cn-beijing.volces.com/api/v3` | 🔴 | |
| 讯飞星火 | `https://spark-api-open.xf-yun.com/v1` | 🔴 | |
| OpenAI | `https://api.openai.com/v1` | 🟡 | 本机不可达，未核实 |
| Mistral | `https://api.mistral.ai/v1` | 🟡 | 本机不可达，未核实 |

> 零一 Yi（`https://api.lingyiwanwu.com/v1`）实测返回 **410 Gone**，服务已停止，未收录进预设。

## 使用

1. 打开在线地址
2. 点一个预设标签（或手动填自定义地址）——Base URL 一般以 `/v1` 结尾
3. 填入 API Key，点「测试并获取模型」

**本地推理**：先启动 Ollama（默认 `http://localhost:11434/v1`）或 LM Studio（`http://localhost:1234/v1`），再选对应预设。Chrome / Firefox 允许 https 页面请求 `http://localhost`。

## 已知限制：跨域（CORS）

页面在浏览器里**直接**请求目标 API，能否成功取决于**对方服务是否下发 CORS 响应头**，与本站怎么部署无关（本地双击打开也一样）。若报「网络或 CORS 错误」，把请求 URL 贴到浏览器新标签直接打开，看响应头里有没有 `Access-Control-Allow-Origin`；没有就得走自建转发层（如 Cloudflare Worker 反代）。

## 部署说明

纯静态托管，`index.html` + 空的 `.nojekyll`（跳过 Jekyll 处理）两个文件即可。
GitHub Pages 免费版只对**公开仓库**开放；仓库级站点不占用账号的个人站点名额。

## 注意

本页面会收集使用者输入的 API Key。若要公开分发，注意被 fork 的副本可能被改动默认地址来收集误输入的 Key——使用者请认准官方地址。
