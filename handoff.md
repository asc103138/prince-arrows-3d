# Handoff 交接紀錄 — 王子折箭 3D 沉浸式舞台閱讀體驗

## 最新狀態（2026-12-01 收工）
- **目前階段**：v1.0.1 舞台視角與 3D 箭矢細節修正完成，已透過 `ego-browser` 實機驗證並部署至 GitHub Pages。
- **GitHub Repo**：`https://github.com/asc103138/prince-arrows-3d`
- **GitHub Pages**：`https://asc103138.github.io/prince-arrows-3d/`
- **RDQ 規格卡歸檔**：
  - [`rdq/RDQ-spec-wangzi-3d-20261130.md`](./rdq/RDQ-spec-wangzi-3d-20261130.md)（主體架構、角色與三幕劇互動規格）
  - [`rdq/RDQ-spec-wangzi-props-20261130.md`](./rdq/RDQ-spec-wangzi-props-20261130.md)（Loft/Lathe 全場景物理部件重製與 `1.20m` 走動視角規格）

## 已完成里程碑
1. 拆解 `3D聖誕English.txt` 單檔純 WebGL2 架構，套用至翰林四上國語 L09《王子折箭》。
2. 逐字核對課本 PDF（P.98–111）並通過 `g4-curriculum-review` 三階漏斗審查。
3. 實作 6 位課本插畫配色 Q 版分節角色，以及 21 組課文括號舞台動作即時 3D 演出與 Lip-sync 張口說話。
4. 以 `makeParamSurface`（Loft）與 `makeLathe` 重製木床、垂墜摺紋毛絨棉被、三足柴火盆、紅渦紋箭袋、案几藥碗、四腳木凳、束繩門簾、原木桁架與落地接觸暗影。
5. 實作 `1.20m` Q 版平視視角、平滑阻尼步伐、`±1.5cm` 漫步律動、慣性轉頭與 `3m` 近距溫和輔助吸附。
6. **（2026-12-01）修正第二幕舞台運鏡視角**（`227548a`）：將第二幕 `viewSpot` 移至 `(-1.25, 13.85)` 回望舞台正面，使四位王子與王后皆正面入鏡；並修正近距轉身最短角差計算。
7. **（2026-12-01）重製第三幕手持 3D 箭矢與十枝箭一把**（`f3dc1db`）：以 `drawSingleArrow3D` 與 `TEN_BUNDLE_OFFSETS` 取代純圓柱佔位，呈現木紋箭桿、流線金屬箭簇、紅白箭羽與十枝箭金銅束帶。

## 後續可延伸方向（待教師指示）
- 若課堂實測後想加入語音朗讀（Web Speech API / 預錄台詞）或學習歷程作答紀錄（GAS / Google Sheets），可在此單檔架構上擴充。
