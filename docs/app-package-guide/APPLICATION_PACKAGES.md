# Astr App Package v2

`.Astr` is a gzip-compressed tar archive imported from local storage. The App manages package validation, dependencies, registration, updates, rollback and interrupted-install recovery. Package hooks implement app behavior and run as root in the shared Ubuntu environment. This format is not a sandbox. SHA-256 detects corruption; it does not authenticate the publisher. This specification defines the `astrbot-app-package-v2` format.

## Archive

The archive has one root directory, `package/`. Only regular files and directories are accepted. Absolute paths, `..`, duplicate paths, symbolic links, hard links and special files are rejected. Expanded size is limited to 1 GiB.

```text
package/
  manifest.json
  icon.png
  ui/index.html
  hooks/                 # optional action scripts
  payload/               # optional application files
  dependencies/<id>-<version>.Astr
```

The manifest, icon and management entry are required. Embedded dependencies are complete `.Astr` packages; both the outer file hash and nested manifest are verified.

## Manifest

V2 requires the fields shown below. `actions`, `dependencies`, `hostCapabilities`, `management.fileImports` and `extensions` may be empty.

```json
{
  "format": "astrbot-app-package-v2",
  "id": "community.example",
  "name": "Example App",
  "version": "1.0.0",
  "author": "Community author",
  "description": "Application purpose",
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
      "label": "Start"
    }
  },
  "extensions": {},
  "integrity": {
    "algorithm": "sha256",
    "files": {
      "icon.png": "<lowercase sha256>",
      "ui/index.html": "<lowercase sha256>",
      "hooks/manage.sh": "<lowercase sha256>"
    }
  }
}
```

`id` remains stable across updates. `version` and `minimumAppVersion` use SemVer. Architecture is currently `arm64`. The SHA-256 map must cover every regular file except `manifest.json`, with no missing or extra paths. Unknown optional fields are ignored; app-specific fields belong in `extensions`.

Each dependency has an exact ID/version and a matching `dependencies/<id>-<version>.Astr` archive. Only one version of an ID may be installed in the shared Ubuntu environment. A version mismatch is an installation conflict; multiple versions are not supported.

## Lifecycle and Hooks

The App validates and stages an archive, installs dependencies, runs optional `install`, then registers it as installed. If there is no install action, successful validation and dependency setup register the package. A failed update restores the previous package and data. Updates preserve app data. If `update` is absent, `install` is rerun and must be safe to repeat. Same-version import is a no-op; downgrades require confirmation.

Uninstall runs optional `uninstall` before removing package files. The user chooses whether to keep or delete that app's data. Dependencies installed only for other apps are retained while referenced and removed when unreferenced. A directly imported dependency is never automatically removed.

If the process is interrupted before installation is committed, the host cleans up the incomplete transaction during a later recovery flow; the package can then be imported again to retry. Hooks should be safe to rerun. System-wide side effects are not automatically rolled back.

`install`, `update`, `uninstall`, `start`, `stop` and `status` are conventional operation names, not required action IDs. `actionId` is the UI key; `operation` is passed to the hook, so multiple buttons may call one operation with different display modes. `display` is `silent`, `terminal` or `terminalAndSwitch`. If `display` is omitted, it defaults to `silent`; ordinary actions do not create terminal tabs unless they explicitly request a terminal mode:

- `silent` runs the hook without a terminal tab.
- `terminal` opens a new terminal tab for this action, leaves the current App page selected, and streams the hook's stdout/stderr into that tab. It does not append output to the fixed `main` terminal.
- `terminalAndSwitch` opens the same kind of tab, selects it, switches the App's main view to the Terminal page, and dismisses the management view that issued the action after a successful response.

An action may start a host-monitored service by running it in the foreground and writing one `ASTRBOT_APP_SERVICE_READY:<JSON>` line to stdout once it is ready. The JSON must include a non-empty `serviceId` unique among the app's active services; an optional `result` value is returned to the requesting page. After this line, the hook must remain active while the service runs and keep the service output connected to its stdout/stderr. The host resolves the start request as soon as it receives the readiness line, keeps the terminal session attached, and reports later process exit through `astrbot-app-service-state`. A clean exit reports `stopped`; a non-zero exit reports `error` and its exit code. If the hook exits before reporting readiness, the action fails normally. Background services without this protocol are not monitored by the host. `status` remains available for reconciliation after the management page is reopened. Cancelling an action is not a substitute for the app's `stop` operation.

