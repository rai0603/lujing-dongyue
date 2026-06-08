# 露境東岳探險渡假營地 — 多語言官網

宜蘭東澳沙灘車體驗活動宣傳官網。靜態網站（純 HTML / CSS / JS，無建置流程），支援 **中文 / 日本語 / 한국어** 三語即時切換。

## 頁面結構

| 檔案 | 內容 |
|------|------|
| `index.html` | 首頁（主視覺、體驗預覽、方案、夜衝、相片牆） |
| `experiences.html` | 體驗項目（七大活動詳述） |
| `pricing.html` | 方案報價（三合一特惠 + 全項目比較表） |
| `navigation.html` | 路線導航（Google Map、交通方式、周邊景點） |
| `faq.html` | 常見問題 |
| `contact.html` | 聯絡我們（資訊卡 + 諮詢表單） |
| `assets/site.css` | 設計系統樣式 |
| `assets/i18n.js` | 多語言字典與切換邏輯 |
| `assets/*.jpg` | 圖片素材 |

## 本機預覽

直接用瀏覽器開啟 `index.html` 即可；或起一個簡單伺服器：

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

## 部署到 GitHub Pages

1. 建立新的 GitHub repository，將本資料夾內所有檔案推上去：
   ```bash
   git init
   git add .
   git commit -m "Initial commit: 露境東岳多語言官網"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<repo 名稱>.git
   git push -u origin main
   ```
2. 在 repo 的 **Settings → Pages**，將 Source 設為 `main` 分支、根目錄 `/ (root)`。
3. 數分鐘後即可透過 `https://<你的帳號>.github.io/<repo 名稱>/` 瀏覽。

> 已附上 `.nojekyll` 空檔，確保 GitHub Pages 正確提供 `assets/` 資料夾。

## 待補事項

- **圖片**：目前僅有兩張山谷照片，其餘項目使用主題色 placeholder（標註 `placeholder`）。取得高解析活動照片後，替換 `assets/` 內圖片並更新對應 `<img src>` 即可。
- **英文版（EN）**：i18n 架構已預留 `en` 入口，補上 `assets/i18n.js` 中的英文字典即可上線。
- **聯絡資訊**：電話 `0918-00-88-77`、LINE `@ATV888`、地址等依官方公開內容整理，上線前請再次核對。
- **線上表單**：目前為前端展示（送出後顯示成功訊息，不會寄出）。若需實際收件，請串接表單服務（如 Formspree、Google Forms）或後端。

## 多語言維護

所有文案集中在 `assets/i18n.js` 的 `I18N` 物件，依 `zh` / `ja` / `ko` 分區。HTML 中以 `data-i18n="鍵名"` 標記文字節點，切換語言時自動替換。新增字串只需在三個語言區塊各加一組鍵值。

---

© 2026 露境東岳探險渡假營地 · 本網站為形象展示設計
