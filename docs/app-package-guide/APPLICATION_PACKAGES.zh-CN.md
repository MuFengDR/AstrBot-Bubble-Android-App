# Astr 应用包 v2

`.Astr` 是从本地导入的 gzip 压缩 tar 归档。App 负责应用包校验、依赖安装、登记、更新、回滚和中断安装恢复。应用包中的钩子脚本实现应用行为，并以 root 身份运行于共享 Ubuntu 环境中。本格式不是安全沙箱。SHA-256 用于发现文件损坏，不用于认证发布者。本规范定义 `astrbot-app-package-v2` 格式。

## 归档结构

归档顶层必须只有 `package/` 目录。只接受普通文件和目录；拒绝绝对路径、`..`、重复路径、符号链接、硬链接和特殊文件。解压后的总大小不得超过 1 GiB。

```text
package/
  manifest.json
  icon.png
  ui/index.html
  hooks/                 # 可选的操作脚本
  payload/               # 可选的应用文件
  dependencies/<id>-<version>.Astr
```

必须包含清单、图标和管理页入口。内嵌依赖必须是完整的 `.Astr` 包；宿主会校验外层文件哈希和依赖包自身的清单。

## 清单

v2 必须包含以下字段。`actions`、`dependencies`、`hostCapabilities`、`management.fileImports` 和 `extensions` 可以为空。

```json
{
  "format": "astrbot-app-package-v2",
  "id": "community.example",
  "name": "示例应用",
  "version": "1.0.0",
  "author": "社区作者",
  "description": "应用用途简介",
  "minimumAppVersion": "0.1.0",
  "architecture": "arm64",
  "icon": "icon.png",
  "management": {
    "entry": "ui/index.html",
    "fileImports": {
      "configFile": {
        "extensions": ["json"],
        "multiple": false,
        "destination": "imports/config",
        "maxBytes": 1048576
      }
    }
  },
  "dependencies": [{"id": "community.runtime", "version": "1.2.0"}],
  "hostCapabilities": ["appData.read", "web.panel", "webui.open"],
  "actions": {
    "start": {
      "script": "hooks/manage.sh",
      "operation": "start",
      "display": "silent",
      "label": "启动"
    }
  },
  "extensions": {},
  "integrity": {
    "algorithm": "sha256",
    "files": {
      "icon.png": "<小写 sha256 值>",
      "ui/index.html": "<小写 sha256 值>",
      "hooks/manage.sh": "<小写 sha256 值>"
    }
  }
}
```

应用更新时 `id` 必须保持不变。`version` 和 `minimumAppVersion` 使用 SemVer。当前架构固定为 `arm64`。SHA-256 清单必须覆盖除 `manifest.json` 外的每个普通文件，不得遗漏或多列路径。未知的可选字段会被忽略；应用专属字段应放在 `extensions` 中。

每项依赖都必须精确声明 ID 和版本，并在 `dependencies/<id>-<version>.Astr` 中提供相应归档。共享 Ubuntu 环境中同一个依赖 ID 只能安装一个版本。版本不符时属于依赖冲突；不支持同一依赖的多个版本并存。

## 生命周期与钩子脚本

App 校验并暂存归档、安装依赖、执行可选的 `install` 操作，全部成功后才登记为已安装。如果没有 `install` 操作，在包校验和依赖配置成功后直接登记。更新失败会恢复旧包和旧数据。更新会保留应用数据。如果没有声明 `update`，宿主会重新运行 `install`，因此该操作必须支持安全重跑。导入相同版本不做处理；降级前会要求用户确认。

卸载时先运行可选的 `uninstall`，再移除应用包文件。用户可以选择保留或删除应用数据。仍被其他应用引用的依赖会保留；不再被引用时，只有通过依赖关系安装的依赖才会自动移除。用户直接导入安装的依赖不会自动移除。

安装尚未提交时若进程中断，宿主会在后续恢复流程中清理未完成的事务；用户可以重新导入以重试。钩子脚本应能安全重跑。系统范围的副作用不保证自动回滚。

`install`、`update`、`uninstall`、`start`、`stop` 和 `status` 是约定的操作名称，不是必需的 action ID。`actionId` 是界面绑定的键；`operation` 会传给钩子脚本，因此多个按钮可以执行同一操作但使用不同显示模式。`display` 可设为 `silent`、`terminal` 或 `terminalAndSwitch`。省略 `display` 时默认为 `silent`；普通操作不会创建终端标签，只有明确指定终端模式时才会创建：

- `silent`：运行钩子脚本，不创建终端标签。
- `terminal`：为本次操作新建终端标签，将 App 留在当前页面，并把钩子脚本的 stdout/stderr 持续写入该标签。输出不会写入固定的 `main` 终端。
- `terminalAndSwitch`：同样新建终端标签并输出日志，选中该标签，将 App 主页面切换到终端页，并在操作成功返回后关闭发起操作的管理页。

