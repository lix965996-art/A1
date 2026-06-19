# 基于多模态大模型技术的设备检修知识检索与作业系统

> 2026 中国软件杯 A1 赛题参赛作品 —— 面向工业 / 能源 / 制造领域设备检修场景的多模态 AI 知识检索与作业辅助平台。

本系统在标准 RAG 之上引入 **GraphRAG 图增强检索**、**Agent 推理链** 与 **人在回路反馈闭环**，构建了从「知识入库 → 智能检索 → 作业指引 → 知识沉淀」的完整闭环，并面向 **LoongArch 龙芯 + 银河麒麟** 国产化环境做了零向量库依赖的轻量化设计。

---

## ✨ 核心亮点（创新点）

| 创新点 | 说明 | 入口 |
|--------|------|------|
| 🔗 **GraphRAG 图增强检索** | 不止"找相似文本"，而是在知识图谱上做「实体识别 → 多跳游走 → 路径回填」，沿"故障→原因→方案"因果链路检索，并与传统向量 RAG **并排对比实验**，可视化展示推理路径 | `/graph-rag` |
| ⚡ **Agent 自主诊断 + 推理链可视化** | AI 自主决定调用 6 类工具（知识检索/设备查询/工单查询/案例匹配/SOP推荐/建工单），界面以流程图展示每步的推理意图、参数、耗时与命中数，让 AI 从黑盒变透明 | `/ai` |
| 🔁 **人在回路反馈修正闭环** | 用户对 AI 输出打分/纠错 → 标注修正中心 → 优质修正一键采纳为知识库案例，实现"模型输出可纠正、知识越用越准" | `/feedback` |
| 🛠 **检修等级个性化作业指引** | 同一份 SOP 按 5 级检修等级（日常巡检/定期保养/小修/大修/紧急抢修）生成不同强度的执行计划，含开工合规校验清单、关键步骤强制确认与双人复核 | `/sop-exec` |
| 🕸 **知识图谱自动构建** | 用 LLM 从知识切片与维修案例中抽取「设备-部件-故障-原因-方案-工具」三元组，构建可检索、可游走的检修知识网络 | `/graph` |
| 📷 **多模态图文联合检索** | 文本 + 故障图片 + 设备型号跨模态输入，视觉大模型分析图片后融合知识库与历史案例输出检修建议 | `/ai` `/search` |

---

## 一、项目简介

围绕工业设备检修的实际需求，系统支持对设备手册、安全规程、检修导则等文档进行自动解析与知识提取，结合大语言模型实现 RAG / GraphRAG 问答检索与故障图片智能分析，并通过「工单 → 案例 → 审核 → 入库」与「AI 输出 → 反馈 → 修正 → 采纳」双闭环，实现检修知识的持续积累、复用与纠偏。

核心能力：
- **文档智能解析**：PDF / Word，可选 MinerU 深度解析或 PDFBox / POI 本地解析
- **RAG 知识检索**：BM25 关键词 + 向量语义混合检索，流式输出，来源可追溯
- **GraphRAG 图增强检索**：图谱游走 + 路径回填，与 Vanilla RAG 对比实验
- **Agent 智能诊断**：自主多轮工具调用，推理链可视化
- **多模态故障检索**：视觉大模型分析故障图片，匹配相似历史案例
- **标准作业指引**：按设备类型 / 检修等级推送个性化流程 + 合规校验提醒
- **知识沉淀闭环**：工单-案例闭环 + AI 输出人工标注修正闭环
- **多服务商 AI 适配**：兼容 DashScope / DeepSeek / 智谱 GLM / MiniMax / Ollama 等任意 OpenAI 格式服务，前端可视化切换云端 / 本地

---

## 二、技术栈

