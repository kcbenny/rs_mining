# OSRS Mining 視覺自動化原型

以 OpenCV 和狀態機辨識礦石，並參考 [cow_bot](../cow_fight/cow_bot/README_COW.md) 的路線引擎。自動化可能違反遊戲規章；本專案需要人工監督，尚未完成採礦、銀行往返的實機驗收。

故障原因與修正方法見 [故障知識](./TROUBLESHOOTING.md)。

## 目前限制

- 銀行步行直接依賴同一上層目錄的 `cow_fight\cow_bot` 程式及其現有 UI 模板。cow 引擎要求 Windows、最大化 OSRS、1920×1080 桌面及相符介面；不可把牛場路線當作礦場路線。
- `BANK_WALK` 必須指定採礦地點自己的路線與小地圖校準；舊的固定小地圖座標、單一色塊及模板導航不再用於銀行往返。路線不確定或存倉失敗會停止，不自動重試或要求重錄。
- 獨立路線引擎會檢查位置及移動、驗證銀行介面和存倉按鈕、確認連續兩次背包全空並確認關閉銀行。`Deposit inventory` 會存入**所有**背包物品，包括工具；有 `keep_slots` 時拒絕執行。
- `DEPOSIT_BOX` 尚未接入經驗證的存款箱流程，執行時會拒絕。`SHIFT_DROP` 保留原本行為，但不具備 cow 路線引擎的輸入守衛；不可無人看管。
- 預設的礦石、背包和 ROI 參數未經實機驗證。顏色候選點不等於已確認的礦石；背景或遮擋可能導致誤判。
- `varrock_east_copper_bank` 使用獨立的 1920×1080 畫面及銅礦 hover 字形參考。候選礦石須經多次核對 `Mine Copper rocks` 才點擊；候選不符時會試其他候選，不確定或背包不可讀時停止。此設定尚未完成實機採礦及完整銀行循環驗證。
- 已驗證採礦模式會等待連續兩次讀到相同的背包格數增加才轉礦；不以畫面動作或閒置 watchdog 判斷已挖完。銅礦設定最多等待 60 秒，仍未確認便停止，不自動點另一粒礦。格數增加不等於識別了銅礦，手動更改背包或畫面辨識錯誤仍可能造成誤判。
- `varrock_east_tin_bank` 依一張錫礦截圖建立顏色樣本和 `Mine Tin rocks` hover 參考，沿用 Varrock East 銅礦的銀行路線及 60 秒安全停止。顏色候選並非已確認的礦石，錫礦位置的路線起點及完整採礦／銀行循環尚未實機驗證；守衛不接受時須停止，不要強行點擊。

## 不操作遊戲的測試

在 `mining` 目錄執行：

```powershell
python -m unittest discover -s tests -v
python main.py --list-presets
python tools\inspect_media.py --preset varrock_east_iron_drop --image "畫面.png"
python tools\inspect_media.py --preset varrock_east_iron_drop --video "錄影.mp4" --sample-every 30
python main.py --preset varrock_east_iron_drop --debug-preview
python main.py --preset varrock_east_iron_drop --dry-run
```

圖片／影片須與設定的視窗座標及尺寸一致；不會自動縮放或換算畫面。`ore_candidate` 和 `occupied_slots` 只是辨識結果。影片回放及 dry-run 不會模擬遊戲回應，也不能證明實機路線或存倉成功；滿包後 dry-run 的銀行策略會停止。

例如，檢查原尺寸銅礦截圖：

```powershell
python tools\inspect_media.py --preset varrock_east_copper_bank --image copper_hover_capture.png
```

此設定需要原尺寸完整畫面與可辨識的背包面板，否則會報錯；`ore_candidate` 仍須通過實際 hover 核對，不能當成已確認的點擊位置。此模式不能使用 `--region` 或 `--debug-preview`。

## 銀行路線準備

