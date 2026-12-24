# 前端常见目录结构规范

> 整理自小红书笔记《🌟前端开发必备！超清晰的目录结构，新》（[原始短链](https://xhslink.com/o/A2f2i6M9vFm)）。示例基于典型 Vue 前后端分离项目，不同框架（React / Next.js 等）名称可能略有差异，但职责划分思想通用。

![前端常见目录结构示意图](../assets/frontend-directory.webp)

## 1. 标准目录树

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
├── .env.development      # 开发环境变量
├── .env.production       # 生产环境变量
├── .env.staging          # 预发/测试环境变量
├── .eslintignore         # ESLint 忽略配置
├── .eslintrc.js          # ESLint 代码规范配置
├── .gitignore            # Git 忽略配置
└── babel.config.js       # Babel 转译配置
```

## 2. 核心目录职责对照表

| 目录 / 文件 | 职责说明 |
| --- | --- |
| `node_modules/` | 外部依赖 |
| `public/` | 公有的静态资源 |
| `src/api/` | 接口定义，调用后端 Controller，连接前后端 |
| `src/assets/` | 图片、CSS 等静态资源 |
| `src/components/` | 公共组件，从各页面抽出来的共用模块（注：原笔记文案误拼为 `componets`，规范拼写为 `components`） |
| `src/directive/` | 自定义 `v-` 指令 |
| `src/layout/` | 页面布局组件，存放侧边栏、导航栏等 |
| `src/plugins/` | 插件，如消息弹窗等 |
| `src/router/` | 路由定义，控制页面跳转 |
| `src/store/` | 页面数据持久化储存，防止页面跳转后数据消失 |
| `src/utils/` | 工具类，如字符串、日期处理等通用方法 |
| `src/views/` | 存放具体的业务页面 |
| `src/App.vue` / `src/main.js` | 应用主入口 |
| `src/permission.js` | 路由权限控制 |
| `src/settings.js` | 全局配置项 |

## 3. 工程实践要点

- **命名可读性**：保持目录与文件名自解释，做到“凭文件名就能猜出用途”。
- **环境隔离**：开发、预发、生产环境配置通过 `.env.development` / `.env.staging` / `.env.production` 分离。
- **代码一致性**：通过 `.editorconfig` 与 `.eslintrc.js` 统一团队格式与 lint 规则。
- **忽略无关文件**：`node_modules/` 及本地 IDE 私有配置应加入 `.gitignore`。
