# 零時光網／因果相位網 (Causal Phase Network)

> [!WARNING]
> **本專案狀態**：探索性研究筆記與思想實驗，**不是**已發表或已驗證的物理理論。  
> **當前結論**：不知道可行性，且**已找到至少一個具體的數學死路**。我們非常歡迎任何形式的檢驗與挑戰。

---

## 這是什麼 / What this is
一個公開、可被檢驗、允許任何人挑戰的思想實驗：**能不能不預設時空背景，只靠因果偏序關係和量子振幅，同時湧現出 3+1 維時空與有質量物質？**  
目前的答案是：**不知道，且已經發現了嚴重的退化死路**（詳見 [STATUS.md](docs/STATUS.md) 的【已否定】部分與 `tests/test_appendix_b.py` 迴歸測試）。

## 這不是什麼 / What this is not
- **不是**同儕審查過的物理學研究。
- **不宣稱**推翻或取代標準模型、廣義相對論或任何已確立的物理學。
- **不是**「AI 發現新物理」的宣傳。本專案是人類提出物理直覺、多個 AI 系統交叉校對數學與文獻、並在大量推導被否定後留下的殘骸。詳細誕生過程請見 [專案產出過程說明 (HOW_THIS_WAS_MADE.md)](HOW_THIS_WAS_MADE.md)。

## 目前研究進度 / Current Status
### 目前已完成：
- **Finite causal-set diagnostic testbed** (診斷測試台)
- **Numerical validation infrastructure** (不變量與防溢位數值驗證)
- **1+1D and 2+1D smeared causal-set d'Alembertian benchmarks** (smeared 算子連續極限校準)
- **First continuum momentum-space calibration in 1+1D** (動量空間 IR/UV 飽和分析)

### 目前研究重點：
- **T1–CF-01 公開閱讀版階段總結（待複核）**：[English summary＋中文摘要](docs/foundations/t1_cf01_public_stage_summary_2026_10_30.md)，集中列出已合併結果的精確作用域、來源SHA、#101新穎性分類及尚未做到的事；#101文獻盤點已封存，兩KQ主問題與formal狀態不變，現行狀態以[STATUS](docs/STATUS.md)為準。
- **Theory-first premise and counterexample audit**：先區分輸入與湧現目標，審計 finite c／signature 的前提與未證橋接；見 [理論優先路線圖](docs/THEORY_FIRST_ROADMAP_DRAFT.md) 與 [T1＋T5 審計草稿](docs/foundations/t1_t5_premise_audit.md)。大規模驗證延後，不把探索結果當正式結論。
- **Stage 5C 與紙上探索**：6a-E 仍為 `PREREGISTRATION-INCOMPLETE`、Freeze-1a 為 `PENDING`，正式候選資格／評測仍未授權。[ACT-X-0001／E0](docs/STAGE5C_EXPLORATION_ACTIVATION.md) 已於生效 commit `0c386716701589c9a6b0b799636a808aacb9ade5` 啟動，範圍為 ACTIVE-PAPER-ONLY，允許另軌紙上 X-I／X-C。沒有主機、seed 或量測授權。契約定案後已有[另軌 X-C 紙上延遲回訊模型與信標反例](docs/foundations/conditional_delay_relay_signal_study_v0_1.md)，其限定解析已獨立複核，模型及物理詮釋仍為探索，不稱物理湧現或正式 PASS。有限出度舊題已由星形反例否定並保留；操作者選定的 [C2 P0.2 契約](docs/foundations/causal_transport_c2_problem_contract_v0_2.md) 已核准定案，固定3+1維無質量光錐目標；[具名紙上 M／V 研究](docs/foundations/c2_johnston_link_mv_study_v0_1.md) 已經獨立複核，限定確認固定來源與連續校準積分的平均／方差收斂；不等於原生探測點的讀值。[P0.3 撒點探測讀值契約](docs/foundations/causal_transport_c2_problem_contract_v0_3.md) 已核准定案；其後的[具名原生點 M_D／V_D 紙上研究](docs/foundations/c2_native_detector_mv_study_v0_1.md) 已經獨立複核，限定確認定案原生點校準求和的 M_D／V_D 與固定輸入機率收斂。這是密度歸一化校準延伸，不稱物理探測器、完整訊號或光速湧現。細項以 [STATUS](docs/STATUS.md) 為準。

- **C2–r3 串接（限定解析已確認）**：[問題契約r2](docs/foundations/c2_r3_response_bridge_problem_contract_v0_1.md)保留不變；[共享配置M／V／P／D研究](docs/foundations/c2_r3_shared_mvpd_study_v0_1.md)經PR #87 exact-head GO與CI #278後原樣合併，限定確認外加線性介面下的M、絕對V、P及單次判定D，保留非最優O(κ⁻¹ᐟ⁸⁰)界。物理詮釋仍探索；四項law比較只算介面構造，r3配對可識別性／穩定性與器件實現OPEN，不報時間／延遲／距離或c湧現。時間偏差原紀錄及reviewer裁定、操作者推送批准與本地版本公開查核限制見接觸帳§26；沒有新推導或科學執行。

