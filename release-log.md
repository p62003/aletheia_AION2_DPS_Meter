# Changelog

<details>

<summary>English</summary>

## v9.4.4 (2026-09-10)

> This version does **not** require re-consenting to the upload terms (they remain at v2.3, unchanged from v9.4).
> This version **contains code changes** — please complete the update; swapping data files alone will not work.

### New Features
- **New Sanctuary: Snowfield of Lament** — The sanctuary dungeon added in the 2026-09-09 game update. This version registers 9 boss entities across its three difficulties — Triton the Returned and Deltras — with full boss detection and report grouping.

### Fixes
- **Fixed boss mode failing to activate in every dungeon after the 9/9 game update** — The 2026-09-09 update rearranged how NPC information is laid out inside game packets. The app kept reading from the old position, so **no NPC's identifier could be read at all**. Boss detection was left with no input, and the overlay never switched to the boss display in any dungeon. This version realigns to the new layout and tightens the detection conditions to reduce misreads.
- **Added 4 missing bosses in Chalice of Musphe** — The Guardian Swords (Left / Right) on Normal difficulty, plus Kaldrix's second entity on both Hard and Normal. Fighting these on Normal previously did not trigger boss mode.
- The boss database grew from 950 to **963**, and the NPC database from 6,626 to **6,639**.

### Included from v9.4.2 – v9.4.3 (neither was published here)
- **New dungeon: Consumed Deus Research Base** — An expedition dungeon with full boss detection and report grouping for its three bosses across Exploration, Conquest [Normal] and Conquest [Hard].
- **New dungeon: Noiran's Hidden Legacy** — A transcendence dungeon with all three bosses supported across all four grades.
- **46 boss clones and summoned entities added for the two new dungeons** — Some bosses split into clones mid-fight or summon entities that carry their own NPC identifiers. Only the main bosses had been registered, so damage landing on those entities was not recognised as a boss.
- **"Large" added to the overlay size options** — The right-click "Overlay Size" menu now offers Large alongside Normal and Mini. Both the window and the text scale up; Normal and Mini look exactly as before.
- **Two previously unrecognised bosses added** — Krao Seal Guardian in Krao Cave and Urugugu Wind Mage in Urugugu Canyon.

### Known Limitations
- **This fix has not been verified in-game** — It was regression-tested offline against real packet data from after the 9/9 update (before the fix no NPC identifier could be read at all; after it, identifiers read correctly and dungeon bosses were detected), and the packaged build was confirmed to launch. But no actual in-game combat test was performed on our side. **If boss mode still fails to activate after updating, please report the dungeon, difficulty and boss name.**
- **Names for Snowfield of Lament and its bosses are provisional** — They follow this app's existing naming conventions and have not been checked against the game's own localised names, so they may differ from what you see in game. **Boss detection, DPS calculation and report uploads are unaffected.** Please report any mismatch and it will be corrected in the next version.
- **The three difficulties of Snowfield of Lament are not labelled separately** — Bosses on all three difficulties are detected correctly, but report categories will not show a difficulty tag (which ID block maps to which difficulty is not yet confirmed).
- **Close the app manually after an update (not fixed in this version)** — Once the updater finishes downloading and closes, the DPS main program does not exit on its own. Close it manually and the new version launches automatically, **completing the update correctly**. This limitation has existed since v9.3.
- **Changing Windows display scaling may freeze or corrupt the app — please restart it** — Change detection and a restart prompt are in place, but Windows event-dispatch timing does not guarantee the prompt appears before the freeze. Close the app before changing display scaling.
- **A few reports may show a wrong gear score** — A known gear-score read anomaly (correct sometimes and wrong other times on the same character, with a constant wrong value) is under investigation. Combat data and DPS are unaffected.
- **Trial difficulty awaits field reports** — Trial data is in place (v9.3), but boss identification and report tagging still await user reports, as we cannot enter Trial content on our side.
- **Overlay not visible in Exclusive Fullscreen** — Exclusive Fullscreen bypasses the Windows DWM compositor, hiding all topmost overlays. Use Borderless / Windowed Fullscreen instead.
- **Combat details may be cut off on small screens at high scaling** — For example 1366×768 at 125%. Lower the display scaling or use a higher resolution.

</details>

<details>

<summary>繁體中文</summary>

## v9.4.4 (2026-09-10)

> 本版**不需重新同意**上傳條款（條款維持 v9.4 的 2.3，無變更）。
> 本版**含程式碼變更**，請務必完成更新，僅替換資料檔無效。

