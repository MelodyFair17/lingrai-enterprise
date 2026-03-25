# LINGRAI Enterprise — 企业数字大脑管理系统

<div align="center">

![LINGRAI Logo](electron/icon.png)

**一套三位一体的企业级智能管理平台**

[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Electron](https://img.shields.io/badge/Electron-Desktop-47848F?logo=electron&logoColor=white)](https://electronjs.org)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## 项目简介

LINGRAI Enterprise 是灵翎科技自主研发的企业数字化管理系统，采用前端 + 后端 + 桌面应用三位一体架构，将 ERP 管理、AI 智能体控制、知识库查询、公司架构管理等核心业务模块集成在同一平台。

## 截图预览

> 📌 截图待补充

## 核心功能

- **Dashboard** — 实时业务数据看板，一屏掌握公司运营全貌
- **ERP 核心** — 任务管理、流程追踪、业务数据录入
- **AI 智能体终端** — 可视化控制 AI Agent，实时查看执行日志
- **知识库** — RAG 知识检索，接入 Dify / Qdrant 向量数据库
- **公司架构** — 多主体架构可视化（灵翎科技 / 中和 / 海悦）
- **监控系统** — 服务健康状态实时监控
- **桌面应用** — Electron 打包为 macOS 原生 .app

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | React 18 · TailwindCSS · Vite · Lucide React |
| 后端 | Node.js 20 · Express.js · JWT 认证 · WebSocket |
| 数据库 | SQLite（开发）· PostgreSQL（生产）|
| 桌面端 | Electron · Electron Builder |
| AI 集成 | Dify · OpenClaw · Qdrant |

## 快速开始

```bash
# 克隆项目
git clone https://github.com/MelodyFair17/lingrai-enterprise.git
cd lingrai-enterprise

# 安装所有依赖
npm run install:all

# 复制环境变量
cp .env.example .env

# 启动开发服务（前端 + 后端同时启动）
npm run dev
```

## 项目结构

```
lingrai-enterprise/
├── frontend/          # React 前端（Vite + TailwindCSS）
│   └── src/
│       └── components/  # Dashboard / ERP / Agent 等模块
├── backend/           # Node.js API 服务
│   ├── routes/        # agents / auth / companies / erp / tasks
│   └── src/           # 主入口
├── electron/          # Electron 桌面应用封装
└── LINGRAI.app        # macOS 打包产物
```

## 部署

```bash
# 打包桌面应用
npm run build:electron

# 部署到阿里云 ECS
bash deploy-aliyun.sh
```

## 开发者

灵翎科技（海南）有限公司 © 2025
