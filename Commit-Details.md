# Commit 明細與 Diff

在 `History` 點選 Commit 後，明細窗格會顯示 Subject、完整 Hash、Parents、Author、Date 和 Refs。Root Commit 會標示沒有 Parent。選取 Commit 不會立即下載所有檔案的完整 Diff。

> [Screenshot: 選取 Commit 後的明細。包含基本資訊、Changed files 清單及已選取檔案的 Diff。]

## 查看 Commit 的檔案變更

1. 在 `History` 點選一筆 Commit。
2. 在 **Changed files** 中選擇 `List` 或 `Tree`。
3. 點選檔案，查看下方的文字 Diff。

`List` 顯示檔名及所在資料夾；`Tree` 顯示資料夾階層。這裡的模式與 `Changes` 中的檔案模式分開選擇。

對 Merge Commit，Woo 的變更檔案與 Diff 是**相對第一個 Parent** 顯示；Root Commit 則與空樹比較。二進位檔不顯示文字 Diff。若 Diff 無法載入，明細區會顯示錯誤。

## Commit 右鍵操作

對歷史列按滑鼠右鍵，可從情境選單使用適用的 `Create tag here…`、`Cherry-pick`、`Revert`、`Reset current branch to here…` 與 `Copy commit hash`。`Create branch here…` 只在所選 Commit 正是目前 HEAD 時可用；`Rebase current branch onto here…` 只在另一個 Local Branch 正好指向該 Commit 時可用。Merge Commit 的 Cherry-pick / Revert 在此選單停用。

詳細步驟與安全事項見 [Git 操作](Git-Operations)。