### 新功能
- **新增聖域「悲嘆的雪原」** — 2026-09-09 遊戲更新新增的聖域副本。本版收錄「歸還者特里頓」與「德爾特拉斯」共 9 筆 BOSS 實體，涵蓋三個難度，BOSS 識別與戰報分組皆已支援。

### 修正
- **修正 9/9 遊戲更新後所有副本都無法進入 BOSS 模式** — 遊戲在 2026-09-09 的更新中調整了 NPC 資訊在封包中的排列方式，本程式沿用舊有的讀取位置，導致**場上任何 NPC 的編號都讀不出來**。BOSS 判斷因此完全沒有輸入，浮窗在任何副本都不會切換到 BOSS 顯示。本版已對齊新的排列方式，並收緊辨識條件以降低誤讀。
- **補上「穆斯菲爾的聖杯」漏收的 4 筆 BOSS** — 普通難度的守護劍（左／右），以及凱德利斯在困難與普通兩個難度下的第二實體。此前在普通難度打這幾隻不會進入 BOSS 模式。
- BOSS 資料庫總數 950 → **963**，NPC 資料總數 6,626 → **6,639**。

### v9.4.2 – v9.4.3 的內容（這兩版未在此發布，一併列出）
- **新增副本「被蠶食的德烏斯研究基地」** — 遠征副本，三隻 BOSS 的探險／征服[普通]／征服[困難] 三個難度全部支援 BOSS 識別與戰報分組。
- **新增副本「諾伊蘭隱藏的遺產」** — 超越副本，三隻 BOSS 四個難度全部支援。
- **補上兩個新副本的 BOSS 分身與召喚實體共 46 筆** — 部分 BOSS 會在戰鬥中分裂出分身，或召喚出帶有獨立 NPC 編號的實體；先前只收錄了 BOSS 本體，打到這些實體時不會被辨識為 BOSS。
- **浮窗新增「放大尺寸」檔位** — 右鍵選單「浮窗尺寸」除原有的「標準」「迷你」外新增「放大」，視窗與文字一起放大；原有兩檔外觀完全不變。
- **補上兩隻先前未被識別的 BOSS** — 克勞洞穴的「克勞封印守護者」與烏努庫庫峽谷的「烏努庫庫風術士」。

### 已知限制
- **本版修正未經遊戲內實測** — 修正已用 9/9 更新後的真實封包資料做離線回歸（修正前完全讀不到 NPC 編號，修正後可正確讀出並辨識副本 BOSS），打包後也確認程式可正常啟動，但開發側未實際進入遊戲對戰驗證。**若更新後 BOSS 模式仍未啟動，請回報所在副本、難度與 BOSS 名稱。**
- **「悲嘆的雪原」的中文名稱與 BOSS 譯名待確認** — 這些名稱依本程式既有的譯名慣例推導，尚未與遊戲內的官方中文名稱核對，可能與遊戲內顯示不同。**不影響 BOSS 識別、DPS 計算或戰報上傳。** 若與遊戲內名稱不符請回報，下一版更正。
- **「悲嘆的雪原」三個難度目前不分開標示** — 三個難度的 BOSS 都會被正確辨識，但戰報分類中不會顯示難度標籤（哪一組對應哪個難度尚未確認）。
- **更新完成後需手動關閉主程式（本版未修復）** — 更新程式下載完成並關閉後，DPS 主程式不會自動退出，請手動關閉；關閉後新版本會自動啟動並完成更新，**更新結果正確**。此限制自 v9.3 起存在。
- **切換 Windows 顯示縮放比後可能卡死或顯示異常，請重新啟動本程式** — 已加入變更偵測與重啟提示，但 Windows 事件派發時機不保證提示能趕在卡死前彈出。切換縮放比前請先關閉本程式。
- **少數戰報的裝備評分可能顯示錯誤** — 已知有裝分讀取異常的個案（同一角色時對時錯、錯值固定），調查中；戰鬥數據與 DPS 不受影響。
- **試煉難度待用戶回報** — 試煉資料已就位（v9.3），但 BOSS 識別與戰報標記仍待用戶回報，開發側無法進入試煉內容。
- **獨佔全螢幕下浮窗無法顯示** — 獨佔全螢幕會繞過 Windows DWM 合成器，所有最上層浮窗都會被隱藏，請改用無邊框／視窗化全螢幕。
- **小螢幕高縮放比下戰鬥細節可能被裁切** — 例如 1366×768 搭配 125% 縮放。可降低顯示縮放比或改用較高解析度。

</details>

<details>

