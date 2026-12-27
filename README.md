<div align="center">

<img src="docs/images/app-icon.jpg" alt="Astrbot泡泡版 安卓APP Logo" width="128" />

<h1>🫧 Astrbot泡泡版 安卓APP</h1>

<p>
  <strong>在安卓手机上零门槛运行 AstrBot，并通过开放的「应用中心」打造你的随身 AI 与 Ubuntu 容器工作台</strong>
</p>

<p>
  <a href="https://github.com/MuFengDR/AstrBot-Bubble-Android-App/releases">
    <img src="https://img.shields.io/github/v/release/MuFengDR/AstrBot-Bubble-Android-App?include_prereleases&style=for-the-badge&logo=github&color=4f8cff" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android" />
  <img src="https://img.shields.io/badge/%E6%B0%B8%E4%B9%85%E5%85%8D%E8%B4%B9-Freeware-ff6b81?style=for-the-badge" alt="Freeware" />
  <a href="docs/app-package-guide/README.md">
    <img src="https://img.shields.io/badge/App_Package-.Astr_v2-7c5cff?style=for-the-badge" alt="Astr App Package v2" />
  </a>
</p>

<p>
  <strong>简体中文</strong> · <a href="README_EN.md">English</a>
</p>

<p>
  <a href="#-界面预览">界面预览</a> ·
  <a href="#-核心特性">核心特性</a> ·
  <a href="#-应用中心与社区生态">应用中心</a> ·
  <a href="#-快速上手">快速上手</a> ·
  <a href="#-常见问题">常见问题</a> ·
  <a href="#-下载与安装">下载安装</a> ·
  <a href="#-交流与反馈">交流反馈</a>
</p>

</div>

> [!IMPORTANT]
> **免费声明 & 防倒卖提醒**：**Astrbot泡泡版 安卓APP** 承诺**永久免费提供**。本项目仅公开安装包发布（Releases）、文档与《应用制作指南》，不以任何形式收费。**请勿向任何个人或商家付费购买，谨防倒卖受骗！**

---

## 📸 界面预览

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-home.jpg" alt="主页" width="210" /><br />
      <sub><b>🏠 主页</b><br />一键启停 AstrBot 与应用中心</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-web.jpg" alt="内置 Web" width="210" /><br />
      <sub><b>🌐 Web</b><br />内置多标签 WebUI 控制台</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-terminal.jpg" alt="终端" width="210" /><br />
      <sub><b>💻 终端</b><br />多会话 Ubuntu 终端与快捷栏</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-settings.jpg" alt="设置" width="210" /><br />
      <sub><b>⚙️ 设置</b><br />自诊断、备份恢复与高级定制</sub>
    </td>
  </tr>
</table>

> [!NOTE]
> 主页截图中的「应用中心」图标为导入社区应用包后的示例效果。**App 本体不内置任何第三方应用**，首次安装后应用中心默认为空，所有社区应用均由用户按需自行导入。

---

## ✨ 核心特性

**Astrbot泡泡版 安卓APP** 围绕 **「AstrBot 核心」+「开放应用中心」** 两大支柱构建，既让纯小白用户点几下即可跑起自己的 AI 机器人，也为折腾党和开发者留足了自由定制的空间。

