# RFIC 射頻積體電路設計筆記

以繁體中文整理的 RFIC 課程教學講義，包含八個主題章節與歷屆考題精解。網站由純 HTML 與 CSS 組成，不需要安裝套件或執行建置程序。

## 線上預覽

部署完成後可直接瀏覽：<https://linforce.github.io/rfic-notes/>

## 本機預覽

在專案根目錄執行：

```bash
python3 -m http.server 8000
```

接著開啟 <http://localhost:8000>。數學公式使用 KaTeX CDN，預覽公式時需要網路連線。

## 內容導覽

| 頁面 | 主題 |
| --- | --- |
| `index.html` | 課程總覽與學習路線 |
| `ch01_transceiver.html` | RF 收發機架構與系統指標 |
| `ch02_transmission_line.html` | 傳輸線理論基礎 |
| `ch03_smith_chart_sparam.html` | 反射係數、Smith Chart 與 S 參數 |
| `ch04_matching.html` | 阻抗匹配網路設計 |
| `ch05_passive_ic.html` | 矽基片上被動元件 |
| `ch06_rf_amplifier.html` | RF 電晶體放大器 |
| `ch07_mixer.html` | 混頻器 |
| `ch08_oscillators.html` | 振盪器與 VCO |
| `past_exams.html` | 歷屆考古題精解 |

## 專案結構

```text
.
├── .github/workflows/deploy-pages.yml  # GitHub Pages 自動部署
├── index.html                          # 首頁與章節索引
├── ch*.html                            # 八個課程章節
├── past_exams.html                     # 歷屆考題
└── style.css                           # 共用樣式
```

## 發佈網站

將變更合併至 `main` 後，GitHub Actions 會自動將專案根目錄發佈至 GitHub Pages。第一次發佈前，請在 repository 的 **Settings → Pages → Build and deployment** 將 **Source** 設為 **GitHub Actions**；部署狀態與預覽網址會顯示在 Actions 工作流程及 `github-pages` environment 中。
