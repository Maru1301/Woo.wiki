# Workspace 與 Repository

Workspace 是整理本機 Repository 的清單；它不改動 Git 資料。Woo 一次只啟用一個 Repository。

> [Screenshot: 展開頂部 Workspace 選單。顯示 Workspace 下拉選擇、新增/重新命名/刪除欄位，以及已登記 Repository 的選取與 Remove 按鈕。]

## 建立 Workspace

1. 按頂部 `Workspace`。
2. 在 **New workspace name** 輸入名稱。
3. 按 `Create workspace`，或在欄位中按 Enter。

## 切換或重新命名 Workspace

- **切換**：展開 `Workspace`，在 **Active workspace** 選擇目標 Workspace。頂部分頁會換成該 Workspace 登記的 Repository。
- **重新命名**：展開 `Workspace`，在 **Rename workspace** 輸入新名稱，按 `Rename`。

## 刪除 Workspace

1. 切換到要刪除的 Workspace。
2. 在 `Workspace` 選單按 `Delete workspace`。
3. 在確認視窗確認。

此操作移除 Woo 的 Workspace 設定，不會刪除磁碟上的 Git Repository。

## 新增 Repository

1. 確認目前 Workspace 正確。
2. 按 Repository 分頁列的 `+`。
3. 輸入路徑或按 `Browse…` 選取 Git Repository 資料夾。
4. 按 `Add and open`。

Woo 會驗證路徑。若加入已登記的 Repository 或無效路徑，依畫面上的錯誤訊息處理。

## 切換或移除 Repository

- **切換**：按頂部對應的 Repository 分頁；也可以在 `Workspace` 選單中按 Repository 名稱。
- **移除登記**：在 `Workspace` 選單中找到 Repository，按 `Remove` 並確認。這只會移除 Woo 的登記，不會刪除磁碟上的檔案。

切換後 Woo 會載入新 Repository 的狀態、Branch 與 History，原 Repository 的選取內容不再當成目前內容。

