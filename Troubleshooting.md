# 疑難排解

## Repository 無法開啟

確認所選路徑仍存在，且是可由 System Git 開啟的 Git Repository。從 Repository 分頁列的 `+` 重新選取路徑；Woo 會在新增畫面顯示錯誤。若原本已登記的 Repository 被移動或刪除，Workspace 紀錄不會因此刪除磁碟檔案，可移除舊登記後新增正確路徑。

## Changes 沒有更新

Woo 會嘗試自動偵測外部檔案與 Git 變更。若畫面仍過時，按 `Changes` 的 `Refresh`。若頂部出現 Auto refresh unavailable 的警示，請先用手動 Refresh；檢查 Repository 路徑是否仍可存取。

## History / Commit Graph 空白或載入失敗

新 Repository 若尚無 Commit，History 會顯示 `No commits yet`。若已有 Commit 卻出現錯誤，按 `Reload history` 或 History 頂部的 `Reload`。切換 Branch 或 Repository 後，Woo 會從新 HEAD 重新載入歷史。

## Diff 無法顯示或部分暫存失敗

二進位檔沒有文字 Diff；某些檔案類型也只能整檔 Stage/Unstage。大型 Diff 可能因安全限制無法載入。若檔案在查看 Diff 後被其他程式修改，部分暫存可能因內容已變動而失敗；回到 `Changes` 按 `Refresh`，重新選取檔案再確認變更。

## Commit 不能執行

確認至少有一筆變更在 `Staged`，且 Commit message 不是空白。若 Git Hooks、簽章設定或 Git 身分造成失敗，Woo 會在 Commit 區顯示 Git 診斷；可開啟 `Activity` 查看操作紀錄。未解決衝突或進行中的 Repository 操作也可能讓一般 Commit 暫時不可用。

## 無法切換 Branch 或執行 Merge / Rebase

Git 可能拒絕覆蓋本機未提交變更。先查看 `Changes`，自行選擇 Commit、Stash 或其他處理方式，再重試。Woo 不會自動丟棄變更。若已進入衝突狀態，請到 `Merge / Conflicts` 解決、繼續或中止目前操作。

## Fetch、Pull 或 Push 失敗

確認 Repository 已設定 Remote；Fetch 必須從下拉選單選擇 Remote。Pull 與 Push 使用 Git 目前 Branch、Upstream 與使用者設定，Woo 不會自動設定 Upstream 或 Force Push。查看頂部 Remote 操作區的錯誤，以及 `Activity` 中該次操作的診斷。認證、SSH 或網路問題仍由 System Git 與你的環境處理。

## 背景 Fetch 沒有立即發生

背景 Fetch 是目前啟用 Repository 的約 10 分鐘週期，不是在開啟時立即啟動。若有不相容的使用者操作，該次可能跳過。需要立即取得遠端更新時，使用頂部的手動 `Fetch`；結果可在 `Activity` 查看。