- **T2＋T3限定解析已確認**：[T2總量審計](docs/foundations/t2_class_sum_audit_v0_1.md)與[T3 sector能力審計](docs/foundations/t3_sector_capability_audit_v0_1.md)經 #90 exact-head GO、CI #285成功後原樣合併main `a5f584a6`（tree `bc579c93`）。T2確認measure換算與條件式相消／改善式；T3確認§6各自有作用域的no-go及「需外加」判定，不構成全面spinor不可能定理。物理詮釋仍探索，具體class／F_N／分母界、一般intrinsic spinor與動力學仍OPEN；契約不改，C2暫停；該輪未構造K。

- **目前狀態：CHI-02 v0.1 與限定結構障礙依作用域封存；部分相對定向修約已生效、P.2 對稱上限、候選設計前提、公開輸入及 CHI-03 v0.1 規格已固定（2026-12-31）**：[#132 候選固定稿](docs/foundations/kq_quantum_process_chi02_candidate_spec_v0_1.md)經 Gemini 文本 GO 與 CI #383 成功後合併 main `f6159e62`；[#133 全部結果稿](docs/foundations/kq_quantum_process_chi02_full_results_v0_1.md)經 Gemini 文本與數學複核 GO、PR CI #385 成功後合併 main `25ee7a2a`，九筆有限目錄各恰一個翻轉對、四對 A／B 分離，`E-FINITE-ALL-PASS` 依有限作用域封存；[#134 C5-H／C5-M 目錄外結果](docs/foundations/kq_quantum_process_chi02_c5_full_results_v0_1.md) 經 Gemini 文本與數學 GO、PR CI run `49850077206` 成功後三步 rebase 合併 main `ed59ac49`，兩變體分別有五個與三個翻轉對，均 `E-RULE-FAIL`。不回寫九筆歷史 PASS 或 CHI-01 FAIL；並列 `EXTERNAL-REPLICATION-PENDING`，E0 `ACTIVE-PAPER-ONLY` 及 formal／raw／sealed／producer／seed 隔離不變。 [#136 對稱性與 PAW-M 紙上障礙](docs/foundations/kq_quantum_process_symmetry_obstruction_paper_v0_1.md) 經 Gemini 實質數學與文本 GO、CI #395 成功後 rebase 合併 main `dfcc66aa`（tree `b656b3b8`），main CI #396 success；S.1 為單筆不變翻轉對存在判準，S.2／PAW-M 反證全體合法非空邊圖普遍滿足同變與 (D.1)，不是全路線 no-go。操作者正式批准 [#137 部分相對定向修約 v0.1](docs/foundations/kq_quantum_process_partial_orientation_amendment_v0_1.md) 生效；Gemini 實質預審 GO、公開同 tree／diff、CI #397 Success 後 rebase 合併 main `8d8878d5`（tree `5677336b`），Main CI #398 Success。依 §5 僅對後續另版探索採 P.1／P.2 與新分類，保留全部舊契約歷史及原結果；有限規格履約不等於非平凡方向資訊，無 CHI-03、正式新資料或方向求值。 [#139 相對方向資訊前提登記](docs/foundations/kq_quantum_process_relative_orientation_information_rationale_v0_1.md)經 Gemini 預審 GO、PR CI #401 及 Main CI #402 成功固定；[#140 P.2 對稱上限紙上分析](docs/foundations/kq_quantum_process_p2_symmetry_upper_bound_paper_v0_1.md)經 Gemini 逐式實質數學與文本 GO、PR CI #403 首次成功後 rebase 合併 main `c4f60cfc`／tree `b97c08de`，其後 Main CI #404 首次成功。U.1–U.3 給單筆群相容的共同鎖定、強制未決及精確分割充要判準；PAW-M 有互不可比極大分割而無最大元，不是候選或物理因果證據。[#141 相對方向資訊候選設計前提登記 v0.1](docs/foundations/kq_quantum_process_relative_orientation_candidate_design_premise_v0_1.md) 經 Gemini 實質方法論與文本 GO、公開兩步同 diff／tree、PR CI #405 與 Main CI #406 首次 Success，Rebase 合併 main `f67fa14f`／tree `e47e2bea`；第一類資訊為完整無向 outcome 聯合分布及 incidence／端口關係，區分完整資料與表示對稱。操作者另行批准下一步公開輸入固定（9 筆原目錄、3 筆壓力例及 2 負控制），尚無 CHI-03 或方向求值；不改舊結果、修約或正式權限。 [#142 公開輸入固定 v0.1](docs/foundations/kq_quantum_process_relative_orientation_fixed_inputs_v0_1.md) 經 Gemini EXP-0293 實質數學與文本 GO、公開同 diff／tree、PR CI #407 及 Main CI #408 首次 Success，Rebase 合併 main `2afa6305`／tree `d14eebcc`。12 筆合法輸入（9＋3）與 2 筆負控制；B2-A/B 完整資料群階 2、第一類表示群階 4，非自動方向 FAIL；本目錄無獨立三頂點以上非平凡聯合關聯。操作者已授權第二步候選固定及有條件直接解除 Draft／Rebase 合併，不含第三步方向求值或科學執行。此為資料入口而非候選結果；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY。 [#143 CHI-03 v0.1 候選固定稿](docs/foundations/kq_quantum_process_chi03_candidate_spec_v0_1.md) 經 Gemini EXP-0296 逐式實質複核 GO、公開同 diff／完整 tree、PR CI #409 與 Main CI #410 首次 Success，Rebase 合併 main `f7c79a20`／tree `e2a27634`。規格為雙側預測資訊餘量、精確最大值全留，不是有限目錄方向結果。操作者其後明示批准第三步全量紙上求值與報告；仍不授權新增資料、候選公式或科學數值／符號程式；EXP-0296–0297。E0 ACTIVE-PAPER-ONLY、EXTERNAL-REPLICATION-PENDING。

### 尚未完成：
- **Emergent Dirac operator** (湧現自旋/手徵 Dirac 算子)
- **Manifold selection** (流形選擇/幾何相消機制)
- **Emergent spacetime** (時空湧現)
- **Gravity** (重力與愛因斯坦方程式極限)
- **Falsifiable new prediction** (可否證的物理預測)

## 專案目錄結構 / Directory Structure

```
├── README.md               # 專案介紹與入口說明
├── HOW_THIS_WAS_MADE.md    # 誠實記錄專案產出過程（人類直覺 + AI 交叉校對）
├── LICENSE-CODE            # 程式碼授權條款 (MIT License)
├── LICENSE-DOCS            # 文件內容授權條款 (CC-BY-4.0 License)
├── docs/
│   ├── handoff_v1.0.md     # 歷史完整交接與背景文件
│   ├── STATUS.md           # 目前研究狀態的最新事實來源 / current source of truth
│   └── foundations/        # Layer 0 / Gate 0 基礎研究與假說層
│       ├── README.md       # 基礎假說層目錄索引
│       ├── invariant_projection_hypothesis.md # 前時空不變量／投影假說提案
│       └── kinematic_selection.md             # Gate 0 入口：運動學選擇（Lorentzian 與有限 c 的選擇問題）
├── tests/                  # 測試程式夾（含 invariants、Q_test 與迴歸測試）
├── benchmarks/             # 基準效能與收斂驗證腳本夾（含 smeared d'Alembertian 2D/3D 與 order 驗證）
└── analysis/               # 分析腳本夾（含 2D 動量空間運算特徵分析）
```

## 為什麼公開 / Why this is public
因果集理論 (Causal Set Theory)、Feynman checkerboard 類模型、因果費米子系統等真實學術研究已存在數十年，本專案很可能只是在重新發現（或弄錯）已知的物理。  

公開專案是為了讓懂這個領域的物理學者或研究者能立刻指出「這在某某論文中已做過／已被排除」，這比讓它留在私有的 AI 對話記錄中更有價值。

## 如何參與與交流 / How to contribute
- **提提案或修正**：請先閱讀 [交接文件 (docs/handoff_v1.0.md)](docs/handoff_v1.0.md) 與 [狀態表 (docs/STATUS.md)](docs/STATUS.md)。
  > [!TIP]
  > 新對話、新協作者或 AI 應優先閱讀 `docs/STATUS.md` 取得目前最新研究狀態，再用 `docs/handoff_v1.0.md` 補足歷史背景。
- **進行修改**：任何修改或提案提交 PR 前，必須先通過本地的 `tests/` 迴歸測試。
- **六道關卡 Issues**：我們使用 GitHub Issues 對應研究路線圖的「六道關卡」（含 Gate 0 前置與 Gate A~E），每個關卡都有對應的 Issue 與 Checklist（參見 Issues 頁面，Gate D 已概念拆分為 D1/D2 但保留原 Issue 4 編號）。
- **直覺探討**：未成形的直覺、物理聯想或大膽猜想，請發布在 **GitHub Discussions**，不要與正式提案混在 Issues 或代碼庫中。

## 授權條款 / License
- **文字與文件內容**：採用 [CC-BY-4.0](LICENSE-DOCS) 授權。
- **程式碼與演算法**：採用 [MIT License](LICENSE-CODE) 授權。
*(注意：此授權聲明不構成法律建議，正式採用前請自行確認條款符合需求。)*
