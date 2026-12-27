# 📦 Astr 应用制作指南（`.Astr` App Package Guide）

本目录提供 **Astrbot泡泡版 安卓APP「应用中心」** 的完整应用包开发资料（`astrbot-app-package-v2` 规范）。无论是手动编写还是搭配 AI 编程工具，都可以快速制作、打包并分享你自己的 `.Astr` 社区应用包。

> English? See [`APPLICATION_PACKAGES.md`](./APPLICATION_PACKAGES.md) for the full v2 specification.

---

## 📁 目录内容

| 文件 | 说明 | 适用人群 |
| :--- | :--- | :--- |
| [**`APPLICATION_PACKAGES.zh-CN.md`**](./APPLICATION_PACKAGES.zh-CN.md) | `.Astr` 应用包 v2 **中文协议规范**（归档结构、`manifest.json` 字段、生命周期、宿主 API、校验与回滚机制） | 中文开发者 |
| [**`APPLICATION_PACKAGES.md`**](./APPLICATION_PACKAGES.md) | `.Astr` App Package v2 **English Specification** | English Developers |
| [**`astrbot-app-package-development.zip`**](./astrbot-app-package-development.zip) | **AI 辅助开发 Skill 包**（内含 `SKILL.md`、`manifest.json` / `manage.sh` 模板与宿主 API 调用示例） | 使用 AI Coding 工具的开发者 |
| [**`demo-v2.Astr`**](./demo-v2.Astr) | **v2 规范示例应用包**（可直接导入 App「应用中心」体验，或解压为参考模板） | 所有开发者 |

---

## 🚀 快速开始制作一个应用包

### 方式一：搭配 AI 编程助手（推荐）

1. 下载并解压 [`astrbot-app-package-development.zip`](./astrbot-app-package-development.zip)。
2. 将该 Skill 导入你常用的 AI 编程工具（如 Codex、Claude Code、Cursor、Antigravity 等）。
3. 告诉 AI 你想封装的目标工具、安装命令、启动脚本及期望的管理页功能，AI 会依据 `SKILL.md` 与内置模板为你生成符合 `astrbot-app-package-v2` 规范的 `.Astr` 应用包。

### 方式二：手动构建

1. 仔细阅读 [`APPLICATION_PACKAGES.zh-CN.md`](./APPLICATION_PACKAGES.zh-CN.md)（或 [`APPLICATION_PACKAGES.md`](./APPLICATION_PACKAGES.md)）。
2. 解压 [`demo-v2.Astr`](./demo-v2.Astr)（标准 `tar.gz` 格式）参考目录布局：
   ```text
   package/
   ├── manifest.json       # 应用清单、宿主能力声明、操作钩子与 SHA-256 校验表
   ├── icon.png            # 应用中心展示图标
   ├── ui/index.html       # 自定义图形化管理页
   ├── hooks/              # 可选：安装/启动/停止/卸载等 Shell 钩子脚本
   ├── payload/            # 可选：随包附带的脚本或资源文件
   └── dependencies/       # 可选：内嵌依赖的其他 .Astr 应用包
   ```
3. 打包并在 **Astrbot泡泡版 安卓APP → 主页 → 应用中心（右上角导入图标）** 中导入测试。

---

## ⚠️ 安全与合规提示

- `.Astr` 应用包中的钩子脚本以 `root` 身份运行在共享 Ubuntu 容器环境中，**本格式不是安全沙箱**，SHA-256 仅用于校验文件完整性而非认证发布者。
- 请开发者规范声明依赖与权限，切勿制作或分发违法违规或恶意应用包；用户导入第三方应用包时请确认来源可信。
