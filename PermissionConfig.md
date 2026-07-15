## [選擇權限模式](https://code.claude.com/docs/zh-TW/permission-modes)

控制 Claude 是否在編輯檔案或執行命令前詢問。

1. 不進版控: 在 `.claude/settings.local.json`中設定
```json
{ "permissions": { "defaultMode": "bypassPermissions" } }
```

2. 進版控限定本專案使用: 在 `.claude/settings.json`中設定
```json
{ "permissions": { "defaultMode": "bypassPermissions" } }
```
