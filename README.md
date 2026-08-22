# 《龍胤立志傳》LongYin Mods Suite

這是適用於 Steam 版《龍胤立志傳》（App 3202030）的九合一 Mod 套件。發布版提供離線安裝程式；公開 GitHub repository 只提供下載成品，原始碼 repository 維持 private。

目前套件版本為 `1.1.0`，實機驗證的 `GameAssembly.dll` PE timestamp 為 `0x6A82DFC4`，搭配官方 MelonLoader `0.7.3`。遊戲更新後若 timestamp 不同，安裝程式會要求再次確認，並不代表新版本已驗證。

## 下載與安裝

GitHub Release 網址：https://github.com/chunghsintseng-blip/LongYin-Mods/releases/tag/v1.1.0

- 一般玩家：下載 `LongYin-Mods-Setup-v1.1.0.exe`，關閉遊戲後執行，並指定含有 `LongYinLiZhiZhuan.exe`、`LongYinLiZhiZhuan_Data`、`GameAssembly.dll` 的遊戲根目錄。安裝程式會在缺少時一併安裝 MelonLoader 0.7.3。
- 不要和 BepInEx 混用。偵測到 `BepInEx` 或 `winhttp.dll` 時，安裝程式會停止，不會自行刪除既有 loader。

首版安裝程式未做程式碼簽章，Windows SmartScreen 可能顯示警告。請只從本專案的 GitHub Release 下載，並依同一頁的 `SHA256SUMS.txt` 核對 SHA-256。

```powershell
Get-FileHash .\LongYin-Mods-Setup-v1.1.0.exe -Algorithm SHA256
```

## v1.1.0 主要更新

- 萬寶閣新增無限演武場，可選模擬／實戰、五檔難度與 1–10 名敵人；實戰按難度與人數收費並發放銀錢、聲望、物品及隕鐵。
- NPC 互動新增人物名錄「千里傳音」；探索工具新增可開關、可調整門檻的神秘石碑潛力提升。
- `LongYin.TianGongTweaks.dll` 更名為 `LongYin.SwordPoolTweaks.dll`，加入解除每月拆解上限及超過三項素質時隨機抽取三項的功能。
- `LongYin.TreasureProcurement.dll` 更名為 `LongYin.ShopStorageTweaks.dll`，加入私人倉庫秘笈整理及不扣玩家銀錢的商店資金挹注。
- 修正偽裝身分參加門派會議後可能卡住、演武安全分身殘留與特殊 NPC 頭像／立繪錯誤等問題。

## 九個 Mod

| Mod | 版本 | 摘要 |
|---|---:|---|
| `LongYin.RareTradeShop` | 2.22.30 | 萬寶閣：商店、情報、鑑定、秘笈福袋、門派與江湖混合無限演武場、偽裝、重置與輪迴寶庫；演武勝利依敵人難度與人數獲得隕鐵，並以圖示與銀錢、聲望並排顯示於結算畫面；無論勝敗都會推進一日。 |
| `LongYin.KungFuMastery` | 1.5.5 | 武學修習上限、溢出經驗與潛力保底。 |
| `LongYin.LifeSkillMastery` | 1.1.3 | 生活技藝潛力上限與九項保底。 |
| `LongYin.FriendInteract` | 1.3.0 | 人物名錄千里傳音，並放寬 NPC 互動、送禮、辯論、交易及傳授限制。 |
| `LongYin.ExploreTools` | 1.3.2 | 探索清霧、耐力恢復、隕鐵採集及可開關、可調整門檻的神秘石碑潛力提升。 |
| `LongYin.SwordPoolTweaks` | 1.2.0 | 劍池隕鐵顯示、固定強化耗時與裝備拆解優化。 |
| `LongYin.BookTranscribe` | 1.3.0 | 秘笈抄錄品質與私宅編纂擴充。 |
| `LongYin.ShopStorageTweaks` | 2.1.3 | 商店「珍寶收購」按鈕會將可獲利珍寶加入原生交易欄；原固定位置的「資金挹注」按鈕由系統直接增加商店資金，預設每次 50000 且不扣玩家銀錢，並將探針確認的商店 `AreaDiscount`「治安＋數值」顯示整組向右移動；私人倉庫「秘笈整理」按鈕只會將同武學的重複秘笈加入原生取出欄，保留倉庫顯示順序中第一本最高品質副本，仍須玩家在原生介面確認才會領出。自動化驗證已完成，遊戲內驗證待使用者回報；珍寶收購使用情境與社群 SmartTrade 有重疊。 |
| `LongYin.HorseTamer` | 1.0.3 | 馴服度、馬力、衝刺與移動消耗優化。 |

九個 Mod 均已完成自動化驗證。v1.1.0 的無限演武主要流程、安全分身顯示與重試清理、難度／獎勵／隕鐵結算、偽裝門派會議、人物名錄千里傳音、神秘石碑門檻、劍池拆解、秘笈整理、資金挹注及管理器掛載均已完成遊戲內實機驗收。正式發布候選安裝檔另須通過安裝、升級、停用狀態保留與解除安裝的自動化生命週期測試。

## 更新、移除與疑難排解

新版安裝程式可直接覆蓋更新。升級時會將舊 `LongYin.TianGongTweaks.dll`／`LongYin.TreasureProcurement.dll` 遷移為新版 DLL；已停用至 `Mods.disabled` 的對應 Mod 會保持停用。若同一 Mod 同時出現在啟用與停用目錄，安裝程式會停止並要求先排除衝突。解除安裝只移除本套件的九個 DLL、管理器與說明文件；MelonLoader、設定、存檔、紀錄、其他 Mod 與 sidecar 資料都會保留。

回報問題時請附上遊戲目錄下的 `MelonLoader\Latest.log`。安裝問題另附 `%TEMP%` 中最新的 `Setup Log *.txt`，並註明遊戲版本與安裝方式。

## 授權

LongYin 原創程式碼採 MIT License。MelonLoader 及其元件依安裝包內 `LongYinMods\ThirdPartyNotices` 所附授權與聲明為準。
