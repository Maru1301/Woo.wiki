# Git 操作

本頁整理 Woo 中實際可用的操作入口。操作會使用目前啟用的 Repository；執行中按鈕可能暫時停用。失敗時請看畫面訊息，遠端及其他已記錄操作也可在 [Activity](Background-Operations) 查看。

## Fetch

### 用途

從已設定的 Remote 取得更新，不直接切換目前 Branch 或改動工作樹。

### 如何操作

1. 在頂部 Fetch 旁的 Remote 選單選擇目標。
2. 按 `Fetch`。
3. 等待頂部顯示完成或錯誤；執行中可按 `Cancel`。

Woo 只列出 Repository 目前已設定的 Remote；這個畫面沒有新增 Remote 的功能。

## Pull

### 用途

依 Repository 的 Git 設定，將遠端更新整合到目前 Branch。Git 可能因未提交變更或 Pull 設定而拒絕操作。

### 如何操作

1. 確認目前 Repository 與 Branch。
2. 按頂部 `Pull`。
3. 等待完成或查看錯誤；執行中可按 `Cancel`。

Pull 可能改變 HEAD、工作樹與 History。Woo 不會為了讓 Pull 成功而自動丟棄本機變更。

## Push

### 用途

使用目前 Branch 的 Git 推送設定執行一般 Push。

### 如何操作

1. 確認目前 Repository 與 Branch，以及 Git 已設定適用的遠端/Upstream。
2. 按頂部 `Push`。
3. 等待完成或查看錯誤；執行中可按 `Cancel`。

Woo 不會自動 Force Push 或建立 Upstream。若 Git 拒絕推送，依顯示的診斷訊息處理。

> [Screenshot: 頂部 Remote 操作區。顯示 Remote 下拉選單、Fetch/Pull/Push，以及一筆執行中操作的 Cancel 與狀態文字。]

## 切換 Branch（Checkout）

1. 在左側 References 的 Local 清單，或 `Branches` 畫面的 Local 清單，點選 Branch 名稱或按右鍵。
2. 選 `Switch to branch`。
3. Woo 會載入新 Branch 的 Changes 與 History。

若切換會覆蓋本機變更，Git 會拒絕；Woo 不會自動 Reset、Stash 或丟棄檔案。Remote tracking Branch 在清單中供檢視，沒有直接切換入口。

## Merge

1. 按左側 `Merge / Conflicts`。
2. 在 **Merge local branch into current branch** 選另一個 Local Branch。
3. 按 `Merge`。

結果可能是已是最新、Fast-forward、完成 Merge，或進入衝突狀態。衝突解決與完成/中止步驟見 [Merge 與衝突](Merge-and-Conflicts)。

## Rebase

1. 按左側 `Merge / Conflicts`。
2. 在 **Rebase current branch onto local branch** 選另一個 Local Branch。
3. 按 `Rebase`。

也可在 `History` 對 Commit 按右鍵：當另一個 Local Branch 正好指向該 Commit 時，`Rebase current branch onto here…` 才會啟用。Rebase 可能重新建立 Commit；若停止於衝突，請到 `Merge / Conflicts` 繼續、略過目前 Commit 或中止。

## Cherry-pick

1. 在 `History` 找到目標 Commit。
2. 對該列按右鍵，選 `Cherry-pick`。
3. 等待操作結果；若產生衝突，到 `Merge / Conflicts` 解決後按 `Continue`，或按 `Abort cherry-pick` 中止。

Cherry-pick 會把所選 Commit 的變更套用到目前 Branch。Merge Commit 在此選單中不能 Cherry-pick。

## Revert

1. 在 `History` 對要撤銷效果的 Commit 按右鍵。
2. 選 `Revert`。
3. 若遇到衝突，到 `Merge / Conflicts` 解決並 `Continue`，或中止。

Revert 會由 Git 建立反向變更；Merge Commit 在此選單中不能 Revert。

## Reset 目前 Branch

1. 在 `History` 對目標 Commit 按右鍵，選 `Reset current branch to here…`。
2. 在對話框選 `Soft`、`Mixed` 或 `Hard`。
3. 按 `Reset to commit`。若選 `Hard`，還要再按一次 `Confirm hard reset`。

`Soft` 保留索引與工作檔案；`Mixed` 重設索引、保留工作檔案；`Hard` 會丟棄已追蹤檔案的索引與工作樹變更。`Hard` 不會清理 Untracked 檔案；若會覆蓋它們，Woo 會拒絕操作。Reset 前請確認目標 Hash 與模式。

> [Screenshot: Reset 對話框。顯示目標 Hash、Soft/Mixed/Hard 選項、Hard 警告與第二次確認按鈕。]

## Stage、Commit、Branch、Tag 與 Stash

整檔/部分暫存及 Commit 步驟見 [本機變更](Local-Changes)。建立/重新命名/刪除 Branch、建立/刪除 Tag、建立/套用/移除 Stash 見 [Branch、Tag 與 Stash](Branches-Tags-and-Stashes)。

