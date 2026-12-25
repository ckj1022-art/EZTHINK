# 易思數學教學選單（GitHub 版）

金門縣開瑄國小 校訂課程「易思數學」一～五年級教學選單：教學流程、教學提問、教學簡報、學習單（含 PDF 下載）與互動小遊戲。

Design by Ray Chen／陳耿睿

## 內容
- `index.html`：主選單（打開就能用，也可加 `#單元代號` 直接跳到某單元，例如 `index.html#b03`）
- `img/`：一、二年級簡報圖片
- `pdf/`：65 份學習單 PDF（a01–a15、b01–b16、c01–c15、d01–d08、e01–e11）
- 內建互動小遊戲（在 `index.html` 裡，網址加 `#play-代號`）：`ten` 合 10 拍拍樂、`take` 搶 20、`clock` 慌張先生的時鐘、`pent` 五連方拼拼看、`lamp` 故障燈號偵探、`big` 大數讀讀看、`hide` 九宮格躲貓貓、`land` 圍地高手、`rect` 長方形數、`frac` 分數拆合
- `games/`：獨立的互動小遊戲
  - `number-turn.html` 數字急轉彎（`#ten` 最多加到 10、`#wrap` 轉圈版）
  - `pinwheel.html` 旋風魔方陣
  - `ratio.html` 五官比例計算器
  - `angle-cannon.html` 角度砲台
  - `monopoly.html` 大富翁小鎮・30 格答題版（需與 `three.module.js` 放同一資料夾）

## 公開版沒有放的東西
- 三～五年級教材原書掃描圖、授權不明的圖片（含超腦麥斯浮水印的魔力球、拼圖照片、名勝照片）。網頁上這些位置會顯示說明方塊，請看實體教材或校內版本。
- 「喚醒皇后」連到原本的線上版本，沒有放進來。

## 上傳到 GitHub
1. 在 GitHub 建一個新的 repository（例如 `yisi-math`）。
2. 用 **GitHub Desktop** 把整個資料夾內容加入並 Commit、Push。
   （網頁版拖曳上傳一次最多 100 個檔案，本資料夾超過，建議用 GitHub Desktop；若用網頁版，請分批上傳 img、pdf。）
3. 到 repository 的 **Settings → Pages**，Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 約 1–2 分鐘後網址會出現：`https://你的帳號.github.io/yisi-math/`
   例：二年級身體長度 → `https://你的帳號.github.io/yisi-math/#b03`