An action may provide `arguments.terminalTitle` as a string. When `display` creates a terminal tab, the host uses this value as the tab title; otherwise it uses `<appId>: <operation>`. This reserved argument is also included in `ASTRBOT_APP_ARGS_B64` so the hook can read it if needed.

Hooks receive `ASTRBOT_APP_ID`, `ASTRBOT_APP_ACTION`, `ASTRBOT_APP_ACTION_ID`, `ASTRBOT_APP_ROOT`, `ASTRBOT_APP_DATA_DIR`, `ASTRBOT_APP_ARGS_B64`, version fields and `ASTRBOT_APP_DELETE_DATA`. Arguments are UTF-8 JSON encoded as Base64. Hooks are noninteractive; exit code indicates success. Hooks may write `ASTRBOT_APP_PROGRESS:<JSON>` lines with phase, message and optional 0-100 percent, and `ASTRBOT_APP_RESULT:<JSON>` for a structured result. Other output is log text. `status` should return `{"state":"stopped|starting|running|error","message":"","data":{}}`; app-specific state belongs in `data`.

## Management Web API

The App loads `management.entry` in the package management WebView. It accepts JSON requests over `AstrBotHost` with `requestId` and `method`, then sends `astrbot-app-response` and progress events. Methods:

- `runAction`: runs only a declared `actionId`.
- `astrbot-app-service-state`: emitted after a service readiness line and when its foreground hook exits. The event detail includes `appId`, `actionId`, `serviceId`, `state`, and, on exit, `exitCode` and an optional `message`.
- `cancelAction`: requests cancellation by request ID. Cancelling an operation does not stop a previously started service.
- `pickFiles`: picks one or more files from a declared `management.fileImports` key; extension, count and size are checked, then files are copied under this app's data directory.
- `readDataFile`: reads a relative file under this app's data directory, up to 10 MiB. Path traversal, directories and links escaping that directory are rejected.
- `openPanel`: opens HTTP/HTTPS inside the management view, with a back path to the app page. The child panel has no `AstrBotHost` bridge.
- `openWebUi`: switches to Flutter WebUI at an HTTP/HTTPS URL; its normal back, zoom and download behavior applies. The request may include `title`; the host uses it as the WebUI tab title and falls back to the app name when omitted.

`hostCapabilities` declares `appData.read`, `web.panel` and `webui.open`; file-picker access is implied by `fileImports`. The install confirmation should show author, description, version, dependencies, host capabilities, import types, actions and the root-execution warning.

The following snippets demonstrate request shapes only. They do not prescribe the app page's layout or interaction flow.

```javascript
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'status-1',
  method: 'runAction',
  actionId: 'status',
  arguments: {}
}));

// Start a monitored foreground service in its own terminal tab.
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'start-instance-1',
  method: 'runAction',
  actionId: 'start',
  arguments: { instance: 'instance-1', terminalTitle: 'instance-1' }
}));

window.addEventListener('astrbot-app-service-state', (event) => {
  const { appId, actionId, serviceId, state, exitCode } = event.detail;
});

// Open an app page in the Flutter WebUI tab.
AstrBotHost.postMessage(JSON.stringify({
  requestId: 'webui-instance-1',
  method: 'openWebUi',
  url: 'http://127.0.0.1:6099',
  title: 'Instance Console'
}));

window.addEventListener('astrbot-app-response', (event) => {
  const { requestId, success, cancelled, error, result } = event.detail;
});
```

The host does not provide a general-purpose native dialog API. App packages must not depend on host support for displaying app-defined dialogs or windows.

## Security

The bridge restricts pages to declared actions and host methods, but it is not a security boundary: hooks run as root in a shared environment and may access other apps or system files. Install only packages from sources you trust. V2 does not include publisher signatures. Compatibility with other formats is outside the v2 specification.
