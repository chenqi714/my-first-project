# 面试项目文件检查与展示优化报告

检查时间：2026-12-20  
检查范围：用户明确提供的四个桌面目录。已忽略第三方依赖目录与缓存：`node_modules`、`.npm-cache`、`__pycache__`，这些不属于可展示的项目源码。  
运行原则：未修改原始文件；构建产物和 Python 隔离环境仅写入当前工作区。所有后台服务在验证后已停止。上传包已排除依赖、缓存、IDE 配置与真实数据库/Redis/Neo4j 配置文件，改为提供脱敏的 `application.example.yml`。

> 面试展示定位：三个项目中，**云织非遗**完整度最高（前端 + 后端 + AI 容错 + 订单存证），建议作为主展示项目；**肉类食品溯源平台**界面完整但缺少本地后端，适合展示业务建模与 UI 设计；**小AI**适合作为入门/规则引擎与 API 适配示例，需弱化“深度学习训练”表述。

---

## 一、总览与实测结果

| 目录 | 文件情况 | 可运行性 | 实测输出 | 展示价值 |
|---|---|---|---|---|
| `小AI` | 9 个源码/文档/脚本 + 1 个缓存 | 可直接运行 | 训练示例正常输出 3 组问答；Flask 首页 200，`/chat` 返回 JSON | 规则聊天机器人、 Flask Web、API 适配思路；文档与实现不一致需修正 |
| `网页` | 空目录（仅有一个空的 `陈琪` 子目录） | 无文件可运行 | 无 | 当前无展示价值，建议删除空目录或补充内容 |
| `东软肉类食品溯源平台` | Vue 前端 + Spring Boot 后端（`market`），含 SQL、压测脚本、实训文档 | 前端可构建；后端可编译并启动，但部分接口依赖 Redis/MySQL/Neo4j | 前端 `vite build` 成功；后端 Spring Boot 启动成功；登录、省份接口返回 200；仪表盘/企业/批次接口因 Redis 未启动返回 500 | 全栈项目，业务建模完整；演示前需启动 Redis、MySQL、Neo4j，或提供缓存降级/Mock |
| `项目` | `yun-zhi-feiye` 前后端共约 37 个源码/配置/资源文件 | 前后端均可运行 | 前端 `vite build` 成功（2048 modules）；后端健康页、商品、定制降级、下单、订单列表均返回 200 | 最适合作为面试主项目：AI 定制、熔断降级、订单存证、微服务拓扑、数字导购 |

### 关键实测输出摘录

- 小AI 训练脚本：`开始训练模型... / 模型训练完成！ / Q: 你好 / A: 你好！很高兴见到你。`
- 小AI Flask：`GET / -> 200`；`POST /chat {"message":"你好"}` 返回 `{"response":"主人，我明白了，我还能为你解决什么吗？"}`（暴露肯定词误匹配问题）
- 云织非遗后端健康页：`{"service":"云织非遗后端服务","status":"running","port":"3001", ...}`
- 云织非遗定制接口（模拟断网）：`status: "FALLBACK"`，返回熔断降级文案与兜底图片 `/images/paper-cutting.jpg`
- 云织非遗传订单接口：生成 `ORD-...` 订单号和 SHA-256 `blockchainHash`
- 肉类溯源：`mvn compile` 成功；Spring Boot 在 8080 端口以 `/api` 为 context-path 启动成功；`POST /api/admin/login` 返回 `code:200 登录成功`；`GET /api/province` 返回省份列表；`GET /api/dashboard/stats` 与部分业务接口返回 `Unable to connect to Redis`

---

## 二、`小AI`：逐文件汇总

