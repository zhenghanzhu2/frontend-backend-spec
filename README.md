# 前后端规范性文档（小白能看懂 · Agent 可直接用）

> **这是什么？**  
> 一份专为**没学过代码的小白**制作的前后端项目规范文档，打包成了标准的 **Agent Skill**。  
> **不用背代码、不用记术语——直接把本仓库扔给 AI Agent（Antigravity、Claude Code、Codex、Cursor 等），它就会自动按规范帮你搭结构、写代码、做检查，并且用大白话给你汇报。**

## 为什么做这个？

用 AI 写项目（Vibe Coding）时，小白最容易遇到的问题不是“写不出来”，而是**写着写着就乱成一锅粥**：
- 改一个按钮，结果把登录页搞崩了；
- 所有代码塞进一个几千行的大文件，AI 自己都看晕；
- 接口地址、密码、数据库操作到处乱写，上线就报错。

这份规范把前后端最经典的“收纳方法”翻译成了两套语言：
1. **给小白看**：咖啡馆 / 奶茶店比喻，一眼看懂每个文件夹负责干什么。
2. **给 Agent 看**：可执行的目录职责表、跨技术栈映射、硬性红线、自检清单和汇报模板。

---

## 3 秒钟上手（不会 Git 也能用）

### 方式一：直接发给 Agent（最简单）
把本仓库地址或压缩包丢给你的 AI 工具，然后复制下面这句话：

```text
请先阅读这个仓库里的 SKILL.md（《前后端规范性文档》），
接下来我新建项目、改功能或检查代码时，都严格按里面的目录职责、分层红线、自检清单和大白话格式执行。
```

### 方式二：安装成 Skill（长期复用）

```bash
# 克隆到你的 Skills 目录（例如 ~/.agents/skills/）
git clone https://github.com/zhenghanzhu2/frontend-backend-spec.git ~/.agents/skills/前后端规范性文档

# 如使用 Antigravity，可顺手软链到全局配置目录
ln -s ~/.agents/skills/前后端规范性文档 ~/.gemini/config/skills/前后端规范性文档
```

> 装好之后，只要提到“按前后端规范来”“帮我整理目录”“检查分层”，Agent 就会自动调用它。

---

## 内容导览

| 文件 | 作用 |
| --- | --- |
| [SKILL.md](SKILL.md) | **核心入口**：给 Agent 直接执行的规则、硬性红线与大白话汇报格式 |
| [references/frontend-structure.md](references/frontend-structure.md) | **前端规范**：咖啡馆收纳比喻 + Vue 标准目录树 + React / Next.js 映射 + 常见踩坑 |
| [references/backend-architecture.md](references/backend-architecture.md) | **后端规范**：奶茶店三层比喻 + Spring Boot 目录树与包明细 + Node / Python 映射 + 常见踩坑 |
| [references/checklists-and-prompts.md](references/checklists-and-prompts.md) | **实战工具包**：交付自检清单 + 5 个直接复制的提问模板 + 小白 FAQ |
| `assets/` | 5 张原始参考图（`.webp`） |

### 效果预览

| 前端常见目录结构 | 后端项目目录总览 |
| :---: | :---: |
| ![前端目录结构](assets/frontend-directory.webp) | ![后端目录总览](assets/backend-tree-overview.webp) |

---

## 原始参考来源与开源协议

- **整理依据**（原图位于 `assets/` 目录，仅供学习参考，版权归原作者所有）：
  - 前端目录结构：[《🌟前端开发必备！超清晰的目录结构，新》](https://xhslink.com/o/A2f2i6M9vFm)
  - 后端三层架构：[《后端项目三层架构🔥小白一眼看懂！带你了解》](https://xhslink.com/o/ThPle85Iz2)（作者：程序员小郑）
- **开源协议**：本项目整理的文档与 Skill 结构采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或 PR 补充更多适合小白和 Agent 的规范与技术栈映射。
