---
name: frontend-backend-spec
version: "1.0.0"
display_name: 前后端规范性文档
display_name_en: Frontend & Backend Architecture Spec
description: 专为没学过代码的小白与 AI 编程 Agent 制作的前后端目录结构与分层架构规范（扔给 Agent 即可直接执行）。覆盖前端标准目录划分（api/assets/components/layout/router/store/utils/views 及环境配置）与后端三层架构（Controller/Service/Mapper 职责边界与 common/config/constants/entity/exception/interceptor/utils 分包），并内置跨技术栈映射（Vue/React/Spring Boot/Node/Python）、反模式红线、交付自检清单与大白话汇报要求。当用户新建项目、整理混乱代码、做 Code Review、要求“按规范开发”或把本 Skill 交给 Agent 使用时触发。
description_zh: 专为没学过代码的小白与 AI 编程 Agent 制作的前后端目录结构与分层架构规范（扔给 Agent 即可直接执行）。覆盖前端标准目录划分（api/assets/components/layout/router/store/utils/views 及环境配置）与后端三层架构（Controller/Service/Mapper 职责边界与 common/config/constants/entity/exception/interceptor/utils 分包），内置跨技术栈映射（Vue/React/Spring Boot/Node/Python）、反模式红线、交付自检清单与大白话汇报要求。
description_en: Beginner-friendly frontend directory structure and backend three-layer architecture specification designed to be dropped directly into AI coding agents. Covers frontend folder conventions (api/assets/components/layout/router/store/utils/views and env configs), backend Controller/Service/Mapper boundaries, cross-stack mappings (Vue/React/Spring Boot/Node/Python), anti-pattern guardrails, delivery checklists, and plain-language reporting.
---

# 前后端规范性文档（Agent 直接执行版）

这是一份**专为没学过代码的小白制作、可以直接扔给 AI Agent 执行**的前后端结构规范。

- **对小白**：不需要背术语，用大白话知道“代码应该怎么摆才不乱”。
- **对 Agent**：在写代码、改代码、审代码时，必须严格遵守下面的**目录职责、分层边界、红线与汇报格式**。

## 1. Agent 执行协议（收到任务后按顺序做）

1. **先识别项目类型与技术栈**（不要盲目套用 Vue 或 Java 文件名）：
   - 先看仓库里现有的目录和依赖文件（如 `package.json`、`pom.xml`、`requirements.txt`、`pyproject.toml`、`*.xcodeproj` 等）。
   - 如果项目**已有约定好的目录结构**，优先遵循现有结构，只纠正明显混乱/越界的文件；不要为了套规范强行推翻重命名大量已有文件。
   - 如果是**新建项目**，按以下参考文档搭骨架：
     - 前端 → [references/frontend-structure.md](references/frontend-structure.md)（含 Vue 标准树 + React / 通用映射）
     - 后端 → [references/backend-architecture.md](references/backend-architecture.md)（含 Spring Boot 标准树 + Node / Python 映射）
2. **新建或移动文件前先确认职责**：
   - 每个文件只干一类事，文件名必须“光看名字就知道干啥的”。
   - 如果一个文件同时混了“画页面 + 写接口地址 + 处理复杂逻辑 + 查数据库”，先提示用户并按职责拆开（小改动除外，避免过度拆分）。
3. **检查硬性红线**（见第 2 节）。一旦发现或用户要求触碰红线，必须主动拦截并给出合规写法。
4. **交付前过一遍自检清单**：详见 [references/checklists-and-prompts.md](references/checklists-and-prompts.md)。
5. **用大白话向小白汇报**（见第 3 节）。

## 2. 硬性红线（绝对不能这么写）

