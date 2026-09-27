# 開始使用

Woo 使用電腦上的 System Git，操作的對象是本機 Git Repository。Workspace 用來整理 Repository；每次只有一個 Repository 是目前正在檢視的對象。

## 新增並開啟 Repository

1. 按頂部 Repository 分頁列的 `+`。
2. 在 **Add repository to active workspace** 輸入本機 Repository 路徑，或按 `Browse…` 選取資料夾。
3. 按 `Add and open`。
4. 開啟後，可在左側切換 `Changes` 與 `History`。

若路徑不是可開啟的 Git Repository，Woo 會在此畫面顯示錯誤。新增 Repository 只是在目前 Workspace 登記它，不會建立新的 Git Repository。

> [Screenshot: 新增 Repository 畫面。顯示路徑輸入欄、Browse…、Add and open，以及頂部分頁列的 + 入口。]

## 開始檢視

1. 按左側 `Changes`，查看 Staged、Unstaged、Untracked 與 Conflicted 檔案。
2. 按左側 `History`，瀏覽 Commit Graph；點選一筆 Commit 可看右側明細。
3. 按頂部其他 Repository 分頁，即可切換目前 Repository。

Woo 會記住 Workspace 與已登記的 Repository。再次開啟應用程式時，它會嘗試還原上次使用的工作階段；如果原路徑已無法開啟，請依畫面錯誤訊息處理。

## 第一次提交

1. 在 `Changes` 選取變更檔案，視需要查看 Diff。
2. 按檔案旁的 `Stage`，或按 `Stage All`。
3. 確認變更出現在 `Staged`。
4. 在 **Commit message** 輸入訊息。
5. 按 `Commit`。Woo 只會提交 `Staged` 中的變更。

詳細操作與部分暫存方式請看 [本機變更](Local-Changes)。