只有在要為新礦場建立路線時才需要以下步驟；不要因小幅偏移便重錄整條路線。先保留原路線，嘗試已驗證的附近恢復；無法確認便停止。如真的需要重新校準，先準備標示起點和目的地的提示圖。

1. 初次使用時，從 cow 專案複製 UI 模板到獨立的 `route_profile`，不改動 cow 原有設定：

   ```powershell
   python tools\route.py init-profile
   ```

   此命令不會覆寫已存在的 `route_profile`。複製模板不等於驗證與目前客戶端配置相符。

2. 手動記錄由礦場到銀行及回礦場的路線，再設定小地圖。錄製／校準只截圖和記錄，不會操作遊戲。用 `--preset` 指定地點，提示會顯示設定檔中的地點名稱；不指定則顯示「礦場」，不會自動偵測遊戲內位置。路線檔內部沿用 `to_cows` 欄位代表返回礦場。

   ```powershell
   python tools\route.py record --route routes\varrock_east.json --preset varrock_east_iron_bank
   python tools\route.py calibrate-minimap --route routes\varrock_east.json --preset varrock_east_iron_bank
   python tools\route.py inspect --route routes\varrock_east.json
   ```

   若錄製中斷，用相同路線檔案重新執行 `record` 即可續錄；已完成的步驟會保留，未完成的步驟須繼續完成。`--preset` 只改變提示名稱，不改動路線資料。起點截圖可可靠辨識 `Walk here` 時會自動確認；其他動作或辨識不確定時仍需手動輸入並通過核對。

   離線 `inspect` 只檢查路線結構和必要檔案，不能證明路線可通行。校準流程須人工確認所選地形及安全區域；不要將圖中選點當作跨畫面的固定有效範圍。

3. 把 `navigation_params.verified_route` 設為 `routes\\varrock_east.json`（JSON 字串中的反斜線需寫兩次）。路線檔放在 `mining\routes`；銀行策略的 `keep_slots` 必須為 `[]`。

## 分階段實機測試

**ALERT：以下命令會控制遊戲。** 先確認人物位置和畫面、手動清除可能誤存的物品，並準備好後才執行。倒數期間切回最大化 OSRS；路線執行期間不要移動滑鼠，有異常按 **F8**。路線測試只走選定方向，不會自動存倉；去銀行最後一步會開銀行。

```powershell
python tools\route.py test-route --route routes\varrock_east.json --direction to_bank --live
```

確認去程結果、手動處理和關閉銀行後，才從已記錄的銀行端起點測試回程：

```powershell
python tools\route.py test-route --route routes\varrock_east.json --direction to_mine --live
```

如兩段已確認，亦可從礦場起點測試完整銀行循環：

```powershell
python tools\route.py test-bank-cycle --route routes\varrock_east.json --live
```

此命令會走到銀行、存入背包全部物品並返回礦場，但不會開始採礦。它要求背包內有物品，並會存入工具；請事先確認裝備及內容。

完成兩段的人工驗證後，才考慮在監督下執行完整採礦。指令必須明確加 `--live`，並至少倒數五秒：

```powershell
python main.py --preset varrock_east_copper_bank --live
```

錫礦設定可用同樣方式啟動：

```powershell
python main.py --preset varrock_east_tin_bank --live
```

在錄製時的礦場、最大化 1920×1080 畫面及相同視角啟動。先裝備礦鎬並確認背包內容；`Deposit inventory` 會存入全部背包物品。程式會嘗試在可確認時開啟背包，滿包後走銀行、存倉、回礦場並繼續搜尋；任何步驟無法確認便停止。此流程尚未實機驗收。

銅礦銀行模式可按 `F8`、`Ctrl+C` 或將滑鼠移到螢幕左上角停止；其他採礦模式以 `Ctrl+C` 或 PyAutoGUI failsafe 停止。事件及畫面保存在 `route_runs`；保存的軌跡不代表已驗證路線。
