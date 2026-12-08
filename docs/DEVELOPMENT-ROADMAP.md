# 卡友经营助手｜GitHub 开发路线与任务清单

**建议仓库名：** `truck-driver-business-assistant`  
**仓库描述：** 面向中国货车司机的开源经营工具：订单利润测算、运输台账和应收运费管理。  
**建议语言：** TypeScript  
**建议许可证：** 暂以 MIT 为候选；公开仓库前确认你希望别人如何使用和再发布代码。许可证不代表用户数据可以公开。  
**开发方式：** AI 辅助编程；每次只做一个 Issue，完成后运行测试，再合并。

## 1. GitHub 仓库初始化

- [ ] **GH-001｜创建公开仓库**（labels: `setup`, `docs`）

  - 仓库名：`truck-driver-business-assistant`

  - 添加简体中文描述和 Topics：`truck`、`logistics`、`pwa`、`typescript`、`open-source`

  - 默认分支使用 `main`

- [ ] **GH-002｜建立 README**

  - 写清楚项目定位、目标用户、功能范围、截图/原型、安装运行方法、路线图和免责声明。

  - 明确声明：不接入货拉拉/运满满内部接口，不自动抢单。

- [ ] **GH-003｜添加 LICENSE**

  - 根据项目开放策略确认 MIT 或其他许可证。

  - 不要把司机的真实订单数据、个人资料或截图放进仓库。

- [ ] **GH-004｜添加 CONTRIBUTING 和 Code of Conduct**

  - 说明如何提 Issue、如何提交 PR、代码格式和沟通规范。

  - 说明反馈必须先脱敏。

- [ ] **GH-005｜配置 Issue 模板和 PR 模板**

  - Bug report：复现步骤、预期结果、实际结果、设备/浏览器。

  - Feature request：用户场景、当前困难、期望结果。

  - User feedback：司机角色、任务、卡点；禁止填写真实手机号、证件号、精确住址等。

- [ ] **GH-006｜创建 Labels、Milestones 和 Project Board**

  - Labels：`bug`、`feature`、`docs`、`ui`、`calculation`、`privacy`、`testing`、`setup`、`research`、`release`、`good first issue`、`needs-validation`。

  - Milestones：M0 需求验证、M1 利润计算器、M2 运单与收款、M3 测试发布。

  - Board 状态：Backlog / Ready / In progress / Review / Done。

## 2. M0：需求验证（编码前）

- [ ] **GH-007｜访谈 10 位目标司机**（`research`, `needs-validation`）

  - 覆盖不同车型、线路和平台使用习惯。

  - 询问司机目前如何算账、记单、跟踪收款。

  - 不收集身份证、银行卡、完整电话等敏感信息。

  - 验收：形成脱敏访谈摘要和高频问题排序。

- [ ] **GH-008｜收集并脱敏 30 笔订单样本**（`research`, `calculation`）

  - 记录运费、载货/空驶里程、油耗、油价、路桥费、平台费和其他成本。

  - 验收：形成可用于公式核对的匿名样本表，不包含真实客户身份。

- [ ] **GH-009｜确认计算字段与术语**（`research`, `docs`）

  - 让司机确认“空驶里程、车辆损耗、平台费、会员费分摊、净利润”的理解。

  - 验收：PRD 中字段名称和计算口径冻结为 V1.0。

## 3. M1：项目骨架与利润计算器

- [ ] **GH-010｜初始化前端项目**（`setup`）

  - 使用 Vite + React + TypeScript。

  - 建立 `src/components`、`src/features/calculator`、`src/features/orders`、`src/lib`。

  - 验收：本地执行 `npm install`、`npm run dev` 可启动。

- [ ] **GH-011｜配置代码质量检查**（`setup`, `testing`）

  - 配置 ESLint、Prettier 和 TypeScript 严格检查。

  - 验收：`npm run lint` 和 `npm run build` 通过。

- [ ] **GH-012｜实现手机优先应用外壳**（`ui`）

  - 实现顶部品牌区、底部四导航和页面容器。

  - 适配 360px、390px、430px 宽度。

  - 验收：无横向滚动；主要按钮触控尺寸合理。

- [ ] **GH-013｜定义计算器数据模型与默认设置**（`calculation`）

  - 定义运费、里程、油耗、油价、平台费模式、车辆损耗和其他成本类型。

  - 验收：字段单位、默认值、可空规则和校验规则有文档。

- [ ] **GH-014｜实现纯计算函数**（`calculation`, `testing`）

  - 实现总里程、燃油成本、车辆损耗、平台费、总成本、净利润、每公里净收益、每小时净收益和盈亏平衡运费。

  - 计算逻辑与 React 页面分离。

  - 验收：固定金额和百分比平台费两种模式都有单元测试。

- [ ] **GH-015｜实现计算器表单与即时结果**（`feature`, `ui`）

  - 输入修改后实时刷新结果。

  - 中文显示单位、错误提示和“估算结果”说明。

  - 验收：非法输入不会产生 NaN/Infinity；费率不得达到或超过 100%。

- [ ] **GH-016｜实现“保存为运单”入口**（`feature`）

  - 将计算器输入映射为新运单草稿。

  - 验收：保存后可在运单列表看到相同金额和里程。

## 4. M2：运单台账与收款管理

