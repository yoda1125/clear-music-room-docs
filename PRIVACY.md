# 隱私權政策 — 清透音樂室（Clear Music Room）

**最後更新日期：2026-12-04**

感謝您使用「清透音樂室 · Clear Music Room」（以下簡稱「本擴充功能」）。我們非常重視您的個人隱私與資料安全，本政策說明本擴充功能如何處理您的資料、使用哪些瀏覽器權限，以及在何種情況下會與第三方服務連線。

---

## 1. 資料收集與本機儲存

* **不設開發者伺服器、無雲端同步**：本擴充功能沒有任何後端伺服器，不會收集、上傳、追蹤、分析、販售或分享您的任何個人資料或瀏覽紀錄，亦不包含任何廣告或第三方分析追蹤碼（Analytics）。
* **資料完全儲存在您的裝置本機**：您的所有工作空間、分類、收納夾、常用網站捷徑、快速筆記、串流清單網址、外觀與版面設定，以及自訂背景圖與圖示，皆僅儲存在您電腦瀏覽器的 `chrome.storage.local` 本機空間中。
* **本機音檔處理**：您在「音樂空間（本機音樂）」匯入的音檔，或透過「音檔工具（Audio Studio）」進行剪切與轉檔的音訊檔案，全程皆於您的瀏覽器本機記憶體中運算處理，絕不會上傳至任何外部伺服器。

---

## 2. 瀏覽器權限用途說明

本擴充功能僅申請維持核心功能運作所需的最小權限：

* **`storage`**：用於在您的裝置本機儲存與讀取工作空間、網站書籤、收納夾、筆記及個人化外觀設定。
* **`favicon`**：用於透過 Chrome 瀏覽器內建的 Favicon 服務取得常用網站的圖示。
* **`declarativeNetRequestWithHostAccess` 與 YouTube 主機權限（`youtube.com` / `youtube-nocookie.com`）**：僅用於在擴充功能新分頁的「內嵌播放器」中播放您自行加入的 YouTube 影片或音樂時，為嵌入子框架（`sub_frame`）補上必要的 `Referer` 標頭，以修正擴充功能頁面嵌入 YouTube 時出現的播放錯誤（Error 153）。本權限**不會**讀取、收集或修改您平時瀏覽的網頁內容。
* **`tabs`（選用權限，預設未啟用）**：僅當您主動點擊「從已開啟分頁加入」並於系統視窗中按下同意授權後才會請求此權限。取得授權後，僅讀取目前視窗中網頁分頁的「標題」與「網址」以供您勾選批次加入書籤，**不會**讀取任何網頁內文或背景監視您的分頁活動。您隨時可以在「外觀設定」中點擊「取消讀取分頁權限」撤銷授權。

---

## 3. 由使用者觸發的第三方連線說明

本擴充功能不會預先載入任何外部媒體內容，也不會主動在背景傳送資料。僅在以下由您操作或檢視的情境下，您的瀏覽器會直接向第三方服務發出請求：

* **網站圖示載入**：當您新增網站並使用「自動抓取圖示」或自行指定外部圖片網址（圖床 URL）時，瀏覽器會直接向 Chrome 內建 `/_favicon/`、Google Favicon 服務（`https://www.google.com/s2/favicons`）或您所指定的圖片網址請求圖示圖片。
* **內嵌音樂播放器**：當您沒有新增任何串流網址或維持在「本機音樂」模式時，播放器不會進行任何外部連線。僅當您主動貼上 **YouTube、SoundCloud 或 Spotify** 的網址／嵌入碼並開啟「內嵌播放器」分頁時，瀏覽器才會直接載入該平台官方的 `<iframe>` 播放器。該連線受對應第三方平台的隱私權政策規範，開發者無法存取或攔截您在該平台上的任何資訊。

---

## 4. 您的資料控制權與備份

