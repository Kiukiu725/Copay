# Copay App — AI Agent Instructions

## 1. 架構與檔案規則
* **單一檔案架構：** 核心應用程式必須嚴格維持在單一 `index.html`（React 18 + Babel + Tailwind CSS），勿隨意拆分成多個 `.js` 或 `.css` 檔案。
* **PWA 與圖示支援：** 必須保留頂部的 `setupAppIcons` 圖示回退腳本，以及 `manifest.json` 與 `/sw.js` 的 Service Worker 註冊代碼。
* **部署來源：** 正式上線以 `Desktop\Copay-web\index.html` 透過 `firebase deploy` 發布至 Firebase Hosting（`https://letscopay.com`）。

## 2. 權限、帳號與房間邏輯 (Critical)
* **Email 登入與雲端同步：** 透過 Firebase Auth 處理 Email 登入／註冊，並於 `copay_users/{uid}` 同步 `isPro` 狀態與 `email`。免費用戶登入 Email 不會自動獲得 Pro 權限。
* **強制登入保護 (Auth-Gated Payment)：** 觸發付費牆（Paywall）時，必須檢查 `currentUser`。若用戶未登入，嚴禁顯示 Stripe PRO 付款按鈕，必須引導用戶先進行 Email 註冊/登入。
* **房間級 Pro 共享（`isProRoom`）：** 免費用戶進入 `isProRoom === true` 的房間時，僅在**該房間內**可使用進階拆帳與 CSV 匯出，並享有同房無廣告體驗。自行建立新的 Pro 旅遊房或於非 Pro 房間使用付費功能時，須檢查個人 `isPro` 狀態。
* **公數錢包：** 維持 `POOL_PAYER_KEY = "🏦 公數錢包"` 的注資、餘額驗證與結算退還計算邏輯。

## 3. 變現與外部整合規範
* **Google AdSense 動態載入：** 嚴禁在 `<head>` 靜態硬編碼載入 `adsbygoogle.js`。必須維持在 React `useEffect` 中依據 `hasNoAds = isPro || isProRoom` 動態載入腳本，並清理殘留廣告節點。橫幅預留位由 `{!hasNoAds && <AdBanner />}` 嚴格控制。
* **雙 Stripe 連結維護：** 
  * `STRIPE_PAYMENT_LINK`: HK$38 一次性付款連結，保留 `?vip=COPAY38` 自動解鎖邏輯與 `VALID_VIP_CODES` 兌換流程。
  * `STRIPE_DONATION_LINK`: 設定頁底部的隨緣樂助按鈕（HK$20 凍檸茶）。
* **客服支援：** 必須保留設定頁底部的客服聯絡方式（`projectfield725@gmail.com`）。