- [ ] **GH-017｜设计运单与收款数据结构**（`feature`, `docs`）

  - Order 与 Payment 分开建模；一笔运单支持多条收款记录。

  - 验收：字段和状态定义与 PRD 一致。

- [ ] **GH-018｜实现本地数据库**（`feature`, `privacy`）

  - 使用 IndexedDB（建议 Dexie）保存运单、收款和司机默认设置。

  - 验收：刷新页面后数据仍存在；不调用自建后端。

- [ ] **GH-019｜实现运单新增、查看、编辑、删除**（`feature`, `ui`）

  - 删除前二次确认；支持状态筛选和日期排序。

  - 验收：CRUD 操作可用，刷新后状态保留。

- [ ] **GH-020｜实现收款记录**（`feature`）

  - 支持多次收款，自动计算已收金额和未收余额。

  - 验收：部分收款、全额收款、超额收款都有测试。

- [ ] **GH-021｜实现逾期状态**（`feature`, `testing`）

  - 依据预计收款日期和未收余额计算逾期。

  - 验收：边界日期和本地时区测试通过；不自动发送催款消息。

- [ ] **GH-022｜实现首页统计**（`feature`, `ui`）

  - 由本地数据计算本月收入、估算净利润、待收款和最近运单。

  - 验收：空数据、跨月和取消订单场景正确。

## 5. M3：数据备份、PWA、测试与发布

- [ ] **GH-023｜实现 JSON 备份与恢复**（`feature`, `privacy`）

  - 导出带版本号的 JSON；恢复前展示数据量并要求确认。

  - 验收：导出后清空再恢复，数据一致；无效文件被拒绝。

- [ ] **GH-024｜实现 CSV 导出**（`feature`）

  - 导出运单和收款明细；正确处理中文、逗号和换行。

  - 验收：主流表格软件可打开，金额和日期字段正确。

- [ ] **GH-025｜实现 PWA 与离线缓存**（`feature`）

  - 配置 Web App Manifest 和 Service Worker。

  - 验收：安装入口正常；离线时可打开应用并读写本地数据。

- [ ] **GH-026｜添加自动化测试**（`testing`）

  - 计算函数单元测试；运单和收款逻辑测试；核心页面端到端冒烟测试。

  - 验收：CI 中测试和构建全部通过。

- [ ] **GH-027｜配置 GitHub Actions CI**（`setup`, `testing`）

  - Pull Request 时执行 lint、test、build。

  - 验收：失败检查阻止合并。

- [ ] **GH-028｜完成隐私与使用说明**（`docs`, `privacy`）

  - 说明本地存储、备份风险、数据导出和不收集的字段。

  - 验收：用户知道数据保存在哪里、如何备份和删除。

- [ ] **GH-029｜司机可用性测试**（`research`, `testing`）

  - 邀请至少 5 位司机完成算账、建单、登记收款和备份任务。

  - 验收：记录完成时间、错误和反馈；修复阻断级问题。

- [ ] **GH-030｜发布 V0.1.0**（`release`）

  - 更新版本号、CHANGELOG、README 截图和已知问题。

  - 验收：公开演示地址可访问；安装、算账、记单、收款和备份流程通过。

## 6. 建议技术栈（首版）

| 层 | 建议 | 原因 |
|---|---|---|
| 前端 | React + TypeScript + Vite | 文档多、AI 辅助开发资料丰富、静态部署方便 |
| 样式 | CSS Modules 或普通 CSS | 首版不引入复杂设计系统 |
| 本地数据库 | IndexedDB + Dexie | 可保存结构化运单和收款数据 |
| PWA | vite-plugin-pwa | 支持安装和静态资源离线缓存 |
| 测试 | Vitest + React Testing Library；后续 Playwright | 先测计算，再测关键页面 |
| 部署 | GitHub Pages 或 Cloudflare Pages | 静态站点即可运行，无需首版后端 |

**首版不需要：** 用户登录、云数据库、支付接口、地图 SDK、平台订单 API。

## 7. GitHub 工作规则

### 每个 Issue 的完成定义（Definition of Done）

- 需求和验收标准明确。

- 代码只解决当前 Issue，不顺手扩张范围。

- 计算逻辑有测试；UI 在手机宽度下检查。

- `npm run lint`、`npm test`、`npm run build` 通过（对应脚本建立后）。

- README 或相关说明同步更新。

- 不提交真实司机个人信息、订单截图或密钥。

### 分支和提交建议

- 分支：`feat/gh-014-profit-formula`、`fix/gh-021-overdue-date`、`docs/update-readme`

- 提交：`feat: add profit calculator`、`fix: handle zero distance`、`docs: clarify local data storage`

- 每次只处理一个 Issue；完成后开 PR 或自检，再合并到 `main`。

### 推荐开发顺序

GH-007～009（验证）→ GH-001～006（仓库）→ GH-010～016（算账）→ GH-017～022（运单收款）→ GH-023～030（备份测试发布）。

**给 AI 编程助手的任务提示模板：**
“请只实现 GitHub Issue GH-014。先阅读 README 和 PRD 中对应需求，列出将修改的文件和实现方案；不要改动无关模块；完成后运行相关测试和构建；如果需求不明确，先指出具体缺口，不要自行增加功能。”