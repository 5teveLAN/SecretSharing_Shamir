# Shamir 機密分享 · 期末專題簡報

用網頁做的一份互動式期末報告：從多項式直覺出發，走進 Galois Field，最後實作出「把一張圖片拆成 n 張雜訊般的分享影像，湊滿 k 張才能還原」的 Shamir 機密影像分享系統。

- 組員：蕭宏均（資工四甲）、林奕妡（資工三甲）、林奕安（資工二丙）
- 課程期末報告 · 2026. 11

---

## 給第一次看的人：怎麼打開

### 方法一：直接看線上版（最簡單）

<https://5tevelan.github.io/SecretSharing_Shamir/>

用瀏覽器打開即可，不用安裝任何東西。

### 方法二：在自己的電腦跑

在專案資料夾開終端機，執行：

```sh
python3 -m http.server 8000
```

然後用瀏覽器開啟 <http://localhost:8000/>。

> ⚠️ **不要直接雙擊 `index.html`**。簡報是用 JavaScript 把各章檔案合併成一整份，直接雙擊（`file://`）會被瀏覽器安全性限制擋下而載入失敗；一定要透過上面的本機伺服器或線上網址開啟。

### 怎麼操作

- 用 **方向鍵 ← → ↑ ↓**、**空白鍵**、**PageUp / PageDown** 換頁或推進頁內動畫
- **F** 全螢幕、**P** 列印成 PDF、**Home / End** 跳第一頁／最後一頁
- 畫面下方的控制列有頁碼、進度條與**章節按鈕**（`HOME` 回首頁、`CH.1`–`CH.6` 跳章、`A1`–`A4` 跳附錄），點目錄列也可以直接跳到該章
- 支援手機／平板左右滑動換頁
- 網址可帶 `?chapter=N#頁碼` 深層連結（例如 `?chapter=4#25` 直接開第 4 章的那一頁）

> 每頁可能有「好幾步」動畫：按一下右鍵先走完這一頁的每一步，再按一下才翻到下一頁。

---

## 這份報告在講什麼

主線是一個問題：**如何把一份秘密（這裡是一張圖片）拆成 n 份，規定要湊滿 k 份才能拼回來，少於 k 份就什麼都得不到？**

| 順序 | 內容 | 重點 |
| --- | --- | --- |
| 封面 / 目錄 | `cover.html` | 題目、組員與整份簡報的導覽 |
| 第 1 章 | Shamir 多項式的原理 | 用「點決定直線／拋物線」的直覺解釋 (r, n) 門檻式機密分享 |
| 第 2 章 | Shamir 多項式的嚴謹定義 | 把直覺寫成公式：Secret 放在常數項 a₀，係數在 Galois Field 隨機 |
| 第 3 章 | 為什麼需要 Galois Field？ | 只用普通整數會數值膨脹、除法失真，示範兩個失敗場景 |
| 第 4 章 | Galois Field 性質與運算 | GF(p) 與 GF(2⁸)：XOR 加法、以不可約多項式做乘法、查表法加速 |
| 第 5 章 | 得到 Share 後，如何解出多項式 | 三種還原方法：拉格朗日插值、行列式（克拉瑪公式）、高斯消去 |
| 第 6 章 | 實作機密影像分享 | 把每個像素的 R、G、B 各自藏進多項式，拆成 n 張看不出內容的分享影像 |
| 附錄 1 | 程式實作 Demo | 直接嵌入實際程式畫面，可當場拆分、還原圖片 |
| 附錄 2 | 程式實作介紹 | 純 HTML + CSS + JS、無後端；三個人如何先講好介面再各自開發 |
| 附錄 3 | 簡報製作介紹 | 這份簡報本身是用 HTML + CSS + AI Coding 一章一章做出來的 |
| 附錄 4 | 合作甘苦談 | 三週的過程：卡關、討論、修正 |

---

## 實作重點（給想看程式的人）

整個系統是**純前端**（HTML / CSS / JavaScript），不裝框架、不需要後端，打開瀏覽器就能跑。核心模組放在 `code/`：

| 檔案 | 內容 |
| --- | --- |
| `code/gf28.js` | GF(2⁸) 數學庫（本原多項式 0x11d）：add / sub / mul / div / pow，log、exp 查表 |
| `code/Lagrange.js` | 拉格朗日插值（代入 x = 0 取回秘密） |
| `code/Determinant.js` | 行列式與克拉瑪公式解法 |
| `code/Gaussian.js` | 高斯消去法解法 |
| `code/shamir.js` | 核心 Shamir 演算法：`generateShares(value, k, n)`、`reconstructPixel(points, k, method)` |
| `code/ui.js` | 影像層：對每個像素每個色彩通道呼叫 shamir.js，`generateSharesAll` / `reconstructAll` |
| `code/index.html` | 實際操作畫面 ＋ 自動測試面板（附錄 1 嵌入的就是這一頁） |
| `code/shamir.test.mjs` | Node 單元測試（40 個） |
| `code/features/shamir.feature` | Gherkin 規格檔（中文句子描述行為，31 個情境） |

### 跑測試

需要 Node.js（只有測試會用到，簡報本身不需要）。

```sh
npm install   # 第一次需要，安裝 cucumber
npm test      # Node 單元測試
npm run bdd   # Cucumber 行為測試（Gherkin 規格）
```

---

## 簡報系統檔案結構

| 檔案 | 用途 |
| --- | --- |
| `index.html` | **主要入口**：把所有章節合併成同一份簡報，提供章節切換與頁碼 |
| `cover.html` | 封面 ＋ 目錄（已包含在 index 的第 1–2 頁） |
| `chapter1.html`–`chapter6.html` | 各章投影片，也可單獨開啟 |
| `appendix1.html`–`appendix4.html` | 附錄投影片 |
| `style.css` | 全簡報共用視覺樣式（固定 1280×720 舞台，自動縮放） |
| `deck.js` | 翻頁播放器：鍵盤、觸控、全螢幕、列印、深層連結 |
| `anim.js` | 頁內分步動畫播放器（搭配各頁的 `window.SlideAnim`） |
| `embed.js` | 讓附錄 1 嵌入的 Demo 也能用方向鍵操作 |
| `slides_SPEC.md` | 簡報製作規格（給要新增章節的人看） |
| `guild.md` | 團隊介面規格討論紀錄（程式模組的函式邊界） |

每一頁投影片就是一個 `<section class="slide">`；要新增章節只要複製任一 `chapterN.html` 當骨架，並在 `index.html` 的 `CHAPTERS` 清單加一筆即可。
