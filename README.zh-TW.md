# Yado

[English](README.md) · [简体中文](README.zh-CN.md) · 繁體中文 · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Yado** 的官方指南和意見回饋儲存庫。Yado 是一款原生 Mac App，既能用 Mac 管好 iPhone，也能讓 iPhone 反過來配合 Mac：整理照片、清理重複照片、大型影片和不用的 App，整理主畫面，傳檔案，在本地留備份，檢測傳輸線功率與 E-Marker 規格、暫緩系統更新，還支援離開時鎖定 Mac、用 iPhone 解鎖和簡報遙控。

Yado 是付費 App，每一份購買都用在後續的開發和更新上，這個儲存庫放使用指南、問題和意見回饋，不包含 App 的原始碼。

## 取得 Yado

| 系統需求 | 下載 | 使用指南 |
| --- | --- | --- |
| macOS 14 或更新版本，Apple 晶片和 Intel 都可以，手機需要 iPhone | [yado.house](https://yado.house/tw/?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) | [說明](https://yado.house/tw/help?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) |

Yado 由 [Tw93](https://github.com/tw93) 開發和維護，用傳輸線連，配對過之後在同一個 Wi-Fi 下也能連，不用越獄，也不用登入 Apple 帳號。Mac 端核心功能無需在手機上安裝 App；搭配免費的 [**Yado: iPhone Companion for Mac**](https://apps.apple.com/app/id6835864021) 配套 App，還能開啟離開時鎖定 Mac、用 iPhone 解鎖、簡報遙控（含 iOS 控制中心按鈕與 Siri／Spotlight 捷徑）、傳送到 iPhone，以及圖庫內照片清理。

![Yado 在 Mac 上的概覽頁](https://yado.house/img/shots/overview-zh.webp)

| 頁面 | 能做什麼 |
| --- | --- |
| 概覽 | 電池健康與硬體檢測、即時充電瓦數、空間佔用分布、傳輸線速率與 E-Marker 功率（60W/100W/240W 及集線器速率）、暫緩系統更新、離開時鎖定 Mac（關窗後常駐選單列燕子圖示）與用 iPhone 解鎖；帶外框截圖與螢幕錄影在選單列 **iPhone** 選單或燕子圖示裡 |
| 清理 | 重複照片、App 快取（LINE／WeChat 等超過 1 GB 的 App）、大型影片、雜亂影片、拍糊的照片、舊截圖及發票、停車位這類雜圖放在一起看，每一項確認後才從手機上刪 |
| 照片 | 依相簿或地點地圖瀏覽、依場景／物體／城市搜尋、全螢幕自動隱藏控制列預覽、原始檔或 JPG 匯出（預設 `~/Downloads`）與從 Mac 加入照片，相似照片每組留最好的一張 |
| App | 找出幾週沒打開、商店已下架、一年沒更新的 App，勾上就能解除安裝，主畫面按用途收進資料夾 |
| 檔案 | 透過 USB 或 Wi-Fi 瀏覽媒體與 App 文件、雙向拖放傳檔案，並支援「傳送到 iPhone」直送 iPhone 檔案 App 的 Yado 資料夾 |
| 備份 | 定時備份到 Mac 或外接硬碟，逐條翻看聯絡人、備忘錄和訊息，支援含附件匯出 HTML／PDF 對話紀錄，並可回復到這台或另一台 iPhone |

### 開始使用

1. 從上面的官網下載 Yado，拖進「應用程式」後開啟。
2. 用傳輸線連上 iPhone，解鎖後在手機上點「信任」，之後想用 Wi-Fi 連，在**概覽**點開**連線方式**（或選單列 **iPhone** 選單）開啟**無線連線**。
3. 每個會更動手機的操作在購買前都能免費用兩次，查看、掃描、本機備份、離開時鎖定 Mac、用 iPhone 解鎖與簡報遙控一直免費；買好後可在付款完成頁一鍵點「在 Yado 裡啟用」，或按 `⇧⌘L`（或在設定 > 一般點「啟用 Yado」）貼上 Dodo Payments 郵件裡的授權碼。

[部落格文章](https://yado.house/tw/blog?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) · [更新紀錄](https://yado.house/tw/releases?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)

**免費瀏覽器小工具**：[yado.house/tw/tools](https://yado.house/tw/tools?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)（HEIC 轉 JPG、MOV 轉 MP4、照片中繼資料與 EXIF 定位清除、VCF 轉 CSV、iCloud 空間計算機）。

**Chrome 擴充功能**：[Yado 照片透視鏡](https://chromewebstore.google.com/detail/yado-photo-lens/ggopopabiabgakhaffjiamjidnkmmidl?hl=zh-TW) 在側邊欄裡檢視照片 EXIF、移除 GPS 定位、為 iPhone 螢幕截圖加外框，轉換 HEIC 和原況照片，[Yado 傳送到 iPhone](https://chromewebstore.google.com/detail/yado-send-to-iphone/pfejcmeaeencnpjhmchammcggiffnjpn?hl=zh-TW) 把網頁、文字或 Wi-Fi 產生本機 QR 碼，iPhone 相機一掃就打開。

### 推薦閱讀

- [在 Mac 上管理 iPhone，內建工具和愛思助手怎麼選](https://yado.house/tw/blog/manage-iphone-from-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iMazing 替代品怎麼選，Mac 上按要做的事來比](https://yado.house/tw/blog/imazing-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [如何刪除 iPhone 重複照片，先用照片 App 合併](https://yado.house/tw/blog/delete-duplicate-photos-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [如何在 Mac 查看 iPhone 備份，匯出訊息和聯絡人](https://yado.house/tw/blog/view-iphone-backup-on-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iPhone 照片存到外接硬碟，怎麼做才不佔 Mac 空間](https://yado.house/tw/blog/move-photos-iphone-to-external-drive?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iPhone 主畫面怎麼整理，按名稱排、分資料夾、常用放第一頁](https://yado.house/tw/blog/organize-iphone-home-screen?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [帶著 iPhone 離開時自動鎖定 Mac](https://yado.house/tw/blog/lock-mac-when-walk-away-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [在 Mac 上檢測 USB-C 傳輸線是不是真 100W/240W，以及為什麼集線器會拖慢 iPhone](https://yado.house/tw/blog/check-usb-c-cable-wattage-emarker-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [在 Mac 上把 iPhone 的 MOV 影片轉成 MP4，無損換殼和轉碼怎麼選](https://yado.house/tw/blog/convert-iphone-mov-to-mp4-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)

## 意見回饋

- [回報問題](https://github.com/tw93/Yado-App/issues/new?template=bug.yml)
- [提功能建議](https://github.com/tw93/Yado-App/issues/new?template=feature_request.yml)
- [提問或參與討論](https://github.com/tw93/Yado-App/discussions)

Issue 和討論都是公開的，購買、啟用和退款的問題寫信到 [hi@yado.house](mailto:hi@yado.house)，安全問題走[私下回報管道](.github/SECURITY.md)。

## 常見問題

### 有公開的 GitHub 儲存庫，是不是說明 Yado 開源？

不是，這個儲存庫只放文件和社群意見回饋，App 的原始碼不公開。

### Yado 多少錢？

早鳥 8 折 $15.20 USD（截至 12 月 30 日，原價 $19 買斷），支援 2 台 Mac，沒有訂閱，之後更新都免費；購買 14 天內用付款信箱寫信到 [hi@yado.house](mailto:hi@yado.house) 可以全額退款。

### 刪照片會不會刪錯？

刪掉的照片會進 iPhone 的最近刪除，30 天內都能在手機上復原，清理時搬到 Mac 的照片要先核對存下的是完整原始檔才會從手機上刪除，重複照片預設每組留下最好的一張。

### 會連網嗎，會上傳什麼？

照片、檔案和備份都不會離開這台 Mac，連網只用來下載 App 分類表、iOS 版本清單、按需下載可選的本機模型與描述檔清單、當照片地名文字與介面語言不同且離線表未收錄時僅憑座標經 Apple `CLGeocoder` 補全城市名、核對授權與檢查更新（無使用分析，亦無當機報告上傳），手機裡裝了哪些 App 不會上傳，詳細內容請見[隱私權說明](https://yado.house/tw/privacy?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)。

### 授權碼在哪，換新 Mac 怎麼辦？

授權碼由 Dodo Payments 寄到結帳時填的信箱，可以在收件匣和垃圾郵件匣裡搜尋 Dodo，還是找不到就用付款信箱或 Payment ID 寫信到 [hi@yado.house](mailto:hi@yado.house)，這些資料不要貼到公開 Issue 裡。一份授權能用在 2 台 Mac 上，兩個名額都占滿時，新 Mac 上會列出已啟用的兩台，解除綁定其中一台就能在新 Mac 上啟用，舊 Mac 不在手邊也可以。

### 哪個網站是官方的？

**yado.house** 是 Yado 唯一的官網，官方配套 iOS App 名稱為 **Yado: iPhone Companion for Mac**；App Store 上的「Yado: Claude Code & Codex」是另一位開發者的 App，和這裡沒有關係。
