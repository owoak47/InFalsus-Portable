# In Falsus 可攜模組包

非官方 Windows x64 測試版，包含粒子庫存提示、精通配置與本機求解、自動配卡，以及歌曲粒子循環。

> **使用前請閱讀 [免責聲明](DISCLAIMER.zh-TW.txt)，並備份存檔。**
> 本版僅針對 **In Falsus 1.0.6b** 的既有相容性資料發佈，2026-11-30 加入聲明不代表已支援當日最新遊戲版本。
> 自動演奏、背景循環、特效與成績保護仍有未完成的遊戲內驗證，不保證完全不留成績或其他紀錄。

## 下載

前往 [Releases](https://github.com/owoak47/InFalsus-Portable/releases) 下載 **InFalsus-Portable-0.5.11-disclaimer.zip**，並用同頁的 `SHA256SUMS.txt` 核對檔案。
請下載 Release 的 ZIP 附件；GitHub 自動產生的 Source code ZIP 只包含此儲存庫的發佈說明。

## 安裝

1. 關閉遊戲，先備份存檔與舊模組。
2. 將 ZIP 的**全部內容**解壓到 `infalsus.exe` 所在資料夾，保留 `BepInEx`、`dotnet`、`winhttp.dll` 與 `doorstop_config.ini` 的相對位置。
3. 舊版升級時備份四個同名模組資料夾，再換成本包版本，避免載入重複的 DLL。
4. 執行 `檢查安裝.cmd`，確認檔案完整與遊戲版本，再正常開啟遊戲。
5. BepInEx 首次初始化可能需要連線下載 Unity 支援程式庫並產生互通程序集，請等候完成。

不需要另裝 Python、Anaconda、OR-Tools 或 .NET SDK。`LocalSolver/Worker/_internal` 是必要檔案，請完整保留。

## 包含內容

| 項目 | 版本／用途 |
| --- | --- |
| ParticleNeeds | 0.5.11，庫存、精通攻略／投影／擺放、本機計算與配卡 |
| ParticleFarm | 0.2.2，歌曲粒子循環測試版 |
| BepInEx IL2CPP x64 | 6.0.755，模組載入環境 |
| ParticleFusion／SkillSelection | 1.0.1，各自原作者的模組 |
| 獨立求解程式 | 封裝 Python 與 OR-Tools，使用套件內相對路徑 |

## 快捷鍵

| 按鍵 | 功能 |
| --- | --- |
| F5 | 精通攻略、投影、原生擺放與本機計算 |
| F7 | 粒子庫存提示 |
| F8 | 依屬性與綜合攻防產生配卡提案 |
| F9 | 製作推薦配置 |
| F2 | 啟用／停止歌曲循環；第一局由玩家自行選曲開始 |
| Shift+F2 | 設定循環局數／不限次數 |
| F11 | 停止自動操作 |

## 驗證與限制

原可攜版於 2026-10-16 完成 28 項求解測試、中文／空白路徑搬移測試、單／多核心啟動測試及完整遊戲資料的求解與配置核對。測試時 PATH 不含 Python 或 Conda。
本次僅補充聲明與發佈文件；原模組、求解程式及資料的位元組保持不變，並重新檢查 ZIP、檔案清單與 SHA-256。
未在下載者的電腦或更新後的遊戲版本逐一實測。計算只涵蓋既有規則模型，限時找不到解或模型內無解不代表遊戲一定無解。
分享包沒有附帶作者存檔、庫存快照、帳號憑證、成績清理候選或個人模組設定。

## 第三方來源與授權

- [BepInEx](https://github.com/BepInEx/BepInEx)／[BepInExPack IL2CPP](https://thunderstore.io/package/download/BepInEx/BepInExPack_IL2CPP/6.0.755/)
- ParticleFusion／SkillSelection：原套件說明與來源收錄於 ZIP 的 `THIRD_PARTY`，可由 [In Falsus Thunderstore 社群](https://thunderstore.io/c/in-falsus/) 查詢。
- [OR-Tools](https://github.com/google/or-tools) 及其他執行依賴：版本與可取得的授權文件收錄於 `THIRD_PARTY`。
- 攻略資料來源包含 [In Falsus Wiki](https://wikiwiki.jp/infalsus/) 與 [InFalsusCalc](https://mengleifudge.github.io/InFalsusCalc/)，詳見資料的來源欄位。

各項第三方內容保留各自權利與授權；本儲存庫及免責聲明不替第三方內容重新授權。
問題回報請附版本與必要日誌，公開前先遮蔽帳號及個人路徑。