| 文件名 | 内容与用途 | 可运行性 | 实际输出 / 运行方式 | 影响展示的问题 |
|---|---|---|---|---|
| `docs/training_guide.md` | 训练流程文档，描述 `ChatbotModel` 的参数与示例 | 文档，不可运行 | 无 | 文档写 LSTM/embedding/latent_dim，但代码实际是规则映射，演示时会被追问；建议改成“规则引擎 + API 适配”说明 |
| `docs/interface_options.md` | 对比 Flask、Streamlit、命令行三种界面方案 | 文档，不可运行 | 无 | 提到 `streamlit_app.py`、`cli_app.py`，但目录中不存在；展示前需删除或补齐 |
| `requirements.txt` | 依赖：`flask`、`requests` | 可安装 | `pip install -r requirements.txt` | 与训练指南中的深度学习描述不匹配；没有 tensorflow/numpy 等依赖 |
| `model/train_model.py` | `ChatbotModel`：文本预处理、规则匹配、三家大模型 API 适配、pickle 保存/加载 | 可直接运行 | `python model/train_model.py` 输出 3 组问答并保存 `saved_model` | “训练”只是建立问答映射；API Key 未配置时走规则兜底；默认回复按哈希选择，语义无关 |
| `interface/flask_app.py` | Flask 服务：初始化示例模型，提供 `/` 页面与 `/chat` 接口 | 可直接运行 | `python interface/flask_app.py`，访问 `http://localhost:5000` | 肯定词检测使用子串匹配：`你好`、`什么是机器学习` 会被误判为肯定回答；`debug=True` 不适合对外展示 |
| `interface/templates/index.html` | 聊天页 + 留言板页面 | 随 Flask 运行 | 首页 200，标题“陈琪专属聊天机器人” | 依赖外部 jQuery CDN，断网可能影响交互；“很开兴”错别字 |
| `interface/static/script.js` | 发送消息、Typing 动画、localStorage 留言板 | 随页面运行 | 聊天 AJAX 与留言提交逻辑可用 | 使用 `innerHTML` 拼接用户输入，存在 XSS 风险；留言仅存在本地浏览器 |
| `interface/static/style.css` | 双栏聊天/留言板响应式样式 | 静态资源 | 页面正常渲染 | 无重大问题，但视觉较基础 |
| `run_ai.bat` | Windows 一键启动：检查 Python、装依赖、释放 5000 端口、启动 Flask | 可运行 | 双击运行 | 会 `taskkill /F` 强杀占用 5000 端口的进程，展示环境有风险；建议改成提示用户换端口 |
| `run_ai_english.bat` | 英文版一键启动脚本 | 可运行 | 双击运行 | 同上；与中文版功能重复 |
| `model/__pycache__/train_model.cpython-314.pyc` | Python 编译缓存 | 不可展示 | 无 | 应从展示包中排除 |

---

## 三、`东软肉类食品溯源平台`：逐文件汇总

前端技术栈：Vue 3 + Vue Router + Element Plus + ECharts + Vite。  
后端技术栈：Spring Boot 3.2.5 + Java 21 + MyBatis + MySQL + Redis + Neo4j，context-path 为 `/api`，端口 8080。  
运行方式：后端 `mvn spring-boot:run`；前端 `npm run dev`，代理 `/api` 到 `localhost:8080`。  
实测：前端 `vite build` 成功；后端 `mvn compile` 成功且可启动；登录与省份接口返回 200；仪表盘、企业、批次等使用缓存的接口因本机 Redis 未启动返回 500。

