# Branch、Tag 與 Stash

## Branch

按左側 `Branches` 可查看目前 Repository 路徑、目前 Branch、HEAD，以及 Local / Remote tracking Branch。左側 References 也會列出兩類 Branch；Remote tracking Branch 是本機已知的遠端參照，不會自行 Fetch。

> [Screenshot: Branches 畫面與 Local Branch 情境選單。讓讀者看到目前 Branch 標記、Remote tracking 分組和 Switch/Rename/Delete。]

### 建立 Local Branch

1. 在 `Branches` 畫面的 **Create local branch from HEAD** 輸入名稱。
2. 按 `Create`。新 Branch 會從目前 HEAD 建立，但不會自動切換。

也可在 `History` 對**目前 HEAD** 的 Commit 按右鍵，選 `Create branch here…`，再輸入名稱。其他 Commit 的此項目目前停用。

### 切換、重新命名、刪除

1. 在 `Branches` 的 Local 清單點選 Branch 名稱或按右鍵。
2. 選 `Switch to branch`、`Rename branch…` 或 `Delete branch…`。
3. 重新命名時輸入新名稱並按 `Save`；刪除時閱讀確認訊息並確認。

目前使用中的 Branch 不能刪除。刪除使用 Git 的安全刪除規則；未完全合併的 Branch 會被拒絕。刪除 Branch 不會刪除 Repository 檔案。左側 References 的精簡清單主要供檢視與切換；重新命名及刪除請到 `Branches` 畫面。

## Tag

按左側 `Tags` 可查看本機 Tag 名稱、類型與目標 Hash。

> [Screenshot: Tags 畫面。顯示 Tag name、Annotated 選項、Annotation message、Create at HEAD、Tag 清單及 Delete。]

### 在 HEAD 建立 Tag

1. 在 **Tag name** 輸入名稱。
2. 若要建立 Annotated Tag，勾選 `Annotated` 並輸入 **Annotation message**。
3. 按 `Create at HEAD`。

### 在選取的 Commit 建立 Lightweight Tag

1. 在 `History` 對目標 Commit 按右鍵。
2. 選 `Create tag here…`。
3. 在輸入視窗輸入 Tag 名稱。

此右鍵流程建立的是 Lightweight Tag；Annotated Tag 的建立入口在 `Tags` 畫面，目標為目前 HEAD。

### 刪除本機 Tag

在 `Tags` 清單找到 Tag，按 `Delete`，再按 `Confirm delete`。此操作只針對本機 Tag；不會刪除遠端 Tag。

## Stash

按左側 `Stashes` 可查看既有 Stash，並建立或套用。Woo 建立 Stash 時包含已追蹤檔案的工作樹及 Staged 變更；Untracked 檔案留在工作樹。

> [Screenshot: Stashes 畫面。顯示訊息欄、Stash changes、各筆 Apply/Pop/Drop 與確認刪除狀態。]

### 建立 Stash

1. 可在 **Optional stash message** 輸入描述。
2. 按 `Stash changes`。

### Apply、Pop、Drop

- `Apply`：套用所選 Stash，保留該筆 Stash。
- `Pop`：套用所選 Stash；若 Git 成功完成，會從 Stash 清單移除。
- `Drop`：按一次後，再按 `Confirm drop` 刪除該筆 Stash。

套用或 Pop 若發生衝突，Repository 可能已經有部分變更。請查看 `Changes` 與 `Merge / Conflicts`，不要只憑錯誤訊息認定工作樹沒有變動。

