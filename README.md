# 重力探勘小筆記｜地物作業 8

淺色系、手繪風的互動閱讀筆記，整理地球物理作業 8 的兩道題目：

- **Q1 大地均衡**：假說、Airy／Pratt 模型、均衡異常，以及台灣是否達到均衡（補償不足）與證據。
- **Q2 重力異常**：自由空間異常與布蓋異常的校正步驟、公式、為什麼會呈現這些型態，以及如何應用。

## 線上瀏覽

部署到 GitHub Pages 後，網址會是：

- 若 repo 命名為 `<你的帳號>.github.io`：`https://<你的帳號>.github.io/`
- 其他 repo 名稱：`https://<你的帳號>.github.io/<repo>/`

## 檔案說明

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 單一自含的互動網站（HTML、CSS、JavaScript、SVG 全部內嵌；字體使用 Google Fonts，離線時退回系統字體） |
| `read.md` | 完整閱讀筆記與文字版解答（網站頁尾有連結） |
| `.nojekyll` | 讓 GitHub Pages 原樣提供靜態檔案，確保 `read.md` 連結可開啟 |
| `README.md` | 本說明檔 |

> 課程講義 `重力探勘.pdf` 屬教材，未包含在部署檔案中。

## 互動功能

- **Hero 山與山根圖**：點一下會顯示「自由空間異常 ↑／布蓋異常 ↓／山根」提示。
- **Airy vs Pratt 模型**：切換模型並拉動山高 `h`，即時看山根深度或密度變化。
- **台灣重力異常圖**：切換自由空間異常／布蓋異常圖層與說明。
- **校正步驟劇場**：切換自由空間、布蓋、完全布蓋異常，看哪些校正被套用。
- **地形與異常曲線**：切換虛線（自由空間）與實線（布蓋）。
- **重力小算盤**：陸地／海洋模式，即時計算 FAC、BC、自由空間異常與布蓋異常，附情境預設。
- **小測驗**：4 題即時對答案與計分。

## 本機預覽

直接雙擊 `index.html` 即可；或用任一靜態伺服器，例如：

```powershell
python -m http.server 8000
# 開啟 http://localhost:8000/
```

## 部署到 GitHub Pages（摘要）

1. 在 GitHub 建立 public repo。
2. 上傳 `index.html`、`read.md`、`README.md`、`.nojekyll`（不要上傳 PDF）。
3. 到 repo 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/(root)`，按 **Save**。
4. 等待約 1–2 分鐘，即可用上方網址開啟。

## 資料來源與文獻

- 課程講義《重力探勘.pdf》（21 頁）。
- oceanicdayi 部落格三篇文章：重力探勘入門、理論重力與自由空間重力、布蓋重力。
- Lowrie, W. (2007). *Fundamentals of Geophysics* (2nd ed.). Cambridge University Press.
- Masson, F., et al. (2012). Lithospheric structure of Taiwan from gravity modelling and sequential inversion of seismological and gravity data. *Tectonophysics*, 578, 3–9. https://doi.org/10.1016/j.tecto.2012.04.012
- Yen, H.-Y., et al. (1990)；Yeh, Y.-H., & Yen, H.-Y. (1992)；Verma (1985)；mynotes.org（均引自課程講義）。

完整的來源連結與說明請見網站最後的「資料來源與文獻出處」段落。

## 備註

- 手繪示意圖非精確比例；台灣重力異常數值為講義圖件的約略讀值。
- 小算盤為簡化教學模型，忽略地形校正、潮汐與儀器漂移。
- 網站的關鍵公式：`Δg_fa = Δg_B + BC`，陸地 `BC = 0.0419ρh`（ρ = 2.67 時約 `0.1119h` mGal，h 用 m）。