| 文件名 | 内容与用途 | 可运行性 | 实际输出 / 展示方式 | 影响展示的问题 |
|---|---|---|---|---|
| `frontend/package.json` | 项目依赖与 dev/build/preview 脚本 | 配置 | `npm run dev` / `npm run build` | 依赖中包含 `express`，但目录内没有服务端入口，容易让面试官误以为有后端 |
| `frontend/vite.config.js` | Vite 配置，`@` 指向 src，开发代理 `/api` → `localhost:8080` | 配置 | 代理已生效，实测可转发到 Spring Boot | 后端需先启动，且 Redis/MySQL/Neo4j 可用 |
| `frontend/index.html` | HTML 入口，引入 Inter 字体 | 随 Vite 运行 | 首页可打开 | 依赖 Google Fonts，国内/离线环境可能加载慢 |
| `frontend/src/main.js` | 创建 Vue 应用，注册路由和 Element Plus | 随项目运行 | 构建通过 | 引入 `./assets/main.css`，该文件存在 |
| `frontend/src/App.vue` | 整体布局：侧栏、顶栏、用户/修改密码/退出、路由出口 | 随项目运行 | 登录后布局可渲染 | 登录态仅靠 localStorage，未校验有效性；修改密码调用后端 |
| `frontend/src/router/index.js` | 登录、仪表盘、企业、四类批次、溯源、问答、管理员、区域路由 | 随项目运行 | 路由守卫可跳转 | 未启动后端时登录失败，导致业务页无法进入 |
| `frontend/src/api/request.js` | Axios 实例、baseURL `/api`、响应拦截与错误提示 | 随项目运行 | 请求失败时弹错误 | Redis/MySQL 未启动时后端返回 500，会连续弹错，影响展示观感 |
| `frontend/src/api/index.js` | 企业、批次、管理员、区域、仪表盘、问答 API 封装 | 随项目运行 | 接口定义完整 | 仅定义调用，无 Mock 数据；建议加演示模式 |
| `frontend/src/assets/main.css` | 全局主题变量与基础样式 | 静态资源 | 页面视觉正常 | 无重大问题 |
| `frontend/src/components/Sidebar.vue` | 左侧导航菜单与品牌标识 | 随项目运行 | 十个菜单项可展示 | 无角色权限区分 |
| `frontend/src/components/ChainProgress.vue` | 养殖→屠宰→批发→零售四阶段进度组件 | 随项目运行 | 各批次页与溯源页复用 | 当前步骤/完成步骤由各页面硬编码，未与真实链路状态联动 |
| `frontend/src/views/LoginView.vue` | 管理员登录页 | 随项目运行 | 实测 `admin/123456` 登录返回 200 | 账号密码来自后端数据；需在 README 中注明 Demo 账号 |
| `frontend/src/views/DashboardView.vue` | 数据大屏：4 个统计卡 + 4 个 ECharts 图表 + 实时时钟 | 随项目运行 | 构建通过；实测因 Redis 未连接返回 500，前端显示错误提示 | `/dashboard/stats` 使用 `@Cacheable`，Redis 未启动即失败；构建后单个 JS chunk 约 1MB |
| `frontend/src/views/EnterpriseView.vue` | 企业 CRUD、类型筛选、省份筛选、分页 | 随项目运行 | 页面结构完整 | 数据接口失败；页面内有调试状态文本，展示前建议清理 |
| `frontend/src/views/FarmBatchView.vue` | 养殖批次 CRUD、查询、分页、链路进度 | 随项目运行 | 页面结构完整 | 需企业列表和后端数据；否则下拉为空 |
| `frontend/src/views/SlaughterBatchView.vue` | 屠宰批次 CRUD，关联上游养殖批次 | 随项目运行 | 页面结构完整 | 上游批次需后端数据；缓存/数据库异常时无法演示关联关系 |
| `frontend/src/views/WholesaleBatchView.vue` | 批发批次 CRUD，关联上游屠宰批次 | 随项目运行 | 页面结构完整 | 同上 |
| `frontend/src/views/RetailBatchView.vue` | 零售批次 CRUD、溯源码复制 | 随项目运行 | 页面结构完整 | 溯源码生成依赖后端；缓存异常时无法演示查询闭环 |
| `frontend/src/views/TraceQueryView.vue` | 输入溯源码，展示四环节全链路卡片 | 随项目运行 | 页面结构完整 | 查询接口 `/retail-batch/trace/{code}` 不可用；这是最能体现业务价值的一页，建议优先补 Mock |
| `frontend/src/views/QaView.vue` | 溯源知识问答助手界面 | 随项目运行 | 页面可展示；`/qa/chat` 需后端支持 | 前端快捷键说明写 Ctrl+Enter，但 `@keydown.enter.exact.prevent` 逻辑与提示存在不一致 |
| `frontend/src/views/AdminView.vue` | 管理员 CRUD | 随项目运行 | 页面结构完整 | 后端有 `AdminOnly` 注解与拦截器，前端未做细粒度权限展示 |
| `frontend/src/views/RegionView.vue` | 省份/城市管理，支持新增、编辑、删除、筛选 | 随项目运行 | `/api/province` 实测返回省份列表 | 城市数据需 MySQL；演示前准备基础数据 |

---

## 四、`项目/yun-zhi-feiye`：逐文件汇总

