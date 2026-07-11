---
name: tony-github-commit
description: Tony 的 GitHub 交付流程：commit 所有變更 → push → 建立 PR → squash merge → 切回主幹 pull。當使用者說「交付」、「commit 並開 PR」、「把變更合併回 master/main」、「跑 github 流程」、「commit push merge」或任何想把目前工作樹的變更一路送進主幹的情境，都要使用這個 skill——即使他沒有明講每個步驟。
---

# Tony 的 GitHub 交付流程

把目前工作樹的所有變更，全自動走完：commit → push → PR → squash merge → 切回主幹 pull。中途不停下來確認，一氣呵成。

## 前置檢查

1. `git status` 確認有變更（含 untracked）。**若工作樹乾淨且分支與遠端同步，告知使用者沒有東西可交付，直接結束。**
2. 確認 `gh auth status` 可用。若未登入，請使用者先執行 `gh auth login`，不要繼續。
3. 取得預設主幹名稱（不要假設是 master 還是 main）：
   ```bash
   gh repo view --json defaultBranchRef -q .defaultBranchRef.name
   ```

## 分支處理

- **若目前在主幹上**：自動建立新分支再繼續，不要問使用者。分支名稱依變更內容取，簡短能描述意圖即可，中文分支名可以接受（例：`優化CLAUDE_MD和README`、`fix-login-timeout`）。
- **若已在功能分支上**：直接沿用。

## 交付步驟

全部步驟連續執行，不中斷等待確認。

### 1. Stage 與檢查

```bash
git add -A
git status
```

看一眼 staged 清單：若有可疑檔案（憑證、.env、金鑰、大型二進位），先檢查內容，有疑慮就 unstage 並告知使用者，其餘照常交付。

### 2. Commit

Commit message 慣例：**Conventional Commits 前綴 + 繁體中文摘要**，結尾加 Co-Authored-By。多行訊息用 Bash heredoc（在 Windows 上比 PowerShell 引號可靠）：

```bash
git commit -m "$(cat <<'EOF'
docs: 補充專案慣例說明與 AI 建立專案紀錄

（可選的補充說明，解釋為什麼改）

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### 3. Push

```bash
git push -u origin <分支名>
```

### 4. 建立 PR

標題與 commit 摘要一致。內文格式：

```bash
gh pr create --title "<標題>" --body "$(cat <<'EOF'
## Summary
- 條列這次變更的重點

## Test plan
- [x] 說明如何驗證（純文件變更可寫「無需測試」）

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

### 5. Squash merge 並清理

```bash
gh pr merge <PR編號> --squash --delete-branch
```

`--delete-branch` 會刪除遠端分支、切回主幹、刪除本地功能分支並同步主幹——大多數清理它都做完了。

### 6. 收尾驗證

```bash
git pull
git remote prune origin
git status
```

確認三件事：目前在主幹上、與 origin 同步、工作樹乾淨。若 `git branch -a` 還殘留本地功能分支（squash merge 後 git 可能認為未合併），用 `git branch -D <分支名>` 刪除。

## 回報格式

結束時簡短總結：commit 內容、PR 連結（用 markdown 連結，不要只寫 PR #N）、merge 方式、主幹目前的 HEAD。

## 踩雷筆記

- 中文分支名在 GitHub URL 會被百分比編碼，功能正常，不用處理。
- `gh pr merge --delete-branch` 在本地分支即為當前分支時，會自動先切回主幹再刪，不需手動 checkout。
- squash merge 後主幹歷史只有一個新 commit，本地功能分支的 commit 不會出現在主幹上，這是預期行為。
