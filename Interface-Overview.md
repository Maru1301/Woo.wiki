# 介面導覽

Woo 的畫面由頂部工具列、Repository 分頁、左側導覽、主要工作區與底部狀態列組成。

> [Screenshot: History 主畫面。標示頂部工具列、Workspace 選擇器、Repository 分頁、左側導覽、Commit Graph、Commit 明細與底部狀態列。]

## 頂部工具列

- **Workspace**：切換、建立、重新命名及刪除 Workspace；選取或移除已登記的 Repository。
- **Fetch / Pull / Push**：對目前 Repository 執行遠端操作。Fetch 可選 Remote；Pull 與 Push 使用目前 Repository 的 Git 設定。
- **Activity**：查看操作紀錄，並以 All、User、Background 篩選。
- **Settings**：切換明細窗格位置與大小預設。

## Repository 分頁

分頁列列出目前 Workspace 的 Repository。點選分頁會切換目前開啟的 Repository；右側 `+` 會開啟新增 Repository 畫面。分頁上目前可能顯示變更提示。這些分頁不是同時載入多個 Git 工作階段。

## 左側導覽

- **Changes**：本機變更、檔案 Diff、Stage / Unstage、部分暫存及 Commit。
- **History**：Commit 清單、Graph、Commit 明細和 Commit Diff。
- **References**：列出 Local 與 Remote tracking Branch；可由 Local Branch 入口切換分支。
- **Branches / Tags / Stashes**：各自的管理畫面。
- **Merge / Conflicts**：開始 Merge 或 Rebase；處理進行中的 Merge、Rebase、Cherry-pick、Revert 與衝突。

`Changes` 和 `History` 是兩個可切換的主要檢視，不會在同一長頁面上下堆疊。

## 主要工作區

在 `History`，左側是可捲動的 Commit Graph 與清單，選取 Commit 後右側顯示明細、變更檔案及選取檔案的 Diff。在 `Changes`，一側是檔案分組和提交區，另一側顯示目前選取檔案的 Diff。

本機變更檔案與 Commit 變更檔案各有獨立的 `List` / `Tree` 切換。`List` 以檔名為主、資料夾為副資訊；`Tree` 依資料夾階層顯示。

## 底部狀態列

顯示目前 Branch（或 Detached HEAD）、變更數，以及目前操作文字或 `Ready`。背景 Fetch 的詳細結果請開啟 `Activity` 查看。

## 版面配置

在頂部按 `Settings`，可為 **History** 的 Commit 明細選 `Right` 或 `Bottom` 位置，以及 `Balanced`、`History focused`、`Detail focused` 大小預設。`Changes` 的檔案與 Diff 仍使用自己的固定配置。