推荐运行方式：先启动后端，再启动前端。  
后端：`cd backend && npm start` → `http://localhost:3001`；前端：`cd frontend && npm run dev` → `http://localhost:5173`。  
实测：前后端构建/启动成功；健康页、商品列表、定制降级、创建订单、订单列表均正常返回。

### 后端

| 文件名 | 内容与用途 | 可运行性 | 实际输出 / 运行方式 | 影响展示的问题 |
|---|---|---|---|---|
| `backend/package.json` | Express 后端依赖和 start/dev 脚本 | 配置 | `npm start` | 依赖已安装；生产展示需说明环境变量来源 |
| `backend/server.js` | Express 入口，挂载 5 组 API，健康页与 404 JSON | 可直接运行 | 健康页返回 `status: running` 和接口清单 | 根路径信息硬编码 `frontend: http://localhost:5173`，换端口需改配置 |
| `backend/data/products.js` | 4 个非遗商品静态数据 | 数据 | `/api/products` 返回 4 条商品 | 图片使用相对路径，前端必须正确托管 `public/images` |
| `backend/data/orders.js` | 内存订单仓储 | 数据 | 创建订单后可在列表中看到 | 进程重启订单丢失；适合演示，不适合声称持久化数据库 |
| `backend/routes/products.js` | 商品路由 | 随服务运行 | `GET /api/products` 200 | 无 |
| `backend/routes/customize.js` | AI 定制入口，兼容新旧字段，支持草图 | 随服务运行 | 模拟断网时返回 FALLBACK | 正常模式依赖 `DEEPSEEK_API_KEY` |
| `backend/routes/orders.js` | 订单创建/查询路由 | 随服务运行 | 创建/查询均 200 | 无 |
| `backend/routes/chat.js` | 智能客服对话路由 | 随服务运行 | 依赖 AI 服务 | 需要 API Key，否则走兜底回复 |
| `backend/routes/bp.js` | 商业计划片段生成路由 | 随服务运行 | 依赖 AI 服务 | 需要 API Key，否则走兜底文本 |
| `backend/controllers/productsController.js` | 商品列表响应封装 | 随服务运行 | 返回 `{code:200,data:[...]}` | 无 |
| `backend/controllers/ordersController.js` | 创建订单、SHA-256 存证、查询订单 | 随服务运行 | 返回 `ORD-...` 与 `blockchainHash` | “区块链存证”是哈希模拟，面试表述需准确，避免被质疑为真实上链 |
| `backend/controllers/customizeController.js` | 定制请求编排：草图识别、提示词拼接、调用 AI 服务 | 随服务运行 | 实测 FALLBACK 文案与兜底图 | 草图识别依赖 `ZHIPU_API_KEY` |
| `backend/services/aiService.js` | DeepSeek 文案生成、智谱 GLM-4V 图片理解、兜底文案/图库 | 随服务运行 | 未配 Key 或断网时自动降级 | 环境变量缺失时功能受限；不要在展示包中暴露任何 Key |
| `backend/utils/circuitBreaker.js` | 熔断器：连续失败 2 次 OPEN，30 秒后半开探测 | 随服务运行 | 模拟断网可稳定触发降级 | 状态保存在进程内存中，重启即重置 |
| `backend/yarn.lock` | 后端依赖锁文件 | 配置 | 可用于复现安装 | 无 |

### 前端