| 层级 | 技术选型 |
|------|----------|
| 前端框架 | Vue 3 + Composition API |
| UI 组件库 | Element Plus |
| 可视化 | ECharts（知识图谱力导向图） |
| 构建工具 | Vite |
| HTTP 客户端 | Axios（含 SSE 流式处理） |
| 后端框架 | Spring Boot 3.4.3 |
| ORM | MyBatis Plus 3.5.10.1 |
| 认证 | JWT（jjwt） |
| AI 调用 | OkHttp（OpenAI 兼容接口 + SSE 流式） |
| 检索算法 | 自研 BM25 + 余弦相似度混合检索（无第三方向量库） |
| JSON | FastJSON2 |
| 文档解析 | PDFBox / Apache POI（本地），MinerU（可选远程） |
| 数据库 | MySQL 8.0 |
| JDK | 17（Temurin） |
| 目标部署 | LoongArch 龙芯 3C5000 + 银河麒麟高级服务器版 |

---

## 三、系统架构

```
┌────────────────────────────────────────────────────────────┐
│                        前端 (Vue 3)                          │
│  工作台 · AI 工作台 · 知识中心 · 作业中心                       │
│  GraphRAG 对比实验 · 知识图谱 · 检修执行向导 · 标注修正中心      │
└───────────────────────────┬────────────────────────────────┘
                            │ Axios + SSE 流式 (/api → :8080)
┌───────────────────────────▼────────────────────────────────┐
│                     后端 (Spring Boot 3)                     │
│                                                              │
│  Controller 层 ── REST + SSE（统一 /api 前缀）                │
│  Service 层    ── RAG / GraphRAG / Agent / 反馈 / 执行计划     │
│  GraphRagService ── 实体识别 → BFS 图谱游走 → 路径评分 → 回填   │
│  AgentService    ── 多轮工具调用 + 推理链追踪                  │
│  AiClient        ── OkHttp 封装 OpenAI 兼容接口（云端/本地）   │
│  VectorUtils     ── BM25 + 余弦相似度混合检索（纯 JVM 内存）   │
└──────────┬───────────────────────────┬─────────────────────┘
           │                           │
     ┌─────▼─────┐              ┌──────▼──────┐
     │  MySQL 8  │              │  大模型服务   │
     │ 知识库 +   │              │ DashScope/  │
     │ 向量(JSON) │              │ DeepSeek/   │
     │ + 知识图谱 │              │ Ollama(本地) │
     └───────────┘              └─────────────┘
```

**架构要点**：向量以 JSON 存于 MySQL，相似度计算在 JVM 内存完成，**无需部署任何向量数据库（Milvus/FAISS）**；AI 能力通过标准 OpenAI 接口调用，可切换云端或本地（Ollama）。两点共同保证了在国产化平台上的**零额外依赖、易部署、数据可不出内网**。

---

## 四、项目结构

```
A1/
├── 00-maintenance-ai-system/          # 主项目目录
│   ├── ai-service/                    # AI 服务 (Python)
│   │   ├── requirements.txt           # Python 依赖
│   │   └── main.py                    # FastAPI 入口
│   │
│   ├── backend/                       # 后端服务 (Java)
│   │   ├── src/main/java/             # Java 源码
│   │   ├── src/main/resources/        # 配置文件
│   │   └── pom.xml                    # Maven 配置
│   │
│   ├── frontend/                      # 前端应用 (Vue 3)
│   │   ├── src/                       # Vue 源码
│   │   ├── public/                    # 静态资源
│   │   └── package.json               # npm 依赖
│   │
│   ├── database/                      # 数据库脚本
│   │   ├── init.sql                   # 建表 + 初始数据
│   │   ├── knowledge_graph.sql        # 知识图谱表
│   │   └── ai_feedback.sql            # AI 反馈表
│   │
│   ├── docs/                          # 项目文档
│   ├── scripts/                       # 部署脚本
│   ├── start.bat                      # Windows 启动脚本
│   └── README.md                      # 主项目文档
│
├── 01-MinerU/                         # MinerU 文档解析工具（可选依赖）
│
└── README.md                          # 本文件
```

---

## 五、快速开始

### 环境要求

- **JDK**：17+（推荐 Temurin）
- **Node.js**：18+
- **MySQL**：8.0+
- **Maven**：3.6+
- **Python**：3.8+（可选，用于 MinerU 深度解析）

