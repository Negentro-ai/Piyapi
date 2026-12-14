<div align="center">

<p>
  <img src="piyapi.png" width="400" alt="PiyAPI by Negentro"/>
</p>

<p>
  <a href="benchmark.md">
    <img src="badge-award.svg" width="290" height="58" alt="#1 Memory Layer Of The Day"/>
  </a>
</p>

<p><b>面向 AI 代理的记忆层：跨会话记住每位用户，只把每个回答所需的内容发送给模型。</b></p>

<p>
  <a href="https://docs.negentro.tech">文档</a> &middot;
  <a href="https://docs.negentro.tech/quickstart">快速开始</a> &middot;
  <a href="https://piyapi.cloud/">控制台</a>
</p>

<p>
  &#x1F1FA;&#x1F1F8; <a href="README.md">English</a> &nbsp;|&nbsp; &#x1F1E8;&#x1F1F3; <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://www.npmjs.com/package/@piyapi/sdk"><img src="https://img.shields.io/npm/v/@piyapi/sdk?style=flat-square&color=5146B8&logo=npm&logoColor=white" alt="npm"/></a>
  <a href="https://pypi.org/project/piyapi-memory/"><img src="https://img.shields.io/pypi/v/piyapi-memory?style=flat-square&color=5146B8&logo=python&logoColor=white" alt="PyPI"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-5146B8?style=flat-square" alt="License"/></a>
  <a href="https://api.piyapi.cloud/health"><img src="https://img.shields.io/badge/Status-Operational-10b981?style=flat-square&logo=statuspage&logoColor=white" alt="System Status"/></a>
  <a href="#分类-mcp-工具目录"><img src="https://img.shields.io/badge/MCP_Tools-63-5146B8?style=flat-square&logo=anthropic&logoColor=white" alt="MCP Tools"/></a>
  <a href="#测试与验证"><img src="https://img.shields.io/badge/Tests-9258%20Passed-10b981?style=flat-square&logo=jest&logoColor=white" alt="Tests"/></a>
</p>

<p>
  <a href="benchmark.md"><strong>&#x1F4C4; 阅读 PiyAPI 长期记忆引擎基准测试报告 &rarr;</strong></a>
</p>

</div>

---

## [基准测试成绩（2026年11月）](benchmark.md)

**[BEAM-1M](reports/BEAM.md) 84.1%** · **[BEAM-10M](reports/BEAM.md) 80.5%** · **[LongMemEval-S](reports/longmem.md) 93.6%** · **recall@10 99.4%** · **LoCoMo 96.0%** · **比完整历史少 97% 的 token**

五项长期记忆基准测试，均不使用答案提示，并按各竞品自己的评测协议运行。PiyAPI 在 [BEAM-1M](reports/BEAM.md) 上领先 mem0 14.0 个百分点，
在一千万 token 规模下（[BEAM-10M](reports/BEAM.md)）领先 30.0 个百分点（在 230 道带数值题上使用同一确定性评判，分别领先 +14.5 和 +31.0 个百分点）；在 [LongMemEval](reports/longmem.md) 上以七分之一的上下文达到与 Mastra 相同的分数（单次 `gpt-5-mini` 读取 **91.4% / 457/500**，3.8k token；双读路由 **93.6% / 468/500**，4.1k token）；在 Supermemory 自己的基准 xAFS 上，每个正确答案所需 token 比 Supermemory 少 6.1 倍。

| 基准（题数） | PiyAPI | 对比对象 | 领先幅度 | 评测条件 |
|---|---|---|---|---|
| [BEAM-1M](reports/BEAM.md) (700) | **84.1%** 通过（589/700；中位 5.4k token） | mem0 70.1%（491/700；200 条记忆） | **+14.0 个百分点**；35 段对话中 29 段领先（McNemar *p* < 10⁻¹³） | mem0 的答题提示、评判提示和通过规则；PiyAPI 由 Claude Sonnet 5.5 作答，mem0 由 gpt-5 作答 |
| [BEAM-10M](reports/BEAM.md) (200) | **80.5%** 通过（161/200；中位 7.5k token） | mem0 50.5%（101/200；200 条记忆） | **+30.0 个百分点**；10 段对话全部领先 | 同上；从 1M 到 10M，PiyAPI 下降 **3.6 个百分点**（平均分 0.749→0.689），mem0 下降 **19.6 个百分点**（0.641→0.486） |
| [BEAM](reports/BEAM.md)，确定性评判 (230) | **84.3%** (1M) · **82.8%** (10M) | mem0 69.8% (1M) · 51.7% (10M) | **+14.5 个百分点** (1M) · **+31.0 个百分点** (10M) | 双方使用同一无模型确定性评判脚本（`value_judge.ts`） |
| [BEAM-1M](reports/BEAM.md)，记忆对记忆 (500) | **397** 题通过 | past.dev 359 | **多 38 题**；评分 +5.7（95% CI 3.1 至 8.1） | 双方使用同一作答模型（Claude Haiku 5.5）、同一提示和同一评判；past.dev 公开的检索结果 |
| [LongMemEval-S](reports/longmem.md) (500) | **93.6%**（468/500，每次读取 4.1k token）· 单读 **91.4%**（457/500，3.8k token） | Mastra 93.6%（468/500，约 30k token） | **分数相同，上下文少 7 倍** | 官方 `gpt-4o` 评判；`gpt-5-mini` 读取两次，不一致的 64 题由 `gpt-5` 作答；上下文组装中位 70 ms / p99 190 ms |
| [LongMemEval-S](reports/longmem.md) 检索 (470) | **99.4%** recall@10，**98.5%** recall@5，3.5k token 全证据轮次 **94.9%** | 朴素向量检索 98.1%、96.8%、43.6% | 前 5 条中命中确切证据轮次 **+13.2 个百分点**（94.7% 对 81.5%） | LongMemEval 自带的检索指标；相同的记忆和嵌入模型；知识更新最新值 72/72 全部召回 |
| LoCoMo，正确标注题 (1,441) | **96.0%**（检索深度 50） | mem0 93.3% | **+2.6 个百分点**；仅 PiyAPI 答对 68 题，仅 mem0 答对 30 题 | mem0 的评判提示；评判模型不同 |
| ConvoMem (2,843) | **95.6%**；事实召回 99.4% | 尚无厂商公布成绩 | | Supermemory 的 MemoryBench 协议 |
| xAFS (102) | 每个正确答案 **59k** token | Supermemory SMFS 359k | **token 少 6.1 倍** | Supermemory 的基准及其核心指标 |
| Claude 上的 token 成本 (120) | 每题 **4.5k** token | 完整历史 168k | **少 97.3%**；在 Claude Opus 5.5 上每 1,000 题 $24.30 对 $678 | Claude 精确 token 计数；不含提示缓存的模型费用 |