| 文件名 | 内容与用途 | 可运行性 | 实际输出 / 展示方式 | 影响展示的问题 |
|---|---|---|---|---|
| `frontend/package.json` | Vue 3 + Element Plus + ECharts + Pinia + Vite | 配置 | `npm run dev` / `npm run build` | 无 |
| `frontend/vite.config.js` | `/api` 代理到 3001 | 配置 | 已实测代理返回商品数据 | 后端必须先启动 |
| `frontend/index.html` | HTML 入口，标题“云织非遗” | 随 Vite 运行 | 首页 HTML 正常 | 无 |
| `frontend/src/main.js` | 注册 Element Plus、Pinia、路由 | 随项目运行 | 构建通过 | 无 |
| `frontend/src/App.vue` | 应用外壳，挂载导航、ChatBot、DigitalHuman | 随项目运行 | 页面正常 | 无重大问题 |
| `frontend/src/router/index.js` | 首页、定制页、订单页与兜底重定向 | 随项目运行 | 三条主路径可访问 | 无 |
| `frontend/src/api/index.js` | 商品、定制、订单、客服、商业计划 API 封装 | 随项目运行 | 代理实测正常 | 聊天与 BP 接口超时较长，需 API Key |
| `frontend/src/stores/app.js` | 熔断状态与本地订单的 Pinia store | 随项目运行 | 可驱动首页拓扑状态 | 订单存 localStorage，换浏览器看不到 |
| `frontend/src/stores/order.js` | 保存最近一次定制结果 | 随项目运行 | 用于定制页→订单页传递 | 仅内存，刷新丢失 |
| `frontend/src/components/NavBar.vue` | 顶部导航 | 随项目运行 | 可展示 | 无 |
| `frontend/src/components/ChatBot.vue` | 悬浮智能客服抽屉、快捷问题、对话记录 | 随项目运行 | UI 可展示；发送消息依赖后端 AI | 未配 Key 时依赖兜底回复 |
| `frontend/src/components/DigitalHuman.vue` | 数字导购形象 + 浏览器语音播报 | 随项目运行 | 点击可触发气泡与语音 | 依赖浏览器 Web Speech API，部分浏览器/环境无声 |
| `frontend/src/views/HomeView.vue` | 首页：Hero、商品卡片、微服务实时拓扑、项目亮点 | 随项目运行 | 商品数据来自 API；拓扑动画可展示 | 页面较大；生产构建主 chunk 约 2MB，建议后续拆包 |
| `frontend/src/views/CustomizeView.vue` | AI 定制：动态定价、灵感输入、语音输入、草图上传、生成方案 | 随项目运行 | 模拟断网可完整走通降级流程 | 语音输入依赖浏览器权限；草图识别依赖智谱 Key |
| `frontend/src/views/OrderView.vue` | 订单卡片、AI 状态标签、ESG 数据、SHA-256 存证、翻转卡 | 随项目运行 | 实测订单可创建并展示 | “区块链存证”需解释为哈希模拟 |
| `frontend/public/images/*.jpg` | 4 张本地非遗图片：苗绣、蜡染、竹编、剪纸 | 静态资源 | 商品与兜底图正常显示 | 图片为展示素材，面试时需说明版权/来源 |
| `frontend/yarn.lock` | 前端依赖锁文件 | 配置 | 可用于复现安装 | 无 |

---

## 五、面试展示优化建议（按优先级）

1. **主项目选云织非遗**：准备一条 60–90 秒演示路径：首页 → 立即定制 → 输入灵感 → 打开“模拟断网”触发熔断降级 → 生成订单 → 订单页展示 SHA-256 存证 → 智能客服。
2. **把“熔断降级”讲成工程亮点**：失败阈值 2 次、30 秒恢复探测、固定兜底文案与本地图库，保证比赛/面试现场 100% 可演示。
3. **修正小AI的话术与逻辑**：不要说“LSTM 深度学习训练”；改为“规则映射 + 多模型 API 适配器 + Flask 交互”。同时把肯定词匹配从子串改成全等或更严格规则，否则“你好”“什么是机器学习”都会误答。
4. **肉类溯源平台补运行条件**：后端已具备 Spring Boot + MyBatis + Redis + Neo4j，演示前需准备 MySQL/Redis/Neo4j，并为 `@Cacheable` 接口提供 Redis；否则登录可用但仪表盘、企业、批次接口会返回 500。
5. **去掉展示噪音**：删除 `__pycache__`、`node_modules`、`.npm-cache`、调试提示文字；不要把 API Key 或 `.env` 放进展示包。
6. **视觉与性能**：两个 Vite 项目均有大 chunk 警告；面试前可先说明是演示项目，或后续做动态导入拆分。

---

## 六、发布说明

- 目标：GitHub 公开仓库 `chenqi714/my-first-project`，用于沉淀报告与项目源码包；同时发布一个可直接打开的公网站点作为面试展示入口。
- 上传内容：本报告、三个项目源码包（排除 `node_modules`、`.npm-cache`、`target`、`.idea`、真实 `application.yml` 等敏感/冗余文件）、脱敏配置模板。
- GitHub Pages：当前连接器可创建仓库和推送文件，但不能直接修改仓库设置开启 Pages。开启路径：仓库 → Settings → Pages → Source = Deploy from a branch → Branch = `main` / `root` → Save。
- 搜索引擎收录：公开链接可直接访问；百度/Google 收录通常需要数天到数周，面试现场建议使用直接链接或 GitHub 仓库地址。