* 您隨時可以使用頁尾的「匯出備份」將所有資料匯出為本機 JSON 檔案妥善保存，或透過「匯入備份」還原。
* 您可以隨時在擴充功能內刪除單筆網站、筆記或工作空間；移除本擴充功能時，Chrome 亦會清除儲存在 `chrome.storage.local` 中的本機資料。

---

## 5. 政策更新與聯絡方式

若本擴充功能未來新增涉及資料處理的新功能，我們將同步更新本隱私權政策並調整頁首的更新日期。

如對本隱私權政策有任何疑問，歡迎透過以下方式聯絡開發者：
* **聯絡信箱**：[musicroom@lumeipaw.com](mailto:musicroom@lumeipaw.com)

---
---

# Privacy Policy — Clear Music Room

**Last Updated: 2026-12-04**

Thank you for using **清透音樂室 · Clear Music Room** ("the Extension"). We respect your privacy and are committed to transparency. This Privacy Policy explains how the Extension handles your data, why specific browser permissions are requested, and when browser-initiated connections to third-party services occur.

---

## 1. Data Collection & Local Storage

* **No Developer Servers & No Cloud Sync**: The Extension does not operate any backend servers. We do not collect, transmit, track, analyze, sell, or share any personal data or browsing history, and the Extension contains no ads or third-party analytics trackers.
* **Strictly Local Storage**: All workspaces, categories, collections/folders, website shortcuts, quick notes, saved stream URLs, appearance/layout preferences, and custom uploaded images/icons are stored exclusively on your device using Chrome's local storage (`chrome.storage.local`).
* **Local Audio Processing**: Local audio files loaded into the Music Space player or processed via the Audio Studio (trimming and format conversion) are handled 100% locally in your browser's memory and are never uploaded anywhere.

---

## 2. Browser Permissions Used

The Extension requests only the minimum permissions necessary for its features:

* **`storage`**: Saves and loads your workspaces, website shortcuts, collections, notes, and customization settings locally on your device.
* **`favicon`**: Retrieves website icons using Chrome's built-in favicon service.
* **`declarativeNetRequestWithHostAccess` & YouTube Host Permissions (`youtube.com` / `youtube-nocookie.com`)**: Used solely to set the required `Referer` header on YouTube embed subframes inside the Extension's New Tab embedded music player to prevent playback Error 153. It does **not** read, collect, or modify webpage content.
* **`tabs` (Optional Permission)**: Requested only when you explicitly click **"Add from open tabs"** and grant permission in Chrome's prompt. It reads only the titles and URLs of tabs in the current window so you can select bookmarks to add. It never reads page contents and never monitors browsing activity in the background. You can revoke this permission at any time from **Appearance** settings.

---

## 3. User-Initiated Third-Party Connections

The Extension does not preload external media and does not transmit data in the background. Your browser connects directly to third-party services only in the following user-initiated situations:

* **Website Icons**: When displaying websites set to auto-fetch icons or using a custom image URL, your browser fetches the icon directly from Chrome's local `/_favicon/`, Google's Favicon service (`https://www.google.com/s2/favicons`), or the image URL you specified.
* **Embedded Music Player**: No external media is loaded unless you explicitly add a **YouTube, SoundCloud, or Spotify** URL or embed code and view the Embed Player tab. When active, your browser loads the respective platform's official `<iframe>` player directly, subject to that platform's own privacy policy. The developer cannot access any data sent to or received from those platforms.

---

## 4. Data Control & Backups

* You can export all local data as a JSON backup file or import a backup at any time via the footer controls.
* You can edit or delete any shortcut, collection, note, or workspace at any time. Uninstalling the Extension removes its `chrome.storage.local` data from your browser.

---

## 5. Changes & Contact

If future updates introduce changes to how data is handled, this Privacy Policy will be updated accordingly with a revised "Last Updated" date.

If you have any questions about this Privacy Policy, please contact the developer:
* **Email**: [musicroom@lumeipaw.com](mailto:musicroom@lumeipaw.com)
