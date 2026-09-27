# Commit Graph 與歷史

按左側 `History` 可以瀏覽目前 Repository 的 Commit。每列包含 Graph 節點與線條、Commit 摘要、縮短的 Hash、作者、日期及可用的 Ref 標籤。線條用來呈現父子關係、分支與合併；Merge Commit 可以有多個 Parent。

> [Screenshot: History 的 Commit Graph。選擇一段同時有分支、合併及 Ref 標籤的歷史，讓讀者看見線條與 Commit 列對齊。]

## 瀏覽較早的 Commit

向下捲動到清單底部附近時，Woo 會載入下一批 Commit。也可按清單下方的 `Load older`。載入時會顯示文字提示；若失敗，可按 `Reload history`，也可使用頂部的 `Reload` 重新載入 History。

Woo 不會在開啟 Repository 時一次載入完整歷史。沒有 Commit 的 Repository 會顯示 `No commits yet`。

## 選取 Commit

點選一列，右側的 [Commit 明細](Commit-Details) 會顯示該 Commit 的資料與變更檔案。對 Commit 列按滑鼠右鍵可開啟情境選單，執行目前可用的操作；停用的項目不可操作。

> [Screenshot: Commit 右鍵選單。截取已開啟選單及其中可用與停用的項目，避免誤以為所有項目都可執行。]

