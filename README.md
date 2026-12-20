# 面试项目展示仓库

本仓库用于沉淀三个面试加分项目的检查报告、源码包与可直接打开的展示页。

## 文件结构

- `index.html`：展示页入口。部署到 GitHub Pages 或任意静态托管后可直接打开。
- `report.md`：逐文件检查报告，包含用途、运行方式、实测输出、展示风险与优化建议。
- `*-source.txt`：源码包的 Base64 文本。展示页会自动解码并提供 ZIP 下载；这是为了适配只能提交文本文件的发布通道。
- `manifest.json`：源码包大小、文件数与 SHA-256 校验信息。

## 三个项目

1. **云织非遗**（主推）：Vue 3 + Express + DeepSeek/GLM-4V + 熔断器 + SHA-256 订单存证。
2. **东软肉类食品溯源平台**：Vue 3 + Spring Boot + MyBatis + MySQL + Redis + Neo4j，覆盖四环节溯源链路。
3. **小AI**：Flask + 规则引擎 + 多模型 API 适配，适合讲解基础工程演进。

## 运行摘要

- 云织非遗：`cd backend && npm start`，再 `cd frontend && npm run dev`，访问 `http://localhost:5173`。
- 肉类溯源：`mvn spring-boot:run`（需 MySQL/Redis/Neo4j），再在 `frontend` 执行 `npm run dev`。
- 小AI：安装 `requirements.txt` 后运行 `python interface/flask_app.py`，访问 `http://localhost:5000`。

## 安全说明

源码包已排除 `node_modules`、`.npm-cache`、`target`、`.idea`、`__pycache__` 以及真实 `application.yml`。肉类溯源项目提供 `application.example.yml`，用环境变量占位符替代真实连接信息。请勿将任何 API Key 或数据库密码提交到公开仓库。

## 开启 GitHub Pages

当前仓库文件已准备好，但 GitHub Pages 需要在网页端开启：

1. 打开仓库 → **Settings** → **Pages**。
2. Build and deployment → Source 选择 **Deploy from a branch**。
3. Branch 选择 `main`，目录选择 `/root`，点击 **Save**。
4. 等待部署完成后，访问 `https://chenqi714.github.io/my-first-project/`。

搜索引擎收录需要时间；面试现场建议直接使用 GitHub Pages 链接或本仓库链接。
