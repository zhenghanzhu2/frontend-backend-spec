# 前端常见目录结构规范（小白能看懂 + Agent 能直接用）

> 整理自小红书笔记《🌟前端开发必备！超清晰的目录结构，新》（[原始短链](https://xhslink.com/o/A2f2i6M9vFm)）。
> 下图以 Vue 项目为例，但**按职责分文件夹**的思路适用于 React、Next.js 等几乎所有前端项目。

![前端常见目录结构示意图](../assets/frontend-directory.webp)

## 1. 一句话看懂前端每个文件夹（搬家收纳比喻）

把你的前端项目想象成一间**咖啡馆的前厅**，每个抽屉只放一类东西，下次找东西不会抓狂：

| 目录 / 文件 | 咖啡馆比喻 | 到底放什么 |
| --- | --- | --- |
| `node_modules/` | 买来的原材料仓库 | 第三方依赖包（自动生成，**绝对不要手动改、不要上传 Git**） |
| `public/` | 门口的招牌和宣传单 | 不需要加工、直接原样对外展示的公共静态资源（如 `favicon.ico`） |
| `src/api/` | **对讲机（联系后厨）** | 和后端通信的所有接口定义（登录、下单、拉列表等全放这里） |
| `src/assets/` | 装饰画和墙纸 | 图片、图标、CSS 样式等静态资源 |
| `src/components/` | 通用餐具 | 多个页面都会复用的小积木（按钮、弹窗、卡片、搜索框） |
| `src/directive/` | 快捷操作贴纸 | 自定义指令（如 Vue 的 `v-` 指令，例如一键防重复点击） |
| `src/layout/` | 门店大框架 | 几乎每个页面都一样的骨架（顶部导航栏、左侧菜单栏、页脚） |
| `src/plugins/` | 外接小家电 | 全局插件封装（消息提示弹窗、图表库初始化等） |
| `src/router/` | **指路牌** | 页面跳转规则（点哪个按钮去哪个页面） |
| `src/store/` | **点单小本本（记性）** | 全局共享与需要保留的数据，防止切换页面后信息丢失（如当前登录用户、购物车） |
| `src/utils/` | 万能工具箱 | 和具体页面无关的小工具（日期格式化、手机号校验、字符串处理） |
| `src/views/` | 各个功能房间 | 真正的业务页面（首页、登录页、个人中心、订单页） |
| `src/App.vue` / `src/main.js` | 大门总开关 | 整个前端应用的启动入口 |
| `src/permission.js` | 门禁保安 | 控制“没登录不能进会员页”“普通用户不能进管理后台” |
| `src/settings.js` | 门店设置牌 | 应用标题、主题等全局配置项 |

> 注：原小红书正文里把 `components` 误拼成了 `componets`，实际写项目请一律使用正确拼写 `components`。

## 2. 标准目录树（Vue 示例）

```text
project-root/
├── .idea/                # JetBrains IDE 配置（通常加入 .gitignore）
├── .vscode/              # VS Code 编辑器配置
├── bin/                  # 脚本文件目录
├── node_modules/         # 外部依赖包（禁止提交到 Git）
├── public/               # 公有的静态资源（不经打包直接拷贝）
├── src/                  # 源码主目录
│   ├── api/              # 接口定义，与后端 Controller 对接
│   ├── assets/           # 图片、CSS 等静态资源（经构建工具处理）
│   ├── components/       # 公共组件（从业务页面抽出的共用模块）
│   ├── directive/        # 自定义指令（如 Vue 自定义 v-指令）
│   ├── layout/           # 页面布局框架（侧边栏、导航栏等）
│   ├── plugins/          # 插件封装（消息弹窗、全局组件注册等）
│   ├── router/           # 路由定义（页面跳转与路由表）
│   ├── store/            # 状态管理与持久化储存（防止页面跳转后数据丢失）
│   ├── utils/            # 工具类（字符串、日期处理等通用函数）
│   ├── views/            # 业务页面组件
│   ├── App.vue           # 根组件（主入口）
│   ├── main.js           # 应用主入口（挂载根实例、注册插件）
│   ├── permission.js     # 权限控制与路由守卫
│   └── settings.js       # 全局配置项
├── .editorconfig         # 编辑器编码与缩进规范
├── .env.development      # 开发环境变量（本地调试用）
├── .env.production       # 生产环境变量（正式上线用）
├── .env.staging          # 预发/测试环境变量
├── .eslintignore         # ESLint 忽略配置
├── .eslintrc.js          # ESLint 代码规范配置
├── .gitignore            # Git 忽略配置（别把密钥和 node_modules 传上去）
└── babel.config.js       # Babel 转译配置
```

## 3. 如果项目不是 Vue，Agent 怎么映射？

不同框架名字略不同，但**按职责分家**的原则完全不变：

| 职责 | Vue (标准示例) | React / Vite | Next.js (App Router) |
| --- | --- | --- | --- |
| 业务页面 | `src/views/` | `src/pages/` | `src/app/` |
| 公共组件 | `src/components/` | `src/components/` | `src/components/` |
| 后端接口封装 | `src/api/` | `src/api/` 或 `src/services/` | `src/lib/api/` |
| 全局状态 | `src/store/` | `src/store/` 或 `src/stores/` | `src/stores/` |
| 布局框架 | `src/layout/` | `src/layouts/` | `src/app/**/layout.tsx` |
| 路由与权限 | `src/router/` + `permission.js` | `src/router/` | `src/middleware.ts` + 路由目录 |
| 静态资源 | `public/` + `src/assets/` | `public/` + `src/assets/` | `public/` + `src/assets/` |
| 工具函数 | `src/utils/` | `src/utils/` 或 `src/lib/` | `src/lib/` |

## 4. 新手最容易让 AI 犯的 4 个错误（Agent 必查）

1. **所有代码都塞进 `App.vue` / `App.jsx`**：几百上千行全挤在一起，改一个按钮怕把整个页面搞崩。→ 按 `views/`、`components/`、`utils/` 拆开。
2. **每个页面里都直接写 `fetch("http://127.0.0.1:8080/...")`**：以后上线换域名要改 20 个文件。→ 统一收口到 `api/`，域名放 `.env.*`。
3. **重复复制粘贴同一段弹窗/卡片代码**：改样式要改好几处。→ 超过 2 个页面用到的模块抽到 `components/`。
4. **把 API Key 或测试密码写死在前端代码里**：前端代码任何人都能看到。→ 敏感密钥必须放后端，前端 `.env` 里只放公开配置。
