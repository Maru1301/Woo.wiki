# Merge 與衝突

按左側 `Merge / Conflicts` 可開始將另一個 Local Branch 合併進目前 Branch，或將目前 Branch Rebase 到另一個 Local Branch。若 Merge、Rebase、Cherry-pick 或 Revert 已在進行中，這裡會顯示目前操作與未解決檔案。Woo 也會重新讀取在外部 Git 工具開始的操作狀態。

> [Screenshot: Merge / Conflicts 的一般狀態。顯示 Merge 與 Rebase 的 Local Branch 選單和執行按鈕。]

## 開始 Merge 或 Rebase

1. 先確認目前 Repository 與 Branch。
2. 在 `Merge / Conflicts` 的對應選單中選另一個 Local Branch。
3. 按 `Merge` 或 `Rebase`。
4. 查看完成訊息，或依畫面指示處理衝突。

Woo 不會自動丟棄本機變更來促成操作。Git 若拒絕開始，畫面會顯示原因。

## 查看與解決衝突

1. 在 **Conflicted files** 點選檔案。
2. 查看 `Ours`、`Theirs`、`Base`（若該一方存在）及 `Working copy`。
3. 選擇解法：
   - 按 `Use ours and stage` 或 `Use theirs and stage`，以整檔其中一方取代工作檔並暫存。
   - 在可編輯的文字 `Working copy` 中修改內容，按 `Save working copy`，再按 `Stage resolved file`。
   - 若正確結果應是刪除檔案，按 `Resolve as deleted`，再按 `Confirm delete and stage`。
4. 逐一處理所有未解決檔案。

選一方會取代目前工作檔並 Stage，請先確認是否要保留手動編輯。Rebase 時，`Ours` 是目標 Branch 加上已重播的 Commit，`Theirs` 是目前正在重播的 Commit；畫面會顯示這項提醒。二進位、非一般檔案或超過文字內容限制的檔案不能在文字編輯區處理，可選整檔一方或在外部處理後回到 Woo 重新整理。

> [Screenshot: 有文字衝突的檔案。顯示 Ours/Theirs/Base、Working copy 編輯區、Use side、Save working copy 與 Stage resolved file。]

## 完成或中止 Merge

當所有衝突都已 Stage，檢查畫面中的 **Merge commit message**，按 `Complete merge`。要中止，按 `Abort merge`，再按 `Confirm abort (discard resolutions)`。中止可能丟棄目前合併過程中的解決內容，請先確認。

Fast-forward 或已是最新時可能不需要建立 Merge Commit。

## 繼續或中止 Rebase、Cherry-pick、Revert

解決並 Stage 所有衝突後，按 `Continue`。Git 可能在下一筆 Commit 再次停止，請重複解決步驟。要中止，按對應的 `Abort ...`，再確認。Rebase 另可按 `Skip current commit` 並再次確認，略過目前重播的 Commit。

衝突是否已解決以 Git 的暫存狀態為準。若你在 Woo 外部編輯或完成操作，Woo 會嘗試自動更新；必要時可回 `Changes` 按 `Refresh`。

