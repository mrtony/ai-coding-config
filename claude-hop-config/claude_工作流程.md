# Claude Code 日常開發工作流程

本指南說明團隊如何在 VS Code 內使用 Claude Code 完成日常開發任務。流程的核心原則是「先規劃、後執行」：先以高推理能力模型建立並審查計畫，確認方向後，再切換至適合實作的模型與自動編輯模式。

## 1. 目的與適用範圍

本流程適用於已完成 VS Code 與 Claude Code 安裝及登入的團隊成員，包括第一次使用 Claude Code 的開發者。

適用情境包括新增功能、修正錯誤、調整設定、重構程式碼及修改文件。若任務進行期間改變完成條件、修改範圍或技術方案，應停止實作並回到 Plan mode 重新規劃。

## 2. 開始前檢查

開始新任務前，先確認：

- VS Code 已開啟正確的專案根目錄。
- 目前位於正確的 Git 分支。
- 已了解工作目錄中既有且尚未提交的變更，避免覆蓋他人的工作。
- 已閱讀專案內的 `CLAUDE.md` 及相關開發規範。
- 任務目標、預期結果與限制已具體描述。
- Claude Code 面板顯示的模型、推理強度與權限模式符合目前階段。

如果帳號或目前版本未提供本指南指定的模型或推理強度，先停止流程並向團隊確認，不要自行改用其他模型。

## 3. 模型與模式分工

| 階段 | 模型 | 推理強度 | 權限模式 | 主要工作 |
| --- | --- | --- | --- | --- |
| 規劃 | Opus 4.8 | High | Plan mode | 閱讀專案、釐清需求、分析影響並產生計畫 |
| 執行 | Sonnet 5 | High | Edit automatically | 依核准的計畫修改專案檔案 |

### Plan mode

Plan mode 用於分析與規劃。Claude 可以閱讀及搜尋專案內容，但不會修改專案檔案。完成分析後，Claude Code 會產生一份 Plan 文件，並在 VS Code 中開啟供使用者審查。

Plan 文件屬於 Claude Code 的本機工作資料，不在專案目錄內：

- 通用位置：`~/.claude/plans/`
- Windows 一般位置：`%USERPROFILE%\.claude\plans\`

因此，Plan 文件不會自動納入 Git，也不代表專案已被修改。除非團隊明確要求保存計畫，否則不需要將它複製到專案或提交至版本控制。

### Edit automatically

Edit automatically 對應 Claude Code 的 `acceptEdits` 權限模式。啟用後，Claude 可以在目前工作目錄內自動接受檔案編輯及部分常見檔案系統操作，不會逐項詢問是否接受每次編輯；它不會解除所有權限限制，其他命令、外部存取或受保護路徑仍可能要求確認。實際允許範圍以畫面上的權限提示及 Claude Code 的 Permission modes 文件為準。

此模式只應在 Plan 已完成審查，且修改範圍已經明確後使用。

## 4. 完整流程圖

```mermaid
flowchart TD
    A[收到開發需求] --> B[完成開始前檢查]
    B --> B1[整理需求內容但先不送出]
    B1 --> C[選擇 Opus 4.8]
    C --> D[將推理強度設為 High]
    D --> E[切換至 Plan mode]
    E --> F[請 Claude 分析需求與專案]
    F --> G[Claude 產生 Plan 文件]
    G -. 儲存在專案外 .-> H["~/.claude/plans/<br/>不會寫入專案目錄"]
    G --> I[在 VS Code 中審查 Plan]
    I --> J{計畫是否可執行？}
    J -- 否 --> K[加入意見並要求修訂]
    K --> F
    J -- 是 --> L[Plan 內容審查通過]
    L --> M[切換至 Sonnet 5]
    M --> N[將推理強度設為 High]
    N --> O[在 UI 核准 Plan<br/>並選擇 Edit automatically]
    O --> P[Claude 執行核准的 Plan]
    P --> Q{需要改變完成條件<br/>範圍或技術方案？}
    Q -- 是 --> R[停止新增編輯並保留目前變更]
    R --> C
    Q -- 否 --> S[在 VS Code 中檢視修改內容]
    S --> T{需要核准範圍內的小幅修正？}
    T -- 是 --> V[留在 Edit automatically 進行調整]
    V --> S
    T -- 否 --> U[流程結束]

    classDef external fill:#f5f5f5,stroke:#777,stroke-dasharray:5 5,color:#333;
    class H external;
```

## 5. 逐步操作指南

### 步驟一：描述任務

先整理具體的任務背景、目標、限制、預期結果與相關檔案。若已知相關檔案，可在提示中以 `@` 引用檔案或資料夾。此時只準備內容，不要送出；完成下一步的模型、推理強度與模式設定後再送出。

### 步驟二：進入規劃階段

在 Claude Code 面板中完成以下設定：

1. 選擇 **Opus 4.8**。
2. 將推理強度設為 **High**。
3. 將權限模式切換為 **Plan mode**。

模型與推理強度可由 Claude Code 的命令選單調整；權限模式可從輸入框下方的模式指示器切換。

完成上述設定後，使用以下完整範本送出需求，要求 Claude 先探索專案，再提出可審查的計畫：

```text
請在 Plan mode 中分析以下任務，並先閱讀相關專案檔案與規範。

