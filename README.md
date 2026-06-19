# 设备智能维护知识库系统

基于 RAG（检索增强生成）技术的设备智能维护知识库系统，集成多模态文档解析、向量检索、大语言模型问答等功能。

## 项目简介

本系统旨在为工业设备维护提供智能化的知识管理与问答服务。通过上传设备手册、维护文档、故障报告等资料，系统能够自动解析文档内容，构建向量知识库，并基于 RAG 技术为用户提供精准的故障诊断和维护建议。

### 核心功能

- **多模态文档解析**：支持 PDF、Word、图片等格式，提取文本、表格、公式等内容
- **智能知识库构建**：自动分块、向量化、索引文档内容
- **RAG 智能问答**：基于检索增强生成技术，提供精准回答
- **故障诊断分析**：结合历史案例，提供故障原因分析和解决方案
- **维护知识管理**：分类管理维护手册、故障案例、维修记录
- **可视化报表**：设备状态监控、故障统计分析

## 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                      前端 (Vue 3)                           │
│  Element Plus + ECharts + Pinia + Vue Router               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   后端 API (Spring Boot)                    │
│  RESTful API + WebSocket + 文件上传处理                      │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   AI 服务       │ │   数据库        │ │   文件存储      │
│   (Python)      │ │  (PostgreSQL)   │ │   (本地/MinIO)  │
│   RAG + LLM     │ │                 │ │                 │
└─────────────────┘ └─────────────────┘ └─────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                   文档解析服务                               │
│              MinerU + RAGFlow                              │
└─────────────────────────────────────────────────────────────┘
```

### 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | Vue 3 + Vite | 现代化前端框架 |
| UI 框架 | Element Plus | 企业级 UI 组件库 |
| 图表 | ECharts | 数据可视化 |
| 后端 | Spring Boot 2.7 | Java 后端框架 |
| ORM | MyBatis-Plus | 数据库操作 |
| 数据库 | PostgreSQL | 关系型数据库 |
| AI 服务 | Python | RAG 服务实现 |
| 文档解析 | MinerU | 多模态文档解析 |
| 向量检索 | RAGFlow | RAG 引擎 |
| 部署 | Docker Compose | 容器化部署 |

## 项目结构

```
A1/
├── 00-maintenance-ai-system/          # 主项目目录
│   ├── ai-service/                    # AI 服务 (Python)
│   │   ├── app/                       # 应用代码
│   │   ├── requirements.txt           # Python 依赖
│   │   └── Dockerfile                 # AI 服务 Docker 配置
│   │
│   ├── backend/                       # 后端服务 (Java)
│   │   ├── src/main/java/             # Java 源码
│   │   ├── src/main/resources/        # 配置文件
│   │   └── pom.xml                    # Maven 配置
│   │
│   ├── frontend/                      # 前端应用 (Vue)
│   │   ├── src/                       # Vue 源码
│   │   ├── public/                    # 静态资源
│   │   └── package.json               # npm 依赖
│   │
│   ├── database/                      # 数据库脚本
│   │   ├── schema.sql                 # 建表语句
│   │   └── init-data.sql              # 初始数据
│   │
│   ├── docs/                          # 项目文档
│   │   ├── 部署文档.md
│   │   ├── API文档.md
│   │   └── 数据库设计.md
│   │
│   ├── scripts/                       # 部署脚本
│   │   ├── deploy.sh
│   │   └── start-services.sh
│   │
│   ├── deploy-package/                # 部署包
│   ├── PDF/                           # 参考文档
│   ├── start.bat                      # Windows 启动脚本
│   └── README.md
│
├── 01-MinerU/                         # MinerU 文档解析工具
├── 02-RAGFlow/                        # RAGFlow 向量检索引擎
├── 03-Qwen3-VL/                       # Qwen3-VL 视觉语言模型
├── 04-equipment-management/           # 设备管理系统
├── 05-opendataloader-pdf/             # PDF 数据加载器
├── 06-Awesome-Multimodal-RAG/         # 多模态 RAG 资源
├── 07-MaxKB/                          # MaxKB 知识库
├── 08-Open-WebUI/                     # Open WebUI 界面
├── 09-DL-based/                       # 深度学习相关
├── 10-data/                           # 数据集
│
└── README.md                          # 本文件
```

## 快速开始

### 环境要求

- **操作系统**：Windows 10/11 或 Linux
- **Java**：JDK 1.8+
- **Node.js**：v16+ (推荐 v18)
- **Python**：3.8+
- **数据库**：PostgreSQL 12+
- **Docker**：20.10+ (可选，用于容器化部署)

### 1. 克隆项目

```bash
git clone https://gitee.com/wu-zhenyu666/software-cup---question-a.git
cd software-cup---question-a
```

或使用 SSH：

```bash
git clone git@gitee.com:wu-zhenyu666/software-cup---question-a.git
cd software-cup---question-a
```

### 2. 数据库配置

#### 创建数据库

```sql
-- 连接 PostgreSQL 后执行
CREATE DATABASE maintenance_kb;
CREATE USER maintenance_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE maintenance_kb TO maintenance_user;
```

#### 导入数据

```bash
cd 00-maintenance-ai-system/database
psql -U maintenance_user -d maintenance_kb -f schema.sql
psql -U maintenance_user -d maintenance_kb -f init-data.sql
```

### 3. 后端配置

```bash
cd 00-maintenance-ai-system/backend

