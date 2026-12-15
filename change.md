# 改動與 Commit 紀錄（Changelog）

本文件用於追蹤 `study_guide`（`RFIC 射頻積體電路設計 · 線上學習講義`）之歷次內容改動、檔案異動以及已推送至遠端分支（`origin/main`）的 Commit 紀錄。

---

## Commit 與 Push 總覽

| 日期 | Commit | 推送狀態 | 摘要 |
| :---: | :---: | :---: | :--- |
| 2026-12-15 | *(待 Commit)* | 未 Push | Ch.4 新增等 $Q_n$ 輪廓圖並於 T 型圖疊加紅色 $Q_n=2$；Ch.6 新增 IMD3 頻譜圖；考古題 2009 Q3 新增純並聯／純串聯 $S_{21}$ 速算式 |
| 2026-12-14 | *(待 Commit)* | 未 Push | Ch.4 補齊 $Z_A/Y_A$ 與 T 型 $Q_n=3$ 軌跡圖；Ch.6 新增梅森公式、代數法 $\Gamma_{\text{in}}$ 與可用功率 $P_A$；考古題新增常見波形 RMS 電壓速查表 |
| 2026-12-13 | *(待 Commit)* | 未 Push | Ch.3 新增 Y-Smith Chart 對照圖，並將原複雜總圖拆分為「開／短路導線圖解」與「串／並聯元件移動圖解」兩張精簡圖 |
| 2026-12-12 | *(待 Commit)* | 未 Push | Ch.1 新增 EVM、Link Budget 與 1.4 早期／超外差接收機共 7 張架構圖（`transceiver_images/`） |
| 2026-12-09 | `452dbbd` | 已 Push (`origin/main`) | 擴充 Ch.8 振盪器說明、新增 13 張教材圖片與圖片排版樣式 |
| 2026-12-09 | `0addd9c` | 已 Push (`origin/main`) | 合併 PR #1 部署工作流程並更新 README（移除本機環境設定說明） |
| 2026-12-09 | `f3f7dd2` | 已 Push (`origin/main`) | 優化 README，加入線上閱讀連結與章節導覽表 |
| 2026-12-09 | `c67e5be` | 已 Push (`origin/main`) | 合併 PR #1（`LinForce/docs/github-pages-preview`） |
| 2026-12-09 | `5597a6e` | 已 Push (`origin/main`) | 更新歷屆考古題詳解並新增原題截圖（`exam_images/`） |
| 2026-12-09 | `d0be472` | 已 Push (`origin/main`) | 新增專案說明文件與 GitHub Pages 自動部署設定 |
| 2026-12-09 | `4be2e55` | 已 Push (`origin/main`) | 合併遠端 README 並發布完整 RFIC 教學講義 |
| 2026-12-09 | `7580541` | 已 Push (`origin/main`) | 新增 Ch.1–Ch.8 教學講義與考古題精解頁面 |
| 2026-12-09 | `9c45592` | 已 Push (`origin/main`) | 新增 RFIC 講義首頁 |
| 2026-12-09 | `dfbe6ca` | 已 Push (`origin/main`) | Initial commit |

---

## 詳細改動紀錄

### 2026-12-15 · *(待 Commit)*（未 Push）
- **修改檔案**：
  - `matching_images/constant_qn_contours.jpg`、`matching_images/t_type_qn3.jpg`、`ch04_matching.html`：於 4.3 節新增等 $Q_n$ 輪廓圖（圖 4.1，$Q_n = 0.3, 1, 3, 10$）；於 4.4 節 T 型匹配軌跡圖（順延為圖 4.2）精準疊加紅色 $Q_n = 2$ 上下輪廓弧線並更新圖說。
  - `amplifier_images/imd3_spectrum.jpg`：新增雙音測試之三階交互調變失真（3rd-order IMD）頻譜與公式定義圖。
  - `ch06_rf_amplifier.html`：於 6.5 節非線性失真插入圖 6.2 並補上 $\text{IMD}_3[\text{dB}] = P_{\text{out}}(f_2) - P_{\text{out}}(2f_2-f_1)$ 定義說明。
  - `past_exams.html`：於 2009 Q3「考點與快速物理驗算」補上純並聯元件（$V_2 = V_1 \Rightarrow S_{21} = 1 + S_{11}$）與純串聯元件（$I_2 = -I_1 \Rightarrow S_{21} = 1 - S_{11}$）兩行速算式；於 Part III 必背公式表「無損傳輸線」補上行波電壓與電流通解 $V(z), I(z)$。
  - `change.md`：記錄本次新增改動。

### 2026-12-14 · *(待 Commit)*（未 Push）
- **修改檔案**：
  - `matching_images/t_type_qn3.jpg`：新增指定 $Q_n = 3$ 之 T 型三元件匹配 Smith Chart 軌跡圖（Figure 8-15）。
  - `ch04_matching.html`：於 4.3 節補上 $Z_A = R_A + jX_A$ 與 $Y_A = 1/Z_A = G_A + jB_A$；於 4.4 節插入圖 4.1 並補充從目標端倒推交點 $B, A$ 到計算 $C_1, C_2, L_3$ 的完整分步詳解。
  - `ch06_rf_amplifier.html`：於 6.1 節新增梅森增益公式（Mason's Gain Formula）、二埠放大器訊號流程向量圖（圖 6.1），改以 S 參數聯立代數法分步推導 $\Gamma_{\text{in}}$／$\Gamma_{\text{out}}$ 並搭配 $b_2/b_S$ 推導，以及最大功率傳輸與可用功率 $P_A$ 四項公式之物理意義與使用時機說明（不嵌入整張簡報截圖）。
  - `past_exams.html`：於 Part III 考前必背公式速查表新增「常見波形之均方根電壓（RMS Voltage）速查表」（含 7 種常見波形 SVG 示意圖、公式與 DC／多頻疊加規則）並同步更新側邊欄目錄。
  - `change.md`：記錄本次新增改動。

