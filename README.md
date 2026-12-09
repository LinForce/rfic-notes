# RFIC 射頻積體電路設計 · 線上學習講義與考古題知識庫

> **立即線上閱讀**：[https://linforce.github.io/rfic-notes/](https://linforce.github.io/rfic-notes/)  
> **歷屆考古題精解**：[https://linforce.github.io/rfic-notes/past_exams.html](https://linforce.github.io/rfic-notes/past_exams.html)

本知識庫以繁體中文編寫、保留核心英文專有名詞，系統化整理 **RFIC（射頻積體電路設計）** 完整 8 大章節觀念推導、公式重點與歷屆期中／補考考古題詳解，可直接透過瀏覽器在電腦或手機上閱讀。

---

## 內容特色

- **符號零門檻**：所有數學符號、希臘字母、下標變數與射頻專有縮寫在各頁第一次出現時皆附清楚定義與說明。
- **完整數學與向量圖解**：內建 KaTeX 數學公式排版，搭配 Smith Chart 軌跡、複數 $\Gamma$ 平面、二埠 S/ABCD 網路、IIP3 雙音外推圖、QVCO 耦合架構等清晰向量圖。
- **互動速查工具**：Ch.3 內建 Smith Chart 阻抗／導納／反射係數即時驗證計算器。
- **考古題實戰與避雷**：收錄 2009 期中考與 2016 補考共 20 題完整詳解、原題截圖、高頻考點總整理與常見手寫陷阱勘誤。
- **支援一鍵列印**：所有頁面皆針對列印排版最佳化，可直接於瀏覽器按 `Ctrl + P` 另存為 PDF。

---

## 建議學習路線

```text
系統觀（Ch.1）──▶ 微波與匹配基礎（Ch.2–4）──▶ 片上被動元件（Ch.5）──▶ 核心主動電路（Ch.6–8）──▶ 考古題實戰
```

---

## 線上章節導覽

| 章節 | 主題 | 核心內容 | 線上閱讀 |
| :---: | :--- | :--- | :---: |
| **總覽** | 講義首頁與符號慣例 | 全課程學習路線、相量與正規化符號統一規範 | [前往](https://linforce.github.io/rfic-notes/) |
| **Ch.1** | RF 收發機架構與系統指標 | EVM、ACPR、靈敏度與 NF、Link Budget、超外差／零中頻／超再生架構 | [前往](https://linforce.github.io/rfic-notes/ch01_transceiver.html) |
| **Ch.2** | 傳輸線理論基礎 | 分布模型界線（$\lambda/10$）、本質阻抗 $\eta$ 與特性阻抗 $Z_0$、反射係數、VSWR、功率失配 | [前往](https://linforce.github.io/rfic-notes/ch02_transmission_line.html) |
| **Ch.3** | 反射係數、Smith Chart 與 S 參數 | 等 $r$/$x$ 圓、複數 $\Gamma$ 平面旋轉、Z–Y 轉換、Table 4-1 ABCD 速查、S 參數用法與三道精選例題 | [前往](https://linforce.github.io/rfic-notes/ch03_smith_chart_sparam.html) |
| **Ch.4** | 阻抗匹配網路設計 | L 型八種拓樸與禁區、節點 $Q_n$ 與頻寬估算、T/$\pi$ 三元件、微帶線與支節匹配 | [前往](https://linforce.github.io/rfic-notes/ch04_matching.html) |
| **Ch.5** | 矽基片上被動元件 | 螺旋電感損耗與 $\pi$ 模型、$Q$ 值萃取與提升技術、片上變壓器、MIM/MOM 電容與 Varactor | [前往](https://linforce.github.io/rfic-notes/ch05_passive_ic.html) |
| **Ch.6** | RF 電晶體放大器設計 | 三種功率增益、穩定圓與 $k$-$\Delta$/$\mu$ 因子、增益／雜訊圓、$P_{1\text{dB}}$/IIP3/SFDR、寬頻與平衡架構 | [前往](https://linforce.github.io/rfic-notes/ch06_rf_amplifier.html) |
| **Ch.7** | 混頻器（Mixers）設計 | SSB vs DSB NF、埠間隔離、Gilbert Cell 切換混頻、偶次諧波混頻器（EHM）、低功耗技巧 | [前往](https://linforce.github.io/rfic-notes/ch07_mixer.html) |
| **Ch.8** | 振盪器（Oscillator / VCO）設計 | Barkhausen 條件、LC Tank、Leeson 與 Hajimiri LTV/ISF 相位雜訊、$2\omega_0$ 尾濾波、QVCO 耦合 | [前往](https://linforce.github.io/rfic-notes/ch08_oscillators.html) |
| **考古題** | 歷屆考古題精解與高頻考點 | 2009 期中考（8 題）與 2016 補考（12 題）逐題詳解、多元解法、考前必背公式速查表 | [前往](https://linforce.github.io/rfic-notes/past_exams.html) |
