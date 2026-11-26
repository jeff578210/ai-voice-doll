# 圓圓語音娃娃（網頁原型）

一隻只會回答「資料庫裡有的內容」的語音小熊。小朋友說話或打字提問，網頁會在 `kb.json` 裡找最像的問題並朗讀答案；找不到夠像的問題時，圓圓會請小朋友去問爸爸媽媽，不會亂答。

這是實體娃娃（Raspberry Pi 5）的網頁版原型，`kb.json` 的格式之後可以直接給樹莓派程式使用。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 整個網頁（樣式、程式都在裡面，不需要建置） |
| `kb.json` | 知識資料庫，網頁啟動時會讀它 |
| `README.md` | 本說明 |

## 部署到 GitHub Pages

純靜態網站，不需要伺服器或雲端資料庫。

1. 在 GitHub 建立一個新的 repo（例如 `ai-voice-doll`），設為 Public（免費帳號的 Pages 需要 Public）。
2. 把這個資料夾的檔案推上 `main` 分支：
   ```bash
   git init
   git add index.html kb.json README.md
   git commit -m "圓圓語音娃娃網頁原型"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/ai-voice-doll.git
   git push -u origin main
   ```
3. 開啟 Pages：repo 的 **Settings → Pages → Build and deployment**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
   用 GitHub CLI 也可以：
   ```bash
   gh api -X POST repos/<你的帳號>/ai-voice-doll/pages -f "source[branch]=main" -f "source[path]=/"
   ```
4. 約 1～2 分鐘後，網站會在 `https://<你的帳號>.github.io/ai-voice-doll/` 上線。

## 更新資料庫內容

- 直接編輯 repo 裡的 `kb.json` 後推上 GitHub，所有人重新整理就會看到新內容。
- 或者在網頁的「資料庫」區塊編輯，展開「匯出／匯入 JSON」按 **下載 kb.json**，用下載的檔案取代 repo 裡的 `kb.json` 再推上去。
- 在網頁上的修改只存在那台電腦的瀏覽器（localStorage），按「還原成網站上的 kb.json」可回到 repo 的版本。

`kb.json` 格式：一個陣列，每筆資料包含

```json
{ "c": "分類", "q": ["問法一", "問法二"], "a": ["回答一", "回答二"] }
```

`q` 是可能的問法（越多越容易對到），`a` 是回答，圓圓會隨機挑一句。

## 注意事項

- **語音輸入**使用瀏覽器的 Web Speech API，Chrome、Edge 最穩定，Safari 部分支援，Firefox 不支援（會自動改成只能打字）。Chrome／Edge 的語音辨識會把聲音送到雲端處理；實體娃娃版本會改用 sherpa-onnx 離線辨識。
- 麥克風需要 HTTPS，GitHub Pages 預設就是 HTTPS。直接雙擊開啟 `index.html`（`file://`）時讀不到 `kb.json`，會改用網頁內建的範例資料；本機測試請用 `python -m http.server` 再開 `http://localhost:8000`。
- **朗讀**使用裝置內建的中文語音，聲音依作業系統而不同，可在頁面的「聲音」選單切換。
- **答案比對**完全在瀏覽器裡計算（字詞相似度），不使用任何雲端 AI 模型。頁面上的「門檻」可調整圓圓要多有把握才回答。