若将超过 mem0 4,096 token 预算的答案计为失败，[BEAM](reports/BEAM.md) 成绩为 81.1% 和 76.5%（Sonnet），以及 74.9% 和 68.0%（Haiku）。在 [LongMemEval-S](reports/longmem.md) 上，全部 500 题在开发期间均被检查过（已调优），单读 `PiyAPI-Mini` 每 1,000 题成本为 $1.87（双读路由 `PiyAPI-Route-2` 为 $5.21），且写入时不调用 LLM。完整方法与全部说明：
[LongMemEval-S 报告](reports/longmem.md) · [BEAM 报告](reports/BEAM.md) · [评测脚本与说明](eval_harness/README.md) · [PiyAPI 基准测试报告（PDF）](https://www.negentro.tech/reports/piyapi-benchmark-results-2026-11.pdf) · [negentro.tech/research](https://www.negentro.tech/research) · [GitHub 上公开的每道题、答案与评判](https://github.com/Negentro-ai/piyapi-benchmarks)

<p align="center">
  <a href="benchmark.md"><img src="https://img.shields.io/badge/完整基准结果-查看详情-5146B8?style=flat-square&logo=databricks&logoColor=white" alt="完整基准结果"/></a>
</p>

---

## PiyAPI 是什么？

**PiyAPI** 是面向 AI 代理的记忆层，由 [Negentro](https://www.negentro.tech) 打造。你的应用保存每位用户的对话、文档和事实；当用户提问时，PiyAPI 只返回回答所需的几千个 token（附带日期，以及所用记忆的回执），而不是整段历史。可通过 REST API、TypeScript 与 Python SDK，或在 Claude Code、Cursor 等 MCP 客户端中通过 MCP 服务器使用。

**在竞品自己的基准上、按竞品自己的规则领先：** 按 mem0 的协议，PiyAPI 在 [BEAM-1M](reports/BEAM.md) 上通过 **84.1%**（mem0 70.1%），在 [BEAM-10M](reports/BEAM.md) 上通过 **80.5%**（mem0 50.5%）；在 Supermemory 自己的 xAFS 上，每个正确答案所需 token 比 Supermemory 的 SMFS 少 **6.1 倍**；在 [LongMemEval](reports/longmem.md) 上，单次 `gpt-5-mini` 读取答对 **500 题中的 457 题（91.4%）**（3.8k token），双读路由答对 **468 题（93.6%）**，与 Mastra 相同，但每次读取只用 4.1k token（Mastra 约 30k）。recall@10 达 **99.4%**，发送的 token 比完整历史少 **97%**；历史越长优势越明显：在 [BEAM](reports/BEAM.md) 上从一百万 token 增至一千万 token，PiyAPI 通过率只下降 **3.6 个百分点**（平均分 **-0.060**），而 mem0 下降 **19.6 个百分点**（**-0.155**）。[所有答案均已公开](https://github.com/Negentro-ai/piyapi-benchmarks) · [PiyAPI 与 mem0、Mastra、Supermemory 的对比](https://www.negentro.tech/compare)。

<sub>PiyAPI 是 Negentro（negentro.tech）的产品，与 PiAPI（piapi.ai）无关；Negentro 也不是 negentro.com。</sub>

| | |
|---|---|
| 🧠 **内存引擎** | 统一的 8 操作原语：存储、检索、更新、删除、合并、摘要、置顶、验证。自动处理时态变化、事实冲突与遗忘机制。 |
| 🔍 **混合检索** | 在单次查询中结合密集向量相似度与 BM25 关键词检索。支持 Alpha 混合参数调节。 |
| 🤖 **认知 RAG** | 上下文感知的问答并自动生成引用。不仅是检索，更是基于记忆图谱的深度推理。 |
| 🕰️ **双时态时间旅行** | 结合 PiyGraph 知识图谱与 `valid_at` 及 `system_at` 推理。查询任意历史时间点的数据状态。 |
| 🔌 **12 大数据连接器** | Google Drive · Notion · GitHub · Slack · Jira/Confluence · Gmail/Calendar · Web Clipper · ChatGPT (`openai`) · Claude · Gemini · Obsidian · OpenClaw —— 基于实时 CDC Webhook 自动同步。 |
| 📄 **多模态处理** | PDF、图像 (OCR)、视频 (转录)、代码 (AST 感知分块)。上传即可使用。 |
| 🔐 **隐私与合规** | PHI/PII 敏感信息脱敏（`/api/v1/tokenize`）、Token 化、SAML 2.0 & OIDC 单点登录、法定保留、数据驻留及地理围栏。 |
| 🌿 **推测性记忆分支** | 创建记忆分支、对比差异并合并 —— 就像为你的 AI 知识库使用的 Git。 |
| 🧩 **63 个 MCP 工具** | 为 Claude Code、Cursor、Codex、Claude Desktop、VS Code、Windsurf、Zed 等 MCP 客户端提供记忆；6 个工具的 core 配置让提示更精简。 |
| 🔑 **自带密钥 (BYOK, 8 家厂商)** | 支持 OpenAI、Anthropic、Google Gemini、DeepSeek、Mistral、Groq、Cohere、Perplexity 的自动故障转移和智能路由。 |

---

## 使用 PiyAPI

<table>
<tr>
<td width="33%" valign="top">

### 🧑‍💻 我是 AI 工具用户

为 Claude Code、Cursor、Codex、Windsurf 和 Claude Desktop 赋予**跨对话的持久记忆**。

**[→ MCP 配置](#给你的-ai-赋予记忆--mcp-配置)**

</td>
<td width="33%" valign="top">

### 🔧 我正在构建 AI 产品

只需**一个 API**，即可为你的智能体和应用集成记忆、认知 RAG、用户画像、知识图谱和 12 个连接器。

**[→ 开发者快速开始](#使用-piyapi-进行开发)**

</td>
<td width="33%" valign="top">

### 🖥️ 专属部署

企业版可在专属或私有化基础设施上运行 PiyAPI，提供 SSO/SAML、审计日志及数据与部署控制。

**[→ 联系我们](https://www.negentro.tech/company)**

</td>
</tr>
</table>

---

## 给你的 AI 赋予记忆 — MCP 配置

PiyAPI 自带完整的模型上下文协议 (MCP) 服务器，提供 63 个工具（core 配置为 6 个）、7 个提示词、7 个资源和 3 个资源模板。

将其添加到您的 `claude_desktop_config.json` 或 `mcp_config.json`:

```json
{
  "mcpServers": {
    "piyapi": {
      "command": "npx",
      "args": ["-y", "@piyapi/mcp-server"],
      "env": {
        "PIYAPI_API_KEY": "your_piyapi_api_key_here",
        "PIYAPI_BASE_URL": "https://api.piyapi.cloud"
      }
    }
  }
}
```

或直接使用远程 MCP 服务器：

```json
{
  "mcpServers": {
    "piyapi": {
      "url": "https://mcp.piyapi.cloud/mcp"
    }
  }
}
```

**支持的客户端：** Claude Desktop · Cursor · Windsurf · VS Code · Claude Code · OpenCode

### 你的 AI 将获得什么

| 工具 | 功能 |
|---|---|
| `memory` | 存储、更新、合并或遗忘信息。8个操作原语集成在统一接口中。 |
| `recall` | 在记忆库中进行混合检索——向量相似度 + 关键词匹配，支持可调的 Alpha 参数。 |
| `context` | 将你的完整画像、偏好和最近活动注入到对话上下文中。 |
| `ask` | 认知 RAG——通过记忆图谱回答问题并自动生成引用。 |
| `graph` | 遍历 PiyGraph 知识图谱，执行双时态时间旅行查询。 |

---

## 使用 PiyAPI 进行开发

如果你正在构建 AI 代理或应用，PiyAPI 通过单一 API 为你提供完整的上下文技术栈——内存、认知 RAG、知识图谱、用户画像、数据连接器及文件处理。

### 安装

```bash
npm install @piyapi/sdk    # 或者: pip install piyapi-memory
```

### 快速开始

<details>
<summary><b>TypeScript / Node.js</b></summary>

```typescript
import { PiyAPIClient } from '@piyapi/sdk';

const client = new PiyAPIClient({
  apiKey: process.env.PIYAPI_API_KEY!,
  baseUrl: 'https://api.piyapi.cloud',
});

// 1. 存储记忆
await client.memories.create({
  content: '用户偏好深色模式 UI，主要使用 React 和 TypeScript 进行开发。',
  metadata: { source: 'onboarding_chat', user_id: 'usr_9918' },
});

// 2. 混合检索 — 一次调用结合向量与关键词
const results = await client.search({
  query: '用户偏好的前端框架是什么？',
  limit: 5,
  alpha: 0.7, // 0 = 纯关键词, 1 = 纯向量
});

// 3. 带有引用的认知 RAG
const answer = await client.ask({
  query: '总结用户的代码偏好和 UI 选择。',
  temperature: 0.2,
});

// 4. 双时态时间旅行查询（独特功能）
const snapshot = await client.graph.query({
  valid_at: '2026-01-15T00:00:00Z',
  system_at: '2026-03-01T00:00:00Z',
  query: '当时用户的角色是什么？',
});

// 5. 记忆分支（独特功能）
const branch = await client.branches.create({ name: 'experiment-a', base: 'main' });
const diff = await client.branches.diff('main', 'experiment-a');
await client.branches.merge('experiment-a', 'main');
```
</details>

<details>
<summary><b>Python</b></summary>

```python
from piyapi_memory import PiyAPIClient

client = PiyAPIClient(api_key="sk_live_...")

# 1. 存储记忆
client.memories.create(
    content="用户偏好深色模式 UI，主要使用 React 和 TypeScript 进行开发。",
    metadata={"source": "onboarding_chat", "user_id": "usr_9918"}
)

# 2. 混合检索
results = client.search(query="前端框架偏好", limit=5, alpha=0.7)

# 3. 认知 RAG
answer = client.ask(query="总结用户偏好", temperature=0.2)
print(answer.response)
print(answer.citations)

# 4. 双时态时间旅行查询（独特功能）
historical_facts = client.graph.time_travel(
    query="当时用户的角色是什么？",
    as_of_date="2026-01-15T00:00:00Z"
)

# 5. 记忆分支（独特功能）
branch = client.branches.create(name="experiment-a", base="main")
diff = client.branches.diff("main", "experiment-a")
client.branches.merge("experiment-a", "main")
```
</details>

<details>
<summary><b>LangChain 适配器</b></summary>

```python
from piyapi_langchain import PiyAPIMemoryRetriever

retriever = PiyAPIMemoryRetriever(api_key="sk_live_your_key_here")
docs = retriever.get_relevant_documents("user database preferences")
```
</details>

### API 概览

| 方法 | 目的 |
|---|---|
| `POST /api/v1/memories` | 存储内容——文本、对话、文档 |
| `POST /api/v1/memories/batch` | 批量存储多条记忆 |
| `POST /api/v1/memory/op` | 统一的 8 操作接口 |
| `POST /api/v1/search` | 向量 + 关键词混合检索 |
| `POST /api/v1/ask` | 带引用的认知 RAG |
| `GET /api/v1/context` | 上下文检索与摘要 |
| `POST /api/v1/kg/*` | PiyGraph 知识图谱查询 |
| `POST /api/v1/branches` | 推测性记忆分支 |
| `POST /api/v1/connectors` | 数据连接器管理 |
| `POST /api/v1/documents` | 文档处理与上传 |
| `POST /api/v1/tokenize` | PHI/PII 脱敏与 Token 化（`/detokenize` 还原） |
| `POST /api/v1/webhooks` | 实时事件回调（`X-PiyAPI-Signature` HMAC-SHA256 验签） |
| `POST /api/v1/feedback` | 自适应学习反馈 |
| `GET /api/v1/verify` | 验证 API 密钥有效性及权限范围 |

完整 API 参考 → [docs.negentro.tech](https://docs.negentro.tech) · OpenAPI 规范 → [api.piyapi.cloud/docs/raw/openapi.json](https://api.piyapi.cloud/docs/raw/openapi.json)

---

## 架构图

### 系统架构

```mermaid
flowchart TD
    CLIENT["客户端层\nTypeScript SDK  |  Python SDK  |  MCP Server  |  cURL"]
    GATEWAY["PIYAPI REST 网关 (api.piyapi.cloud)\n命名空间隔离  |  限流器  |  认证 & BYOK 守卫"]
    MEMORY["内存引擎\n• 8种操作符\n• 双时态\n• 分支管理"]
    COGNITIVE["认知引擎\n• 混合 RAG\n• PiyGraph 知识图谱\n• 主动推理"]
    INTEGRATIONS["集成层\n• BYOK 管理器\n• 12个连接器\n• 63个 MCP 工具"]
    DATA["数据与向量底座\nPostgreSQL + pgvector  |  双时态知识图谱  |  Redis 缓存"]

    CLIENT --> GATEWAY
    GATEWAY --> MEMORY
    GATEWAY --> COGNITIVE
    GATEWAY --> INTEGRATIONS
    MEMORY --> DATA
    COGNITIVE --> DATA
    INTEGRATIONS --> DATA
```

### 认知请求流程

```mermaid
flowchart LR
    AGENT(["🤖 AI 智能体"])
    AUTH{"认证 &\n命名空间\n守卫"}
    INFER["主动推理\n引擎"]
    HYBRID["混合检索\n向量 + BM25\n(alpha 混合)"]
    PRM["6策略\nPRM 评分器"]
    GRAPH["PiyGraph\n双时态知识图谱"]
    SLEEP["离线睡眠\n巩固"]
    RESP(["📦 上下文响应\n+ 引用来源"])

    AGENT -->|API 调用| AUTH
    AUTH -->|已授权| INFER
    INFER --> HYBRID
    INFER --> GRAPH
    HYBRID --> PRM
    GRAPH --> PRM
    PRM -->|评分记忆| SLEEP
    SLEEP -->|整合上下文| RESP
    RESP -->|回答 + 引用| AGENT
```

---

## 兼容生态

**OpenAI** · **Anthropic** · **Google Gemini** · **LangChain** · **LlamaIndex** · **OpenAI Agents SDK** · **Mastra** · **Vercel AI SDK** · **CrewAI** · **Cursor** · **Claude Code** · **Claude Desktop** · **Windsurf** · **VS Code** · **Ollama** · **Groq**

---

## 部署方式

PiyAPI 以托管 API 的形式运行于 [piyapi.cloud](https://piyapi.cloud)：从免费的 Explore 套餐开始，无需运维。企业版提供专属基础设施、
SSO/SAML、审计日志以及数据与部署控制；[联系我们](https://www.negentro.tech/company)。

客户端库、MCP 服务器和各框架集成均以 MIT 许可证开源：[github.com/Negentro-ai/piyapi-sdks](https://github.com/Negentro-ai/piyapi-sdks)。
MCP 服务器运行在你自己的机器上（`npx -y @piyapi/mcp-server`），并使用你的密钥调用 API。
---

## 企业级功能

| 功能 | 描述 |
|---|---|
| **SAML 2.0 & OIDC SSO** | 支持与任何身份提供商的企业单点登录 |
| **数据驻留与地理围栏** | 控制数据的物理存储位置 |
| **法定保留与诉讼锁定** | 满足合规需求的双重保管防篡改机制 |
| **PHI/PII 脱敏** | 自动 token 化及隐私过滤 |
| **命名空间隔离** | 多租户部署的严格租户隔离 |
| **Prometheus 指标** | 通过 `/metrics` 端点实现全景可观测性 |
| **管理员控制台** | 用户管理、身份模拟、计划覆盖、缓存控制 |
| **本地私有化授权** | 在你的基础设施内完全独立运行 PiyAPI |

**企业合作与 BAA：** `care.piyapi@outlook.com`

---

## SDKs 与集成生态

| 平台 | 包名 / 文档链接 |
|---|---|
| **TypeScript / Node.js** | [`@piyapi/sdk`](https://docs.negentro.tech/open-source/nodejs-quickstart) |
| **Python** | [`piyapi-memory`](https://docs.negentro.tech/open-source/python-sdk) |
| **REST API** | [HTTPS API 指南](https://docs.negentro.tech/open-source/rest-api) · [API 参考](https://docs.negentro.tech/api-reference/overview) |
| **MCP 服务器** | [`@piyapi/mcp-server`](https://docs.negentro.tech/integrations/mcp)（63 个工具，7 个提示词，7 个资源和 3 个资源模板） |
| **框架与语音平台** | [LangChain](https://docs.negentro.tech/integrations/langchain) · [LangGraph](https://docs.negentro.tech/integrations/langgraph) · [LlamaIndex](https://docs.negentro.tech/integrations/llamaindex) · [Vercel AI SDK](https://docs.negentro.tech/integrations/vercel-ai) · [CrewAI](https://docs.negentro.tech/integrations/crewai) · [AutoGen](https://docs.negentro.tech/integrations/autogen) · [Mastra](https://docs.negentro.tech/integrations/mastra) · [Google ADK](https://docs.negentro.tech/integrations/google-adk) · [LiveKit](https://docs.negentro.tech/integrations/livekit) · [Pipecat](https://docs.negentro.tech/integrations/pipecat) · [ElevenLabs](https://docs.negentro.tech/integrations/elevenlabs) |
| **AI 编程代理插件** | [Claude Code](https://docs.negentro.tech/agent-plugins/claude-code) · [Cursor](https://docs.negentro.tech/agent-plugins/cursor) · [Codex](https://docs.negentro.tech/agent-plugins/codex) · [OpenCode](https://docs.negentro.tech/agent-plugins/opencode) · [Gemini CLI](https://docs.negentro.tech/agent-plugins/gemini-cli) · [Cline](https://docs.negentro.tech/agent-plugins/cline) · [Kimi Code](https://docs.negentro.tech/agent-plugins/kimi-code) · [Antigravity](https://docs.negentro.tech/agent-plugins/antigravity) · [OpenClaw](https://docs.negentro.tech/agent-plugins/openclaw) · [Hermes](https://docs.negentro.tech/agent-plugins/hermes-agent) |

---

## 官方文档（[docs.negentro.tech](https://docs.negentro.tech)）

| 板块 | 核心指南 |
|---|---|
| **快速入门** | [文档首页](https://docs.negentro.tech/) · [5 分钟快速开始](https://docs.negentro.tech/quickstart) · [定价方案](https://docs.negentro.tech/pricing) · [基准测试](https://docs.negentro.tech/benchmarks) |
| **核心平台与架构** | [平台概览](https://docs.negentro.tech/platform/overview) · [系统架构](https://docs.negentro.tech/platform/architecture) · [记忆引擎](https://docs.negentro.tech/platform/memory) · [上下文组装](https://docs.negentro.tech/platform/context) · [混合检索](https://docs.negentro.tech/platform/retrieval) · [用户与会话](https://docs.negentro.tech/platform/users) · [数据管理](https://docs.negentro.tech/platform/data) · [分析监控](https://docs.negentro.tech/platform/analytics) |
| **实战手册 (Cookbooks)** | [手册总览](https://docs.negentro.tech/cookbooks/overview) · [存储、召回与问答](https://docs.negentro.tech/cookbooks/start-here) · [记忆最佳实践](https://docs.negentro.tech/cookbooks/essentials) · [Agent 循环记忆](https://docs.negentro.tech/cookbooks/ai-agents) · [多智能体共享记忆](https://docs.negentro.tech/cookbooks/multi-agent) · [医疗数据脱敏](https://docs.negentro.tech/cookbooks/healthcare-adk) · [持久人设](https://docs.negentro.tech/cookbooks/persistent-persona) |
| **REST API 参考** | [API 总览](https://docs.negentro.tech/api-reference/overview) · [添加记忆](https://docs.negentro.tech/api-reference/add-memories) · [混合检索](https://docs.negentro.tech/api-reference/search-memories) · [获取上下文](https://docs.negentro.tech/api-reference/context-retrieve) · [智能问答](https://docs.negentro.tech/api-reference/ask) · [按条件遗忘](https://docs.negentro.tech/api-reference/delete-memories) · [版本历史](https://docs.negentro.tech/api-reference/memory-history) · [Webhooks](https://docs.negentro.tech/integrations/webhooks) |
| **发布日志与索引** | [发布说明](https://docs.negentro.tech/release-notes) · [SDK 与工具更新](https://docs.negentro.tech/release-notes/sdk-tools) · [平台更新](https://docs.negentro.tech/release-notes/platform) · [`llms.txt`](https://docs.negentro.tech/llms.txt) |

---

## 分类 MCP 工具目录

| 类别 | 工具 | 描述 |
| :--- | :--- | :--- |
| **内存生命周期** | `store_memory`, `update_memory`, `get_memory`, `delete_memory`, `list_memories`, `batch_create`, `pin_memory` | 完整的增删改查及批量摄取，具备自动嵌入和图谱提取功能。 |
| **搜索与检索** | `search_memories`, `fuzzy_search`, `get_context`, `create_context_session`, `ask_memory` | 混合检索、三元组容错以及面向 LLM 提示词的 Token 感知上下文打包。 |
| **知识图谱** | `get_graph`, `graph_traverse`, `create_relationship`, `delete_relationship`, `get_clusters`, `kg_search`, `kg_entities`, `kg_ingest`, `kg_stats` | 交互式关系图谱、多跳遍历、实体查找和集群提取。 |
| **时间与时态旅行** | `kg_time_travel`, `version_history`, `rollback_memory` | 重建过去任何历史时间点的内存状态；检查差异并回滚。 |
| **认知与质量** | `session_mine`, `session_propose`, `deduplicate`, `find_contradictions`, `memory_audit`, `feedback_positive`, `feedback_negative` | 从对话记录中提取候选记忆、解决事实冲突并训练自适应衰减机制。 |
| **数据连接器** | `list_connectors`, `trigger_connector_sync`, `clip_web_page`, `get_connector_logs` | 手动触发 Google Drive/Notion/GitHub 的 CDC 同步并将网页文章剪藏至内存。 |
| **安全与隐私** | `check_phi`, `export_all` | 验证文本中是否存在受保护的健康信息 (PHI)，并生成 GDPR 导出数据包。 |

---

## 引擎指标验证 (审计时间：2026年8月)

| 指标 | 实时生产数据 |
|---|---|
| **生产基础代码** | **426,524+ 行代码** 分布在 **1,239** 个 TypeScript 模块中 |
| **测试套件** | **9,258** 个测试用例，覆盖 **673** 个测试文件 (100% Jest) |
| **基于属性的测试** | **1,329** 个 `fc.property()` 数学正确性断言 |
| **对外 API 端点** | **16** 个对外端点 (内部共 516 个) |
| **MCP 工具** | **63 个工具**（core 配置为 6 个）（`@piyapi/mcp-server` 2.3.2） |
| **数据库迁移** | **298** 个 SQL 迁移文件，包含 **90** 个 RLS 安全策略 |
| **CDC 数据连接器** | **12** 个内置提供商 |
| **认知子系统** | **51** 个专用服务模块 |
| **困难基准测试通过率** | **93.8%** (75/80) |
| **对抗性安全测试通过率** | **82.6%** (71/86) |

---

## 测试与验证

```bash
npm test           # 运行 Jest 下的所有 9,258 个测试用例
npm run test:props # 运行 1,329 个基于属性的测试 (fast-check)
npm run test:chaos # 运行混乱及弹性测试套件
```

---

### 记忆与认知设计

**记忆不等于 RAG。** RAG 检索的是文档片段 — 无状态，对所有人返回相同结果。记忆随时间推移提取并追踪*用户相关事实*，解决矛盾并遗忘过期信息。PiyAPI 默认同时运行两者。

**双时态推理。** 每条记忆都有两个时间维度：该事实在现实世界中为真的时间（`valid_at`）以及系统记录它的时间（`system_at`）。这使得时间旅行查询和审计追踪成为可能，而传统记忆系统无法做到这一点。

**主动推理。** PiyAPI 的认知引擎采用 Friston 自由能原则框架进行智能记忆形成 — 不只是存储你告诉它的内容，而是主动建模和预测需要什么上下文。

---

## 开发者配置手册

> **本指南中的每个代码片段均已于 2026年9月3日针对实时 API 进行测试。**
> 无任何假设。一切皆可运行。

### 第一步 — 获取 API 密钥

1. 前往 [piyapi.cloud/register](https://piyapi.cloud/register)
2. 创建账户
3. 控制台 → 复制你的 API 密钥（`sk_live_...`）

保存密钥：

```bash
export PIYAPI_API_KEY="sk_live_your_key_here"
```

---

### 第二步 — 验证连接（30秒）

```bash
# 健康检查（无需认证）
curl https://api.piyapi.cloud/health
# → {"status":"ok","timestamp":"..."}

# 认证检查
curl -H "Authorization: Bearer $PIYAPI_API_KEY" \
  https://api.piyapi.cloud/api/v1
# → {"name":"PiyAPI Memory API","status":"operational",...}
```

---

### 路径 A — REST API (Python)

```python
import json, os, urllib.request

API_KEY = os.environ["PIYAPI_API_KEY"]
BASE = "https://api.piyapi.cloud/api/v1"
HEADERS = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",
}

def piy_post(endpoint, payload):
    req = urllib.request.Request(
        f"{BASE}/{endpoint}",
        data=json.dumps(payload).encode(),
        headers=HEADERS,
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=30) as r:
        return r.status, json.loads(r.read())

def piy_get(endpoint):
    req = urllib.request.Request(f"{BASE}/{endpoint}", headers=HEADERS)
    with urllib.request.urlopen(req, timeout=30) as r:
        return r.status, json.loads(r.read())

# 存储记忆
status, result = piy_post("memories", {
    "content": "用户偏好深色模式，使用 React 和 TypeScript 进行开发。",
    "namespace": "my-app",
    "tags": ["preferences"],
    "metadata": {"user_id": "u_123"},
})
memory_id = result["memory"]["id"]
print(f"已存储: {memory_id}")
```

#### 混合检索

```python
status, result = piy_post("search/hybrid", {
    "query": "用户偏好的前端框架是什么？",
    "namespace": "my-app",
    "limit": 10,
})
for hit in result["results"]:
    mem = hit["memory"]
    score = hit.get("similarity", 0)
    print(f"  [{score:.3f}] {mem['content']}")
```

#### 获取上下文（最适合注入 LLM 提示词）

```python
status, result = piy_post("context/retrieve", {
    "query": "用户的工作内容是什么？",
    "namespace": "my-app",
})
context = result["content"]
prompt = f"""你是一个助手。请利用以下用户上下文：

{context}

用户问题：我应该如何搭建项目？"""
```

> [!TIP]
> **推荐使用 `context/retrieve` 搭配你自己的 LLM。** 它返回格式化、带日期且已计算 token 的记忆上下文，可直接传入任意模型（OpenAI、Anthropic、Gemini 或本地模型），让你完全掌控生成成本与延迟。`/ask` 端点运行 PiyAPI 内置的 RAG 流水线。

---

### 路径 B — REST API (JavaScript / TypeScript)

```javascript
const API_KEY = process.env.PIYAPI_API_KEY;
const BASE = "https://api.piyapi.cloud/api/v1";

async function piy(method, endpoint, body) {
  const res = await fetch(`${BASE}/${endpoint}`, {
    method,
    headers: {
      "Authorization": `Bearer ${API_KEY}`,
      "Content-Type": "application/json",
    },
    ...(body && { body: JSON.stringify(body) }),
  });
  return { status: res.status, data: await res.json() };
}

// 存储
const { data } = await piy("POST", "memories", {
  content: "用户偏好深色模式，使用 React 进行开发。",
  namespace: "my-app",
});
console.log("已存储:", data.memory.id);

// 混合检索（免费）
const search = await piy("POST", "search/hybrid", {
  query: "前端偏好",
  namespace: "my-app",
  limit: 10,
});
search.data.results.forEach(hit => {
  console.log(`  [${hit.similarity?.toFixed(3)}] ${hit.memory.content}`);
});

// 上下文检索（免费——最适合 LLM 注入）
const ctx = await piy("POST", "context/retrieve", {
  query: "用户偏好什么？",
  namespace: "my-app",
});
console.log("使用 Tokens:", ctx.data.tokenCount);
console.log("上下文:", ctx.data.content);
```

---

### 完整 API 参考（已验证）

| 方法 | 端点 | 费用 | 目的 |
|---|---|---|---|
| `GET` | `/health` | 免费 | 健康检查（无需认证）；`/ready` 检查数据库与 Redis |
| `GET` | `/ping` | 免费 | Ping → pong |
| `GET` | `/api/v1` | 免费 | API 信息 |
| `GET` | `/api/v1/verify` | 免费 | 验证 API 密钥有效性及权限范围 |
| `POST` | `/api/v1/memories` | 免费 | 存储记忆 |
| `GET` | `/api/v1/memories?namespace=X&limit=N` | 免费 | 列举记忆 |
| `DELETE` | `/api/v1/memories/<id>` | 免费 | 删除记忆 |
| `POST` | `/api/v1/search` | **免费** | 基础语义检索 |
| `POST` | `/api/v1/search/hybrid` | **免费** | 混合检索 |
| `POST` | `/api/v1/context/retrieve` | **免费** | Token 感知上下文 |
| `POST` | `/api/v1/ask` | **消耗算力** | 完整 RAG |

---

### 命名空间

```python
# 按用户隔离
piy_post("memories", {"content": "...", "namespace": "user-alice"})
piy_post("memories", {"content": "...", "namespace": "user-bob"})

# 仅检索 Alice 的记忆
piy_post("search/hybrid", {"query": "...", "namespace": "user-alice"})
```

命名空间只是字符串。使用连字符而非下划线（例如 `my-app` 而非 `my_app`）。

---

### 故障排除

#### SSL/TLS 错误

```bash
docker run --dns 8.8.8.8 your-image
pip install certifi
```

#### 401 认证错误

- 检查 `PIYAPI_API_KEY` 是否已设置
- 确保密钥以 `sk_live_` 开头

#### 速率限制 (429)

```python
import time, urllib.error
try:
    response = urllib.request.urlopen(req, timeout=30)
except urllib.error.HTTPError as e:
    if e.code == 429:
        wait = float(e.headers.get("Retry-After", 2))
        time.sleep(wait)
```

---

### 快速复制粘贴入门

```python
#!/usr/bin/env python3
"""PiyAPI 快速开始 — 零依赖。"""

import json, os, urllib.request

API_KEY = os.environ["PIYAPI_API_KEY"]
BASE = "https://api.piyapi.cloud/api/v1"
HDR = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

def post(ep, body):
    req = urllib.request.Request(f"{BASE}/{ep}", json.dumps(body).encode(), HDR, method="POST")
    with urllib.request.urlopen(req, timeout=30) as r:
        return r.status, json.loads(r.read())

s, r = post("memories", {"content": "用户喜欢 React 和深色模式", "namespace": "demo"})
print(f"已存储: {r['memory']['id']}")

import time; time.sleep(2)
s, r = post("search/hybrid", {"query": "前端偏好", "namespace": "demo", "limit": 5})
for hit in r["results"]:
    print(f"  [{hit.get('similarity',0):.3f}] {hit['memory']['content']}")

s, r = post("context/retrieve", {"query": "用户偏好什么？", "namespace": "demo"})
print(f"\n上下文（{r['tokenCount']} tokens）：")
print(r["content"][:500])
```

```bash
export PIYAPI_API_KEY="sk_live_..."
python3 piyapi_quickstart.py
```

**就这些。无 SDK，无依赖，无配置文件。仅 HTTP。**

---

## 法律与合规免责声明

> ⚠️ PiyAPI 提供技术控制措施 (例如 PHI/PII 脱敏、字段级加密、审计日志)，旨在协助满足合规要求。若要全面遵守 HIPAA、GDPR 或 SOC 2 等法规，必须进行适当的基础设施配置、组织治理，并在适用的情况下签署业务伙伴协议 (BAA)。

**安全披露：** `negentroai@gmail.com` — 请勿就安全漏洞提交公开 GitHub Issue。

---

## 社区与支持

<p align="center">
  <a href="https://www.negentro.tech/"><img src="negentro.jpeg" width="80" alt="Negentro"/></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/company/negentroai/"><img src="https://img.shields.io/badge/LinkedIn-negentroai-5146B8?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://x.com/negentroai?s=11"><img src="https://img.shields.io/badge/X-negentroai-1f2328?style=flat-square&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://www.instagram.com/negentro_ai"><img src="https://img.shields.io/badge/Instagram-negentro__ai-5146B8?style=flat-square&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <a href="https://www.reddit.com/u/Negentro_AI"><img src="https://img.shields.io/badge/Reddit-u%2FNegentro__AI-5146B8?style=flat-square&logo=reddit&logoColor=white" alt="Reddit"/></a>
  <img src="https://img.shields.io/badge/Telegram-Coming%20Soon-6e7681?style=flat-square&logo=telegram&logoColor=white" alt="Telegram (channel link coming soon)"/>
</p>

- 🐛 **问题反馈：** [GitHub Issues](https://github.com/Negentro-ai/Piyapi/issues)
- 💬 **讨论区：** [GitHub Discussions](https://github.com/Negentro-ai/Piyapi/discussions)
- 📖 **文档：** [docs.negentro.tech](https://docs.negentro.tech)
- 🏢 **企业合作与 BAA：** `care.piyapi@outlook.com`
- 🔒 **安全披露：** `negentroai@gmail.com`

---

## 贡献者

<a href="https://github.com/Negentro-ai/Piyapi/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Negentro-ai/Piyapi" alt="Contributors"/>
</a>

[在 GitHub 上查看项目](https://github.com/Negentro-ai/Piyapi)

---

## 引用

```bibtex
@misc{piyapi2026,
  title={PiyAPI: Long-Term Memory for AI Agents},
  author={PiyAPI Research, Negentro},
  year={2026},
  url={https://github.com/Negentro-ai/Piyapi}
}
```

---

## 许可证

Apache 2.0 © [Negentro](https://www.negentro.tech/)

<p align="center">
<strong>PiyAPI by Negentro — 赋予 AI 代理真正持久的心智。</strong>
</p>
