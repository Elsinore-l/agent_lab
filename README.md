# 智能实验室预约系统（Agent Lab Reservation）

面向高校实验室场景的 **实验室 / 设备预约管理系统 + AI 智能助手**。学生可以浏览实验室、预约实验室或设备、查看与取消预约，并用自然语言让 AI 助手查询规则、查询实验室、提交预约；管理员负责实验室、设备、用户管理与预约审核。

系统的核心特色是内置了一个基于 **LangGraph + Tool Calling + Chroma RAG** 的 AI Agent：它不是外挂的 FAQ 机器人，而是直接复用业务 Service 层——既能检索本地知识库回答问题，也能查询真实数据库，并在用户确认后调用创建预约工具，走与手工页面**完全相同**的校验与落库逻辑；整个过程通过 SSE 实时推送到前端。

> 前后端分离：`Vue 3 + Element Plus` → `FastAPI` → `SQLAlchemy + MySQL`，旁挂 `LangGraph + LangChain + OpenAI 兼容 LLM` 与 `Chroma + BGE 中文嵌入模型`。

---

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [系统架构](#系统架构)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [AI 智能助手说明](#ai-智能助手说明)
- [主要接口一览](#主要接口一览)
- [测试与自测](#测试与自测)
- [常见问题（FAQ）](#常见问题faq)
- [已知问题与改进方向](#已知问题与改进方向)
- [二次开发提示](#二次开发提示)
- [接口文档](#接口文档)

---

## 功能特性

**学生（`student`）**

- 浏览开放实验室与实验室设备（按名称、实验室筛选）
- 提交实验室预约 / 设备预约（日期、起止时间、备注，自动校验开放时段与时段冲突）
- 查看「我的预约」、按状态筛选、取消本人待审核的预约
- 维护个人信息与头像、修改密码
- 使用 AI 智能助手：知识库问答、查询实验室 / 设备、对话式提交预约（流式展示思考与工具调用过程）

**管理员（`admin`）**

- 实验室管理：新增 / 编辑 / 删除、开放状态、开放时间、封面上传
- 设备管理：新增 / 编辑 / 删除、型号规格、数量、正常 / 维修状态、图片上传
- 用户管理：新增 / 编辑 / 启用禁用 / 删除（不能删除当前登录账号）
- 预约审核：查看待审核预约，执行「通过」或「拒绝」

**系统能力**

- JWT 鉴权（24 小时有效，每次请求回查数据库校验用户状态）
- 预约状态机：待审核(0) → 已通过(1) / 已拒绝(2) / 已取消(3)；后台每 60 秒扫描一次，将到期仍未审核的预约自动置为已取消
- 统一响应格式 `{code, message, data}` 与统一异常处理
- 文件上传（后缀白名单、单文件 ≤ 100MB），`/uploads` 静态访问
- AI 流式对话（SSE）：`status / tool_start / tool_end / token / done / error` 事件

---

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 | Python 3.13、FastAPI 0.115、Uvicorn、SQLAlchemy 2.0、PyMySQL、Pydantic Settings |
| 认证 | PyJWT（HS256）、bcrypt |
| AI | LangGraph 1.2、LangChain 1.6（`langchain-openai`）、OpenAI 兼容 LLM（`temperature=0`、流式） |
| RAG | ChromaDB 1.5（本地持久化向量库）、Sentence-Transformers、`BAAI/bge-small-zh-v1.5` |
| 数据库 | MySQL（开发环境 9.7.2，建议 8.0+），库名 `lab_agent` |
| 前端 | Vue 3（`<script setup>`）、Vite 8、Vue Router 5、Element Plus 2、Axios |
| 前端 AI 渲染 | `marked` + `DOMPurify`（Markdown 解析与 XSS 过滤） |
| 运行环境 | Node.js `^22.18.0 \|\| >=24.12.0`（开发使用 v24.20.0） |

---

## 系统架构

```mermaid
flowchart TB
    subgraph C["浏览器"]
        V["Vue 3 + Element Plus<br/>Vite :5173"]
    end

    subgraph B["FastAPI 后端 :8000"]
        R["API 路由层 /api/*"]
        S["业务 Service 层"]
        A["Agent 服务<br/>LangGraph + ToolNode"]
        G["RAG 服务<br/>Chroma + BGE 嵌入"]
        F["静态文件 /uploads"]
        R --> S
        R --> A
        R --> F
        A --> S
        A --> G
    end

    DB[("MySQL<br/>lab_agent")]
    CH[("Chroma 持久化<br/>backend/data/chroma")]
    LLM["OpenAI 兼容 LLM"]
    FS[("本地磁盘<br/>backend/uploads")]

    V --> R
    V -->|"/uploads"| F
    S --> DB
    A --> LLM
    G --> CH
    F --> FS
```

- 浏览器通过 Vite 开发服务器的 `/api`、`/uploads` 代理访问后端（`127.0.0.1:8000`）。
- 普通接口路径：`路由 → 鉴权依赖（JWT）→ Service（校验 + ORM）→ 统一 Response`。
- AI 接口路径：`POST /api/ai/chat/stream → StreamingResponse（SSE）→ LangGraph astream_events → 事件逐条下发`。
- 应用启动时：自动建表（`Base.metadata.create_all`）→ 预热嵌入模型与向量库 → 启动到期预约扫描任务（每 60 秒）。

---

## 目录结构

```text
agent-lab-project/
├── backend/
│   ├── app/
│   │   ├── api/              # 路由层：auth / user / lab / equipment / reservation / files / ai
│   │   ├── services/         # 业务层：用户、实验室、设备、预约、RAG（kb_service）、Agent（agent_service / agent_tools）
│   │   ├── models/           # SQLAlchemy 模型：User / Lab / Equipment / Reservation
│   │   ├── schemas/          # Pydantic 请求 / 响应模型
│   │   ├── dependencies/     # JWT 解析、get_current_user、get_current_admin
│   │   ├── utils/            # jwt.py / password.py
│   │   ├── common/           # 统一 Response、分页模型、业务异常与异常处理器
│   │   ├── config.py         # Settings（读取 .env）、上传目录与白名单
│   │   ├── database.py       # engine / SessionLocal / get_db / Base
│   │   └── main.py           # FastAPI 入口：CORS、异常、静态目录、lifespan
│   ├── data/
│   │   ├── kb/               # RAG 知识库源文档（4 篇 Markdown）
│   │   └── chroma/           # Chroma 持久化数据（运行时自动生成，已 gitignore）
│   ├── uploads/              # 上传文件目录（运行时自动生成，已 gitignore）
│   ├── requirements.txt      # 后端依赖
│   └── .env.example          # 环境变量示例（复制为 .env 后填写）
├── frontend/
│   ├── src/
│   │   ├── api/              # 接口封装（ai.js 使用 fetch + ReadableStream 解析 SSE）
│   │   ├── views/            # 13 个页面：登录/注册、首页、实验室列表、设备列表、预约、审核、管理、AI 对话等
│   │   ├── components/       # ReserveDialog.vue（通用预约弹窗）
│   │   ├── layouts/          # Layout.vue（顶部栏 + 角色化侧边菜单）
│   │   ├── router/           # 路由表与登录守卫
│   │   ├── utils/            # axios 拦截器、token / userInfo 本地存储
│   │   └── assets/
│   ├── vite.config.js        # 5173 开发服务器；/api、/uploads 代理到 8000；SSE 关闭缓冲
│   └── package.json
├── package.json              # 根依赖：marked、dompurify（供前端向上解析）
├── package-lock.json
├── .gitignore
└── README.md
```

> 说明：`backend/data/chroma/` 与 `backend/uploads/` 由程序运行时自动创建，已加入 `.gitignore`，无需手动准备。

---

## 快速开始

### 环境要求

| 软件 | 版本 / 说明 |
| --- | --- |
| Python | 推荐 3.13（与开发环境一致） |
| Node.js | `^22.18.0 \|\| >=24.12.0`（推荐 v24） |
| MySQL | 8.0+，需提前创建数据库 `lab_agent`（字符集 `utf8mb4`） |
| 大模型 | 任意 **OpenAI 兼容**接口，需支持 Function Calling（`tools`）与流式输出 |
| 网络 | 首次启动后端需要下载嵌入模型 `BAAI/bge-small-zh-v1.5`（约 100 MB，仅首次） |

### 1. 获取代码

```bash
git clone <你的仓库地址>
cd agent-lab-project
```

### 2. 创建数据库

```sql
CREATE DATABASE lab_agent CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

（表结构会在后端首次启动时自动创建，无需手动执行建表 SQL。）

### 3. 启动后端（端口 8000）

**Windows（PowerShell）**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
# 编辑 .env，填入你的数据库口令、JWT 密钥与大模型配置（见「配置说明」）
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

> 也可以先激活虚拟环境（`.\.venv\Scripts\Activate.ps1`）再执行 `pip install -r requirements.txt` 与 `uvicorn app.main:app --reload --port 8000`。

**macOS / Linux**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# 编辑 .env
python -m uvicorn app.main:app --reload --port 8000
```

启动日志出现 `Application startup complete.` 即成功（首次启动会加载嵌入模型并预热，约需 15~30 秒）。

- Swagger 接口文档：<http://127.0.0.1:8000/docs>
- 健康检查：`GET http://127.0.0.1:8000/` 返回 `{"message":"Hello FastAPI"}`

### 4. 启动前端（端口 5173）

> 注意：当前项目把 `marked`、`dompurify` 声明在**仓库根目录**的 `package.json` 中，前端通过 Node 向上解析依赖。因此请先在仓库根目录安装一次依赖，再安装前端依赖。

```bash
# 仓库根目录：安装 marked、dompurify
npm install

# 安装并启动前端
cd frontend
npm install
npm run dev
```

打开 <http://localhost:5173> 即可访问系统。

### 5. 初始化管理员账号

注册接口只会创建**学生**账号。首次使用时请按以下步骤得到一个管理员：

1. 打开 <http://localhost:5173/register> 注册一个账号（例如 `admin`）；
2. 在 MySQL 中将其角色提升为管理员：

   ```sql
   USE lab_agent;
   UPDATE users SET role = 'admin' WHERE username = 'admin';
   ```

3. 退出登录后重新登录（前端会清除本地缓存的用户信息），侧边栏即出现「实验室管理 / 设备列表管理 / 用户管理 / 预约审核」菜单。

### 6. 验证流程

1. 管理员登录 → 「实验室管理」新增实验室（如 `计算机实验室`，开放时间 `08:00`–`21:00`）→ 「设备列表管理」新增设备；
2. 学生账号登录 → 「实验室列表」→「预约」→ 选择日期与时段提交 → 「我的预约」查看待审核记录；
3. 管理员 →「预约审核」→ 通过 / 拒绝；
4. 学生 →「AI 智能助手」→ 可尝试：
   - `计算机实验室的开放时间是什么？`（触发 RAG 知识库检索）
   - `帮我预约明天下午2点到4点的计算机实验室`（触发日期与实验室查询，复述后等待你回复「确认预约」才会落库）

---

## 配置说明

### 后端环境变量（`backend/.env`）

从 `backend/.env.example` 复制生成，**不要提交到 Git**（已被 `.gitignore` 忽略）。

| 变量 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- |
| `DATABASE_URL` | 是 | SQLAlchemy MySQL 连接串；密码含特殊字符时需 URL 编码 | `mysql+pymysql://root:password@127.0.0.1:3306/lab_agent` |
| `JWT_SECRET_KEY` | 是 | JWT 签名密钥，泄露即可伪造任意用户 Token，请使用足够长的随机串 | `change-me-...` |
| `JWT_ALGORITHM` | 否 | 签名算法，默认 `HS256` | `HS256` |
| `JWT_EXPIRE_HOURS` | 否 | Token 有效期（小时），默认 24 | `24` |
| `LLM_API_KEY` | 是 | 大模型网关密钥 | `sk-...` |
| `LLM_BASE_URL` | 是 | OpenAI 兼容接口基址（通常以 `/v1` 结尾） | `https://api.openai.com/v1` |
| `LLM_MODEL` | 是 | 模型名称（需支持 tools / function calling 与流式） | 按服务商填写 |

> 模型相关的 3 个变量都可以只改 `.env` 切换服务商（OpenAI、DeepSeek、通义、vLLM、Ollama 等 OpenAI 兼容网关均可），无需改代码。

### 前端配置

- `frontend/.env.development` 中 `VITE_API_BASE_URL` 默认为空，表示走同源（Vite 代理到 `http://127.0.0.1:8000`）。
- 若前后端部署在不同域名，可设置 `VITE_API_BASE_URL=http://<后端地址>:8000`，并同步把前端域名加入 `backend/app/main.py` 的 CORS `origins` 白名单。
- 代理与接口地址见 `frontend/vite.config.js`。

### 上传与静态资源

- 允许的后缀：`.jpg .jpeg .png .gif .webp .pdf .doc .docx .xls .xlsx .zip`（`backend/app/config.py`）
- 单文件上限：100 MB；落盘目录 `backend/uploads/`，访问路径 `/uploads/<文件名>`

### RAG 知识库

- 源文档：`backend/data/kb/*.md`（当前包含 `开放时间.md`、`预约规则.md`、`安全规范.md`、`设备使用.md`）
- 向量库：Chroma 持久化在 `backend/data/chroma/`（集合名 `lab_kb`），**仅当集合为空时**会从 `kb/*.md` 自动灌库
- 修改或新增知识库文档后，需要**删除 `backend/data/chroma/` 目录并重启后端**才会重建生效
- 嵌入模型 `BAAI/bge-small-zh-v1.5` 首次使用时会自动下载到 HuggingFace 缓存目录；国内网络可设置镜像后再启动：

  ```powershell
  $env:HF_ENDPOINT = "https://hf-mirror.com"   # PowerShell
  ```

  ```bash
  export HF_ENDPOINT=https://hf-mirror.com     # bash
  ```

  若模型已缓存但启动时卡在联网检查，可设置 `HF_HUB_OFFLINE=1` 与 `TRANSFORMERS_OFFLINE=1` 强制离线加载。

---

## AI 智能助手说明

- **编排**：LangGraph `StateGraph`，`agent` 节点与 `tools` 节点通过条件边 `tools_condition` 构成 ReAct 循环；`recursion_limit=10`（最多约 5 轮工具调用）。
- **模型**：`ChatOpenAI(api_key, base_url, model)`，`temperature=0`、`streaming=True`，通过 `bind_tools` 绑定 5 个工具。
- **会话**：服务端无状态；前端每次携带完整历史 `{role, content}`（每次请求独立建图）。
- **知识**：Chroma 向量库 + BGE 中文嵌入；检索 Top-5 → `score = 1/(1+distance)` → 过滤 `< 0.5` → 取前 2 篇作为上下文。

### 5 个工具

| 工具 | 作用 | 说明 |
| --- | --- | --- |
| `search_lab_docs(query)` | RAG 检索知识库 | 回答开放时间、预约规则、安全规范、设备使用等问题 |
| `list_open_labs(keywords)` | 查询开放实验室 | 返回实验室 ID、名称、位置、容量、开放时间 |
| `list_lab_equipments(lab_id, keywords)` | 查询某实验室设备 | 返回设备 ID、名称、型号、数量、状态 |
| `create_lab_reservation(...)` | 提交预约 | **复用 `reservation_service.create_reservation`**，与手工页面走同一套校验链与落库逻辑 |
| `get_today()` | 获取服务器当前日期 | 用于换算「今天 / 明天 / 后天」 |

设计要点：

- 工具都是闭包，持有当前请求的 `db` 与 `current_user`，只能操作当前用户的数据；
- 工具错误以 JSON 字符串返回（`{"ok": false, "error": "..."}`），由模型向用户解释或换参数重试；
- 系统提示词要求：涉及相对日期先调用 `get_today`；缺少 `lab_id` / `equipment_id` 先查询；提交前必须复述实验室、日期、起止时间，**用户回复「确认」后才允许调用创建工具**；
- 工具返回精简 JSON，过程预览仅截取前 200 个字符。

### SSE 事件协议

`POST /api/ai/chat/stream`，请求体 `{"messages":[{"role":"user","content":"..."}]}`，响应 `text/event-stream`，每帧格式为 `data: {...}\n\n`：

| `type` | 字段 | 含义 |
| --- | --- | --- |
| `status` | `message` | 状态文案（固定「正在思考…」） |
| `tool_start` | `name`、`label` | 工具开始执行 |
| `tool_end` | `name`、`label`、`preview` | 工具执行完成（结果前 200 字符） |
| `token` | `content` | 模型逐字输出 |
| `done` | — | 正常结束 |
| `error` | `message` | 出错（流内以事件返回，不改变 HTTP 状态码） |

前端 `frontend/src/api/ai.js` 使用 `fetch` + `ReadableStream`（`EventSource` 无法携带 `Authorization` 头），按空行切帧解析，并以 `done` / `error` 作为结束标志。

---

## 主要接口一览

- 统一前缀：`/api`；除注册、登录、文件上传外均需 `Authorization: Bearer <JWT>`
- 分页参数：`page`（默认 1）、`page_size`（默认 10），返回 `{list, total}`
- 统一响应：`{code, message, data}`；业务错误返回 HTTP 200 + 业务 `code`（如 403 / 500），HTTP 401 为登录失效
- 完整字段与示例请查看运行后的 Swagger：<http://127.0.0.1:8000/docs>

| 模块 | 接口 | 说明 |
| --- | --- | --- |
| 认证 | `POST /api/auth/register`、`POST /api/auth/login` | 注册（固定学生角色）、登录获取 JWT |
| 用户 | `GET /api/user/me`、`PUT /api/user/me`、`PUT /api/user/password` | 当前用户信息、资料修改、修改密码 |
| 用户管理 | `GET /api/user/list`、`POST /api/user`、`PUT /api/user/{id}`、`DELETE /api/user/{id}` | 仅管理员 |
| 文件 | `POST /api/files/upload` | multipart 字段 `file`，返回 `url` |
| 实验室 | `GET /api/lab/list`、`GET /api/lab/{id}`、`POST /api/lab`、`PUT /api/lab/{id}`、`DELETE /api/lab/{id}` | 列表 / 详情 / 增删改（写操作仅管理员） |
| 设备 | `GET /api/equipment/list`、`POST /api/equipment`、`PUT /api/equipment/{id}`、`DELETE /api/equipment/{id}` | 列表支持 `lab_id`、`keywords` 筛选 |
| 预约 | `POST /api/reservation`、`GET /api/reservation/list`、`PUT /api/reservation/{id}/cancel`、`PUT /api/reservation/{id}/audit` | 创建 / 列表（学生仅本人）/ 取消 / 审核（仅管理员） |
| AI | `POST /api/ai/chat/stream` | SSE 流式对话 |

### 预约校验链（`create_reservation`）

按顺序校验，任一失败返回业务错误：

1. 预约日期不早于今天
2. 结束时间不早于开始时间
3. 当天预约的开始时间不早于当前时间
4. 实验室存在
5. 实验室状态为开放
6. 开始时间不早于实验室开放时间
7. 结束时间不晚于实验室关闭时间
8. 若预约设备：设备存在
9. 若预约设备：设备状态为正常
10. 时段不冲突（同一实验室、同一天、状态为待审核/已通过、时间区间相交；设备预约按设备互斥，实验室预约按实验室互斥）
11. 写入 `status = 0`（待审核）的预约单

---

## 测试与自测

仓库未内置自动化测试套件，可通过以下方式验证环境与功能：

```bash
cd frontend
npm run build        # 前端生产构建检查，成功生成 dist/ 即通过
```

- **接口自测**：启动后端后打开 <http://127.0.0.1:8000/docs>，在 Swagger 中依次调用 `POST /api/auth/register` → `POST /api/auth/login` → 创建实验室 / 设备 → 提交预约（`POST /api/reservation`）→ 审核（`PUT /api/reservation/{id}/audit`）；
- **端到端验证**：按上文[验证流程](#6-验证流程)使用学生与管理员账号走一遍预约与审核；
- **AI 助手验证**：在「AI 智能助手」页面提问 `计算机实验室的开放时间是什么？`（验证 RAG 检索）与 `帮我预约明天下午2点到4点的计算机实验室`（验证日期换算、实验室查询与确认流程；回复「确认预约」后才会真正落库）。

---

## 常见问题（FAQ）

**1. 后端启动卡在 `Waiting for application startup.` 很久**

首次启动需要加载（或下载）嵌入模型 `BAAI/bge-small-zh-v1.5`，通常 15~30 秒。若长时间无响应，多半是在联网下载模型被阻塞：设置 `HF_ENDPOINT=https://hf-mirror.com` 后重试；模型已缓存时可设置 `HF_HUB_OFFLINE=1`、`TRANSFORMERS_OFFLINE=1`。

**2. 启动报数据库错误，如 `Unknown database 'lab_agent'` 或连接失败**

先确认 MySQL 已启动，并已创建 `lab_agent` 数据库；再核对 `.env` 中 `DATABASE_URL` 的用户名、密码、主机、端口。表结构会在启动时自动创建。

**3. 前端报错 `Failed to resolve import "marked"` / `"dompurify"`，或构建失败**

`marked`、`dompurify` 声明在**仓库根目录**的 `package.json`，请在仓库根目录执行一次 `npm install`，再在 `frontend` 目录执行 `npm install` / `npm run build`。

**4. 登录后看不到管理菜单，或无法审核预约**

注册得到的账号角色是 `student`。请按[初始化管理员账号](#5-初始化管理员账号)把角色改为 `admin`，然后退出重新登录。

**5. 修改了 `backend/data/kb/*.md`，AI 回答没有变化**

向量库只在集合为空时灌库。删除 `backend/data/chroma/` 目录并重启后端即可重建索引。

**6. AI 对话返回「大模型调用失败，请稍后重试」**

检查 `LLM_API_KEY`、`LLM_BASE_URL`、`LLM_MODEL` 是否正确、网关是否可访问，以及所选模型是否支持 tools（function calling）与流式输出。若只是偶发失败，重试即可。

**7. 前端请求 401 / 跨域失败**

- Token 有效期默认 24 小时，过期后重新登录；
- CORS 默认只放行 `http://localhost:5173` 与 `http://127.0.0.1:5173`，请通过 Vite 开发地址访问；
- 若改了后端端口，同步修改 `frontend/vite.config.js` 中的代理目标。

**8. 8000 端口被占用**

启动时改用其他端口（如 `--port 8001`），并同步修改 `frontend/vite.config.js` 里的代理地址。

---

## 已知问题与改进方向

本项目为课程 / 学习取向，未做生产化加固。以下问题在开发与测试过程中已确认存在，复用或二次开发时建议按需修复：

- `POST /api/files/upload` 未鉴权，任意访问者可上传文件；
- 设备预约未校验设备是否属于所预约的实验室；
- 预约允许零时长（开始时间等于结束时间）；
- 管理员新增用户时默认密码为 `123`；
- 实验室列表 `status=0` 过滤不生效；
- 修改设备接口响应丢失 `lab_name`；
- `GET /api/lab/{id}` 调用了不存在的 `lab_service.get_lab`，返回 500（导致「查看设备」页无法加载实验室简介）；
- 知识库文档与代码规则存在不一致（如「已通过可预约取消」「设备占用实验室」）；
- AI 的「确认后才预约」仅依赖系统提示词，无服务端两阶段确认；
- 无请求限流与会话持久化，长对话上下文无截断；
- 无数据库迁移（Alembic）、容器化部署与 CI 配置。

**扩展方向**：修复上述缺陷并补充回归测试；增加数据库唯一约束 / 并发锁；为 AI 增加更多工具（查询我的预约、取消预约等）；文档分块与重排提升 RAG 质量；服务端确认令牌；会话持久化与上下文滑窗。

---

## 二次开发提示

| 想做的事 | 修改位置 |
| --- | --- |
| 新增 Agent 工具 | `backend/app/services/agent_tools.py` 的 `build_tools` 增加 `@tool` 闭包 → 加入返回列表 → 在 `agent_service.py` 的 `TOOL_LABELS` 加中文名 → 同步更新 `SYSTEM_PROMPT` |
| 更换大模型 / 网关 | 只改 `backend/.env` 的 `LLM_BASE_URL`、`LLM_MODEL`、`LLM_API_KEY` |
| 调整提示词 / 确认流程 | `backend/app/services/agent_service.py` 的 `SYSTEM_PROMPT` |
| 调整 RAG 检索 | `backend/app/services/kb_service.py`（召回数量、阈值 0.5、Top 2、文档分块） |
| 修改业务校验规则 | `backend/app/services/reservation_service.py` 的 `create_reservation` |
| 新增页面 | 在 `frontend/src/views/` 新增 `.vue` → 在 `frontend/src/router/index.js` 注册 → 在 `frontend/src/api/` 增加接口封装 → 在 `frontend/src/layouts/Layout.vue` 添加菜单项 |
| 修改接口地址 / 端口 | `frontend/vite.config.js`（开发代理）、`frontend/.env.development`（`VITE_API_BASE_URL`）、`backend/app/main.py`（CORS） |

---

## 接口文档

启动后端后访问 <http://127.0.0.1:8000/docs> 可查看并在线调试全部 24 个接口（Swagger UI），请求与响应字段以 Swagger 为准。代码中关键模块均有中文注释，配合本 README 的架构、AI 助手说明、接口一览与二次开发提示即可上手。

---

<p align="center">如果这个项目对你有帮助，欢迎 Star ⭐ 或提出 Issue。</p>