### 后端文件逐项索引（`market/`）

以下文件均属于 Spring Boot 后端；已编译通过并可启动。实际数据接口依赖外部 MySQL、Redis、Neo4j。

| 文件名（相对 `东软肉类食品溯源平台/market`） | 内容/用途 |
|---|---|
| `main/java/com/market/CorsConfig.java` | 项目配置或资源文件 |
| `main/java/com/market/MarketApplication.java` | Spring Boot 启动类 |
| `main/java/com/market/Result.java` | 统一响应结果封装 |
| `main/java/com/market/annotation/AdminOnly.java` | 自定义注解，用于权限或横切逻辑 |
| `main/java/com/market/config/GlobalExceptionHandler.java` | 配置类，注册 Redis/Neo4j/CORS/拦截器等组件 |
| `main/java/com/market/config/Neo4jConfig.java` | 配置类，注册 Redis/Neo4j/CORS/拦截器等组件 |
| `main/java/com/market/config/RedisConfig.java` | 配置类，注册 Redis/Neo4j/CORS/拦截器等组件 |
| `main/java/com/market/config/WebMvcConfig.java` | 配置类，注册 Redis/Neo4j/CORS/拦截器等组件 |
| `main/java/com/market/controller/AdminController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/CityAreaController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/DashboardController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/EnterpriseController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/FarmBatchController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/ProvinceAreaController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/QaController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/RetailBatchController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/SlaughterBatchController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/controller/WholesaleBatchController.java` | Spring MVC 控制器，负责接口路由与响应封装 |
| `main/java/com/market/entity/CityArea.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/FarmProductBatch.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/NodeEnterprise.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/ProvinceArea.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/RetailerProductBatch.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/SlaughterProductBatch.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/SysAdmin.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/entity/WholesalerProductBatch.java` | 实体类，映射数据库表或传输对象 |
| `main/java/com/market/enums/BatchStatusEnum.java` | 枚举，定义状态或企业类型 |
| `main/java/com/market/enums/EnterpriseTypeEnum.java` | 枚举，定义状态或企业类型 |
| `main/java/com/market/interceptor/AdminInterceptor.java` | 拦截器，负责登录/权限校验 |
| `main/java/com/market/mapper/CityAreaMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/FarmProductBatchMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/NodeEnterpriseMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/ProvinceAreaMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/RetailerProductBatchMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/SlaughterProductBatchMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/SysAdminMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/mapper/WholesalerProductBatchMapper.java` | MyBatis Mapper 接口，定义数据库操作 |
| `main/java/com/market/service/CityAreaService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/FarmProductBatchService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/NodeEnterpriseService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/ProvinceAreaService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/RetailerProductBatchService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/SlaughterProductBatchService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/SysAdminService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/WholesalerProductBatchService.java` | 服务接口，定义业务能力 |
| `main/java/com/market/service/impl/CityAreaServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/FarmProductBatchServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/NodeEnterpriseServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/ProvinceAreaServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/RetailerProductBatchServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/SlaughterProductBatchServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/SysAdminServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/service/impl/WholesalerProductBatchServiceImpl.java` | 服务实现类，承载业务逻辑与事务/缓存调用 |
| `main/java/com/market/util/BatchStatusMachine.java` | 工具类，封装状态机或通用逻辑 |
| `main/resources/application.yml` | 运行配置（含外部服务连接信息，展示包已脱敏） |
| `main/resources/mapper/CityAreaMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/FarmProductBatchMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/NodeEnterpriseMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/ProvinceAreaMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/RetailerProductBatchMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/SlaughterProductBatchMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/SysAdminMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/mapper/WholesalerProductBatchMapper.xml` | MyBatis SQL 映射文件，定义具体 SQL |
| `main/resources/test-data.sql` | 数据库建表/测试数据脚本 |