### 🤖 一站式 AstrBot 移动端运行环境
- **零门槛部署**：无需电脑、无需云服务器、无需敲命令行，在手机上直接运行完整的 [AstrBot](https://docs.astrbot.app/) 框架。
- **双模式安装**：支持「**在线安装**」与「**导入离线包**」，网络环境不佳也能顺畅完成部署。
- **即点即用**：主页一键启停服务并直达图形化 WebUI，轻松接入主流大语言模型与多消息平台。

### 📦 开放的「应用中心」（`.Astr` 生态）
- **标准化的 `.Astr` 应用包架构**：基于 `astrbot-app-package-v2` 规范，支持本地导入 `.Astr` 应用包，App 自动完成文件完整性校验、依赖安装、版本更新、回滚以及中断恢复。
- **完全去内置化**：App 本体仅提供运行环境与包管理能力，**不内置任何第三方应用**，由社区开发者自由创作、用户按需导入。
- **专属《应用制作指南》**：提供完整的中英文协议规范、**AI 辅助开发 Skill** 与 **Demo 示例包**，轻松将喜欢的工具打包进手机里的应用中心。

### 🌐 内置多标签 Web & 💻 全功能 Ubuntu 终端
- **多标签 Web 视图**：在 App 内直接打开并自由切换 AstrBot 及各社区应用的本地 WebUI，告别外部浏览器反复跳转。
- **多会话交互式终端**：随时查看实时运行日志或直接进入底层 Ubuntu 环境操作，底部配备 `ESC`、`TAB`、`CTRL` 及方向键等移动端快捷按键栏。

### 🛠️ 面向小白与进阶用户的实用能力

| 维度 | 能力说明 |
| :--- | :--- |
| **小白排障与维护** | 一键**自诊断**、AstrBot **数据备份与恢复**、**环境重置**、**离线包缓存清理**、应用内检查更新 |
| **稳定后台保活** | 一键引导开启**电池优化豁免**，支持常驻后台稳定运行 |
| **进阶环境定制** | 支持自动/自定义 **Python PyPI 与 Ubuntu ports 依赖源**、**自定义 Git Clone 命令** |
| **系统级文件互通** | 可将 **Ubuntu 文件系统直接挂载至安卓系统「文件」管理器**，像管理本地目录一样编辑配置与插件 |
| **高颜值个性化 UI** | 支持自定义背景图片、背景遮罩调节与**液态玻璃（Liquid Glass）**视觉效果，支持主页字体与卡片显示定制 |

---

## 🧩 应用中心与社区生态

应用中心支持运行由社区开发者制作的各类 `.Astr` 应用包，覆盖聊天协议适配器、AI 角色扮演、AI 编程工具、桌面环境与浏览器等丰富方向，例如社区常见的探索案例包括：

> **NapCat** · **SillyTavern** · **OpenCode** · **TRSS-Yunzai** · **SnowLuma** · **Chromium** · **Ubuntu 虚拟桌面** 等（*均为社区独立制作，非本 App 内置*）

### 📘 想自己制作应用包？看这里：《应用制作指南》

我们为开发者与折腾党准备了开箱即用的应用包开发套件，全部存放在 👉 [**`docs/app-package-guide/`**](docs/app-package-guide/README.md)：

| 资源文件 | 内容介绍 |
| :--- | :--- |
| 📄 [**`APPLICATION_PACKAGES.zh-CN.md`**](docs/app-package-guide/APPLICATION_PACKAGES.zh-CN.md) | `.Astr` 应用包 v2 完整中文协议文档（含目录结构、`manifest.json`、宿主 API、依赖与回滚规范） |
| 📄 [**`APPLICATION_PACKAGES.md`**](docs/app-package-guide/APPLICATION_PACKAGES.md) | `.Astr` App Package v2 English Specification |
| 🤖 [**`astrbot-app-package-development.zip`**](docs/app-package-guide/astrbot-app-package-development.zip) | **AI 开发 Skill 包**（含 `SKILL.md`、模板与 API 示例，导入支持 Skill 的 AI 编程工具即可让 AI 帮你制作应用包） |
| 📦 [**`demo-v2.Astr`**](docs/app-package-guide/demo-v2.Astr) | 官方 v2 **Demo 示例包**，可直接导入应用中心测试或解压学习 |

---

## 🚀 快速上手

<table>
  <tr>
    <td valign="middle" width="58%">
      <h3>1. 初次启动准备环境</h3>
      <p>安装并打开 App，等待初次运行自动准备底层运行环境，准备完成后会自动进入主页。</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step1-init.jpg" alt="初次启动准备环境" width="240" />
    </td>
  </tr>
  <tr>
    <td valign="middle" width="58%">
      <h3>2. 安装并运行 AstrBot</h3>
      <p>进入主页后，在 AstrBot 卡片中根据网络情况选择「<strong>在线安装</strong>」或「<strong>导入离线包</strong>」，安装完成后点击启动即可运行 AstrBot。</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step2-install.jpg" alt="选择在线安装或导入离线包" width="240" />
    </td>
  </tr>
  <tr>
    <td valign="middle" width="58%">
      <h3>3. 登录 WebUI 控制台</h3>
      <p>AstrBot 启动后会自动跳转至内置 WebUI；若未自动跳转，回到主页点击「<strong>打开 WebUI</strong>」即可进入。</p>
      <p>🔑 <strong>初始登录凭据</strong>：默认用户名与密码均为 <code>astrbot</code>，首次登录后建议及时修改密码。</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step3-webui.jpg" alt="AstrBot WebUI 登录页面" width="240" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>4. 配置大模型与消息平台</h3>
      <p>进入 AstrBot 配置页面后，接入大模型与各消息平台的详细步骤请参阅官方说明书：👉 <a href="https://docs.astrbot.app/platform/start.html"><strong>接入消息平台 | AstrBot 官方文档</strong></a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>5. 按需获取并导入社区应用包</h3>
      <p>如需使用社区扩展应用，可前往下方官方交流群获取社区作者分享的 <code>.Astr</code> 应用包，点击主页「应用中心」右上角按钮导入即可。</p>
    </td>
  </tr>
</table>

---

## ❓ 常见问题

<details>
<summary><b>📱 App 使用、后台保活与排障（点击展开）</b></summary>

#### 1. 如何让机器人在后台更稳定运行？
除了授予通知权限（运行期间切勿手动划掉常驻通知）并在 App「设置 → 电池优化豁免」中完成授权外，建议在手机系统中完成以下优化：
1. **应用自启动与通知**：在手机系统「应用信息」中开启**自启动**，并确认已允许**通知权限**。
2. **后台任务加锁**：在手机**最近任务（多任务切换）界面**将本应用**锁定**，防止被系统一键清理。
3. **关闭省电模式**：关闭手机系统的省电 / 超级省电模式，避免限制后台网络与 CPU。
4. **开发者选项 → 后台进程限制**：设置为**标准限制**，或**最多 4 个进程及以上**。
5. **开发者选项 → 停用子进程限制**：开启该开关（部分机型显示为「停止限制子进程」），可有效避免 Android 12+ 系统误杀容器内的子进程。

#### 2. 忘记 WebUI 用户名或密码怎么办？
点击主页 **AstrBot** 卡片右上角的 `...` 菜单，即可直接「**查看用户名**」或「**重置面板密码**」（同一菜单还支持更换版本、修改监听端口和卸载）。

<p>
  <img src="docs/images/faq-astrbot-menu.jpg" alt="AstrBot 卡片菜单" width="260" />
</p>

#### 3. 内置 WebUI 界面划不动、显示不全或卡顿怎么办？
点击顶部「**Web**」页右上角的 `...` 菜单，选择「**在浏览器中打开**」，即可跳转到手机系统外部浏览器中流畅操作。

#### 4. 在线安装下载较慢怎么办？
前往「**设置 → 依赖下载源**」切换适合当前网络的 Python PyPI 与 Ubuntu ports 镜像源，或先下载离线包后在主页选择「**导入离线包**」。

#### 5. 如何备份数据或直接访问容器里的文件？
- **数据备份与恢复**：前往「**设置 → AstrBot 管理**」，支持一键备份、恢复数据与环境重置。
- **访问容器文件**：前往「**设置 → 文件系统**」，可将 Ubuntu 文件系统挂载至手机系统「文件」管理器侧栏，直接查看或编辑文件。

#### 6. 运行异常或机器人不回复怎么排查？
先前往「**设置 → 自诊断**」一键检查环境、AstrBot 状态、适配器客户端接入与默认模型配置；也可以切到底部「**终端**」页查看实时日志，复制诊断报告或截图后前往交流群求助。

</details>

<details>
<summary><b>🤖 AstrBot 常用功能与配置指引（点击展开）</b></summary>

#### 1. 如何下载和安装插件？
打开 AstrBot WebUI，点击左上角导航栏，进入「**插件 → 插件市场**」即可浏览和安装所需插件。若插件市场无法加载，可能需要配置网络代理环境。

#### 2. 如何重置对话 / 清空记忆？
直接向机器人发送 `/reset` 即可清空当前会话记忆。
> 注：如果你在配置中修改了唤醒词前缀，请将 `/` 替换为你设置的对应唤醒词。

#### 3. 如何修改或更换人设（人格）？
在 WebUI 中前往「**配置文件 → AI → 人格 → 选择人格**」进行编辑或切换，修改完成后务必点击**保存**才会生效。
> 💡 **防串味提醒**：修改或切换人格**不会自动删除历史记忆**。即使彻底更换了新的人格设定，旧对话留下的记忆仍可能导致新旧人设“串味”，建议切换后按需发送 `/reset` 清空记忆。

#### 4. 如何设置白名单（控制谁能触发机器人）？
在 WebUI 中前往「**配置文件 → 访问控制 → 白名单**」进行添加：
- **QQ 群聊**：直接填写对应的 **QQ 群号**，即对整个群生效；
- **个人私聊**：不可直接填写 QQ 号，需要填写对应的 **UMO 编号**——向机器人发送 `/sid` 即可查询当前会话的 UMO。

#### 5. 还能实现哪些有趣玩法？
AstrBot 的扩展能力非常强大，社区生态也极其丰富：借助各类插件可以实现让机器人**唱歌、发语音、发表情包、主动发动态、逛社区**等各种创意玩法！欢迎在插件市场中自由探索，也欢迎加入官方交流群和大家一起分享折腾心得。

</details>

---

## 📥 下载与安装

请通过以下官方渠道获取最新 `.apk` 安装包（永久免费）：

| 下载渠道 | 入口链接 | 说明 |
| :--- | :--- | :--- |
| **GitHub Releases** | [**前往 Releases 下载**](https://github.com/MuFengDR/AstrBot-Bubble-Android-App/releases) | 推荐，第一时间同步最新版本 |
| **百度网盘** | [**点击打开链接**](https://pan.baidu.com/s/1s7bR2WeRmOKZmHHAGgcsQQ?pwd=POPO) | 提取码：`POPO` |
| **夸克网盘** | [**点击打开链接**](https://pan.quark.cn/s/af1ee9aaffb8?pwd=PjbJ) | 提取码：`PjbJ` |

---

## 💬 交流与反馈

欢迎加入官方 QQ 群交流使用心得、反馈建议或获取社区作者分享的 `.Astr` 应用包：

> [!CAUTION]
> **群规提示：所有交流群严禁接入 Bot！** 如需测试机器人功能，请务必前往专用的 **BOT 测试群**。

| 群名称 | QQ 群号 | 用途说明 |
| :--- | :--- | :--- |
| **交流 1 群** | `777156380` | 日常交流、问题反馈、社区应用包分享（禁 Bot） |
| **交流 2 群** | `952573476` | 日常交流、问题反馈、社区应用包分享（禁 Bot） |
| **交流 4 群** | `1011089277` | 日常交流、问题反馈、社区应用包分享（禁 Bot） |
| **BOT 测试群** | `567403704` | 机器人联调与效果测试专用群 |

遇到 Bug 或有功能建议，也欢迎直接在本仓库提交 [**GitHub Issues**](https://github.com/MuFengDR/AstrBot-Bubble-Android-App/issues)。

---

## 🙏 致谢与许可说明

感谢以下优秀的开源项目与社区贡献者：

- [**AstrBot**](https://docs.astrbot.app/)：强大而活跃的多平台 AI 聊天机器人与 Agent 框架
- [**Code LFA**](https://github.com/nightmare-space/code_lfa)：提供安卓端 Ubuntu 容器运行环境基础（BSD-3-Clause）
- [**AstrBot-Android-App**](https://github.com/zz6zz666/AstrBot-Android-App)：早期移动端部署探索项目
- **所有社区应用包开发者**：感谢你们为 `.Astr` 生态带来的无限可能！

> 本软件目前以**免费闭源（Freeware）**形式分发，不公开应用本体源代码；我们严格遵守所有上游开源组件的使用协议，完整的第三方开源许可与版权声明请参阅 [**`THIRD_PARTY_LICENSES.md`**](THIRD_PARTY_LICENSES.md)。

---

## ⚠️ 免责声明

1. **软件性质**：本应用仅提供安卓端本地运行环境、AstrBot 运行管理工具及 `.Astr` 应用包管理框架，**不内置、不预装、不直接分发任何第三方协议端或社区应用**。
2. **第三方应用包责任**：用户通过「应用中心」自行导入的所有 `.Astr` 应用包均由社区独立制作与维护，其内容合法性、代码安全性与使用风险均由应用包制作者及使用者自行承担。
3. **合规使用**：请严格遵守所在国家或地区的法律法规，以及所接入各消息平台、大模型服务商的用户协议。因违规使用本应用或第三方组件所导致的账号封禁、数据损失或任何法律纠纷，均与本应用作者无关。
4. **免费声明**：本应用始终免费提供。任何第三方进行的倒卖、收费代装或商业捆绑行为均未获作者授权，请提高警惕。