目標：<要完成的結果>
背景：<目前行為或問題>
限制：<不可改動的範圍、相容性或技術限制>
預期結果：<完成時應具備的行為或產出>
相關檔案：<檔案或資料夾>

計畫請至少說明：
1. 你對需求的理解。
2. 預計修改的檔案與原因。
3. 每個實作步驟。
4. 可能的影響與需要我決定的事項。
5. 執行時不得超出的修改範圍。

目前只建立計畫，不要修改專案檔案。
```

### 步驟三：審查 Plan 文件

Claude 完成分析後，VS Code 會開啟 Plan 文件。此文件位於 Claude Code 的使用者資料目錄，不在目前專案內。

如果 Plan 沒有自動開啟，先回到 Claude Code 面板確認 Plan 是否已產生，並要求 Claude 重新顯示目前的 Plan；不要直接從目錄中猜測哪一份舊 Plan 屬於本次任務。

審查時確認：

- Claude 對需求與完成條件的理解正確。
- 預計修改的檔案與範圍合理。
- 沒有遺漏關鍵步驟或依賴項目。
- 沒有加入未要求的功能或重構。
- 仍需決定的事項已獲得回答。

若計畫不完整，可在對話中要求修訂。也可以在 Plan 文件加入行內意見；編輯並儲存後，返回 Claude Code 面板，明確要求 Claude 依意見更新 Plan：

```text
請依以下意見修訂 Plan，仍然不要修改專案檔案：

- <要補充或調整的內容>
- <不應修改的範圍>
- <需要重新確認的假設>
```

重複審查與修訂，直到 Plan 可以直接執行。

當上述審查項目全部確認，且需求提出者或任務負責人明確同意修改範圍時，代表 **Plan 內容審查通過**；否則繼續留在 Plan mode 修訂。個人任務可由執行者自行完成內容審查，團隊任務則依團隊分工由負責人確認。

內容審查通過不會自動開始實作。使用者仍需在下一步完成模型切換，並在 Claude Code 的 Plan 核准提示中正式核准。

### 步驟四：切換至執行階段

Plan 確認完成後，先不要讓 Claude 立即開始編輯。依序完成：

1. 將模型切換為 **Sonnet 5**。
2. 將推理強度設為 **High**。
3. 確認最終 Plan 已寫入所有執行限制。
4. 在 Claude Code 的 Plan 核准提示中，選擇以 **Edit automatically** 執行的核准選項。

切換模型與推理強度後，先確認面板顯示 **Sonnet 5／High**，但不要手動離開 Plan mode。第 4 步才是正式核准；完成後，Claude Code 會離開 Plan mode、切換至 Edit automatically，並立即依 Plan 開始實作。這個順序可確保實作由 Sonnet 5 High 執行，而不是沿用規劃階段的模型設定。

### 步驟五：執行核准的 Plan

正式核准後，Claude 會依 Plan 開始實作，不需要再送出另一則執行提示。Claude 執行期間，留意 VS Code 顯示的檔案修改與權限要求。

如果 Claude 發現必須改變完成條件、預計影響的檔案或元件，或已核准的技術方案，應停止新增編輯並說明原因，不得自行擴大修改。Edit automatically 會自動接受工作目錄內的檔案編輯，但不代表所有命令或外部存取都會自動執行。

### 步驟六：檢視修改內容

實作完成後，在 VS Code 中檢視 Claude 修改的檔案，確認修改內容仍符合核准的 Plan。

若只是核准範圍內的小幅修正，可留在 Edit automatically 繼續調整；若需求、檔案範圍或實作方向已改變，應切回 **Opus 4.8 High＋Plan mode**，重新產生並審查 Plan。

「小幅修正」是指不改變完成條件、核准的技術方案及預計影響的檔案或元件。只要其中任一項改變，就應停止新增編輯、保留目前變更供重新分析，並回到 Plan mode 更新計畫；新版 Plan 必須重新取得明確核准後才能繼續實作。除非使用者明確要求，Claude 不應自行捨棄或還原已產生的修改。

## 快速參考

```text
規劃：Opus 4.8 + High + Plan mode
  ↓
審查：檢查 ~/.claude/plans/ 內的 Plan 文件
  ↓
執行：Sonnet 5 + High + Edit automatically
  ↓
範圍改變：回到規劃階段
```

## 參考資料

- [Claude Code：Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Claude Code：VS Code integration](https://code.claude.com/docs/en/ide-integrations)
- [Claude Code：The `.claude` directory](https://code.claude.com/docs/en/claude-directory)
