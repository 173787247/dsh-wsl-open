# dsh-wsl-open

> **DSH 0.4.0-alpha.2：** 已适配 DeepSeek Harness `0.4.0-alpha.2`（`engines.dsh: ^0.4.0-alpha.2`）。
> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。推荐 `KIT_SET=daily` | `llm` | `github` | `full`。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。


DeepSeek Harness 插件：在聊天里点击 **WSL Linux 路径**，在 **Windows** 上打开（默认程序；目录用资源管理器）。

属于 **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**。

[English → README.md](./README.md)

## 在套件里的位置

用 Windows 资源管理器或默认应用打开一个 Linux 路径。

```mermaid
flowchart LR
  agent["dsh 聊天"] --> open["dsh-wsl-open"] --> win["资源管理器或默认应用"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（daily，也在 llm）。不要把那份总表抄进本 README。


---
## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-open` **0.2.0** |
| **最低 dsh** | ≥ **0.4.0-alpha.2**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.0-alpha.2`**）— 套件唯一真源 |
| **套件档位** | `daily`（亦含于 `github` / `full`；fetch+net 亦在 `llm`） |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

## 为什么需要

官方聊天不会把 `/home/.../deck.pptx` 变成可点链接；通用「打开路径」插件往往调用 Linux `xdg-open`，打不开 Windows 上的 Office / WPS。

## 行为

1. 在助手文本里高亮绝对 Linux 路径（CSS Highlight，不改写 React DOM）
2. 用 `wslpath -w`（或回退方案）映射到 `\\wsl$\<发行版>\...` 或 `C:\...`
3. 文件 → `cmd.exe /c start`（Windows 默认程序）；目录 → `explorer.exe`

仅打开真实存在的路径：家目录、会话工作区、`/mnt/c/Users`（以及 `/mnt/d/Users`）。非 WSL 主机跳过打开。

打开**文件/目录**用本插件；开应用用 [dsh-wsl-launch](https://github.com/173787247/dsh-wsl-launch)；开网页用 [dsh-wsl-browser](https://github.com/173787247/dsh-wsl-browser)。

## 0.2 改进

- 虚线下划线点击更稳（像素命中）
- 识别中文全角标点后的路径（如 `：/home/...`）
- Windows 可执行文件走 `/mnt/c/Windows/...` 绝对路径 + PowerShell `Invoke-Item` 回退

## 安装

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-open
```

重启 `dsh web` 并刷新页面。在**新消息或重新渲染**的助手回复里，点击带点状下划线的路径。

## 验证

1. 让 Agent 在 `/home/<你>/...` 下写一个文件（例如 `.pptx`）。
2. 绝对路径应带点状下划线。
3. 点击后，Windows 用默认程序打开。

调试：浏览器控制台 `[dsh-wsl-open]`；主机日志 `dsh-wsl-open: loaded distro=...`。

## 配置

```yaml
- id: dsh-wsl-open
  name: dsh-wsl-open
  config:
    enabled: true
```

| 键 | 默认 | 含义 |
|----|------|------|
| `enabled` | `true` | 设为 `false` 可关闭 |

## 测试

```sh
npm test
```

## 许可

MIT