### 2026-12-13 · *(待 Commit)*（未 Push）
- **修改檔案**：
  - `smith_images/y_smith_chart.jpg`：新增 Z-Smith Chart 與 Y-Smith Chart 導納網格對照圖（$z = 0.6 + j1.2$ 與 $y = 1/3 - j2/3$ 同點對應 $|\Gamma| = 0.63\angle 71.57^\circ$）。
  - `ch03_smith_chart_sparam.html`：於 3.3 節插入圖 3.3（Z/Y-Smith 對照圖）；移除 3.4.2 冗長條列文字並將原資訊過多的總圖拆分為兩張精簡圖解——圖 3.4（短路／開路導線電路與順時針等效電感／電容圖解）與圖 3.5（串聯／並聯 $L, C$ 移動軌跡圖解），原 S 參數圖順延為圖 3.6。
  - `change.md`：記錄本次新增改動。

### 2026-12-12 · *(待 Commit)*（未 Push）
- **修改檔案**：
  - `transceiver_images/evm_example.jpg`：新增 EVM（誤差向量幅度）I/Q 平面幾何圖與百分比／dB 換算公式圖。
  - `transceiver_images/link_budget.jpg`：新增通訊鏈路預算（Link Budget）功率遞減曲線、EIRP 與 Link Margin 示意圖。
  - `transceiver_images/regenerative_rx.png`、`super_regenerative_rx.png`、`high_speed_adc_sdr_rx.png`、`superheterodyne_rx.png`、`double_superheterodyne_rx.png`：裁切自教材 `RF Transceiver_slide_rev_6.1_unlocked.pdf`（p.18–20, 22, 27）之五張接收機架構圖。
  - `ch01_transceiver.html`：於 1.1 節 EVM 插入圖 1.1、1.2 節 Link Budget 插入圖 1.2 並補充對數域鏈路預算與 Link Margin 公式；於 1.4 節插入再生式／超再生式（圖 1.3）、高速 ADC/SDR（圖 1.4）、超外差（圖 1.5）與雙次降頻超外差（圖 1.7）架構圖，並將超外差鏡像頻率關係圖更新為圖 1.6。
  - `change.md`：記錄本次新增改動。

### 2026-12-09 · `452dbbd`（已 Push 至 `origin/main`）
**標題**：`Update Ch.8 oscillators with slide images and styling`

- **內容擴充（`ch08_oscillators.html`）**：
  - 8.1：新增 VCO 八大設計指標權衡表、起振條件避雷提示，以及「正回授 Barkhausen 與 VCO 調頻曲線」向量 SVG（圖 8.1）。
  - 8.2：補齊 Colpitts 單埠負阻 $Z_{\text{in}}$ 完整推導、起振條件與 Ring vs. LC 比較表。
  - 8.3：補充互易混頻（Reciprocal Mixing）說明、VCO FoM 公式與實戰計算例題。
  - 8.4–8.8：深化 Hajimiri LTV / ISF 雜訊折疊、除頻改善、Pushing / Pulling、尾電流 $2\omega_0$ 濾波、Varactor AM-to-PM、模式切換（偶／奇模）與 QVCO 各拓樸原理。
- **新增圖片（`oscillator_images/`，共 13 張，裁切自 `Oscillators_unlocked.pdf`）**：
  - `colpitts_hartley.png`、`colpitts_oneport.png`
  - `reciprocal_mixing.png`、`leeson_measured_pn.png`、`noise_folding.png`
  - `lc_vco_topologies.png`、`tail_current_filtering.png`、`varactor_am_pm.png`
  - `mode_switching_even_odd.png`、`hybrid_mode_switching.png`
  - `pqvco.png`、`tsqvco.png`、`superharmonic_qvco.png`
- **樣式更新（`style.css`）**：
  - 新增 `.figure-box img` 與 `.figure-grid` 響應式雙欄圖片排版樣式。

### 2026-12-09 · `f3f7dd2` ～ `0addd9c`（已 Push 至 `origin/main`）
- 完善 `README.md` 線上閱讀連結與全章節導覽表。
- 合併 PR #1，啟用 `.github/workflows/deploy-pages.yml` 自動部署至 GitHub Pages。

### 2026-12-09 · `dfbe6ca` ～ `5597a6e`（已 Push 至 `origin/main`）
- 建立 RFIC 教學講義首頁（`index.html`）、Ch.1–Ch.8 各章 HTML 與共用樣式 `style.css`。
- 建立 `past_exams.html` 並收錄 2009 / 2016 考古題原題截圖（`exam_images/`）。

---

## 後續紀錄範本

```markdown
### YYYY-MM-DD · `<commit-hash>`（未 Push / 已 Push 至 `origin/main`）
**標題**：`<commit message>`

- **修改檔案**：
  - `檔案名稱`：修改內容摘要
- **備註**：
```
