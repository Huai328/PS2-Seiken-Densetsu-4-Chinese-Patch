# PS2-Seiken-Densetsu-4-Chinese-Patch
PS2《聖劍傳說4》（SLPM-66576）繁體中文／~簡體中文版 v1.0~ 中文化補丁
# PS2《聖劍傳說4》（聖剣伝説4 / Dawn of Mana）繁體中文／~~簡體中文版 v1.0~~

本專案為 PlayStation 2 動作冒險遊戲《聖劍傳說4》（日版編號：`SLPM-66576`）之**雙語完整中文化補丁**（提供**臺灣正體中文版**與**~~簡體中文版~~**兩個獨立補丁包），採用輕量化 `.xdelta` 差異補丁形式發布（補丁包僅約 700 KB）。

已有同好發布簡體中文版，為尊重同好故本專案僅提供臺灣正體中文版【簡體版補丁已移除】
---

## ✨ 中文化特色

1. **全文本 100% 中文化（14,218 筆非空文本）**
   - 完整翻譯全遊戲劇情對話、過場字幕、系統選單、任務提示、道具與技能說明。
   - **繁體中文版**：嚴格遵循臺灣正體中文用語習慣，專有名詞與各國設定（法・迪爾大陸、大樹的木靈等）統一考據校訂。
   - ~~**簡體中文版**：採用規範簡體字與專屬詞彙校訂，字型採用清晰易讀的微軟雅黑 Bold。~~
   - 針對過場動畫（Cinematics）長句手動調整斷行，徹底消除畫面底部遮罩裁切字幕的問題。
2. **動態字形快取技術（零讀碟延遲）**
   - 克服 PS2 GS VRAM 容量上限，分別完整收錄 **1,735 個繁體不重複字形** 與 ~~**1,708 個簡體不重複字形**。~~
   - 實作 **LZ ＋ 全域靜態 Huffman 分塊壓縮** 打包技術，開機時一次性載入保留記憶體（僅約 0.2 秒），遊戲全程零額外讀碟延遲。
   - 動態同步跑馬燈捲動寬度表，長譯文捲動順暢零重疊。
3. **UI 貼圖與標題大 Logo 精修**
   - 全面中文化系統按鈕提示貼圖（是／否／返回／裝備／卸下／選擇／購買／恢復預設／變更難度等；~~簡體版額外重繪「决定／设定」~~）。
   - 精修全章節標題大 Logo（**「聖劍傳說4 瑪娜黎明」**／~~**「圣剑传说4 玛娜黎明」**~~）並加入製作人署名 `kaqhahk`。
4. **記憶卡存檔完全互通**
   - 繁體中文版與~~簡體中文版~~之記憶卡存檔（Memory Card）完全相容互通。

---

## 🧪 目前實測項目

- [x] **開機與標題畫面**：片頭動畫、全章節標題大 Logo 與製作人署名顯示正常。
- [x] **系統選單與介面貼圖**：主選單、設定介面、系統按鈕提示貼圖顯示清晰。
- [x] **字庫與渲染穩定度**：動態字形快取運作正常，無缺字（無「※」符號）或亂碼。
- [x] **字幕與跑馬燈排版**：跑馬燈長句捲動無重疊，過場動畫字幕無底部遮罩裁切。
- [x] **記憶卡存檔互通**：繁體中文版與~~簡體中文版~~存檔讀取與寫入互通正常。
- [x] **光碟結構完整性**：全碟 24 個檔案 LBA 100% 零偏移，嚴格鎖定原版容量。
- [ ] **全章節通關測試**：全文本 14,218 筆雖已完成 100% 翻譯與自動化控制碼健檢，但作者目前尚未實機全破通關，歡迎玩家遊玩並依下方規範回報通關過程中的問題！

---

## 🔍 檔案校驗資訊（SHA-1）

### 1. 日版原始光碟規格（套用補丁前請務必核對）
> ⚠️ **嚴格防呆提醒**：本補丁**僅限使用標準 Redump 日版原始 ISO**。若使用美版（`SLUS-21574`）、網路流傳之二創修改版、預打補丁版或壓縮精簡版（`.cso` / `.chd`），將導致補丁套用失敗或遊戲崩潰。

- **標準原始檔名**：`Seiken Densetsu 4 (Japan).iso`
- **檔案大小**：`3,516,530,688` Bytes
- **SHA-1**：`5DB8DE21202FA4DB1D6288C25219929AB3005ED9`
- **光碟內 `SYSTEM.CNF` 原始內容**：
  ```ini
  BOOT2 = cdrom0:\SLPM_665.76;1
  VER = 1.02
  VMODE = NTSC
  ```

### 2. 發布檔案與成品 ISO 校驗表

