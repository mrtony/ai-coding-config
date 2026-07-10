# VS Code 使用 Codex：Plugin、Skill 與 MCP 設定

VS Code 的 **Codex 擴充功能**會與 Codex CLI、ChatGPT 桌面版共用 Codex 主機上的設定；因此通常不需要修改 VS Code 的 `settings.json`。在 Windows 中，`~` 代表使用者家目錄，例如 `C:\\Users\\你的帳號`。

| 需求 | 建議位置 | 用途 |
| --- | --- | --- |
| 個人共用設定／MCP | `~/.codex/config.toml` | 套用至此電腦所有 Codex 專案 |
| 專案限定設定／MCP | `<專案>/.codex/config.toml` | 僅套用至此受信任專案，可提交至 Git |
| 專案 Skill | `<專案>/.agents/skills/<skill 名稱>/SKILL.md` | 隨專案共享的可重複工作流程 |
| 個人 Skill | `~/.agents/skills/<skill 名稱>/SKILL.md` | 個人所有專案皆可用的工作流程 |
| Plugin 市集 | `<專案>/.agents/plugins/marketplace.json` | 讓專案提供可安裝的本機 Plugin |

修改後重新載入 VS Code 視窗，或重新開啟 Codex 工作階段；若 Skill 或 MCP 沒出現，請完整重啟 VS Code。

## 1. MCP：連接外部工具與服務

在 `~/.codex/config.toml`（個人）或 `.codex/config.toml`（專案）加入伺服器。兩種位置可並存，專案設定只會在信任該專案時讀取。

### 遠端 HTTP MCP

```toml
# ~/.codex/config.toml
[mcp_servers.context7]
url = "https://mcp.context7.com/mcp"
http_headers = { "CONTEXT7_API_KEY" = "你的_CONTEXT7_API_KEY" }

[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
enabled_tools = ["get_design_context", "get_screenshot"]
```

