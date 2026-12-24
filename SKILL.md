---
name: 前后端规范性文档
description: 前后端项目目录结构与分层架构规范性参考文档（基于前后端分离常见实践整理）。涵盖前端标准目录结构（Vue 等 SPA 项目：api/assets/components/directive/layout/plugins/router/store/utils/views 及入口与环境配置）与后端三层架构规范（Spring Boot + MyBatis-Plus：Controller/Service/Mapper 三层职责边界、common/config/constants/entity/exception/interceptor/utils 分包与 resources 配置）。当用户需要搭建新项目骨架、规范前后端目录结构、检查分层职责边界或查阅前后端规范文档时使用。
---

# 前后端规范性文档

本 Skill 收录了两份前后端分离项目的常见规范参考：

1. **前端目录结构规范**（以 Vue 项目为例）→ 详见 [frontend-structure.md](references/frontend-structure.md)
2. **后端三层架构与分包规范**（以 Spring Boot + MyBatis-Plus 项目为例）→ 详见 [backend-architecture.md](references/backend-architecture.md)

## 使用场景

- 新建前后端分离项目时，快速生成清晰、可读的目录骨架。
- Code Review 或重构时，核对代码文件是否放在正确目录与层级、是否存在跨层调用。
- 向新手成员讲解前端目录职责与后端 `Controller` / `Service` / `Mapper(DAO)` 三层边界。

## 快速总览

### 前端目录核心原则

- 按**职责**拆分 `src/`：`api`（接口定义）、`assets`（静态资源）、`components`（公共组件）、`directive`（自定义指令）、`layout`（布局框架）、`plugins`（插件）、`router`（路由）、`store`（状态持久化）、`utils`（工具类）、`views`（业务页面）。
- 清晰、合理的目录结构能让成员仅凭目录名判断其用途。

### 后端三层架构核心原则

| 层级 | 通俗角色 | 核心职责 | 边界约束 |
| --- | --- | --- | --- |
| `Controller` | 前台接单员 | 接收请求、参数校验、调用 `Service`、封装统一响应返回 | **不写业务逻辑、不直接操作数据库** |
| `Service` | 核心主厨 | 处理业务流程、逻辑判断、事务边界与数据调度 | 衔接接口层与持久层，避免塞入 HTTP 细节 |
| `Mapper` (`DAO`) | 仓库搬运工 | 专注数据库增删改查与 SQL 映射 | **不掺杂业务逻辑** |

三层严格单向调用：`Controller` → `Service` → `Mapper`。

## 图文原图与参考文件

- 前端详解：[references/frontend-structure.md](references/frontend-structure.md)
  - 原图：[assets/frontend-directory.webp](assets/frontend-directory.webp)
- 后端详解：[references/backend-architecture.md](references/backend-architecture.md)
  - 原图总览：[assets/backend-tree-overview.webp](assets/backend-tree-overview.webp)
  - `common` / `config` / `constants` / `controller`：[assets/backend-common-config-controller.webp](assets/backend-common-config-controller.webp)
  - `entity` / `exception` / `interceptor` / `mapper` / `service`：[assets/backend-entity-mapper-service.webp](assets/backend-entity-mapper-service.webp)
  - `service` / `utils` / `resources`：[assets/backend-service-utils-resources.webp](assets/backend-service-utils-resources.webp)

## 原始来源

- 前端目录结构笔记：
  - 短链：https://xhslink.com/o/A2f2i6M9vFm
  - 完整链接：https://www.xiaohongshu.com/explore/67c06aab000000001201d456?xsec_token=CBN92-fT7NjJa09EFl_lOo-1IO_2eSO5Zh6PlNGSf51eA=&xsec_source=app_share
- 后端三层架构笔记：
  - 短链：https://xhslink.com/o/ThPle85Iz2
  - 完整链接：https://www.xiaohongshu.com/explore/6a3f3c160000000015024d66?xsec_token=CBnWkLpx1-Ce1km58wFZt0-60FWsBQ4dcmmAfiMh5z_Wc=&xsec_source=app_share
