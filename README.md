## Light of the World｜世界的光

<p align="center">
  <a href="https://worship.rainless1125.com/"><img src="docs/intro.gif" alt="Light of the World 介紹影片：十字架誕生、100 則經文、沉浸式光影特效、隨音樂律動、一鍵掌控、8 種字體、電腦與手機皆可用" width="440"></a>
  <br>
  <a href="docs/intro.mp4">▶ 觀看有配樂的完整版（MP4，48 秒）</a>
</p>

自製 worship 背景頁面網頁



### 線上網址

👉 **https://worship.rainless1125.com/**

備用網址（GitHub Pages）：https://rainless1125.github.io/worship_web/

手機或電腦用瀏覽器直接打開即可；手機可「加入主畫面」當作 App 使用。

### 使用方式

直接用瀏覽器打開 `worship.html` 即可，不需要安裝任何東西（打開 `index.html` 也會自動跳轉過去）。

### 功能

- 發光十字架（呼吸光），下方輪播 100 則和合本經文（新標點和合本・神版，已逐字核對）（可依序或隨機）
- 兩種背景主題：星空宇宙、平靜海洋（在設定選單最上方切換，或按 T 鍵）
- 畫面特效：天降光束、光點粒子、銀河星空、弧線流星、地平線微光（皆可在設定選單開關；銀河星空、流星、地平線微光只在星空宇宙主題顯示）
- 手動換經文（上一則／下一則）時，星空曲速推進（海洋主題則是十字架的光隨湧浪推向岸邊）、光束光波與粒子漣漪同步觸發
- 底部 Dock 功能列：字體放大／縮小、下一則、隨機播放、顯示／隱藏經文（純背景模式）、偵測音樂、設定、防止螢幕休眠、全螢幕
- 操作回饋：按鈕按壓微縮、用快捷鍵時對應按鈕亮起、不能再按或等待中的按鈕有清楚區分；「下一則」外圍的金色細線顯示多久後換經文
- 簡報筆／方向鍵換經文：PageDown 或 → 下一則、PageUp 或 ← 上一則
- 手機與平板：在畫面上往左滑下一則、往右滑上一則
- 經文自動配合畫面：經文較長或螢幕較矮時會自動縮小字體，不會被切掉，也不會被功能列蓋住
- 鍵盤快捷鍵：F 全螢幕、N 下一則、S 隨機播放、H 顯示／隱藏經文、T 切換主題、＋／－ 字體大小
- 8 種經文字體可切換，設定會記在瀏覽器中
- 音樂律動：按 Dock 上的聲波鍵分享電腦音訊（Windows Chrome／Edge 選整個螢幕並勾選「分享系統音訊」，或選播放音樂的分頁），可開關底部頻譜（流光波形／升起的光粒兩種樣式）與特效隨音樂律動

### 檔案

- `worship.html`：敬拜頁面本體
- `index.html`：自動跳轉到 `worship.html`
- `icons/`：網站圖示（`logo.svg` 為原始向量檔）
- `docs/intro.gif`、`docs/intro.mp4`：介紹影片（GIF 無聲；MP4 含配樂）
- `wrangler.jsonc`、`.assetsignore`：Cloudflare 部署設定；網頁新增檔案時，要在 `.assetsignore` 加上才會公開

### 備註

- 光束、粒子、星空、海洋使用 WebGL2，建議使用近幾年版本的 Chrome、Edge、Safari 或 Firefox
- 字體由 Google Fonts 載入，離線時會改用系統字體
- 頁面特效與UI元素部分引用自 https://www.reactbits.dev/

