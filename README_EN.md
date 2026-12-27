<div align="center">

<img src="docs/images/app-icon.jpg" alt="AstrBot Bubble Android App Logo" width="128" />

<h1>🫧 Astrbot泡泡版 安卓APP (AstrBot Bubble for Android)</h1>

<p>
  <strong>Run AstrBot effortlessly on Android — and expand your mobile AI &amp; Ubuntu container workbench with an open App Center</strong>
</p>

<p>
  <a href="https://github.com/MuFengDR/AstrBot-Bubble-Android-App/releases">
    <img src="https://img.shields.io/github/v/release/MuFengDR/AstrBot-Bubble-Android-App?include_prereleases&style=for-the-badge&logo=github&color=4f8cff" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android" />
  <img src="https://img.shields.io/badge/Price-Freeware-ff6b81?style=for-the-badge" alt="Freeware" />
  <a href="docs/app-package-guide/APPLICATION_PACKAGES.md">
    <img src="https://img.shields.io/badge/App_Package-.Astr_v2-7c5cff?style=for-the-badge" alt="Astr App Package v2" />
  </a>
</p>

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p>
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-key-features">Features</a> ·
  <a href="#-app-center--developer-ecosystem">App Center</a> ·
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="#-download">Download</a> ·
  <a href="#-community--feedback">Community</a>
</p>

</div>

> [!IMPORTANT]
> **Freeware Notice & Anti-Resale Warning**: **AstrBot Bubble for Android** is **100% free to use**. This repository publishes official releases, documentation, and the App Package Guide (application source code is currently closed-source to prevent unauthorized reselling). **Never pay any third party for this app!**

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-home.jpg" alt="Home" width="210" /><br />
      <sub><b>🏠 Home</b><br />One-tap AstrBot &amp; App Center</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-web.jpg" alt="Built-in Web" width="210" /><br />
      <sub><b>🌐 Web</b><br />Multi-tab built-in WebUI</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-terminal.jpg" alt="Terminal" width="210" /><br />
      <sub><b>💻 Terminal</b><br />Multi-session Ubuntu shell</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/screenshot-settings.jpg" alt="Settings" width="210" /><br />
      <sub><b>⚙️ Settings</b><br />Diagnostics, backup &amp; tweaks</sub>
    </td>
  </tr>
</table>

> [!NOTE]
> The items displayed under the **App Center** in the Home screenshot are examples after importing community-made `.Astr` packages. **No third-party applications are bundled with the app itself** — the App Center starts empty until you import packages of your own choice.

---

## ✨ Key Features

Built around two core pillars — **AstrBot** and an **open App Center** — AstrBot Bubble bridges zero-config simplicity for everyday users with deep customizability for power users and developers.

