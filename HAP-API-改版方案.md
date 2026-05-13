# HAP API 文档改版方案

> **一句话核心**：APIfox 作为接口结构的唯一来源，本地仓库拉下来做翻译和鉴权配置，生成多语言文档站点，并把英文版反推 APIfox 作为独立项目。

---

## 1. 背景与动机

- 旧链路：GitLab 模板 + APIfox 双写维护，成本高。
- 现状：各产品已经在 APIfox 上维护接口结构，APIfox 已经是事实中心。
- 目标：本地只承担"读 APIfox → 多语言、多鉴权生成 → 部署"，由 PM 单点配置。

## 2. 数据流向

```
APIfox 中文项目（应用 / 组织 各一个）
   │ 手动 pull
   ▼
本地仓库（newAPI 分支）
   ├─ application/ openapi.yaml       ← 接口结构副本
   ├─ organization/ openapi.yaml
   ├─ i18n/translations.json          ← 词条 { key, zh-Hans, en }
   └─ 各 API 的鉴权配置（per-API）
   │ 生成
   ▼
多鉴权 × 多语言 静态文档站点
   │ 反向推送（仅英文，覆盖式）
   ▼
APIfox 英文项目（应用 / 组织 各一个，仅供浏览/测试）
```

## 3. 鉴权设计

- **方案目录**：只有"名称 + 描述"，变动很少。
  - 应用 API：AppKey + Sign / PAT / OAuth 2.0
  - 组织 API：AppKey + Sign（唯一）
- **真正的 Header 参数下沉到 API**：同一鉴权下不同 API 的 header 可以不同（例如部分接口额外需要 `X-Workspace-Id`）。
- **Host 占位**：复用现有 `host_api` / `host_oauth_authorize` 等变量 + nginx `sub_filter` 按域名替换。

## 4. 核心工作流（每个项目独立 4 个操作）

| # | 操作 | 输入 → 输出 | 边界 |
|---|---|---|---|
| 1 | 拉取 APIfox 文档 | APIfox 中文 → 本地 `openapi.yaml` | 新增不分配鉴权、删除二次确认、字段直接覆盖 |
| 2 | 提取词条并翻译 | 模板里的 `[[占位]]` → `translations.json` | AI 翻译，已翻译不重译 |
| 3 | 生成 / 更新本地多语言文档 | 模板 + 词条 + 鉴权配置 → `dist/` | 鉴权 × 语言 笛卡尔积 |
| 4 | 推送更新 APIfox 多语言文档 | 本地英文版 → APIfox 英文项目 | 覆盖更新，保留 APIfox 上的 Saved Examples |

## 5. 管理后台页面

| 模块 | 功能 |
|---|---|
| 鉴权 | 方案目录（名称 + 描述）+ 使用统计（只读，由 API 列表汇总） |
| 应用 API 列表 | 接口 + 文档（按分组）；顶部 4 个操作 + APIfox 配置；每行可配 per-API 鉴权 |
| 组织 API 列表 | 同上结构（鉴权只有 AppKey） |
| 词条管理 | 词条名称 / 中文 / 英文 表格 + 翻译状态筛选 |
| 预览 | Redoc 风格的渲染样式参考 |

## 6. 关键决策

| 决策点 | 决策 | 原因 |
|---|---|---|
| 真相源 | APIfox（中文）单向同步 | 各产品已在 APIfox 工作 |
| 鉴权管理粒度 | 方案仅名称+描述、Header 按 API 配 | 同鉴权下不同 API 参数可能不同 |
| 新增接口默认鉴权 | 不分配，待人工分配 | 避免误暴露 |
| 删除接口 | 二次确认 | 防误删 |
| 字段变化 | 直接覆盖，翻译不标 stale | 翻译漂移可接受，靠 git log |
| 多语言维护 | 本地，APIfox 不参与 | APIfox 仅是接口源 |
| 英文反推 APIfox | 是，作为独立项目，覆盖式更新 | 让英文用户可在 APIfox 在线测试 |

## 7. 实施提示（技术参考）

- 推荐架构：浏览器（管理后台） ↔ 本地 Node.js 小服务 ↔ `child_process` 起脚本 ↔ SSE 把 stdout 流回前端。
- 当前产物：本目录下的 `api-doc-admin-demo.html` 是产品侧原型，技术侧据此实现。

## 8. 待落实

- [ ] APIfox API 接入：拉取 / 推送的具体接口
- [ ] 翻译引擎：Claude API 或已有翻译服务
- [ ] 灰度：旧 `dev` 分支与新 `newAPI` 何时切换