<summary>简体中文</summary>

## v9.4.4 (2026-09-10)

> 本版**不需重新同意**上传条款（条款维持 v9.4 的 2.3，无变更）。
> 本版**含代码变更**，请务必完成更新，仅替换数据档无效。

### 新功能
- **添加圣域「悲叹的雪原」** — 2026-09-09 游戏更新添加的圣域副本。本版收录「归还者特里顿」与「德尔特拉斯」共 9 笔 BOSS 实体，涵盖三个难度，BOSS 识别与战报分组皆已支持。

### 修正
- **修正 9/9 游戏更新后所有副本都无法进入 BOSS 模式** — 游戏在 2026-09-09 的更新中调整了 NPC 信息在封包中的排列方式，本程序沿用旧有的读取位置，导致**场上任何 NPC 的编号都读不出来**。BOSS 判断因此完全没有输入，浮窗在任何副本都不会切换到 BOSS 显示。本版已对齐新的排列方式，并收紧辨识条件以降低误读。
- **补上「穆斯菲尔的圣杯」漏收的 4 笔 BOSS** — 普通难度的守护剑（左／右），以及凯德利斯在困难与普通两个难度下的第二实体。此前在普通难度打这几只不会进入 BOSS 模式。
- BOSS 数据库总数 950 → **963**，NPC 数据总数 6,626 → **6,639**。

### v9.4.2 – v9.4.3 的内容（这两版未在此发布，一并列出）
- **添加副本「被蚕食的德乌斯研究基地」** — 远征副本，三只 BOSS 的探险／征服[普通]／征服[困难] 三个难度全部支持 BOSS 识别与战报分组。
- **添加副本「诺伊兰隐藏的遗产」** — 超越副本，三只 BOSS 四个难度全部支持。
- **补上两个新副本的 BOSS 分身与召唤实体共 46 笔** — 部分 BOSS 会在战斗中分裂出分身，或召唤出带有独立 NPC 编号的实体；先前只收录了 BOSS 本体，打到这些实体时不会被辨识为 BOSS。
- **浮窗添加「放大尺寸」档位** — 右键菜单「浮窗尺寸」除原有的「标准」「迷你」外添加「放大」，窗口与文本一起放大；原有两档外观完全不变。
- **补上两只先前未被识别的 BOSS** — 克劳洞穴的「克劳封印守护者」与乌努库库峡谷的「乌努库库风术士」。

### 已知限制
- **本版修正未经游戏内实测** — 修正已用 9/9 更新后的真实封包数据做脱机回归（修正前完全读不到 NPC 编号，修正后可正确读出并辨识副本 BOSS），打包后也确认程序可正常启动，但开发侧未实际进入游戏对战验证。**若更新后 BOSS 模式仍未启动，请回报所在副本、难度与 BOSS 名称。**
- **「悲叹的雪原」的中文名称与 BOSS 译名待确认** — 这些名称依本程序既有的译名惯例推导，尚未与游戏内的官方中文名称核对，可能与游戏内显示不同。**不影响 BOSS 识别、DPS 计算或战报上传。** 若与游戏内名称不符请回报，下一版更正。
- **「悲叹的雪原」三个难度目前不分开标示** — 三个难度的 BOSS 都会被正确辨识，但战报分类中不会显示难度标签（哪一组对应哪个难度尚未确认）。
- **更新完成后需手动关闭主程序（本版未修复）** — 更新程序下载完成并关闭后，DPS 主程序不会自动退出，请手动关闭；关闭后新版本会自动启动并完成更新，**更新结果正确**。此限制自 v9.3 起存在。
- **切换 Windows 显示缩放比后可能卡死或显示异常，请重新启动本程序** — 已加入变更侦测与重启提示，但 Windows 事件派发时机不保证提示能赶在卡死前弹出。切换缩放比前请先关闭本程序。
- **少数战报的装备评分可能显示错误** — 已知有装分读取异常的个案（同一角色时对时错、错值固定），调查中；战斗数据与 DPS 不受影响。
- **试炼难度待用户回报** — 试炼数据已就位（v9.3），但 BOSS 识别与战报标记仍待用户回报，开发侧无法进入试炼内容。
- **独占全屏幕下浮窗无法显示** — 独占全屏幕会绕过 Windows DWM 合成器，所有最上层浮窗都会被隐藏，请改用无边框／窗口化全屏幕。
- **小屏幕高缩放比下战斗细节可能被裁切** — 例如 1366×768 搭配 125% 缩放。可降低显示缩放比或改用较高分辨率。

</details>