### 前端红线
1. **禁止把接口请求散落在页面里**：和后端通信的接口统一收口到 `api/`（或 `services/`），不要在十几个页面里各自写死 `http://...`。
2. **禁止把所有代码塞进一个超级大文件**：可复用的按钮/弹窗/卡片抽到 `components/`，通用工具函数抽到 `utils/`，侧边栏/导航抽到 `layout/`。
3. **禁止把环境配置或密钥写死在源码里**：接口地址、端口、环境差异放 `.env.development` / `.env.production` 等环境文件。
4. **禁止把 `node_modules/` 或本地 IDE 私有配置提交到 Git**。

### 后端红线
1. **严格单向三层调用**：`Controller` → `Service` → `Mapper`（`DAO`）。禁止 `Controller` 直接查数据库，禁止 `Mapper` 反调 `Service`。
2. **`Controller` 只接单、不干重活**：只负责收参数、做参数校验、调 `Service`、返回统一格式（如 `common/R`）；禁止把复杂业务判断和 SQL 写在 `Controller` 里。
3. **`Service` 管业务与事务**：业务流程、状态流转、跨表操作和事务边界放在 `Service` 层；不要塞进 HTTP 请求/响应细节。
4. **`Mapper` / `DAO` 只搬数据**：只做数据库增删改查和 SQL 映射，禁止夹带业务规则。
5. **异常与鉴权统一收口**：用统一响应封装、全局异常处理（如 `GlobalExceptionHandler`）、自定义业务异常（如 `BizException`）和拦截器/中间件（如 `JwtInterceptor`），不要每个接口各写一套报错格式。
6. **禁止把数据库密码、Token 密钥写死进代码或公开提交到 Git**。

## 3. 给小白看的汇报格式（Agent 每次改完代码都要照做）

小白看不懂一堆技术黑话。完成任务后，用以下 3 句话结构简短说明：

- **这次改了哪里**：用通俗的话列出新建/修改了哪些目录和文件（例如：“在 `api/` 里加了登录接口，在 `views/` 里加了登录页”）。
- **为什么这么放**：一句话说明放这里的理由（例如：“以后改后端地址只改 `api/` 就行，不用翻页面”）。
- **规范检查结果**：明确说出“已按前后端规范检查，没有越界/混写/写死配置”；如果有例外或待补项，用小白能听懂的话说明原因。

## 4. 资料索引

| 文档 | 给谁看 | 内容 |
| --- | --- | --- |
| [references/frontend-structure.md](references/frontend-structure.md) | Agent + 小白 | 前端目录结构（大白话比喻、Vue 标准树、React/通用映射、常见错误） |
| [references/backend-architecture.md](references/backend-architecture.md) | Agent + 小白 | 后端三层架构（奶茶店比喻、Spring Boot 标准树、Node/Python 映射、常见错误） |
| [references/checklists-and-prompts.md](references/checklists-and-prompts.md) | Agent + 小白 | 交付前自检清单 + 小白直接复制的提问模板 + 常见 FAQ |
| `assets/` | 小白对照看 | 5 张原始图文参考图 |

## 5. 原始参考来源

本 Skill 的骨架整理自以下两篇公开小红书图文（原图保留在 `assets/` 目录中仅供学习参考，版权归原作者所有）：

- **前端目录结构**：《🌟前端开发必备！超清晰的目录结构，新》
  - 短链：https://xhslink.com/o/A2f2i6M9vFm
  - 完整链接：https://www.xiaohongshu.com/explore/67c06aab000000001201d456?xsec_token=CBN92-fT7NjJa09EFl_lOo-1IO_2eSO5Zh6PlNGSf51eA=&xsec_source=app_share
- **后端三层架构**：《后端项目三层架构🔥小白一眼看懂！带你了解》（作者：程序员小郑）
  - 短链：https://xhslink.com/o/ThPle85Iz2
  - 完整链接：https://www.xiaohongshu.com/explore/6a3f3c160000000015024d66?xsec_token=CBnWkLpx1-Ce1km58wFZt0-60FWsBQ4dcmmAfiMh5z_Wc=&xsec_source=app_share