### 🤖 Turnkey Mobile Runtime for AstrBot
- **Zero Server, Zero PC**: Run the full [AstrBot](https://docs.astrbot.app/) framework directly on your Android phone with no command-line expertise required.
- **Flexible Installation**: Supports both **Online Install** and **Offline Package Import** for reliable setup under any network condition.
- **One-Tap Control**: Start/stop AstrBot and jump straight into the graphical WebUI to configure LLMs, plugins, and messaging platforms.

### 📦 Open App Center (`.Astr` Package Ecosystem)
- **Standardized `.Astr` Format (`astrbot-app-package-v2`)**: Import local `.Astr` packages with automatic SHA-256 integrity checks, dependency resolution, upgrades, rollbacks, and interrupted-install recovery.
- **Zero Bundled Third-Party Apps**: The app provides only the runtime host and package manager. All community apps are independently created by community authors and imported on demand by users.
- **Complete App Package Guide**: Includes full bilingual protocol specs, an **AI coding Skill**, and a **v2 Demo Package** so anyone can build custom `.Astr` apps with HTML management UIs and shell hooks.

### 🌐 Multi-Tab Built-in Web & 💻 Full Ubuntu Terminal
- **Built-in Web Tabs**: Access and switch between AstrBot and community app WebUIs right inside the app without juggling external browser tabs.
- **Multi-Session Interactive Terminal**: Inspect live logs or run any command directly in the underlying Ubuntu environment, complete with a mobile shortcut key bar (`ESC`, `TAB`, `CTRL`, arrows, and more).

### 🛠️ Tools for Beginners & Power Users Alike

| Area | Highlights |
| :--- | :--- |
| **Diagnostics & Maintenance** | Built-in **Self-Diagnostics**, AstrBot **Data Backup & Restore**, **Environment Reset**, offline package cache cleanup, and in-app update checks |
| **Background Reliability** | One-tap **Battery Optimization Exemption** guide and persistent foreground service support |
| **Advanced Customization** | Auto/custom **Python PyPI & Ubuntu ports mirrors** and **Custom Git Clone command** |
| **System File Integration** | Mount the **Ubuntu filesystem directly into Android's system Files app** for effortless config & plugin editing |
| **Refined Personalization** | Custom wallpaper, overlay dimming, **Liquid Glass** UI effects, and customizable home font size & cards |

---

## 🧩 App Center & Developer Ecosystem

Community developers have created `.Astr` packages spanning chat protocol adapters, AI roleplay frontends, AI coding agents, desktop environments, and more — including examples such as:

> **NapCat** · **SillyTavern** · **OpenCode** · **TRSS-Yunzai** · **SnowLuma** · **Chromium** · **Ubuntu Virtual Desktop** (*all independently authored by the community; none are bundled with this app*)

### 📘 Build Your Own `.Astr` Package

Everything you need to develop and package custom apps lives in 👉 [**`docs/app-package-guide/`**](docs/app-package-guide/README.md):

| File | Description |
| :--- | :--- |
| 📄 [**`APPLICATION_PACKAGES.md`**](docs/app-package-guide/APPLICATION_PACKAGES.md) | Complete `.Astr` App Package v2 Specification (English) |
| 📄 [**`APPLICATION_PACKAGES.zh-CN.md`**](docs/app-package-guide/APPLICATION_PACKAGES.zh-CN.md) | `.Astr` 应用包 v2 完整中文协议规范 |
| 🤖 [**`astrbot-app-package-development.zip`**](docs/app-package-guide/astrbot-app-package-development.zip) | **AI Agent Skill** (`SKILL.md`, templates & host API examples) — load into your AI coding assistant to generate `.Astr` packages rapidly |
| 📦 [**`demo-v2.Astr`**](docs/app-package-guide/demo-v2.Astr) | Official v2 **Demo Package** ready to import or unpack as a reference |

---

## 🚀 Quick Start

<table>
  <tr>
    <td valign="middle" width="58%">
      <h3>1. First-Time Initialization</h3>
      <p>Install and launch the app, then wait for the initial runtime environment setup to finish. You will be taken to the Home screen automatically.</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step1-init.jpg" alt="Initial Environment Preparation" width="240" />
    </td>
  </tr>
  <tr>
    <td valign="middle" width="58%">
      <h3>2. Install &amp; Launch AstrBot</h3>
      <p>On the Home screen's AstrBot card, choose either <strong>Online Install</strong> (<code>在线安装</code>) or <strong>Import Offline Package</strong> (<code>导入离线包</code>). Once installed, tap to start AstrBot.</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step2-install.jpg" alt="Online Install or Import Offline Package" width="240" />
    </td>
  </tr>
  <tr>
    <td valign="middle" width="58%">
      <h3>3. Sign In to the WebUI</h3>
      <p>The app jumps to the built-in WebUI automatically after AstrBot starts. If it doesn't, tap <strong>Open WebUI</strong> (<code>打开 WebUI</code>) on the Home screen.</p>
      <p>🔑 <strong>Default Credentials</strong>: Both the initial username and password are <code>astrbot</code>. Please change your password after the first login.</p>
    </td>
    <td align="center" valign="middle" width="42%">
      <img src="docs/images/quickstart-step3-webui.jpg" alt="AstrBot WebUI Login Screen" width="240" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>4. Configure LLMs &amp; Messaging Platforms</h3>
      <p>Once signed in, follow the official AstrBot guide to configure your models and messaging platforms: 👉 <a href="https://docs.astrbot.app/platform/start.html"><strong>Connect Messaging Platforms | AstrBot Docs</strong></a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>5. Import Community Packages (Optional)</h3>
      <p>Obtain community-shared <code>.Astr</code> packages from the official community groups below and import them via the top-right button on the <strong>App Center</strong> card.</p>
    </td>
  </tr>
</table>

---

## ❓ FAQ

<details>
<summary><b>📱 App Usage, Background Persistence &amp; Troubleshooting (Click to expand)</b></summary>

#### 1. How do I keep the bot running reliably in the background?
In addition to granting Notification permission (do not dismiss the persistent foreground notification) and enabling `Settings → Battery Optimization Exemption`, we strongly recommend these Android system tweaks:
1. **Auto-Start & Notifications**: Enable **Auto-Start** and confirm **Notifications** are allowed in Android's App Info page.
2. **Lock in Recent Tasks**: Open Android's **Recent Apps / Task Switcher** screen and **lock** the app so it won't be cleared by one-tap cleanup.
3. **Disable Battery Saver**: Turn off system Power Saving / Battery Saver mode.
4. **Developer Options → Background Process Limit**: Set to **Standard limit** or **At most 4 processes** (or higher).
5. **Developer Options → Disable Child Process Restrictions**: Enable this toggle to prevent Android 12+ from killing container child processes.

#### 2. Forgot WebUI username or password?
Tap the `...` menu in the top-right corner of the **AstrBot** card on the Home screen to **View Username** (`查看用户名`) or **Reset Dashboard Password** (`重置面板密码`). The same menu also lets you switch versions, change the listening port, or uninstall AstrBot.

<p>
  <img src="docs/images/faq-astrbot-menu.jpg" alt="AstrBot Card Menu" width="260" />
</p>

#### 3. Built-in WebUI won't scroll, looks clipped, or feels laggy?
Tap the `...` menu in the top-right corner of the **Web** tab and select **Open in Browser** (`在浏览器中打开`) to use your phone's external browser instead.

#### 4. Slow downloads during Online Install?
Switch PyPI and Ubuntu ports mirrors under `Settings → Dependency Sources`, or download an offline package and choose **Import Offline Package** on the Home screen.

#### 5. How do I back up data or edit container files?
- **Backup & Restore**: Go to `Settings → AstrBot Management` to back up, restore data, or reset the environment.
- **Container Files**: Open `Settings → File System` to mount the Ubuntu filesystem into Android's system Files app sidebar.

#### 6. Something went wrong or the bot isn't replying?
Run `Settings → Self-Diagnostics` first to inspect the environment, AstrBot status, adapter client connections, and default model configuration, or check live logs in the **Terminal** tab before asking for help in our community groups or GitHub Issues.

</details>

<details>
<summary><b>🤖 AstrBot Usage &amp; Configuration Tips (Click to expand)</b></summary>

#### 1. How do I install AstrBot plugins?
Open the AstrBot WebUI, tap the top-left navigation menu, and go to **Plugins → Plugin Marketplace** (`插件 → 插件市场`) to browse and install plugins. If the marketplace fails to load, a network proxy may be required.

#### 2. How do I reset a conversation / clear memory?
Send `/reset` directly to your bot to clear the current conversation memory.
> Note: If you customized the wake prefix in settings, replace `/` with your configured wake prefix.

#### 3. How do I edit or switch personas (characters)?
In the WebUI, go to **Configuration → AI → Persona → Select Persona** (`配置文件 → AI → 人格 → 选择人格`), make your changes, and click **Save** to apply.
> 💡 **Avoid Persona Mixing**: Editing or switching a persona **does not clear existing conversation memory**. Leftover memory from the previous persona may cause the bot to mix personalities — send `/reset` after switching if you want a clean slate.

#### 4. How do I configure the whitelist (access control)?
In the WebUI, go to **Configuration → Access Control → Whitelist** (`配置文件 → 访问控制 → 白名单`):
- **Group chats**: Enter the **QQ Group ID** directly to allow the entire group.
- **Private chats**: Do **not** enter a raw QQ number — enter the session's **UMO ID** instead. Send `/sid` to the bot to query the current session's UMO.

#### 5. What else can AstrBot do?
AstrBot has a rich plugin ecosystem supporting creative capabilities such as singing, voice messages, sticker replies, proactive posts, browsing communities, and much more. Explore the Plugin Marketplace or join our official groups to discover and share setups!

</details>

---

## 📥 Download

Get the latest `.apk` from our official channels (always free):

| Mirror | Link | Notes |
| :--- | :--- | :--- |
| **GitHub Releases** | [**Download from Releases**](https://github.com/MuFengDR/AstrBot-Bubble-Android-App/releases) | Recommended — always up to date |
| **Baidu Netdisk** | [**Open Link**](https://pan.baidu.com/s/1s7bR2WeRmOKZmHHAGgcsQQ?pwd=POPO) | Passcode: `POPO` |
| **Quark Cloud** | [**Open Link**](https://pan.quark.cn/s/af1ee9aaffb8?pwd=PjbJ) | Passcode: `PjbJ` |

---

## 💬 Community & Feedback

Join our official QQ groups for discussion, troubleshooting, and community-shared `.Astr` packages:

> [!CAUTION]
> **Group Rule: NO Bots allowed in general chat groups!** Please use the dedicated **BOT Testing Group** for bot testing.

| Group | QQ Group ID | Purpose |
| :--- | :--- | :--- |
| **Community Group 1** | `777156380` | Discussion, support & community packages (No Bots) |
| **Community Group 2** | `952573476` | Discussion, support & community packages (No Bots) |
| **Community Group 4** | `1011089277` | Discussion, support & community packages (No Bots) |
| **BOT Testing Group** | `567403704` | Dedicated group for testing bots |

For bug reports and feature requests, please open an issue on [**GitHub Issues**](https://github.com/MuFengDR/AstrBot-Bubble-Android-App/issues).

---

## 🙏 Acknowledgements & Licenses

Our sincere thanks to the open-source projects and community contributors who make this possible:

- [**AstrBot**](https://docs.astrbot.app/) — Powerful open-source multi-platform LLM chatbot & Agent framework
- [**Code LFA**](https://github.com/nightmare-space/code_lfa) — Foundation for the Android Ubuntu container runtime (BSD-3-Clause)
- [**AstrBot-Android-App**](https://github.com/zz6zz666/AstrBot-Android-App) — Early Android deployment exploration project
- **Community `.Astr` Developers** — Thank you for expanding the App Center ecosystem!

> This application is distributed as **closed-source freeware** while strictly honoring all upstream open-source licenses. See [**`THIRD_PARTY_LICENSES.md`**](THIRD_PARTY_LICENSES.md) for full copyright notices and license texts.

---

## ⚠️ Disclaimer

1. **Scope of the App**: This application solely provides a local Android container runtime, AstrBot management tools, and the `.Astr` package manager. It **does not bundle, pre-install, or directly distribute any third-party chat protocol adapters or community applications**.
2. **Third-Party Packages**: All `.Astr` packages imported by users via the App Center are independently authored and maintained by the community. Package authors and end users assume full responsibility for their legality, security, and compliance.
3. **Lawful Use**: Users must comply with all applicable local laws and the terms of service of any messaging platforms or LLM providers they connect to. The developer is not liable for account restrictions, data loss, or legal disputes resulting from misuse or third-party components.
4. **Always Free**: This software is provided free of charge. Any paid resale, commercial bundling, or paid installation service is unauthorized and unaffiliated with the developer.