| 版本 | 檔案名稱 | 檔案大小 | SHA-1 校驗碼 |
| :--- | :--- | :--- | :--- |
| **繁體中文發布包** | `SD4_TW_v1.0_Patch.zip` | `714,809` Bytes | `DA54060B60B9EF2D81E9DC00F477A2DC19B63811` |
| **繁體中文補丁檔** | `SD4_TW_v1.0.xdelta` | `723,802` Bytes | `939FFDED140FBB4585D5895E3F3A61E1DBD0245E` |
| **繁體中文說明檔** | `README_TW.txt` | `5,301` Bytes | `C108E22FB97EB3C3754E97CA2D677EAAD9D241B0` |
| **繁體中文成品 ISO** | `SD4_TW_v1.0_full.iso` | `3,516,530,688` Bytes | `569D862AB65BCBE39F27ED7A86F07D5B14F06844` |
| ~~**簡體中文發布包**~~ | ~~`SD4_CN_v1.0_Patch.zip`~~ | ~~`721,440` Bytes~~ | ~~`A0F40540D401E4688C179563EAC7B5127AA13336`~~ |
| ~~**簡體中文補丁檔**~~ | ~~`SD4_CN_v1.0.xdelta`~~ | ~~`730,206` Bytes~~ | ~~`B329E6C00CA08DFFC14A306823FBA9F5C043DDE2`~~ |
| ~~**簡體中文說明檔**~~ | ~~`README_CN.txt`~~ | ~~`5,382` Bytes~~ | ~~`4117A3BBD06897081EBFB99112BE7345977C3811`~~ |
| ~~**簡體中文成品 ISO**~~ | ~~`SD4_CN_v1.0_full.iso`~~ | ~~`3,516,530,688` Bytes~~ | ~~`5CF968BA0183D291E261B7DCC4F731E37C5B5A62`~~ |

---

## 🛠️ 補丁套用教學與模擬器建議

1. 解壓縮下載的 `SD4_TW_v1.0_Patch.zip`（繁體版）或 ~~`SD4_CN_v1.0_Patch.zip`（簡體版）~~。
2. 準備乾淨的日版原版 `Seiken Densetsu 4 (Japan).iso`（請先確認 SHA-1 與上方原片完全一致）。
3. 開啟 **Delta Patcher** 或 **xdelta UI**，在「Original File」選擇日版原版 ISO，在「XDelta Patch」選擇 `.xdelta` 補丁檔，點擊「Apply Patch」即可生成中文化 ISO。
4. **PCSX2 模擬器設定建議**：建議使用 PCSX2 v1.7 / v2.0 以上正式版，渲染器（Renderer）建議使用 Vulkan 或 Direct3D 11/12；若畫面邊緣有微幅雜訊，可於進階設定開啟 `Half-pixel Offset（半像素偏移）`。

---

## 🚨 問題回報規範（回報前必讀）

為避免模擬器設定或來源檔案損毀造成誤判，回報遊戲卡死、黑屏或亂碼時，**請務必同時附上以下 4 項資訊**（缺一不可，資訊不齊全將無法協助排查）：

1. **成品 ISO 的 SHA-1 雜湊值截圖**（須與本頁校驗表 100% 一致，以排除來源光碟損毀）。
2. **是否為「全新開局（New Game）」**（讀取舊日文存檔或他人存檔導致的異常不予受理）。
3. **模擬器版本與渲染設定**（例如：PCSX2 v2.x、渲染器為 Vulkan/軟體模式，並**確認已關閉所有金手指、寬螢幕補丁、60FPS 補丁與超頻**）。
4. **出錯前的記憶卡存檔（`.ps2` 檔），或是出錯當下的記憶卡存檔**（沒有附存檔無法重現問題，兩者皆有最好）。

---

## ⚠️ 免責聲明

本中文化補丁僅供個人學習、技術研究與懷舊交流使用，**嚴禁任何形式之商業販售、營利或捆綁下載**。遊戲本體版權歸原開發商與發行商（SQUARE ENIX）所有，請支持正版遊戲。

## 遊戲截圖

<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001348" src="https://github.com/user-attachments/assets/9a68bc5b-dcb7-4a20-9d10-5c92368def3e" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001326" src="https://github.com/user-attachments/assets/9c0fb3e2-ad7c-41fc-88bb-5009d7c58b14" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001554" src="https://github.com/user-attachments/assets/3bc892be-4007-4448-8453-610be70371d5" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001527" src="https://github.com/user-attachments/assets/8a95d675-e22e-4806-b917-40d69de2b6b3" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001514" src="https://github.com/user-attachments/assets/7f44229e-d81d-4156-9fbf-3c50a0e317ed" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001502" src="https://github.com/user-attachments/assets/5a80aecc-78e3-46f7-a12f-fea98f3466bf" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001409" src="https://github.com/user-attachments/assets/b9c80d54-32cc-413b-9977-e5f169f60487" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001826" src="https://github.com/user-attachments/assets/bd385a60-a2fc-4d39-82aa-8e4386f7ed6c" />
<img width="817" height="613" alt="Seiken Densetsu 4_SLPM-66576_20261207001815" src="https://github.com/user-attachments/assets/538affe3-b0cb-4d90-b7e0-82f7ae9fe611" />