在 VS Code 的 Codex 對話輸入 `/mcp` 可確認伺服器是否已連線。OAuth 型 MCP 依提示完成登入即可。更多欄位（HTTP header、逾時、工具核准策略）請見官方 [MCP 文件](https://learn.chatgpt.com/docs/extend/mcp) 與 [設定參考](https://learn.chatgpt.com/docs/config-file/config-reference)。

## 2. Skill：把重複工作流程放進專案

一個 Skill 就是一個資料夾；必要檔案只有 `SKILL.md`。專案層級的完整範例如下：

```text
<專案根目錄>/
└─ .agents/
   └─ skills/
      └─ release-note/
         ├─ SKILL.md
         ├─ references/       # 選用：規範、範本說明
         ├─ scripts/          # 選用：可執行腳本
         └─ assets/           # 選用：範本或資源
```

`<專案>/.agents/skills/release-note/SKILL.md`：

```md
---
name: release-note
description: 撰寫或檢查版本發布說明時使用；根據 Git 變更產出繁體中文發布摘要。
---

1. 讀取指定版本的 Git diff 與既有發布格式。
2. 依「新增、改善、修正、已知限制」分類摘要。
3. 不要臆測未在變更紀錄中出現的功能。
```

在 Codex 對話中輸入 `$release-note` 可明確啟用；也可以讓 Codex 依 `description` 自動選用。Skill 的 `name` 與 `description` 為必要的 YAML front matter。Codex 會從目前工作目錄往上掃描每層 `.agents/skills` 至 Git 根目錄，因此可以在子資料夾放置只供子模組使用的 Skill。

若要停用一個已發現的 Skill，可在 `~/.codex/config.toml` 加入：

```toml
[[skills.config]]
path = "C:/Users/你的帳號/.agents/skills/release-note/SKILL.md"
enabled = false
```

參考：[Build skills](https://learn.chatgpt.com/docs/build-skills)。

## 3. Plugin：封裝並分發多個 Skill、MCP 與 Hook

單一專案工作流程優先使用 Skill；只有需要讓他人安裝、同時發佈多個 Skill，或要把 MCP／Hook 一併打包時，才建立 Plugin。

```text
<專案根目錄>/
├─ plugins/
│  └─ team-toolkit/
│     ├─ .codex-plugin/
│     │  └─ plugin.json       # 必要
│     ├─ skills/
│     │  └─ release-note/
│     │     └─ SKILL.md
│     └─ .mcp.json            # 選用：Plugin 內含的 MCP
└─ .agents/
   └─ plugins/
      └─ marketplace.json
```

`plugins/team-toolkit/.codex-plugin/plugin.json`：

```json
{
  "name": "team-toolkit",
  "version": "0.1.0",
  "description": "團隊共用的發布與文件工具。",
  "skills": "./skills/",
  "mcpServers": "./.mcp.json",
  "interface": {
    "displayName": "Team Toolkit",
    "shortDescription": "團隊共用工作流程"
  }
}
```

`plugins/team-toolkit/.mcp.json`：

```json
{
  "docs": {
    "command": "npx",
    "args": ["-y", "@example/docs-mcp"]
  }
}
```

`<專案>/.agents/plugins/marketplace.json`：

```json
{
  "name": "team-local-plugins",
  "interface": { "displayName": "Team local plugins" },
  "plugins": [
    {
      "name": "team-toolkit",
      "source": { "source": "local", "path": "./plugins/team-toolkit" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

> **IDE extension 的限制：** VS Code 的 Codex IDE extension 無法自行安裝或管理 Plugin。請改在 **ChatGPT Web** 或 **Codex** 的 Plugins 介面，從上述 marketplace 安裝、啟用或停用 Plugin；IDE extension 隨後會使用已安裝的 Plugin。

安裝或變更 Plugin 後，重新啟動 VS Code。Plugin 安裝後可在個人設定覆寫其中 MCP 的啟用狀態與工具權限：

```toml
[plugins."team-toolkit".mcp_servers.docs]
enabled = true
enabled_tools = ["search"]
default_tools_approval_mode = "prompt"
```

### 範例：將 Superpowers 加入 VS Code 的 Codex

Superpowers 是以 Plugin 形式提供。安裝與管理必須在 ChatGPT Desktop 或 Codex 中完成；VS Code 的 Codex extension 會在後續工作階段使用同步後的 Plugin。

1. 開啟 **ChatGPT Desktop**。
2. 在側邊欄選擇 **外掛程式（Plugins）**。
3. 點選右上角 **建立**，再選擇 **新增市集（New marketplace）**。
4. 在來源欄位輸入 Superpowers repository：[`obra/superpowers`](https://github.com/obra/superpowers)。
5. 前往 **設定 → 外掛程式（Plugins）**；在 **Marketplace** 清單中選擇剛加入的市集，即可看到 **Superpowers Dev**。
6. 回到 ChatGPT Desktop 的 **外掛程式（Plugins）**，開啟新增的市集並安裝 **Superpowers Dev**。
7. 回到 VS Code，重新開啟 Codex 工作階段；即可使用已安裝的 Superpowers。

### 安裝後：查看市集位置與設定紀錄

在 **設定 → 外掛程式（Plugins）→ Marketplace** 中選擇 **superpowers**，可查看此市集在本機的快取路徑：

```text
C:\Users\<使用者名稱>\.codex\.tmp\marketplaces\superpowers-dev
```

加入市集後，`~/.codex/config.toml` 也會自動記錄市集來源與目前同步版本，例如：

```toml
[marketplaces.superpowers-dev]
last_updated = "2026-07-10T07:26:11Z"
last_revision = "d884ae04edebef577e82ff7c4e143debd0bbec99"
source_type = "git"
source = "https://github.com/obra/superpowers.git"
```

`last_updated` 與 `last_revision` 會隨市集更新而改變；它們是 Codex 自動維護的同步狀態，無須手動填寫。若需確認或更新市集，請優先從 **設定 → 外掛程式（Plugins）→ Marketplace** 操作。

若看不到新增的市集或 Plugin，先重新啟動 ChatGPT Desktop，再確認該 Plugin 已啟用。

Plugin 的必要入口是 `.codex-plugin/plugin.json`；`skills/`、`.mcp.json`、`hooks/` 和 `assets/` 都必須位於 Plugin 根目錄，不要放進 `.codex-plugin/`。完整格式與本機市集設定請見官方 [Build plugins](https://learn.chatgpt.com/docs/build-plugins)。

## 快速選擇

| 想做到的事 | 選用 |
| --- | --- |
| 讓 Codex 遵循某個專案的步驟或格式 | Skill |
| 讓 Codex 可使用瀏覽器、文件、Figma、Issue 系統等工具 | MCP |
| 將多個 Skill 與 MCP 打包給團隊安裝 | Plugin |
