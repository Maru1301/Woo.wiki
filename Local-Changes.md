# 本機變更

按左側 `Changes`，檢視目前 Repository 的工作樹與索引。Woo 將檔案分成 `Staged`、`Unstaged`、`Untracked`；有未解決衝突時也會顯示 `Conflicted`。

> [Screenshot: Changes 畫面。顯示 Staged、Unstaged、Untracked 分組、檔案旁的 Stage/Unstage、右側 Diff 與底部 Commit 區。]

## 檔案 List / Tree

在 Changes 標題旁按 `List` 或 `Tree`。`List` 以檔名為主並顯示資料夾；`Tree` 依 Repository 內的資料夾階層排列。兩種模式呈現的是同一批 Git 變更，不會改變暫存狀態。

> [Screenshot: 同一批 Changes 的 List 與 Tree 模式。讓讀者看到檔名/路徑與資料夾階層的差別。]

## 查看檔案 Diff

點選 Staged、Unstaged 或 Untracked 中的檔案，右側會載入對應 Diff。新增與刪除以不同顏色呈現，旁邊顯示舊/新行號。二進位檔沒有文字 Diff；不適合部分暫存的檔案會提示使用整個檔案操作。

## Stage 與 Unstage 整個檔案

1. 在 `Unstaged` 或 `Untracked` 找到檔案，按旁邊的 `Stage`；也可以對檔案按右鍵選 `Stage`。
2. 檔案的暫存變更會出現在 `Staged`。
3. 要移出索引，在 `Staged` 按 `Unstage`，或從右鍵選單選 `Unstage`。

按 `Stage All` 可暫存目前適用的變更；按 `Unstage All` 可將已暫存變更移出索引。這些操作完成後，Woo 會更新 Changes。

## 只暫存部分 Hunk 或行

1. 在 `Unstaged` 選取文字檔，查看右側 Diff。
2. 按目標 Hunk 標題上的 `Stage Hunk`；或勾選同一個 Hunk 中的新增/刪除行，再按 `Stage Selected Lines`。
3. 在 `Staged` 選取檔案，可用 `Unstage Hunk` 或 `Unstage Selected Lines` 做反向操作。

也可對檔案按右鍵，選 `Stage selected lines…` 或 `Unstage selected lines…`，再到 Diff 中勾選行。選擇範圍限同一個 Hunk；Context 行不能單獨選取。操作後 Woo 會重新讀取狀態與 Diff。如果檔案在外部已改動、補丁不再適用，Woo 會顯示錯誤並要求重新查看 Diff。

> [Screenshot: 可部分暫存的文字 Diff。顯示 Stage Hunk、可勾選的變更行與 Stage Selected Lines。]

## 建立 Commit

1. 確認要提交的變更位於 `Staged`。
2. 在 **Commit message** 輸入非空白訊息；可輸入多行。
3. 按 `Commit`，或在訊息欄按 `Ctrl+Enter`（macOS 可用 `Command+Enter`）。
4. 完成後，Woo 會更新 Repository 狀態與 History。未暫存與未追蹤的變更不會因此自動加入 Commit。

若沒有 Staged 變更、訊息為空白，或 Git 拒絕 Commit，畫面會提供提示。Git Hooks 與使用者的 Git 設定仍會生效。

## 重新整理與衝突

Woo 會嘗試自動偵測外部檔案和 Git 變更。若狀態看起來過時，按 `Changes` 的 `Refresh`。衝突檔案請改到 [Merge 與衝突](Merge-and-Conflicts) 處理；一般部分暫存控制不適用於未解決衝突。

