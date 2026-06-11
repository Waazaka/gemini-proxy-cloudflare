注意 openclaw目前中转调用gemini不支持自定义api 所以配置设置都是基于自定义openai格式！！

这段 Cloudflare Workers 代码是一个**专门针对 Google Gemini API 优化的“中转适配代理”**。它不仅能帮助您在国内网络环境中顺畅调用 Gemini，还针对 AI Agent（如 OpenClaw）在调用工具和修改文件时遇到的各种顽固报错进行了深度的协议修补。

以下是这段代码的优势、解决的问题以及具体的部署使用指南：

---

### 一、 它解决了什么问题？（核心优势）

在不使用代理的情况下，直接用第三方客户端（如 OpenClaw）将 Gemini 当作 OpenAI 接口调用时，常常会遇到以下报错。这段代码逐一解决了解这些问题：

1. **解决工具 Schema 格式不兼容报错（HTTP 400）：**
   * **问题：** 许多客户端（包括 OpenClaw）生成的工具调用参数中含有 `const`、`$schema`、`patternProperties` 或嵌套的 `anyOf` / `oneOf`。Gemini 官方 API 对此极其严格，检测到这些字段会直接返回 400 报错。
   * **解决：** 代码中的 `sanitizeSchema` 函数会**递归净化 JSON Schema**，自动剔除 Google 不支持的多余修饰符，确保 OpenClaw 的文件操作工具能正常加载。

2. **解决 Gemini 3 系列模型的“思维签名”报错（HTTP 400）：**
   * **问题：** 当调用新模型（如 Gemini 3.x 系列）进行多轮工具调用时，Google 强制要求客户端在下一轮对话中原样返回之前的 `thought_signature`（思维签名）。由于常规 OpenAI 客户端不具备保存此签名的机制，导致第二轮对话直接报错 `missing thought_signature`。
   * **解决：** 代码中增加了 `sanitizeRequestBody` 逻辑，在检测到缺失签名时，**自动补全官方允许的绕过标识** `"skip_thought_signature_validator"`，从而彻底打通多轮 Agent 工具调用的闭环。

3. **应对高频调用下的 429 频控限制（HTTP 429）：**
   * **问题：** 正如您之前遇到的情况，Agent 执行任务时会在极短时间内发起多次请求，极易触发 Gemini 的频控并导致 OpenClaw 判定所有模型整体冷却。
   * **解决：** 代码中**内置了 429 自动捕获与静默重试机制**。一旦代理服务器发现 Google 返回了 429 频控报错，它会在后台静默等待 2.5 秒，自动发起第二次尝试。在 OpenClaw 看来，请求只是稍微慢了一点，但整个执行流不会中断，成功规避了前端的强制锁定。

4. **处理不兼容的 OpenAI 独有参数：**
   * **问题：** 部分客户端默认会携带类似 `store`、`reasoning_effort`（O1/O3 系列模型特有参数）或带斜杠的模型名称（如 `openai/gemini-2.5-flash`）。
   * **解决：** 代理在发送给 Google 前，会**自动剥离不兼容参数**，并将模型名称净化为 Google 识别的标准格式。

5. **网络直连与安全密钥保护：**
   * **运行在 Cloudflare CDN 边缘：** 解决了国内网络无法直连 Google API 的问题，且速度极快。
   * **隐藏真实 Key：** 您可以对客户端公开一个自定义的密码（`PROXY_TOKEN`），代理会在服务器端安全地将其替换为真实的 `GOOGLE_API_KEY`，防止您的谷歌 API 密钥在前端配置中泄露。

---

### 二、 这个代码怎么用？（部署指南）

该代码专为 **Cloudflare Workers** 设计，您可以完全免费部署它。

#### 第一步：在 Cloudflare 中创建 Worker
1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 点击左侧菜单栏的 **Workers & Pages**（Workers 和 Pages）。
3. 点击 **Create Application**（创建应用程序），选择 **Create Worker**（创建 Worker）。
4. 给 Worker 起一个名字（例如 `gemini-proxy`），点击 **Deploy**（部署）。
5. 部署完成后，点击 **Edit Code**（编辑代码），删掉编辑器里的默认代码，将**上文给出的整段 JavaScript 代码**粘贴进去，点击右上角的 **Save and deploy**（保存并部署）。

#### 第二步：配置环境变量（Secrets）
必须在 Cloudflare 的后台配置好您的真实 Key 和安全密码，代理才能正常工作：
1. 回到该 Worker 的主页面，点击 **Settings**（设置）选项卡，选择 **Variables**（变量）。
2. 在 **Environment Variables**（环境变量）区域，点击 **Add variable**，添加以下两个变量：type secret 
   * **`GOOGLE_API_KEY`**：填入您在 Google AI Studio 申请的真实 Gemini API 密钥（例如 `AIzaSy...`）。
   * **`PROXY_TOKEN`**：自定义一个强密码（例如 `my_private_pass_123`），用于保护您的代理不被他人滥用。
3. 添加完成后，点击 **Save and deploy**（保存并部署）使其生效。

#### 第三步：在 OpenClaw 或其他客户端中配置
部署成功后，Cloudflare 会为您提供一个二级域名（例如：`https://gemini-proxy.xxxxx.workers.dev`）。
也可以 绑定自己的域名

在 OpenClaw 的配置文件或设置界面进行如下更改：
**provider是自定义openai******
* **API 接口地址（Base URL）：** 填入您的 Worker 域名，并加上 `/v1` 后缀：
  `https://gemini-proxy.xxxxx.workers.dev/v1`
* **API Key：** **不要**填写谷歌的 Key，而是填写您刚才在环境变量中自定义的 **`PROXY_TOKEN`**（例如 `my_private_pass_123`）。
* **选择模型：** 填写你想使用的模型名称（例如 `gemini-2.5-flash` 或 `gemini-1.5-pro`），代理会自动为您完成路由。