动作可以通过以前台方式运行服务并向 stdout 写入一行 `ASTRBOT_APP_SERVICE_READY:<JSON>` 来请求宿主监控服务。服务就绪后再输出该行，JSON 必须包含非空的 `serviceId`，且该 ID 在此应用当前运行的服务中唯一；可选的 `result` 会返回给发起请求的页面。输出就绪行后，钩子必须在服务运行期间保持活动，并让服务 stdout/stderr 持续连接到自身输出。宿主收到就绪行后立即完成启动请求，同时保持终端会话连接；前台钩子之后退出时，宿主通过 `astrbot-app-service-state` 上报进程状态。退出码为 0 时状态为 `stopped`，非 0 时状态为 `error` 并包含退出码。若钩子在就绪上报前退出，则该动作按普通失败处理。未使用此协议的后台服务不会由宿主监控。重新打开管理页后仍可用 `status` 操作核对状态。取消动作不能代替应用自己的 `stop` 操作。

动作可以在 `arguments.terminalTitle` 中提供字符串。`display` 创建终端标签时，宿主会将其用作标签标题；未提供时使用 `<appId>: <operation>`。该保留参数也会包含在 `ASTRBOT_APP_ARGS_B64` 中，供钩子脚本按需读取。

钩子脚本会收到 `ASTRBOT_APP_ID`、`ASTRBOT_APP_ACTION`、`ASTRBOT_APP_ACTION_ID`、`ASTRBOT_APP_ROOT`、`ASTRBOT_APP_DATA_DIR`、`ASTRBOT_APP_ARGS_B64`、版本字段和 `ASTRBOT_APP_DELETE_DATA`。参数是 UTF-8 JSON 再经 Base64 编码。钩子脚本以非交互方式运行；退出码表示成功或失败。脚本可以向 stdout 写入 `ASTRBOT_APP_PROGRESS:<JSON>` 行报告阶段、说明和可选的 0 到 100 百分比，也可以写入 `ASTRBOT_APP_RESULT:<JSON>` 返回结构化结果。其他 stdout/stderr 会作为日志显示。`status` 应返回 `{"state":"stopped|starting|running|error","message":"","data":{}}`；应用专属状态放在 `data` 中。

## 管理 Web 宿主接口

App 在应用管理 WebView 中加载包内 `management.entry` 页面。页面通过 `AstrBotHost` 发送带 `requestId` 和 `method` 的 JSON 请求；宿主通过 `astrbot-app-response` 和进度事件返回响应。支持以下方法：

- `runAction`：只允许运行清单中声明的 `actionId`。
- `astrbot-app-service-state`：服务上报就绪后及其前台钩子退出时发送。事件包含 `appId`、`actionId`、`serviceId`、`state`；退出时还包含 `exitCode` 和可选的 `message`。
- `cancelAction`：按请求 ID 请求取消操作。取消操作不会停止此前已启动的服务。
- `pickFiles`：按 `management.fileImports` 中声明的键选择一个或多个文件。宿主会校验扩展名、数量和大小，并将文件复制到当前应用的数据目录。返回项包含文件名、Ubuntu 环境路径、大小和 MIME 类型。
- `readDataFile`：读取当前应用数据目录中的相对路径文件，单次最多 10 MiB。拒绝路径穿越、目录以及解析后逃出该目录的链接。
- `openPanel`：在当前管理页中打开 HTTP/HTTPS 地址，并提供返回应用管理页的路径。子面板不注入 `AstrBotHost`。
- `openWebUi`：跳转到 Flutter WebUI 页签并打开 HTTP/HTTPS 地址；浏览器的后退、缩放和下载行为与 Flutter WebUI 一致。请求可以带 `title` 设置 WebUI 标签标题；未提供时使用应用名称。

`hostCapabilities` 声明应用要使用的 `appData.read`、`web.panel` 和 `webui.open` 能力；文件选择能力由 `fileImports` 声明，不需重复列出。安装确认页应展示作者、简介、版本、依赖、宿主能力、文件导入类型、操作列表以及脚本将以 root 身份运行的提示。

以下代码仅示范宿主接口的请求格式，不规定应用页面的布局或交互流程。

```javascript
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'status-1',
  method: 'runAction',
  actionId: 'status',
  arguments: {}
}));

// 在独立终端标签中启动由宿主监控的前台服务。
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'start-instance-1',
  method: 'runAction',
  actionId: 'start',
  arguments: { instance: 'instance-1', terminalTitle: 'instance-1' }
}));

window.addEventListener('astrbot-app-service-state', (event) => {
  const { appId, actionId, serviceId, state, exitCode } = event.detail;
});

// 将应用页面跳转到 Flutter WebUI 页签。
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'webui-instance-1',
  method: 'openWebUi',
  url: 'http://127.0.0.1:6099',
  title: '实例控制台'
}));

window.addEventListener('astrbot-app-response', (event) => {
  const { requestId, success, cancelled, error, result } = event.detail;
});

window.addEventListener('astrbot-app-progress', (event) => {
  const { requestId, phase, message, percent } = event.detail;
});
```

宿主不提供通用原生弹窗 API。应用包不得依赖由宿主弹出应用自定义对话框或窗口的能力。

## 安全约束

宿主桥接接口会限制页面可调用的操作和宿主方法，但这不是安全边界：钩子脚本以 root 身份运行在共享环境中，能够访问其他应用或系统文件。只安装来自可信来源的应用包。v2 不提供发布者签名。其他格式的兼容行为不属于 v2 规范承诺的内容。
