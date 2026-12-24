# 后端项目三层架构与分包规范

> 整理自小红书笔记《后端项目三层架构🔥小白一眼看懂！带你了解》（作者：程序员小郑，[原始短链](https://xhslink.com/o/ThPle85Iz2)）。示例基于 Spring Boot + MyBatis-Plus 标准单体项目 `online-mall-backend`。

## 1. 三层架构核心职责（奶茶店比喻）

标准单体项目遵循三层层层调用、各司其职、互不越界：

1. **`Controller`（前台接单员）**
   - 核心职责：只接请求，不写业务逻辑。
   - 接收前端参数、校验参数合法性。
   - 分发任务给 `Service`、封装统一结果返回前端。
   - 简单说：**只接客、不干活**，保证接口简洁清晰。
2. **`Service`（核心主厨）**
   - 核心职责：业务逻辑大脑，处理全部核心工作。
   - 处理全部业务流程与逻辑判断。
   - 调度数据、衔接接口层与数据库需求（事务边界也推荐放在 `Service` 层）。
   - 简单说：**默默搞定所有复杂业务**，是项目的核心支柱。
3. **`DAO / Mapper`（仓库搬运工）**
   - 核心职责：只操作数据库，不掺杂业务。
   - 专注查库与增删改查数据，纯 SQL 搬运，不思考、不干预业务逻辑。
   - 简单说：**指令干啥就干啥，专注搬数据**。

> 一句话总结：**Controller 接客转发 → Service 处理业务 → DAO(Mapper) 操作数据库**。

## 2. 项目总览目录树

![后端项目目录结构总览](../assets/backend-tree-overview.webp)

```text
online-mall-backend/
├── avatar/                      # 图片/头像保存位置
├── file/                        # 上传文件保存位置
├── src/
│   └── main/
│       ├── java/com/shop/em/
│       │   ├── common/          # 通用类：常量定义、封装统一格式的接口数据
│       │   ├── config/          # 配置类：各种系统配置
│       │   ├── constants/       # 枚举类、系统常量统一管理
│       │   ├── controller/      # 控制层：提供接口给前端调用
│       │   ├── entity/          # 实体类：对应数据库表
│       │   ├── exception/       # 异常处理类：自定义业务异常等
│       │   ├── interceptor/     # 拦截器：请求拦截、权限/Token 验证等
│       │   ├── mapper/          # 持久层：操作数据库接口（与业务模块对应）
│       │   ├── service/         # 服务层：接口及具体业务实现（与控制层对应）
│       │   ├── utils/           # 工具类：封装的通用方法
│       │   └── BackendApplication.java  # 系统启动类（主入口）
│       └── resources/
│           ├── db/              # 数据库脚本（如 DB_OnlineMall.sql）
│           ├── mapper/          # MyBatis 与数据库交互的 XML SQL
│           ├── application.yml  # 配置文件（端口、Redis/MySQL 连接等）
│           └── banner.txt       # 启动 Banner
├── .gitignore                   # Git 忽略配置
├── pom.xml                      # Maven 依赖配置
└── README.md                    # 项目说明文档
```

## 3. 各包与核心类明细

### 3.1 `common` / `config` / `constants` / `controller`

![common、config、constants、controller 明细](../assets/backend-common-config-controller.webp)

- **`common/`**
  - `R`：接口返回对象统一封装
- **`config/`**
  - `CorsConfig`：跨域配置 / Web 配置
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
  - `AddressController`：收货地址控制层
  - `AvatarController`：头像上传相关控制层
  - `CarouselController`：轮播图控制层
  - `CartController`：购物车控制层
  - `CategoryController`：商品分类控制层
  - `FileController`：文件上传控制层
  - `GoodController`：商品管理控制层
  - `IconController`：图标控制层
  - `IncomeController`：营收统计控制层
  - `OrderController`：订单控制层
  - `RoleController`：系统角色控制层
  - `UserController`：用户控制层

### 3.2 `entity` / `exception` / `interceptor` / `mapper` / `service`

![entity、exception、interceptor、mapper、service 明细](../assets/backend-entity-mapper-service.webp)

- **`entity/`**：实体对象，一一对应数据库表。
- **`exception/`**
  - `BizException`：自定义业务异常。
- **`interceptor/`**
  - `JwtInterceptor`：JWT 拦截器，处理 Token 校验等。
- **`mapper/`**（持久层接口，与业务模块及控制层对应）
  - `AddressMapper`、`AvatarMapper`、`CarouselMapper`、`CartMapper`、`CategoryMapper`、`FileMapper`、`GoodMapper`、`IconCategoryMapper`、`IconMapper`、`IncomeMapper`、`OrderGoodsMapper`、`OrderMapper`、`StandardMapper`、`UserMapper`
- **`service/`**（服务层接口及具体业务实现，与控制层对应）
  - `AddressService`、`AvatarService`、`CarouselService`、`CartService`、`CategoryService`、`FileService`、`GoodService`、`IconService`、`IncomeService`、`OrderGoodsService`、`OrderService`、`StandardService`、`UserService`

### 3.3 `utils` / `BackendApplication` / `resources`

![service、utils、resources 明细](../assets/backend-service-utils-resources.webp)

- **`utils/`**
  - `InterfaceWrapper`：接口响应包裹
  - `TokenUtils`：Token 工具（生成、校验等）
  - `UserHolder`：用户信息工具类
- **`BackendApplication`**：项目启动类（主入口）。
- **`resources/db/`**：数据库初始化脚本（示例：`DB_OnlineMall.sql`）。
- **`resources/mapper/`**：与持久层 `mapper` 对应的 SQL XML 文件（如 `Address.xml`、`Carousel.xml`、`GoodMapper.xml`、`Order.xml`、`User.xml` 等；使用 MyBatis-Plus 时可省略大部分基础增删改查 SQL）。
- **`resources/application.yml`**：Redis、MySQL 数据库连接、端口等配置文件。

> 注：原示例截图中的 `Advatar.xml` 与 `Mybatsi-Plus` 属于原图笔误，实际项目中请统一拼写为 `Avatar.xml` 与 `MyBatis-Plus`。
