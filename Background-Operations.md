# 背景作業與 Activity

Woo 會觀察目前啟用的 Repository。若你在編輯器或終端機中修改檔案、執行 Git 操作、切換 Branch，Woo 會嘗試自動重新讀取受影響的狀態。檔案事件只是更新提示，畫面最後仍以 Git 讀到的狀態為準。

## 背景 Fetch

目前啟用的 Repository 約每 10 分鐘嘗試一次背景 Fetch；剛開啟 Repository 時不會立即因此 Fetch。切換 Repository 後，計時會跟著新的 Repository。背景 Fetch 不會對所有 Workspace 中的 Repository 同時執行；若與使用者操作衝突，該次可能跳過。

背景 Fetch 使用已設定的 System Git 與 Remote，不會自動 Pull 或 Push。若失敗，不會跳出反覆打斷你的視窗；可在 Activity 查看結果。
若目前 Repository 沒有設定 Remote，Woo 會略過背景 Fetch。

## 查看 Activity

1. 按頂部 `Activity`。
2. 在篩選器選 `All`、`User` 或 `Background`。
3. 查看操作類型、來源、狀態、Repository、時間、執行時長及可能顯示的錯誤資訊。

Activity 是最近的操作紀錄，不是執行 Git 指令的入口。此紀錄保存在目前執行中的應用程式記憶體內，數量有上限；不要將它當作永久審計紀錄。

> [Screenshot: 頂部 Activity 彈出視窗。顯示 User 與 Background 操作、狀態、時間、篩選器，以及一筆可辨識的失敗診斷。]

## 手動重新整理

若檔案變更沒有立即出現在畫面上，先到 `Changes` 按 `Refresh`。若自動重新整理無法啟動，Woo 會在 Repository 畫面顯示警示；此時仍可用手動 Refresh。