### 1. 克隆项目

```bash
git clone https://gitee.com/wu-zhenyu666/software-cup---question-a.git
cd software-cup---question-a/00-maintenance-ai-system
```

### 2. 初始化数据库

```sql
CREATE DATABASE IF NOT EXISTS maintenance_kb DEFAULT CHARSET utf8mb4;
USE maintenance_kb;
SOURCE database/init.sql;
SOURCE database/knowledge_graph.sql;
SOURCE database/ai_feedback.sql;
```

### 3. 配置数据库连接

编辑 `backend/src/main/resources/application.yml`，修改数据库用户名和密码。

### 4. 启动后端

```bash
cd backend
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Dfile.encoding=UTF-8"
```

> 中文环境务必加 `-Dfile.encoding=UTF-8`，否则流式输出可能乱码。

### 5. 启动前端

```bash
cd frontend
npm install
npm run dev
```

访问 http://localhost:5173，账号 `admin` / 密码 `123456`。

### 6. 配置 AI 密钥

登录后进入「系统设置」，填入 API 地址与 Key（推荐），或在 `application.yml` 预配置。

配置完成后，在「知识中心」点击 **重建向量索引** 为种子切片生成向量。

### 7.（可选）MinerU 深度解析服务

```bash
cd ai-service
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8001
```

不启动时自动回退本地解析（PDFBox / POI），不影响基本功能。

---

## 六、AI 服务商支持

兼容任意 OpenAI 格式（`/v1/chat/completions`、`/v1/embeddings`、`/v1/models`）服务：

| 服务商 | API 地址 | 推荐模型 |
|--------|----------|----------|
| 阿里云 DashScope | `https://dashscope.aliyuncs.com/compatible-mode/v1` | qwen-plus / text-embedding-v3 / qwen-vl-plus |
| DeepSeek | `https://api.deepseek.com/v1` | deepseek-chat |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | glm-4-plus / glm-4v-plus |
| Ollama（本地） | `http://localhost:11434/v1` | 任意已拉取模型 |

文本 / 向量 / 视觉模型可分别配置不同服务商。

---

## 七、数据库设计

数据库名：`maintenance_kb`，主要数据表：

| 表名 | 说明 |
|------|------|
| user | 用户（用户名、BCrypt 密码、角色） |
| device | 设备台账（名称、类型、位置、状态、规格） |
| category / location | 设备分类 / 位置 |
| knowledge_doc | 知识文档（文件名、类型、解析状态） |
| knowledge_chunk | 知识切片（内容、embedding 向量 JSON） |
| knowledge_graph | 知识图谱三元组（源实体-关系-目标实体、置信度、来源） |
| sop / sop_step | 标准作业指引及步骤 |
| maintenance_order | 检修工单（状态流转、处理记录） |
| repair_case / case_image | 维修案例及图片（embedding 向量） |
| ai_feedback | AI 输出反馈与人工修正（评分、标签、修正答案、采纳状态） |

---

## 八、部署说明（龙芯 3C5000 + 银河麒麟 OS）

LoongArch 架构 + 银河麒麟，无 GPU 纯 CPU 推理。要点：
1. **JDK**：LoongArch 架构 JDK 17
2. **Node.js**：LoongArch 架构 Node.js 18+，`npm run build` 生成静态文件由 Nginx 代理
3. **MySQL**：银河麒麟兼容 MySQL 8.0
4. **AI 推理**：Ollama 部署本地模型（纯 CPU），或调用远程 API
5. **后端**：`mvn clean package -DskipTests` 生成 jar，`java -Dfile.encoding=UTF-8 -jar` 运行
6. **零向量库依赖**：检索在 JVM 内存完成，无需在龙芯上移植 Milvus/FAISS

---

## 九、默认账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 管理员 | admin | 123456 |

> 生产环境请务必修改默认密码与 `application.yml` 中的 JWT 密钥。

---

## 十、许可证

本项目为 2026 中国软件杯 A1 赛题参赛作品，仅供学习交流使用，请勿用于商业用途。
