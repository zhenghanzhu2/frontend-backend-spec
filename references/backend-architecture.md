# 后端项目三层架构与分包规范（小白能看懂 + Agent 能直接用）

> 整理自小红书笔记《后端项目三层架构🔥小白一眼看懂！带你了解》（作者：程序员小郑，[原始短链](https://xhslink.com/o/ThPle85Iz2)）。
> 下图以 Spring Boot + MyBatis-Plus 单体项目 `online-mall-backend` 为例，但**三层分工**的思路适用于 Node.js、Python、Go 等几乎所有后端项目。

## 1. 一句话看懂三层架构（奶茶店比喻）

把后端想象成一家**奶茶店**，各干各的、不越界，代码就不会变成“一锅粥”：

| 层级 | 奶茶店角色 | 核心职责 | 绝对不要干的事 |
| --- | --- | --- | --- |
| **`Controller`** | **前台接单员** | 接前端请求、检查参数对不对、喊 `Service` 干活、把结果统一打包返回 | **不写复杂业务逻辑、不直接查数据库** |
| **`Service`** | **核心主厨** | 处理全部业务流程、判断规则、算账、调度多个数据、管好事务 | 不直接拼前端 HTTP 细节 |
| **`DAO / Mapper`** | **仓库搬运工** | 只负责去数据库拿数据、存数据、改数据、删数据 | **不夹带业务判断** |

> 终极口诀：**Controller 接客转发 → Service 处理业务 → DAO(Mapper) 操作数据库**。

## 2. 项目总览目录树（Spring Boot 示例）

![后端项目目录结构总览](../assets/backend-tree-overview.webp)

```text
online-mall-backend/
├── avatar/                      # 图片/头像保存位置
├── file/                        # 上传文件保存位置
├── src/
│   └── main/
│       ├── java/com/shop/em/
│       │   ├── common/          # 通用类：统一格式的接口返回对象（如 R）
│       │   ├── config/          # 配置类：跨域、Redis、文档、全局异常等
│       │   ├── constants/       # 常量与枚举类统一管理
│       │   ├── controller/      # 控制层：接单员，提供接口给前端调用
│       │   ├── entity/          # 实体类：对应数据库表的一张张“表格模板”
│       │   ├── exception/       # 异常处理类：自定义业务异常（如 BizException）
│       │   ├── interceptor/     # 拦截器：门卫，负责请求拦截、Token/权限验证
│       │   ├── mapper/          # 持久层：搬运工，操作数据库接口
│       │   ├── service/         # 服务层：主厨，处理具体业务逻辑
│       │   ├── utils/           # 工具类：封装的通用小方法
│       │   └── BackendApplication.java  # 系统启动类（总开关）
│       └── resources/
│           ├── db/              # 数据库脚本（如 DB_OnlineMall.sql）
│           ├── mapper/          # MyBatis 与数据库交互的 XML SQL
│           ├── application.yml  # 配置文件（端口、Redis/MySQL 连接等）
│           └── banner.txt       # 启动图案（可选）
├── .gitignore                   # Git 忽略配置（别把密钥/编译产物传上去）
├── pom.xml                      # 项目依赖清单（jar 包等）
└── README.md                    # 项目说明文档
```

## 3. 各包与核心类明细

### 3.1 `common` / `config` / `constants` / `controller`

![common、config、constants、controller 明细](../assets/backend-common-config-controller.webp)

- **`common/`**
  - `R`：接口返回对象统一封装（让前端每次收到的格式都长一样，比如 `{ code, msg, data }`）
- **`config/`**
  - `CorsConfig`：跨域配置 / Web 配置（解决前端连不上后端的常见报错）
  - `GlobalExceptionHandler`：全局异常处理，统一捕获全局异常
  - `InterceptorConfig`：拦截器配置
  - `MybatisPlusConfig`：MyBatis-Plus 配置
  - `RedisConfig`：Redis 配置
  - `SwaggerConfig`：接口文档生成管理
- **`constants/`**
  - `FileConstants`：文件相关常量
  - `RedisConstants`：Redis 相关常量
  - `Status`：系统状态码
- **`controller/`**（按业务模块一一对应）
  - `AddressController`、`AvatarController`、`CarouselController`、`CartController`、`CategoryController`、`FileController`、`GoodController`、`IconController`、`IncomeController`、`OrderController`、`RoleController`、`UserController`

### 3.2 `entity` / `exception` / `interceptor` / `mapper` / `service`

![entity、exception、interceptor、mapper、service 明细](../assets/backend-entity-mapper-service.webp)

- **`entity/`**：实体对象，一一对应数据库表。
- **`exception/`**
  - `BizException`：自定义业务异常（例如“余额不足”“商品已下架”）。
- **`interceptor/`**
  - `JwtInterceptor`：JWT 拦截器，处理登录 Token 校验等。
- **`mapper/`**（持久层接口，与业务模块对应）
  - `AddressMapper`、`AvatarMapper`、`CarouselMapper`、`CartMapper`、`CategoryMapper`、`FileMapper`、`GoodMapper`、`IconCategoryMapper`、`IconMapper`、`IncomeMapper`、`OrderGoodsMapper`、`OrderMapper`、`StandardMapper`、`UserMapper`
- **`service/`**（服务层接口及具体业务实现，与控制层对应）
  - `AddressService`、`AvatarService`、`CarouselService`、`CartService`、`CategoryService`、`FileService`、`GoodService`、`IconService`、`IncomeService`、`OrderGoodsService`、`OrderService`、`StandardService`、`UserService`

### 3.3 `utils` / `BackendApplication` / `resources`

![service、utils、resources 明细](../assets/backend-service-utils-resources.webp)

- **`utils/`**
  - `InterfaceWrapper`：接口响应包裹
  - `TokenUtils`：Token 工具（生成、校验等）
  - `UserHolder`：当前登录用户信息工具类
- **`BackendApplication`**：项目启动类（主入口）。
- **`resources/db/`**：数据库初始化脚本（示例：`DB_OnlineMall.sql`）。
- **`resources/mapper/`**：与持久层 `mapper` 对应的 SQL XML 文件（如 `Address.xml`、`Carousel.xml`、`GoodMapper.xml`、`Order.xml`、`User.xml` 等；使用 MyBatis-Plus 时可省略大部分基础增删改查 SQL）。
- **`resources/application.yml`**：Redis、MySQL 数据库连接、端口等配置文件。

> 注：原示例截图中的 `Advatar.xml` 与 `Mybatsi-Plus` 属于原图笔误，实际项目中请统一拼写为 `Avatar.xml` 与 `MyBatis-Plus`。

## 4. 如果项目不是 Java，Agent 怎么映射？

| 分层职责 | Java (Spring Boot) | Node.js (Express / Nest) | Python (FastAPI) |
| --- | --- | --- | --- |
| 接单员（路由/参数/响应） | `controller/` | `routes/` 或 `controllers/` | `routers/` 或 `api/` |
| 主厨（业务逻辑/事务） | `service/` | `services/` | `services/` |
| 搬运工（数据库操作） | `mapper/` + `resources/mapper/` | `repositories/` / `models/` | `repositories/` / `crud/` |
| 数据库表结构 | `entity/` | `models/` / `entities/` | `models/` + `schemas/` |
| 拦截器/门卫（鉴权） | `interceptor/` | `middlewares/` | `dependencies/` / `middlewares/` |
| 统一异常与响应 | `common/` + `exception/` | `utils/response` + `errors/` | `core/exceptions` + `schemas/` |
| 配置文件 | `config/` + `application.yml` | `config/` + `.env` | `core/config.py` + `.env` |

## 5. 新手最容易让 AI 犯的 4 个错误（Agent 必查）

1. **所有逻辑塞进一个 `Controller` / 路由文件**：改一个规则要通读几百行，容易牵一发动全身。→ 业务移到 `service/`，数据库操作移到 `mapper/`（或 `repositories/`）。
2. **返回格式五花八门**：有的接口直接返字符串，有的返数组，有的返 `{ ok: true }`，前端根本接不住。→ 统一包一层返回对象（如 `common/R`）。
3. **没有全局异常处理**：一出错就给前端吐一堆英文报错堆栈。→ 用 `GlobalExceptionHandler` + 自定义 `BizException` 统一转成人能看懂的提示。
4. **把数据库密码/密钥写死在代码里并传上 GitHub**：极大安全风险。→ 放进 `.env` 或本地私有配置，并确认已被 `.gitignore` 忽略。