# 修改配置文件
vim src/main/resources/application.yml
```

关键配置项：

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/maintenance_kb
    username: maintenance_user
    password: your_password

# 文件上传路径
app:
  upload-path: /path/to/uploads
```

### 4. 前端配置

```bash
cd 00-maintenance-ai-system/frontend

# 安装依赖
npm install

# 开发模式
npm run dev

# 构建生产版本
npm run build
```

### 5. AI 服务配置

```bash
cd 00-maintenance-ai-system/ai-service

# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或 venv\Scripts\activate  # Windows

# 安装依赖
pip install -r requirements.txt

# 启动服务
python app/main.py
```

### 6. 启动服务

#### Windows 用户

直接双击运行 `start.bat`，或在命令行执行：

```bash
cd 00-maintenance-ai-system
start.bat
```

#### Linux 用户

```bash
cd 00-maintenance-ai-system
chmod +x start-services.sh
./start-services.sh
```

#### Docker 部署

```bash
cd 00-maintenance-ai-system
docker-compose up -d
```

## 功能模块说明

### 1. 文档管理

- **上传文档**：支持 PDF、Word、TXT、图片等格式
- **文档解析**：自动提取文本、表格、图片内容
- **文档预览**：在线查看原始文档和解析结果
- **分类管理**：按设备类型、文档类型分类

### 2. 知识库

- **自动分块**：智能切分文档内容
- **向量化索引**：使用 Embedding 模型生成向量
- **语义检索**：基于语义相似度检索相关知识
- **知识更新**：支持增量更新和全量重建

### 3. 智能问答

- **RAG 问答**：检索增强生成，提供精准回答
- **多轮对话**：支持上下文关联的连续对话
- **引用溯源**：显示答案来源的文档片段
- **问答评分**：用户反馈，持续优化

### 4. 故障诊断

- **故障录入**：记录设备故障现象和处理过程
- **智能推荐**：基于相似故障推荐解决方案
- **知识图谱**：构建故障-原因-解决方案关系图

### 5. 数据统计

- **设备状态**：实时监控设备运行状态
- **故障统计**：故障类型、频率、处理时长分析
- **知识库统计**：文档数量、问答次数、命中率

## 常见问题

### Q1: 后端启动失败，提示数据库连接失败

**解决方案**：
1. 确认 PostgreSQL 服务已启动
2. 检查 `application.yml` 中的数据库配置
3. 确认数据库用户和密码正确
4. 确认数据库已创建并导入了表结构

### Q2: 前端页面空白

**解决方案**：
1. 检查浏览器控制台是否有错误
2. 确认后端服务已启动并可访问
3. 检查 `vite.config.js` 中的代理配置

### Q3: AI 服务响应慢

**解决方案**：
1. 检查 GPU 是否可用（推荐使用 GPU 加速）
2. 减小文档分块大小
3. 调整 RAG 检索参数（top_k、相似度阈值）

### Q4: 文档解析失败

**解决方案**：
1. 检查文档格式是否支持
2. 确认 MinerU 服务已启动
3. 检查日志文件查看具体错误

## 开发指南

### 代码规范

- **Java**：遵循阿里巴巴 Java 开发手册
- **Vue**：使用 ESLint + Prettier 格式化
- **Python**：使用 Black 格式化

### 分支管理

- `main`：主分支，稳定版本
- `develop`：开发分支，最新功能
- `feature/*`：功能分支
- `bugfix/*`：修复分支

### 提交规范

```
feat: 新增功能
fix: 修复 bug
docs: 文档更新
style: 代码格式调整
refactor: 重构
test: 测试相关
chore: 构建/工具相关
```

## 相关资源

- [MinerU 文档](https://github.com/opendatalab/MinerU)
- [RAGFlow 文档](https://github.com/infiniflow/ragflow)
- [Spring Boot 文档](https://spring.io/projects/spring-boot)
- [Vue 3 文档](https://vuejs.org/)
- [Element Plus 文档](https://element-plus.org/)

## 许可证

本项目仅供学习交流使用，请勿用于商业用途。

## 联系方式

如有问题或建议，请通过以下方式联系：

- 提交 Issue
- 邮箱：[请填写]

---

**注意**：使用本项目前，请确保已阅读并理解相关文档，遵守相关法律法规。
