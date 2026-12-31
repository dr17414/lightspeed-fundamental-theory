# 專案結論與研究狀態 (STATUS.md)

本文件為「零時光網／因果相位網」專案的常駐更新狀態頁。每次有新結論、新提案或否定結果時，應優先更新此處，避免每次都大幅修改主交接文件。

---

## 1. 標記與狀態定義

在專案文件與討論中，所有結論、猜想與模型均採用以下五種標記分類：

| 標記 | 英文對應 | 意思 | 後續處理方式 |
| :--- | :--- | :--- | :--- |
| **【已知】** | **Known** | 現有物理或數學已有可靠學術文獻與理論依據。 | 可以當作限制條件與基底，但引用時仍須精確。 |
| **【已確認】** | **Confirmed** | 本專案中的特定推導與數值模擬已經過核對無誤。 | 可以繼續沿用；若未來有改動必須說明理由。 |
| **【提案】** | **Proposed** | 目前看來合理、但尚未被證明的全新構想或假說。 | 須有完整可檢查的推導、精確反例或適用的驗證；敘述與測試不自動代替證明。 |
| **【探索】** | **Exploratory** | 有可檢查的推導片段或精確例支持，但一般性、橋接或獨立複核尚未完成。 | 可用於研究排序；引用時保留未證前提，不得冒充已確認、scientific PASS 或執行授權。 |
| **【已否定】** | **Rejected** | 已找到明確的物理／數學矛盾，或被證明必然失效的方案。 | **不得再作為後續理論設計的支柱**。 |

---

## 2. 結論與核心主張狀態清單

**現行紙上探索（ACT-X-0001／E0，已生效）：** PR #78 的核准 head
`69e57e4183792c02ba17615b1afce89ee2c71e57` 原樣合併 main
`0c386716701589c9a6b0b799636a808aacb9ade5`，merge tree
`c8e4e6ffae89718f77cc70431423244b88b53e79` 與獨立 GO 相同。CI #255 為
556 passed／5 既有 warnings，integrity 通過。[ACT-X-0001](STAGE5C_EXPLORATION_ACTIVATION.md)
於 Git committer 時間 UTC 2026-10-12 09:57:23／台北17:57:23 生效，範圍 ACTIVE-PAPER-ONLY。
正式候選資格／評測、來源禁用／未知隔離、core／gate、fresh holdout／burn／spending
與執行限制全保留；不是 scientific PASS，未授權主機／量測／研究 RNG／seed／程式模型。
操作者已選「訊號回應」；[X-SIGNAL-RESPONSE-P0.1 r3](foundations/signal_response_problem_contract_v0_1.md)
已由 PR #79 head `ea487295…`／tree `312e3142…` 獨立 GO 原樣合併
`ac2226ee08a8babf71e326a7aabcd71388e24515`；CI #259為556 passed／5既有warnings。
契約定案後首次構造[具名 X-C 紙上研究](foundations/conditional_delay_relay_signal_study_v0_1.md)：
`X-SIGNAL-DELAY-RELAY-v0.1` 與負模型 `X-SIGNAL-BEACON-CONTROL-v0.1`，
兩項解析結果經 Claude 對 PR #80 head `f1017f88…`／tree `429da9a1…` 複核，
限定升格【已確認／C1–C6 下的解析】，模型及物理詮釋仍【探索】。
CI #261 為556 passed／5既有warnings、integrity通過；原樣合併 main
`0f88bf2e46e0864bdffba865e81eeefce0cc428f`，tree 與 GO 相同。
現在有紙上模型，不再稱全部 model ID NONE；尚無正式候選 K。
外加 tick、移位鏈、局部 XOR 與理想無串音均列前提，回訊判準／串接不放寬。
沒有實作、執行、RNG、seed、主機或量測，沒有 scientific PASS；B6物質實現與原OPEN不關閉。
來源／新申報追加EXP-0027–0040，舊版本／失敗／UNKNOWN保留。tick／rod目標不另擴域。
C2 [P0.1 原題](foundations/causal_transport_c2_problem_contract_v0_1.md) 因 Claude 在複核提出
星形反例而限定否定：同構等變、方向、非空與統一有界出支持四項不能聯立。
PR #81 r1 `02645cae…`／tree `6d4436e7…` 未 GO、未合併；此簡單反例及原稿保留。
不推成所有訊號／因果集的 no-go。操作者選方向1，改交
[X-CAUSAL-TRANSPORT-C2-P0.2](foundations/causal_transport_c2_problem_contract_v0_2.md)
經 Claude 對 PR #81 r2 head `b0f53948…`／tree `3e415ff4…` GO，CI #264 綠
（556 passed／5既有warnings、integrity通過），原樣合併
`c5bc9c6533f34c3121f793e68e3710cc9f67f6e5`，tree相同，問題契約定案。
其後 [X-C2-LINK-MV-v0.1](foundations/c2_johnston_link_mv_study_v0_1.md)
經Claude對PR #82 head `1e067c63…`／tree `3b53b07a…`逐式手算GO，CI #266綠
（556 passed／5既有warnings、integrity通過）後原樣合併
`f43762f2917a3b2ce86782d1b4de033b2075da3f`，tree與GO相同。
限定升格【已確認／固定來源augmented-endpoint Lebesgue M／V及機率收斂】。
具名參照 `X-C2-JOHNSTON-LINK-v0.1` 與物理詮釋仍【探索】；M明列文獻覆核，
V沒有假設link獨立，但連續積分的平均作用不能直接搬給原生探測點。
不稱a.s.／逐點／sampled-pair／器件或c已湧現，不產生scientific PASS。
[X-CAUSAL-TRANSPORT-C2-P0.3](foundations/causal_transport_c2_problem_contract_v0_3.md)
經Claude對PR #83 head `7271b215…`／tree `aa53f2b1…`給GO，CI #268綠
（556 passed／5既有warnings、integrity通過）後原樣合併
`8a8524cdfdd34934d629547449c92d0668a34cc6`，tree相同，契約此時定案。
其後[X-C2-NATIVE-MV-v0.1](foundations/c2_native_detector_mv_study_v0_1.md)
經Claude對PR #84 exact head `577ea0e3…`／tree `1ddfc5fd…`逐式手算GO，
CI #270綠（556 passed／5既有warnings、integrity通過）後原樣合併
`8839df0eb8bff88dd6e040b8c81ee60117932445`，tree與GO相同。
限定升格【已確認／定案原生點校準求和的M_D／V_D與機率收斂】，
讀值 `X-C2-NATIVE-READOUT-v0.1`／核 `X-C2-JOHNSTON-LINK-v0.1` 的物理詮釋仍探索。
Mecke期望恆等式、Var S=Var F+D−J、有符號阻擋項及兩項O(κ⁻¹ᐟ²)界保持原式；
整體仍是非最優O(κ⁻¹ᐟ²⁰)校準延伸，不稱a.s.／逐點／全φ一致、器件／回訊或c湧現。
本輪只有複核／狀態紀錄，沒有新推導、研究選題、權重／law或科學執行。
原P0.2／P0.3全文、已核准證明、r3、所有formal／OPEN及凍結來源保留。

**C2–r3共享配置雙段讀值的限定解析已確認（2026-10-19）：**
[X-C2-R3-BRIDGE-P0.1 r2](foundations/c2_r3_response_bridge_problem_contract_v0_1.md)
在head b4e3deb1／tree435fc3e8獲Claude GO，CI #276 success後原樣合併
`7bc202b586167ac2eb15a12a8846ec59e90d2a9f`，tree相同。契約全文與r1／r2歷史保留。
[X-C2-R3-SHARED-MVPD-v0.1](foundations/c2_r3_shared_mvpd_study_v0_1.md)：
補H平滑性與C良定性，轉用一致單段bias給M，另以高階矩／共享Π的L²比較給V，
再分別推P與固定閾值D；保守V界O(κ⁻¹ᐟ⁸⁰)保持非最優。
Claude對PR #87 head `924c90c1bb89d887fd140d3795c6bec147c6f865`／tree
`e7d4c476e762d2b091c010e5f2d8a19269ed1233` 給GO，CI #278 success後原樣合併
main `6cd3eb4386582eb80e528b631673b6b8aebca647`，tree相同。
限定升格【已確認／定案共享配置雙段讀值（外加線性介面）的M、絕對V、P與單次判定D】；
只限契約固定輸入與量詞，物理詮釋仍探索。
沒有新核／回應介面／權重／窗口，也不把四項構造性law當成果。
配對可識別性、穩定性／failure及物理實現仍OPEN，不報時間／延遲／距離。
EXP-0054逐字本人申報、0055作者同步scope只追加於接觸帳§26；EXP-0051時間偏差保留，
Claude裁定不阻擋，因r2判準與合併blob未變；不倒填最早推理時間。
公開推送批准人是操作者，Claude只提供預讀建議與後續exact-head GO。
舊本地commit2247edb4及tree7adb918b未公開，外部不能直接由Git驗證其與公開tree的差異；
reviewer實際比對的是上傳研究稿／接觸帳與公開版本，不擴張其查核範圍。
無科學執行或scientific PASS；原formal／凍結來源、所有UNKNOWN與禁止資料隔離不改。

下方 #75–78 的 pending／未生效文字是各次歷史狀態，現行權限引用上述生效 SHA／E0。

**目前狀態：CHI-01／CHI-02 依原作用域封存；PAW-M 限定障礙、部分相對定向生效修約、P.2 對稱上限、候選設計前提、公開輸入及 CHI-03 v0.1 規格已固定（2026-12-31）：**

#106經Claude exact-head GO（head `a38542f097da629c63ef531717a95c1e0ea23f9f`）；
GPT直接核對CI #323（run `42009322713`）同head首次因既有`/proc`程序消失競態失敗，
重跑失敗job後completed／success，再依操作者限定授權原樣squash main
`b2532a67710526fbaa011ee5ab7da9218a703b72`，tree
`d023341965602f0e17c4c9635d08f9e0525030ec`與GO head相同，唯一parent `5d7f6e34`；
Git committer台北2026-11-05 19:32:09。Claude沒有API權限核實CI，僅按操作者轉述；
其r2複核與合併後方向提示原句見接觸帳§62 EXP-0131–0132，GPT接觸見EXP-0133。

[IB-01規格](foundations/kq_initial_boundary_attempt_spec_v0_1.md)與
[固定研究稿](foundations/kq_initial_boundary_attempt_study_v0_1.md)原樣保留，
六例完整FAIL／undefined與限定紙上推導已複核：C₃守恆及Green識別FAIL；
C₄的{1}與{3}已定義面守恆FAIL，{4}合法面另有奇異、該面undefined；
diamond原P不可比對的microcausality FAIL。本版IB-01對全域量詞FAIL封存，
**不**推出所有P0.2可能K或因果序先行路線的no-go；不改係數、規則、面或判準。

Claude合併後提出dual star的初值容量／仿射L計數／微因果障礙提示；
[限定紙上稿](foundations/kq_dual_star_initial_data_obstruction_study_v0_1.md)
經#108 exact head `faa2075d`複核GO、同head CI #328（run `42192873267`）成功，
原樣合併main `e2f8e8123bd46c7b6811c4a04f1a6ab726085863`，tree
`242e31d22a3686b9369ca551b44e4e14a1b92088`與GO head相同，唯一parent
`12f42061`、committer台北2026-11-06 18:25:05。這是**P0.2＋B-01 限定障礙**，
不擴為整條因果序先行路線no-go；IB-01固定版FAIL保留。Claude複核與作者接觸
見接觸帳§65–66，#106本地／公開對照見§61。

操作者選定「內部事件可帶入量子自由度」的修約方向；
[P0.3問題契約](foundations/kq_conditional_internal_innovation_problem_contract_v0_3.md)
§1把現行P0.2 §3任何合法β在dual star被迫B₀={a}列為較#108更廣的新引理；
§2–6固定新的問題型別與停止條件，保留完整D_KQ、原P微因果、逐輸入非零傳播。
PR #109由Claude代推送並獨立複核GO，CI #330同head成功，原樣合併main
`59926a64b89f0750729b588ceae33a9c64aa55c9`，tree
`c13f9b9ef4c00499b70c98568e02b56f322c53a2`與GO head相同；
唯一parent `e2f8e812`、Git committer台北2026-11-08 13:25:38。
squash標題殘留Claude所取「（draft）」不改契約GO；遠端`p03-contract`已由操作者刪除，
PR head紀錄仍保留，相關原句逐字見接觸帳§68 EXP-0144–0148。
[Q-01純資料登記稿](foundations/kq_p03_correlated_innovation_data_registration_v0_1.md)
經PR #110 exact head `1694bb07`／tree `b39c2058`獨立GO，CI #333同head首次成功後
原樣squash main `9db3ba7d7de71a61bdfb90dd2ed31bbc863271bf`，tree相同、
唯一parent `59926a64`，committer台北2026-11-09 20:18:00。資料GO已取得；
遠端`q01-data`由操作者刪除，PR head引用仍保留。Claude的r2與合併後申報
逐字見接觸帳§71 EXP-0152–0153，GPT合併核對見EXP-0154。
[dual star span 限定紙上稿](foundations/kq_p03_dual_star_span_obstruction_paper_v0_1.md)
經PR #111 exact head `a2c205ecdfff1f60748f7c1fb317dd3adc888cf3`／tree
`14c82a2add3c5aa01bea41c918055bd3a7d24ac8`由Claude逐式複核GO；
CI #335同head completed／success後原樣squash main
`80c55c1e3d0e59538f65118702d8981ae64fb7c1`，tree相同，唯一parent
`9db3ba7d`，committer台北2026-11-09 21:32:57。Q-01下的原P微因果與
逐輸入§7(b)衝突已限定確認；一般資料的同類結論**額外要求邊界投影滿射**，
非滿射類未決，不能宣稱一般P0.3 no-go。Claude原句及GPT合併核對見
接觸帳§73 EXP-0159–0160，Markdown跳脫說明同處。
[階段整理](foundations/kq_p03_stage_checkpoint_2026_11_09.md)經 PR #112
exact head `d426297c6f2d737436fde5c055c74ee5159cdfdf`／tree
`5ee6f754a7ae42d28592bc2770ab49a77ba729d8` 由 Claude 複核 GO，
同 head CI #337 success 後原樣合併 main
`305ca0be1a9619e06164cf192db3fedc6ea3b6d5`、同 tree、唯一 parent
`80c55c1e`，committer 台北 2026-11-10 13:11:30；遠端 `stage-checkpoint`
已不存在。Claude 兩段原句與 GPT 合併核對見接觸帳 §75 EXP-0163–0165。
操作者另授權[§7(b) 物理理由短稿](foundations/kq_span_two_on_symmetric_inputs_rationale_v0_1.md)，
經 PR #113 exact head `cfd495c298856821784081b61888086d0e490e2d`／tree
`8d8e6b3abac044bd970520ff8e1e85f7dcb376b7` 獨立複核 GO、同 head
CI #340 success 後，原樣合併 main `93b75dc598e3ca83a66205fd18599fac317c7b1e`，
同 tree、唯一 parent `305ca0be`，committer 台北 2026-11-12 14:30:04；
遠端 `span-rationale` 已由操作者刪除。Claude 的 r2 和合併後申報見
接觸帳 §78 EXP-0170–0171；本稿結論只支持啟動修約審查。
操作者隨後選擇起草[§7(b) 修約審查提案](foundations/kq_span_amendment_review_proposal_v0_1.md)；
PR #114 exact head `aa36032c354986a2c49f307f8e70bef1d8f36e42`／tree
`d7666db71d8531325670369bf20c23fe22503272` 經 Claude 複核 GO、
CI #342 同 head 成功後合併 main
`4a543e6768b5d488718762194ea34c46708fd29c`，tree 相同、唯一 parent
`93b75dc5`，committer 台北 2026-11-15 16:14:04。這個 GO **只是提案可審**。
Claude 本人原句與 GPT 合併接觸見接觸帳 §80 EXP-0174–0175。
操作者其後明確選擇「採納 (b′)，起草 P0.4」；
[P0.4 契約](foundations/kq_conditional_internal_innovation_problem_contract_v0_4.md)
經 PR #115 exact-head `c96500b31ff0ee9bbf97a4db1c83fa7dd7b52057`
獨立複核 GO、CI #344 同 head 首次成功後原樣合併 main
`655e9605e1b6fa51babf59f187cbd715cce146fd`，tree
`53e8de0831b1894983c48d9f43a781cd163f5aa2` 與受審 head 相同，
唯一 parent `4a543e67`，committer 台北 2026-11-15 21:09:58。
新 (b′) 正式生效，僅開放第二道資料門檻；遠端 `p04-contract`、
`span-amendment` 已由 Claude 後續核對不存在。Claude 兩段申報與
GPT 合併接觸見接觸帳 §82 EXP-0177–0179；兩項非阻擋建議已登記。
[Q-02 純資料](foundations/kq_p04_correlated_innovation_data_registration_v0_1.md)
重新登記 Q-01 law 並以鏈族證 (4.3)，經 PR #116 exact head
`3e045cb2a5480c8b8574884057121178879f1491` 由 Claude 獨立複核 GO，
CI #346 同 head 首次成功後原樣合併 main
`aa9d2fd3d20d0df588a74961ca45ea21811fd67e`，tree
`853fc46c448d84249274db875aff22ecfeb30baa` 與 GO head 相同，
唯一 parent `655e9605`，committer 台北 2026-11-15 22:24:21。
舊 Q-01 GO 不繼承；本版 Q-02 取得 P0.4 資料 GO。Claude 兩段本人
原句與 GPT 合併／分支更正見接觸帳 §84 EXP-0181–0183。
遠端 `q02-data` 於原規格撰寫時待刪，現已由操作者刪除。
[IK-01 第三道規格](foundations/kq_p04_internal_innovation_attempt_spec_v0_1.md)
經 PR #117 exact head `9aa67745505b21eccabfb41e760df80b4a7c3b6b`
由 Claude 獨立規格 GO、同 head CI #348 成功後原樣合併 main
`6f8b4a17b5067ef62b43e15617ec623a489b84f3`；tree
`97b5b67b4471b8c587f42e3052e84ed0a2141121` 等於 GO head，
唯一 parent `aa9d2fd3`，committer 台北 2026-11-16 00:06:26。
本地先行 `dd973cea` 與公開 `ce8baeb7` 同 tree `deff5808`。
遠端 `ik01-spec` 已由操作者刪除。Claude 原句及 GPT 合併接觸見接觸帳
§86 EXP-0185–0186。[IK-01 紙上研究稿](foundations/kq_p04_ik01_paper_study_v0_1.md)
依 §8 先列固定目錄含 FAIL，得本版 Q-02＋固定 K 的限定 FAIL：
$K_{2,2}$ 微因果、鏈守恆／Green、diamond 第二面微因果／守恆／Green。
#118 r2 exact head `4f8b7033` 經獨立 GO、CI #351 同 head 首次成功後
合併 main `0fda7d36`，tree `9437cfe0` 同 GO head，唯一 parent
`6f8b4a17`，committer 台北 2026-11-16 18:54:22；
遠端 `ik01-study`、`ik01-spec` 已由操作者刪除。EXP-0188 中的
`\_` 只是 Markdown 跳脫。新[K₂,₂ 不讀 L 限定障礙證明稿](foundations/kq_p04_k22_order_only_obstruction_paper_v0_1.md)
以 Q-02 原樣資料與原 P 微因果，推得此子類若要非零同源傳播即在
$c_1\parallel c_2$ 失敗；#119 exact head `d8bb4f08` 已獨立 GO，CI #353 第一次因既有 `/proc` 競態失敗、第二次同 head 重跑成功後合併 main `7884ec87`，tree `3c1b975f` 同 GO head。限定結論只及不讀 L 類。[#120 下一版 K 必要條件盤點](foundations/kq_p04_next_k_necessary_conditions_paper_v0_1.md)經 Claude exact-head GO、CI #355 首次同 head 成功後合併 main `ff446fd0`，tree `50ebf04e` 與 GO head `8591ee92` 相同，唯一 parent `7884ec87`，committer 台北 2026-11-18 09:15:06。Q-02 的 diamond 只在兩面逆存在且完整守恆時有 `G_R(d,b)=G_R(d,c)=0`，等價於每 L 的 `K(d,b)=K(d,c)=0`；沿用 IK.S1 的矛盾另列，其他 Green 式與其他形狀未決。遠端 `next-k-conditions` 已刪；早期 `codex/…` 分支不動。[#121 階段整理](foundations/kq_p04_stage_checkpoint_2026_11_18.md)列已證範圍、未決與選項代價；其合併身分及本次比較見下段。
[#121 階段整理](foundations/kq_p04_stage_checkpoint_2026_11_18.md)經 Claude exact-head GO、CI #357 同 head 首次成功後合併 main `4b952a5f`，tree `cbeb3d49` 同 GO head `41574ab2`，唯一 parent `ff446fd0`，committer 台北 2026-11-18 12:04:08；遠端 `p04-checkpoint` 已由操作者刪除。[#122 兩路比較框架](foundations/kq_two_routes_comparison_framework_2026_11_19.md)以「標準與空表」獨立 commit 在前、填表在後，四步 rebase 合併 main `b96a87f8`／tree `4b06558d`，CI #359 同 head 成功；其比較不是轉向 GO。操作者此後選擇量子過程先行；[轉向決定紀錄](foundations/kq_quantum_process_pivot_decision_2026_11_23.md)經 Claude exact-head GO、CI #361 首次同 head 成功後兩步 rebase 合併 main `e39da6c3`／tree `87c7d880`。#122 §3 的 11/3 兩項條件仍為「部分」與「未滿足／未盤點」，不冒稱已觸發。P0.4／Q-02、IK-01 FAIL、#108／#111／#119／#120、T1–T3 依原作用域封存，未決義務暫停，不擴大為因果序 no-go；新[八來源有界文獻盤點](foundations/kq_quantum_process_literature_inventory_2026_11_23.md)先固定問題／來源，再讀指定原文，經 Claude exact-head GO、CI #363 同 head 首次成功後三步 rebase 合併 main `2e253d2d`／tree `7e3187d3`，parent 鏈及同 tree 見接觸帳 EXP-0219–0221；兩條遠端分支已由操作者刪除。S6／S7 的 B 類定位不等於局部方向或 3+1／時間箭頭已湧現。[局部方向問題契約](foundations/kq_quantum_process_local_direction_problem_contract_v0_1.md)經 Claude r4 文字 GO、CI #368 同 head 成功後以五步 rebase 合併 main `12d027ab`／tree `04f184e7`，只固定輸入型別、唯一性及具名 FAIL；[公開資料門檻準備稿](foundations/kq_quantum_process_data_gate_preparation_2026_12_06.md)經 Gemini 文本 GO、CI #370 同 head 成功後以兩步 rebase 合併 main `55f7be1e`／tree `ab357e55`；操作者選擇 GPT／Gemini 雙 AI 全公開探索，[#127 修約](foundations/kq_quantum_process_open_exploration_amendment_v0_1.md)經 Gemini 文本 GO、CI #372 同 head 成功後兩步 rebase 合併 main `ad685d86`／tree `776f155d`；新版本改用公開輸入→固定 χ→全部結果，不回寫 #125／#126 歷史。[公開輸入 v0.1](foundations/kq_quantum_process_public_inputs_v0_1.md)經 Gemini 文本 GO、CI #374 同 head 成功後兩步 rebase 合併 main `c3c8c407`／tree `76b0b13f`；[CHI-01 候選固定稿](foundations/kq_quantum_process_chi01_candidate_spec_v0_1.md)經 Gemini 文本 GO、CI #376 同 head 成功後兩步 rebase 合併 main `03780d24`／tree `314dba3a`；[全部結果](foundations/kq_quantum_process_chi01_full_results_v0_1.md)經 Gemini 文本 GO、CI #378 同 head 成功後兩步 rebase 合併 main `01288b09`／tree `53696a0d`，Y3-B、C3-A 各三個翻轉對，CHI-01 v0.1 以 E-RULE-FAIL 封存；[下一版前提理由登記](foundations/kq_quantum_process_next_candidate_premise_note_2026_12_10.md)經 Gemini 本地 patch 文本 GO、CI #380 同 head 第三次成功後兩步 rebase 合併 main `50f5e90d`／tree `a09dbc84`；[CHI-02 紙上候選](foundations/kq_quantum_process_chi02_candidate_spec_v0_1.md)經 Gemini 文本 GO、CI #383 run `48623229919` 同 head 首次成功後三步 rebase 合併 main `f6159e62`／tree `a843eb26`；[全部紙上結果](foundations/kq_quantum_process_chi02_full_results_v0_1.md)逐列給出九筆有效輸入與兩負控制，經 Gemini 文本與數學 GO、PR CI #385 成功後合併 main `25ee7a2a`，九筆有限目錄 `E-FINITE-ALL-PASS` 依其有限作用域封存；[#134 C5-H／C5-M 目錄外結果](foundations/kq_quantum_process_chi02_c5_full_results_v0_1.md) 經 Gemini 文本與數學 GO、PR CI run `49850077206` 成功後三步 rebase 合併 main `ed59ac49`，兩變體分別有五個與三個全局翻轉對，均違反 (D.1) 而記 `E-RULE-FAIL`；Main CI run `49967238680` success，`EXTERNAL-REPLICATION-PENDING` 不變。E0 僅紙上，舊 Q-01、#111 作用域不變。 [#136 對稱相容性與 PAW-M 證明](foundations/kq_quantum_process_symmetry_obstruction_paper_v0_1.md) 經 Gemini 實質數學與文本 GO、CI #395 run `50728160478` 同 head 成功後三步 rebase 合併 main `dfcc66aa`／tree `b656b3b8`，Main CI #396 run `50745808299` success。S.1 及 S.2 證明和 PAW-M 合法性、非空邊單純連通圖頂點優先最小性封存；僅反證全體合法圖普遍同變唯一，不構成全路線 no-go。操作者正式批准 [#137 部分相對定向修約 v0.1](foundations/kq_quantum_process_partial_orientation_amendment_v0_1.md) 生效；Gemini 本地實質預審 GO、公開同 tree／diff、CI #397 run `50846161826` 同 head Success 後兩步 rebase 合併 main `8d8878d5`／tree `5677336b`，Main CI #398 run `51091885339` Success。僅依 §5 替換未來另版探索的指定義務，P.1／P.2、完整集合及有限規格履約不等於非平凡方向資訊；不回寫 #125/#127 及既有結果，未製作 CHI-03 或求值。EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY 不變。 [#139 相對方向資訊前提登記](foundations/kq_quantum_process_relative_orientation_information_rationale_v0_1.md)經 Gemini 預審 GO、PR CI #401、Main CI #402 首次 Success，兩步 rebase 合併 main `b59a3672`／tree `f910e21c`；[#140 P.2 對稱上限紙上分析](foundations/kq_quantum_process_p2_symmetry_upper_bound_paper_v0_1.md)經 Gemini 逐式實質數學與文本 GO、公開兩步同 diff／完整 tree 與 PR CI #403 run `52147780754` 首次 Success 後 rebase 合併 main `c4f60cfc`／tree `b97c08de`，Main CI #404 run `52213829288` 首次 Success。U.1–U.3 為單筆群相容共同鎖定、強制未決、精確分割充要判準；PAW-M 有兩個互不可比極大分割且無最大元，不能直接合併逐對可能關係，不是跨資料同變候選或物理方向。三層 SHA、技術驗證及 Gemini 接觸詳 EXP-0285–0287。[#141 相對方向資訊候選設計前提登記 v0.1](foundations/kq_quantum_process_relative_orientation_candidate_design_premise_v0_1.md) 經 Gemini EXP-0289 實質方法論與文本 GO、公開兩步同 diff／完整 tree、PR CI #405（Run 52466401437）首次 Success 後 Rebase 合併 main `f67fa14f`／tree `e47e2bea`，Main CI #406（Run 52471504832）首次 Success。兩步三層 SHA、完整 tree 與技術紀錄見 EXP-0289–0291。第一類資訊限完整無向 outcome 聯合分布及 incidence／端口關係、合法型別／維度，分開完整資料對稱與表示對稱；操作者另行批准下一步公開輸入固定（9＋3＋2），未固定新候選或方向求值，不把有限履約、定向排除與非平凡分塊混稱；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY 不變。 [#142 公開輸入固定 v0.1](foundations/kq_quantum_process_relative_orientation_fixed_inputs_v0_1.md) 經 Gemini EXP-0293 實質數學與文本 GO、公開同 diff／tree、PR CI #407 及 Main CI #408 首次 Success，Rebase 合併 main `2afa6305`／tree `d14eebcc`。12 筆合法輸入（9＋3）與 2 筆負控制；B2-A/B 完整資料群階 2、第一類表示群階 4，非自動方向 FAIL；本目錄無獨立三頂點以上非平凡聯合關聯。操作者已授權第二步候選固定及有條件直接解除 Draft／Rebase 合併，不含第三步方向求值或科學執行。此為資料入口而非候選結果；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY。 [#143 CHI-03 v0.1 候選固定稿](foundations/kq_quantum_process_chi03_candidate_spec_v0_1.md) 經 Gemini EXP-0296 逐式實質複核 GO、公開同 diff／完整 tree、PR CI #409 與 Main CI #410 首次 Success，Rebase 合併 main `f7c79a20`／tree `e2a27634`。規格為雙側預測資訊餘量、精確最大值全留，不是有限目錄方向結果。操作者其後明示批准第三步全量紙上求值與報告；仍不授權新增資料、候選公式或科學數值／符號程式；EXP-0296–0297。E0 ACTIVE-PAPER-ONLY、EXTERNAL-REPLICATION-PENDING。
原始輸入與P0.1仍OPEN。
探索軌不具§5.2.1(v)資格，formal／E0、A／B、UNKNOWN、
G0-B／G0-C及全部隔離維持；item7不可ADOPT、item8 OPEN、6a-E PREREGISTRATION-INCOMPLETE、
Freeze-1a PENDING不變。本輪只作紙上解析，沒有科學數值／符號程式、RNG／撒點／producer／raw／sealed資料或seed。

**前份交付：T6限定解析已確認（2026-10-21）：**

【已確認／限定解析：任意已給 CAR 資料下的條件式必要界（A=Q+R、0≤Q≤A、Riesz 表示、charged／self-dual 必要式、正部分障礙、form 保留與逐對極限）】

PR #93 exact head `9c26d4729462ae03688b24341b019c05e443a54a`／tree
`1a85110bc0e3d44a64efa2a9f6df24deff5c0208`取得操作者轉交的Claude GO；
CI #292（run39466497029）success後轉ready並原樣squash合併main
`630d4628b7e8603a08d2167a92122b3073dc9759`，merge tree與核准tree完全相同。
Git committer時間為2026-10-21 12:10:52 Asia/Taipei（UTC04:10:52）。
限定確認已知CAR代數必要條件與抽象轉用；物理詮釋、同一K的Green到總CAR form、
state／pairing／time來源與量子continuum對接仍OPEN。沒有新的量子實現或新穎性結論。
探索軌，不具 §5.2.1(v) 依據資格；D.1第8項A／B、E0、全部formal、
item7不可ADOPT、item8 OPEN、6a-E／Freeze-1a及UNKNOWN／禁止資料隔離不變。
本輪只封存複核與同步狀態；下一研究方向尚未選定，不開始構造或文獻盤點。

以下待審文字保留為#93提交時點歷史。

**探索軌，不具 §5.2.1(v) 依據資格。**

[T6契約r2](foundations/t6_quantum_necessity_problem_contract_v0_1.md) exact head ada4b412／tree12634a4a
取得Claude增量GO，CI #290 run39444635314及job118703171118全部成功後，原樣合併main
`865d74a37960a76e1585ec5065ff21ff76395e2d`，tree `12634a4a80ee9b5aa11d2353da419249c972d767`。
Git committer UTC17:14:49／台北次日01:14:49，契約blob ce332f5f不改。
0068已在原ID逐字補齊，三項開始條件及merge tree核對後才開始本輪新策略／推導，無本輪時間偏差。
r1、r2與舊待補／待審敘述作歷史保留；0073本人原句及0074作者scope只追加於接觸帳§34。

[具名義務審計 X-T6-QUANTUM-OBLIGATION-AUDIT-v0.1](foundations/t6_quantum_obligation_audit_v0_1.md)
現為【探索／完整紙上稿待exact-head獨立複核】，model ID NONE，限1+1 massless two-sector比較路徑。
新稿對任意已給資料證A=Q+R、0≤Q≤A及負方向的正state障礙，並交null quotient／Riesz表示、
charged異常兩點與self-dual Γ分型、scalar positive-part轉用障礙、已給dynamics的form保留、
逐對form極限必要界，以及QO1–9分項來源表。這些是已知代數的條件式校準，不稱新物理機制。
實際總CAR form、Green／adjoint／pairing對接、state來源與同一K相容性、物理Hilbert、
正能量／unitarity與量子連續極限仍OPEN；沒有本專案quantum PASS／FAIL或具體K／state／pairing構造。
Araki／Noldus／Sorkin本輪重讀範圍與reviewer已知提示均披露，不冒稱Claude也讀過原文。

T6即使獲GO、合併、寫入STATUS或被轉述，另案handoff、曝光對應與合資格審查前，
不構成§5.2.1(v)可用既有STATUS／數學必要條件依據，不能完成D.1第8項路徑A。
原文閱讀不是路徑B mapping，不提升原文承重資格；沒有提出／修改C9／C10 criterion、
物理test space、projector或evaluator，acceptance與所有formal來源一個位元不改。
僅紙上；既有回歸只作repo驗證，沒有新數值／符號診斷、RNG、撒點、producer或科學執行。
C2暫停及全部前份限定確認／OPEN、E0／formal／item7／8／6a-E／Freeze-1a與隔離限制不變。

**前份交付：T2＋T3限定解析確認，物理橋接OPEN（2026-10-19）：**
操作者轉交Claude對#90 exact head `81f1a260`／tree `bc579c93`的GO；
CI #285 run39257616818及job118076754933在該head成功後，原樣合併main
`a5f584a679911f13eb3e4a1909407856e203d39d`，tree相同；UTC15:42:54／台北23:42:54。
兩題仍獨立，各自限定升格：

- [T2總量審計](foundations/t2_class_sum_audit_v0_1.md)：【已確認／限定解析：measure 換算，以及純相位與一般物質因子的條件式必要與充分式】。純phase的精確等價式、分母上下界方向與同重力baseline依原條件成立；一般F的(T2.10)仍僅是充分界，不擴為任意F的必要且充分定理。
- [T3能力審計](foundations/t3_sector_capability_audit_v0_1.md)：【已確認／限定解析：§6 分格矩陣中的限定 no-go 與「需外加」判定】。各格作用域分開，不拼成全面spinor no-go；「需外加」不否定未給出的其他來源路徑，一般intrinsic spinor／L-FIN仍OPEN。

**T2提問方向釐清：** [契約](foundations/t2_t3_problem_contract_v0_1.md) §4.5原問
「給定流形類分母獨立下界，χ須滿足什麼必要速率」，已由研究稿§4.2更正方向：
下界只能支撐充分條件，必要條件須用上界或匹配尺度資訊。記錄釐清，不改契約blob434e85fc或判準。
T2 §2–6、T3 §2–7及其矩陣／公式原樣保留；只更正審核狀態、在檔尾追加複核紀錄。
EXP-0064逐字收錄本人申報，0065記作者本輪合併／紀錄scope；文獻原文未由Claude重讀，不擴大雙方查核範圍。
物理詮釋仍【探索】：具體class predicate、物質機制／F_N與分母界、一般intrinsic spinor、
局部fiber／表示來源及動力學仍OPEN；沒有K／作用量／傳播或mass law構造，新model ID NONE。
C2暫停及既有限定解析、r3配對可識別性／穩定性／failure／器件OPEN保留。
該輪沒有新推導或科學執行，E0、formal、item7／8、6a-E／Freeze-1a、UNKNOWN及隔離限制不變。

本清單條列了本專案目前累積的所有具體論斷及其狀態：

**研究排序（2026-10-11）：** 操作者選擇先推進理論，優先前提審計、解析限制與精確
反例，大規模驗證留到有值得檢驗的具名目標。具體路線與協定調整方案見
[理論優先路線圖](THEORY_FIRST_ROADMAP_DRAFT.md)（PR #70 已獨立複核並合併；
路線中的物理提案仍待證）。原排序決定只許無候選的必要條件分析；其後候選探索
另案版本化，已批准的僅紙上 activation 作用域見上列 ACT-X-0001，
不以此歷史排序句否定其後生效的 X 權限。6a-E closure／執行條件與已封存結果不變。

**探索軌道決策草案（2026-10-12，未生效）：** 操作者選擇 B，授權
[協定修訂決策草案](STAGE5C_EXPLORATION_TRACK_DECISION_DRAFT.md) 供 Claude exact-head
複核，再由操作者裁定是否生效；本輪只寫草案，沒有構造模型。擬議權限先限另軌
紙上 X-I／X-C，原 formal oracle／output-only／seed／arm／core 限制保留。
[接觸帳初盤](stage5c_exploration_exposure_log.md) 明列公開材料、burned／sealed 邊界與
actor 尚待申報的未知項，不宣稱完整盲性。merge／CI／GO 均不等於 activation；
現行 Freeze-1a 前 K 禁令仍有效，正式 closure／資料／執行授權不變。

**PR #75 已審核、未生效：** Claude 核准 `d57d3cb6…`／tree `4353c6f0…`，操作者
授權原 head 合併為 `83b54e05…`，merge tree 與核准 tree 相同。本次补充
[禁令定位清單](STAGE5C_EXPLORATION_BAN_LOCATION_AUDIT.md) 及 review-only 有限數值／符號
檢查的界線，新增文字另待exact-head複核。Claude 的[本人申報原檔](claude_exposure_declaration_2026-10-12.md)
原樣保存，GPT 的[有界本人申報](gpt_exposure_declaration_2026-10-12.md) 亦已提交；
接觸帳只追加，不以別人的申報代填。Claude 人工E4 endpoint屬evaluator-development，
不倒改成純數學spot check；舊階段UNKNOWN保留。
操作者其後提供[本人有界申報](operator_exposure_declaration_2026-10-12.md)：下載截圖四包、
未打開raw檔，其他UNKNOWN，追加EXP-0019。三方有界申報已收存，未知隔離仍待核對；沒有activation。

**PR #76 已審核、未生效（2026-10-12）：** Claude 核准 `450a7cfd…`／tree `4c198ce7…`，
依操作者轉交的批准原 head 合併為 `8d16f9b2…`，merge tree 相同；CI #251 為
556 passed／5 個既有 warnings，integrity 通過。§1.1、禁令定位與三方有界申報已複核。
另依本次轉交的 Claude 事實補充，在操作者申報和接觸帳追加 EXP-0020：具名材料轉交、
run1 最後兩筆計時／summary、preflight／image smoke JSON、stub 狀態輸出。
已知範圍不再僅列 UNKNOWN；其餘未知隔離、現行禁令仍保留，沒有 activation 或模型構造。

**T1＋T5 第一份交付（【已確認／限定解析；橋接 OPEN】）：**
[前提、公理與反例審計](foundations/t1_t5_premise_audit.md) 分帳 L0–L4 輸入、oracle
與真正湧現目標；區分 order-interval／拓撲局部有限、volume／density、metric／symmetry。
給出裸 order 的 metric 反例、nonquadratic cone 反例、compact Galilean 反例與 scale／density
不可識別性；另列完整 spacetime rotations 與 full-space absolute-time Poisson 的有條件
排除證明。未證 B1–B7 必須沿用，沒有報成 finite c／Lorentzian／3+1D 已湧現。
Gate 0 總目標維持 OPEN；本輪無候選 K、量測、seed、主機或 ledger。

PR #71 已獨立核對數學並合併為 `f574e06b…`，合併前只增補 G0-B 歷史直覺原文及
註記，受審解析內容不變。依操作者的 PR #72 複核，Nicholas 已由 Claude 獨立讀取
並確認引用範圍一致；Anker–Ziegler 仍未讀取，亦未認證兩篇的全篇證明。

**B2＋B5 續篇（【已確認／限定解析；橋接 OPEN】）：**
[有限區間體積與錐體前提審計](foundations/b2_b5_interval_volume_cone_audit.md) 在已給定
finite-dimensional affine space、closed convex full-dimensional cone 與 Lebesgue measure
的類別中，提出 interior FV iff pointed closure 的完整短證明，並處理 Poisson intensity
及所有 sampled pairs 的同時性。strictly positive linear clock 的存在不等於物理時計
已導出；finite-volume 時計反例及明訂 clock／spatial O(d) 後的 quadratic-cone 命題分帳。
B1–B7、Gate 0、Freeze-1a 與 6a-E closure 不因條件式結果而結案。

PR #72 的 `9a4c219a…`／tree `fdeb9edb…` 已獲獨立數學 GO；僅補正文獻讀取說明，
`36b3bb4e…`／tree `7c4341e2…` 經 CI #241（556 passed／5 warnings）後合併
為 `044879b8…`，合併 tree 相同。Nicholas 的有限引用已由 Claude 核對，Anker–Ziegler
仍未讀取；不認證全篇證明。

**B3＋B4 續篇（【已確認／限定解析；物理橋接 OPEN】）：**
[可操作的時鐘與觀察者等價審計](foundations/b3_b4_operational_clock_observer_audit.md)
給出正時計非唯一、tilted clock 的 coordinate cap 反例、給定 Lorentz cone／fixed
volume 下的最大 affine 幾何群、boost 下沒有單一 invariant positive clock、
calibrated metric 下的等變時計族；並區分 process-law symmetry、固定 mark 與實際
裝置／完整物理 law。BHS 的 full-space Poisson 作用域保留；不報物理時計、observer
或 signal 已由 L0 湧現。B3／B4 及其他橋接 OPEN，協定與既有結果不變。

PR #73 的 `9e86874e…`／tree `8d6e584a…` 已獲獨立數學 GO；依授權只補正四份
Markdown 的限定解析狀態／provenance，`6cac0553…`／tree `e6cec988…` 經 CI #244
（556 passed／5 warnings）後合併 `4ff0227e…`，合併 tree 相同。解析 §0–8 原樣保留。

**B4＋B6 續篇（【已確認／限定解析結果；實現 OPEN】）：**
[時計、尺規、訊號的紀錄與實現必要條件](foundations/b4_b6_clock_rod_signal_record_realization_audit.md)
給出 forgetful-fiber 可識別性、標準時計的 affine 刻度、單 Poisson count 無 exact duration
readout、指定 homogeneous Poisson 全域無 exact null pairs、ideal echo 解碼及未知
response latency／距離混淆的完整解析。區分 chronology／weak causality／actual signal，
不把 no exact null pair 報成無有效 light propagation；不把 record contract 當裝置 law。
B4／B6 與其他橋接 OPEN；下一步建議具名實現問題之前先起草探索軌道決策修訂，
本稿不啟動 amendment、不解除候選禁令，也不授權任何量測／seed／主機。

PR #74 的 `5b4c0127…`／tree `91aa8411…` 已獲 Claude 獨立數學 GO，依操作者
授權原 head squash 合併為 `87ff77a1…`，合併 tree 與核准 tree 完全相同。
Q／J／C／Z／R、E／D／L 只按原前提確認；B4／B6 裝置與物理橋接仍 OPEN。

| 主張 / 結論內容 | 分類狀態 | 詳細說明與物理根據 | 關聯章節 / 程式檔案 |
| :--- | :--- | :--- | :--- |
| **光狀虛歷史量子總和可表現有質量傳播** | **【已知】** | 在 1+1 維 Feynman Checkerboard 模型中，以光速前進的鋸齒路徑經疊加後可重現 Dirac 傳播子。 | `handoff_v1.0.md#4.1` |
| **因果集 Order + Number = Geometry** | **【已知】** | 離散因果偏序關係加上事件數量可以對應時空幾何，且其隨機離散化與勞侖茲對稱相容。 | `handoff_v1.0.md#4.5` |
| **光折返一次就累積一點固有時間** | **【已否定】** | 錯誤。每一段光速路徑固有時間為零。轉彎不會增加固有時間。非零時間是端點有效類時間隔。 | `handoff_v1.0.md#4.2` |
| **質量是客觀的折返頻率或次數** | **【已否定】** | 錯誤。質量是 Dirac 方程中手徵通道混合的複數振幅演化參數，不能解釋為真實折返事件。 | `handoff_v1.0.md#4.3` |
| **Checkerboard 鋸齒是電子真實軌跡** | **【已否定】** | 錯誤。這些鋸齒路徑是路徑積分中的虛歷史疊加，不代表粒子真實運動軌跡。 | `handoff_v1.0.md#4.1` |
| **單向延遲傳播核行列式可作幾何選擇** | **【已否定】** | 錯誤。單向延遲矩陣 $D_C$ 在因果偏序排序下必然為嚴格下三角矩陣，其行列式為定值，看不到網絡結構。 | `handoff_v1.0.md#8` |
| **物質選幾何核心假說** | **【提案，範圍已限縮】** | 非時空因果網因無法承載穩定的費米子傳播而量子相消；類流形網絡則獲得相對增強。**注意**：此假說原本設想的機制（費米子行列式的相消相位壓低 KR）已因下一列「Q_test 特徵值對稱與行列式相位固定」而受限——任何 BdG 型算子 $\begin{pmatrix} mI & R\\ R^\dagger & -mI \end{pmatrix}$ 在代數結構上都不可能提供可相消的複數相位，這與 $R$ 內部裝的具體因果結構無關（已用任意隨機 $R$ 驗證）。因此本假說若要以「相位相消」的原始形式成立，需要換一種不是這個對稱形狀的候選算子；目前 Gate C 已改為聚焦「費米子如何與因果集重力作用量互動」，不再單靠費米子相位獨立相消。 | `handoff_v1.0.md#7.3`, `tests/test_gate_a_testbed.py` |
| **雙區塊 Q_test 診斷算子** | **【提案】** | 將傳播核與伴隨矩陣結合為 $Q_{\text{test}} = \begin{pmatrix} mI & R_C \\ R_C^\dagger & -mI \end{pmatrix}$ 可以解除三角退化，提供非平凡特徵譜。 | `handoff_v1.0.md#9.2` |
| **Q_test 特徵值對稱與行列式相位固定** | **【已確認】** | $Q_{\text{test}}$ 的特徵值成對出現（$\pm\sqrt{m^2 + \sigma_k^2}$），因此行列式實虛相位和正負號固定。各網絡間無可互相抵消的量子相位，無法單獨作為幾何選擇的相消機制。 | `tests/test_gate_a_testbed.py` |
| **附加相位場的標籤不變性** | **【已確認】** | 當隨機相位 $U_{ij}$ 從數字 ID 分離並定義為隨時空置換的附加物理場資料時，重新標記事件編號後 $Q_{\text{test}}$ 的特徵值與行列式嚴格不變。 | `tests/test_gate_a_testbed.py` |
| **Q_test 的結構敏感性（而非幾何選擇）** | **【已確認】** | $Q_{\text{test}}$ 的特徵譜與 $\log|\det|$ 在不同因果網絡間（如鏈、反鏈、KR、Poisson 灑點）具備結構敏感性，可作為幾何結構的診斷工具，但不能證明物質能選出幾何。 | `tests/test_gate_a_testbed.py` |
| **區間大小 $|I(j,i)|$ 足以描述自旋傳輸** | **【已否定】** | 錯誤。區間大小僅為純量，自旋傳輸必須具備 Clifford 代數結構或框架傳輸規則。 | `handoff_v1.0.md#9.4` |
| **Ignatowski 類無光相對論限制** | **【已知】** | 可以在不假設光速不變下限制慣性系變換；不同公理化版本假設不同，不宣稱存在唯一「公認五條最小公理」。 | `docs/foundations/kinematic_selection.md` |
| **因果共形重建 (Malament/HKM)** | **【已知】** | 在適當條件下決定 continuum metric 的 conformal structure；Malament/HKM 是在既有 Lorentzian spacetime 類別中的重建定理，不能誤寫成「任意偏序會產生 Lorentzian spacetime」。 | `docs/foundations/kinematic_selection.md` |
| **非平凡因果偏序排除歐氏特徵 (G0-B)** | **【提案／OPEN；解析審計待複核】** | bare order 可與外加 Euclidean metric 並存；完整 spacetime rotations 與非平凡 translation-invariant strict order 才有有條件排除。尚未由 poset 選出 Lorentzian signature。 | `docs/foundations/kinematic_selection.md`, `docs/foundations/t1_t5_premise_audit.md` |
| **多公理融合排除伽利略極限 (G0-C)** | **【提案／OPEN；解析審計待複核】** | compact spatial volume 是 unlimited-propagation 反例；full infinite-volume absolute-time order＋正密度 homogeneous Poisson 則不滿足 order-interval 局部有限。這組 continuum／sampling 前提未由 L0 導出，也未證其排除會選出有限 physical c。 | `docs/foundations/kinematic_selection.md`, `docs/foundations/t1_t5_premise_audit.md` |
| **前時空不變量／投影假說** | **【提案】** | 探索事件、因果關係與量子振幅是否本身可由更底層的不變結構產生。目前沒有候選數學定義，僅作為基礎研究支線。 | `docs/foundations/invariant_projection_hypothesis.md` |
| **Smeared causal-set d'Alembertian benchmark** | **【已確認／Benchmark】** | $B_{\epsilon}^{(2)}$ 通過 1+1D 連續極限基準驗證，符合對應 mesoscale $\xi$ 下的波動算子極限，且波動係數隨 density 上升符合 $N^{-0.6}$ 左右之收斂速度；$B_{\epsilon}^{(3)}$ 通過獨立 2+1D 基準驗證，利用已發表 3D 係數在 past cone 上順利回復 $\Box$。 | `benchmarks/b_eps_2d.py`, `benchmarks/b_eps_3d.py` |
| **Momentum-space 2D continuum operator** | **【已確認】** | 已數值驗證 2D continuum averaged nonlocal d'Alembertian 的動量空間特徵：IR 極限下回復 continuum $\Box$，UV 極限下飽和為常數（$g \cdot \xi^2 \to -2$）。**追加確認**：此 UV 常數即 BBMM Eq.(4) 的 $a^{(2)}\rho$（$a^{(2)}=-2$），本專案獨立導出的 $g$ 與 BBMM Eq.(15)（取 $\gamma_2=1/2$）逐位吻合，subleading 係數 $b^{(2)}=8$。 | `analysis/gmom_2d.py`, `analysis/gmom_2d_bbmm.py` |
| **2015 spectral calculation 的 regularization / Wick rotation / P(s) 定義** | **【已確認／literature-faithful】** | 三者皆直接取自 BBMM (arXiv:1507.00330, PRD 93 044017)，未自行發明：(a) **regularization** = BBMM Eq.(5) $g_{\text{reg}} = a\rho^{2/d} g/(a\rho^{2/d}-g)$，源自 Aslanbeigi–Saravani–Sorkin (arXiv:1403.1622)，動機是 $g\to$ const 造成 Green function 在 coincidence limit 的 delta 發散，而離散理論本無 coincidence limit；(b) **Wick rotation** = BBMM Sec.II B：原算子為 retarded，$\Gamma_R$ 不可轉（會穿過奇點），須先解析延拓 $g$ 至全複平面改用 Feynman contour $\Gamma_F$。完整鏈條為 retarded $g$ → 解析延拓至全複平面 → Feynman prescription（$\Gamma_F$ 取代 $\Gamma_R$）→ Wick rotation $k^0\to-ik^0$ → Euclidean section $k^2>0$。**只有走完整條鏈之後**所有動量才皆為 spacelike，程式因而得以只在實數 $k^2>0$ 上求值（Bessel-$K$ 表示式單值實值的一側）。**警告**：看到 $k^2>0$ 本身不等於 Wick rotation 已完成；analytic continuation 與 contour prescription 是不可省略的載重步驟，嚴禁把 Lorentzian retarded $g$ 直接當成 Euclidean function 使用；(c) **$P(s)$** = BBMM Eq.(10) $P(s)=\int \frac{d^dk}{(2\pi)^d} e^{s g_{\text{reg}}}$，$d_s=-2\,\partial\ln P/\partial\ln s$（Eq.(8)）。 | `analysis/spectral_dim_2d.py`, `tests/test_spectral_dim_2d.py` |
| **2D spectral dimension 數值重現** | **【已確認】** | 通過五項 BBMM 自述之解析檢查：(C1) IR $g\to-k^2$；(C2) UV $g\to a\rho=-2$；(C3) $g_{\text{reg}}$ UV 斜率 $=-a^2/b=-0.5$；(C4) **未正則化時 $d_s = 4\rho s$ 嚴格成立**（BBMM Eq.(14)，數值比值 1.000000，為 $P(s)$ 定義與 Euclidean section 最銳利的驗證）；(C5) 正則化後 $d_s$ **曲線形狀**與 BBMM Fig.2 上圖一致：兩端皆 $\to 2$，中間出現 overshoot，由上方趨近 Hausdorff 維度。數值觀察到極大值 $\approx 2.26$ 位於 $s\approx 1.8$（$\rho=1$），但 **Fig.2 為圖形數值、其 caption 僅稱極大值位於 nonlocality scale 附近，故極大值的位置與高度只作數值觀察記錄，不作為文獻精確驗收條件**。注意 $d=2$ 因 UV 與 IR 同為二次而兩端同值，**不足以檢驗「普適降維至 2」**，該主張須待 $d=3,4$。 | `analysis/spectral_dim_2d.py`, `tests/test_spectral_dim_2d.py` |
| **2D operator 之精確閉式驗證** | **【已確認】** | ASS (arXiv:1403.1622) Eq.(2.5) 給出 $d=2$ 精確閉式 $\rho^{-1}g^{(2)}=-Ze^{Z/2}E_2(Z/2)$。本專案的 Eq.(15)（$\gamma_2=1/2$）求值與之在 $k^2\in[10^{-6},10^{3}]$ 吻合至機器精度（rel diff $\lesssim10^{-15}$）；其 $Z\to\infty$ 展開 $-2+8/Z$（ASS Eq.(2.8)）獨立確定 $a^{(2)}=-2$、$b^{(2)}=8$ 為精確值。此閉式解取代先前的數值交叉檢查，成為 2D 動量空間構造的最強驗收條件。 | `tests/test_spectral_dim_2d.py::test_closed_form_2d` |
| **4D spectral dimension（Track A / replication）** | **【已確認／replication】** | 以 ASS Eq.(2.12) 之 $a^{(4)}=-4/\sqrt6$、$b^{(4)}_{0..3}$ 與 $C_4=\pi/24$ 實作，通過 ASS Eq.(3.13) IR、Eq.(3.16) UV（$b_{UV}=2^{D-1}\pi^{D/2-1}\Gamma(D/2)b_0=32\pi/\sqrt6\approx41.0416$）、BBMM Eq.(6) 正則化 UV 斜率 $-a^2/b_{UV}\approx-0.064975$ 三項檢查。$d_s$ 由 UV 端 $2.003$ 流至 IR 端 $4.003$，中間於 $s\approx10$ 出現 overshoot 至 $4.17$（BBMM 稱 $d=3,4$ 極大值位於 $s\sim10\rho^{1/d}$，由上方趨近 Hausdorff）。**此為 replication benchmark，不得作為理論支柱**（見下兩列）。 | `analysis/spectral_dim_D.py` |
| **UV 降維與 non-positive spectral density 的關聯** | **【已知警告／未決物理解讀】** | BBMM 結論節指出：對 $d>2$，有證據顯示此類 causal-set-derived operator 的 Källén–Lehmann 譜函數 $\rho(\mu^2)=\mathrm{Im}(g)/|g|^2$ **非正定**，意味量子理論存在負模 (negative-norm states)；依 Weinberg 論證，propagator 在 UV 衰減快於 $1/k^2$ 與 spectral positivity 不相容。BBMM 並就此討論 spectral positivity 與 UV propagator 行為的關聯，提及 positivity-compatible generalized operators。**因此 $d_s\to2$ 不可視為天然正面的物理結論。** **來源歸屬警告**：arXiv:1502.01655 **本身並未計算 spectral dimension**；「positivity-preserving theory 之 $d_s^{UV}$ 維持 4」不得歸因為該論文的結論。對 Track B concrete operator，本專案已**解析預測**：$g$ 在 UV 為 $a+b/Z$（$a=-2,b=8$），若採與 Track A 同一 BBMM regularization（其動機——UV 常數飽和造成 coincidence-limit delta 發散——對 Track B 同樣成立，此為本專案推論），則 $g_{reg}\sim-Z/2\sim k^2$，兩端皆為二次，預期 $d_s^{UV}\to4$。**此預測待 Stage 4 數值驗證，程式算出什麼就記什麼。** 但 BBMM 自己的措辭是 natural question / possible linkage，**尚未證明二者必然因果等價**，本專案不得寫成「已證明降維源於負模」。 | BBMM Sec.IV–V |
| **Track B 工作框架（arXiv:1502.01655 concrete 4D operator）** | **【提案／進行中】** | 分階段：Stage 1 source-faithful operator → Stage 2 analytic structure + stability → Stage 3 spectral weight / positivity → Stage 4 才碰 $P(s)$ 與 $d_s$。來源表每項須同時記錄 equation number、dimension、$\Lambda$／$\rho$ 冪次約定、無因次變數定義、coefficient convention，再建立與 Track A notation 的 mapping；**不得預設 $a$ 值**。**驗收條件框架**：$d_s^{UV}\to4$ 僅為文獻啟發之預期，**不得作為驗收條件**；驗收條件是「operator 實作忠於原文、stability 與 positivity 重現原文」，$d_s$ 算出多少記多少。 | `analysis/track_b_4d.py` |
| **Track B Stage 1–2 完成** | **【已確認】** | Operator 定義取 Eq.(13)/(A7) + Eq.(11)/(A36)。$\delta_+$ 依原文 $\delta_+(u)=\lim_{\epsilon\to0^+}\delta(u-\epsilon)$ 與 $u=s^2$ 精確拆出，貢獻 $8/Z$（**不可用窄 Gaussian 近似**，其係數直接參與 IR 相消）。通過 A9（$k=0,1,2$）、A10、A11 moment 條件與 A8 IR 極限。**Stability**：以 argument principle 在割平面內部數零點得 $N=0$（$R=20\ldots300$），割線邊界另由 $\mathrm{Im}\,g\ne0$ 排除——此二分正是 A37 的實作而非窄化。附 planted-zero 對照測試確保計數器非恆回 0。 | `analysis/track_b_4d.py`, `analysis/track_b_4d_analytic.py`, `tests/test_track_b_4d.py`, `tests/test_track_b_4d_stage2.py` |
| **跨文獻解析識別：Track B 4D 與 ASS minimal 2D 共用同一 $g(Z)$** | **【已確認／本專案導出，非原文陳述】** | 1502.01655 的 4D concrete operator 與 ASS (arXiv:1403.1622) minimal **2D** operator 產生同一個無因次動量空間函數 $g(Z)=-Ze^{Z/2}E_2(Z/2)$。解析證明：$E_2(w)=e^{-w}-wE_1(w)$ 給 $g=-Z+\frac{Z^2}{2}e^{Z/2}E_1(Z/2)$，其割線不連續性給 $\mathrm{Im}\,g(-x-i0)=\frac\pi2x^2e^{-x/2}$，恰為 Eq.(A33) 主動指定並據以反建 kernel 的 $g_I$（數值吻合至 $10^{-26}$）。**分類註記**：1502.01655 全文不含 $E_2$，亦未明文說明其所選 $g$ 即 ASS 2D 那條；此識別為本專案獨立導出，**不得寫成原文陳述**。**措辭紀律**：「同一個 $g(Z)$」不等於「同一個理論」——維度 $D$ 仍經動量測度 $d^Dk/(2\pi)^D$ 獨立進入 Green function、spectral density 與 $d_s$。 | `analysis/track_b_4d_analytic.py` |
| **Track B physical branch prescription** | **【已確認／原文】** | 由 Eq.(12) $B(p)=\Lambda^2\lim_{\epsilon\to0^+}g((p+ip_\epsilon)^2/\Lambda^2)$ 直接定出：$p_\epsilon$ 為 infinitesimal future-directed timelike，原文用 $(-+++)$，故 future-directed timelike $p$ 有 $p\cdot p_\epsilon<0\Rightarrow\mathrm{Im}Z<0$，而 $p^2<0\Rightarrow\mathrm{Re}Z<0$。物理邊界為**下側** $Z=-x-i0$。與 Appendix A.3（割線下方 $\mathrm{Im}\,g>0$、上方為負）一致，數值亦重現。**注意**：此 prescription 取自 1502.01655 自身，不得從 ASS 進口——兩篇共用函數 $g$，但 contour prescription 各自陳述。 | `analysis/track_b_4d_analytic.py` |
| **深 IR catastrophic cancellation（已修）** | **【已確認／已封住】** | $g=a+8/Z+\int$ 形式在 $Z\to0$ 須讓兩個 $O(1/Z)$ 巨量相消到只剩 $O(Z)$，double precision 下必然失效：實測 $Z=10^{-6}$ 相對誤差 $6.8\times10^{-4}$，$Z\lesssim10^{-7}$ **回傳錯號正數且不拋錯**。修法用原文自身的 A9/A11 把相消移至解析層：$K_1$ 小宗量展開後，$1/x$ 項由 A9($k{=}0$) 與 $\delta_+$ 的 $8/Z$ 精確相消、$\ln\sqrt Z$ 與常數項由 A9($k{=}1$) 消去、$\ln s$ 項由 A11 與 $a=-2$ 相消，餘 $g(Z)=4\pi Z^{-1/2}\int ds\,s^2f_{\rm smooth}(s^2)R(\sqrt Zs)$。三層求值器有效範圍：直接積分 $Z\ge10^{-4}$（已加 `Z_MIN_DIRECT` 硬性拒絕，不再靜默出錯）、IR-safe 主項至 $10^{-10}$／修正項至 $10^{-8}$、閉式全域（已修 $Z\gtrsim1418$ 的 $e^{Z/2}$ 溢位）。**IR 修正律** $g/(-Z)-1=-\frac Z2(\ln\frac2Z-\gamma)$ 為真實解析修正（$Z=10^{-6}$ 時達 $7\times10^{-6}$），非求積誤差；要求精度優於此的測試會讓正確實作失敗。 | `analysis/track_b_4d_irsafe.py` |
| **Track B Stage 3：quantum spectral structure** | **【已確認／原文條件已重現】** | 來源：Eq.(55) $\tilde W=2\,\mathrm{Im}B\,\theta(p^0)/|B|^2$、Eq.(56) $\mathrm{sgn}\,\mathrm{Im}B=\mathrm{sgn}\,p^0$（**此為作者為使 two-point function 正定而另加的 quantum condition，非 Sec.II 六項 operator axioms 之一**）、Eq.(85) $\rho=\tilde W/2\pi$、Eq.(86) $\rho(\mu^2)=\delta(\mu^2)+\tilde\rho(\mu^2)$。**本專案由 Eq.(12)+(55)+(85) 組合導出**（原文未印出）：$\tilde\rho=\frac{1}{\pi\Lambda^2}\frac{g_I}{g_R^2+g_I^2}$，其中 $g_R(x)=x-\frac{x^2}{2}e^{-x/2}\mathrm{Ei}(x/2)$、$g_I(x)=\frac\pi2x^2e^{-x/2}>0$，$x=\mu^2/\Lambda^2$。故 positivity 解析可見：$\mu^2>0\Rightarrow g_I>0\Rightarrow\tilde\rho>0$。已通過 12 項驗收（Eq.(55) 定義、future/past bank 符號、$\tilde W\ge0$、$\tilde\rho>0$、$\rho=\tilde W/2\pi$、端點有限性、$\Lambda$ 冪次）。**massless $\delta(\mu^2)$ 未以函數表示**——不得用窄峰假造。 | `analysis/track_b_4d_spectral.py`, `tests/test_track_b_4d_spectral.py` |
| **連續譜總權重 $=b/a^2-1=1$** | **【本專案解析導出（用到 Stage-2 stability + IR residue + UV asymptotics）／非原文 sum rule／非文獻驗收條件】** | 數值：$\int_0^\infty d\mu^2\,\tilde\rho=1$（50 位精度，兩組獨立細分）。**解析來源**：令 $h(Z)=-1/g-1/Z-1/2$。**前提（易漏且承重）**：$h$ 在割平面外無極點，**依賴 Stage 2 的 stability 結果**——$g(Z)\ne0$ 對所有 $Z\ne0$ 成立；$g$ 若有任何額外零點即為 $1/g$ 的極點，論證立刻瓦解（$1/Z$ 減項處理的正是原點那個唯一存在的零點）。在此前提下：$g\simeq-Z$ 使 $-1/g$ 在原點留數為 1，大 $Z$ 端 $g=a+b/Z$ 給 $-1/g=-1/a+b/(a^2Z)$，$h$ 無窮遠趨零，Cauchy 得 $\int d\mu^2\tilde\rho=b/a^2-1$。**故此 sum rule 實為複合陳述**：IR 歸一化（$g\to-Z$）＋ UV 係數（$b/a^2$）＋ Stage 2 stability $\Rightarrow$ 連續譜權重 $=1$。**價值**：同時約束 IR、UV 與 stability，故為 Eq.(12)$\to$(55)$\to$(85) 歸一化鏈的強檢驗——鏈上任何多餘的 2 或 $\pi$ 都不會留下整數。**紀律警告**：1502.01655 **未**陳述任何 Källén–Lehmann sum rule，此結果**不得**作為忠於原文的驗收條件，僅作本專案自身算術的 regression lock。**推論**：完整 $\rho=\delta+\tilde\rho$ 積分為 **2 而非 1**，不得「修正」。 | `analysis/track_b_4d_spectral.py` |
| **positivity 對 stability 是承重而非裝飾** | **【本專案導出】** | $\mathrm{Re}\,g(-x-i0)$ 在 $x\to0^+$ 為 $+x>0$、$x\to\infty$ 趨 $-2$，故必在中間穿零：數值定於 $x_0=2.6943105$，即 $\mu=1.6414\Lambda$。**在該質量處 $\mathrm{Re}\,g=0$，$\mathrm{Im}\,g>0$ 是唯一阻止 $g$ 成為零的成分。** 故 A38–A42 的 positivity$\Rightarrow$stability 對此 operator 並非抽象蘊涵，而是在一個具體質量上實際承重。**主張範圍**：此陳述為條件式——若**保持 $g_R$ 結構不變**而將 $g_I$ 壓至零，首先會在 $x_0\simeq2.6943$ 產生 on-cut zero；它**不**主張任何對 $g_I$ 的修改都會在此處造成不穩定性，因為同時改動 $g_R$ 可使穿零點移位甚至消失。另註（**數值觀察／已鎖定 regression，非解析證明**）：在掃描範圍 $x\in[10^{-4},10^2]$ 內 $\tilde\rho$ 自端點 $1/(2\Lambda^2)$ 單調下降、未見共振峰（該處 $g_I=2.96$ 阻尼甚強）。**尚未證明** $d\tilde\rho/dx<0$ 對全部 $0<x<\infty$ 成立，不得改寫為全域單調性結果。 | `tests/test_track_b_4d_spectral.py` |
| **Sorkin–Johnston 交叉檢查（Eq.72–73）** | **【未實作／刻意保留】** | 原文以 SJ construction 獨立得到同一 $2\mathrm{Im}B/|B|^2$ 權重，作為兩種量子化途徑的一致性檢查。本專案**未**實作，因需另從原文抽出 SJ 公式；**嚴禁**由 Eq.(55) 端反推近似，那是循環論證。 | — |
| **Stage 4 通則：$d_s=D/\alpha$** | **【已確認／本專案解析導出】** | 若 Euclidean regularized eigenvalue 在某尺度區間滿足 $g_{\rm reg}(Z)\sim-cZ^\alpha$（$c>0,\alpha>0$），代換 $t=csZ^\alpha$ 於 $P(s)=\int dZ\,Z^{D/2-1}e^{sg_{\rm reg}}$ 得 $P\propto s^{-D/(2\alpha)}$，故 $d_s=D/\alpha$。**UV 為推論**：$u=a-g\sim-b/Z^\beta\Rightarrow g_{\rm reg}=ag/u\to-(a^2/b)Z^\beta$，即 $\alpha=\beta$。**IR 由同一式涵蓋**：兩 operator 共有 IR 條件 $g\to-Z$ 給 $g_{\rm reg}\to-Z$，即 $\alpha=1$，故 $d_s^{IR}=D$。（註：不可把 IR 寫成「$u\to a$ 常數即 $\beta=1$」——$u$ 在 IR 並非 $-b/Z^\beta$ 形式，該律必須寫在 $g_{\rm reg}$ 上才兩端統一。）以植入 $\alpha$ 的合成 operator 驗證（$\alpha=1,2,4$；$D=2,4$），驗的是管線本身而非任一物理 operator。 | `tests/test_stage4_comparison.py` |
| **BBMM「universal $d_s^{UV}\to2$」的代數來源** | **【已確認／本專案解析導出】** | ASS Eq.(3.16) 給 minimal GCB 族在**任意** $D$ 皆 $u\sim-b/Z^{D/2}$，即 $\beta=D/2$，代入通則得 $d_s^{UV}=D/(D/2)=2$ **恆成立**。故 BBMM 所述之 dimension-independent UV limiting value 2，在其 spectral-dimension prescription 內可代數追溯至該 $D/2$ 指數。**主張範圍**：此結果解釋 limiting value 2 的直接數學來源，**不判定該 exponent 本身是否具有更深物理起源**——「為何這族 causal-set operator 恰好給出 $D/2$」仍可能反映其構造或物理。**不得**改寫為「universal reduction 只是算術」。 | `tests/test_stage4_comparison.py` |
| **Stage 4 公平比較：Track A vs Track B** | **【已確認／本專案公平數值比較】** | 控制變因：兩 track 共用 `build_operator` 與 `d_s()`，相同 $z_{lo}=10^{-6}$、$z_{hi}=10^{6}$、$n_{pts}=801$、log-$Z$ 網格、cubic spline、內插法、BBMM Eq.(5)、$D=4$ 動量測度、$s$ 網格與求積設定；**唯一 operator-specific 輸入為 $a,u_{\rm raw},u_{IR},u_{UV}$**。結果：Track A（minimal GCB，$u\sim Z^{-2}$）得 $d_s^{UV}\to2$；Track B（1502.01655 concrete operator，$u\sim Z^{-1}$）得 $d_s^{UV}\to4$；兩者 $d_s^{IR}\to4$。**故最終對比是 Track A $4\to2$ vs Track B $4\to4$（帶中尺度 overshoot），而非「有無 overshoot」之別——兩者皆 overshoot，差別在 UV endpoint。** 差異可解析追溯至 UV subleading power，非 spline、網格或求積參數：Track B spline↔direct 之 $u$ 最大 rel err $2.372\times10^{-10}$、$d_s$ 最大絕對差 $1.862\times10^{-9}$；$n_{pts}=401/801/1601$ 僅動 $\sim10^{-8}$。 | `analysis/track_b_spectral_dim.py`, `analysis/spectral_dim_D.py`, `tests/test_stage4_comparison.py` |
| **「共用 asymptotic」不是公平控制變因** | **【已確認／executable counterexample】** | 把 Track A 的指數**連續銜接**到 Track B（取 $b=8z_{hi}$ 使 $-b/Z^2$ 在 $z_{hi}$ 接上 $-8/Z$），$d_s^{UV}$ 落在 **2.000000**——與 Track A 相同。spline 邊界以下 Track B 的 operator 一個位元未變，只換掉尾部，而 $s\to0$ 看到的正是尾部。**強制統一漸近行為等同更換 operator，非收緊控制變因。** 另記錄較粗糙版本（直接貼 Track A 的 $b_{UV}$、不做連續銜接）：留下五個數量級不連續，回傳 **0.0067**，既非 2 亦非 4——失效模式不總是「看似合理的錯答案」。 | `tests/test_stage4_comparison.py::test_forcing_track_A_asymptotics_onto_track_B_fakes_the_result` |
| **BBMM regularization 保留 Stage 3 spectral-weight factor** | **【已確認／本專案代數導出】** | $g_{\rm reg}=ag/(a-g)$ 且 $a$ 為實數 $\Rightarrow 1/g_{\rm reg}=1/g-1/a\Rightarrow\mathrm{Im}(1/g_{\rm reg})=\mathrm{Im}(1/g)$，故 $$\frac{\mathrm{Im}\,g_{\rm reg}}{|g_{\rm reg}|^2}=\frac{\mathrm{Im}\,g}{|g|^2}$$ **在兩側皆有定義之處**逐點成立（即避開分母之零點與極點 $g=0$、$g=a$；物理割線上兩者皆不發生——$g=0$ 由 Stage 2 stability 與 $\mathrm{Im}\,g>0$ 排除，$g=a$ 僅漸近達到）。50 位精度下差 $<10^{-40}$。此組合正是 Stage 3 的 $\tilde W=\frac{2}{\Lambda^2}\frac{\mathrm{Im}\,g}{|g|^2}$（Eq.55+Eq.12）與 Eq.(85) 譜密度所用因子。**此結果不證成「BBMM Eq.(5) 適用於 Track B」**（見下列），它排除的是該推論可能自我拆台的一種方式：Stage 4 所需之 regularization 未將 Stage 3 已確立的 positive spectral weight 改掉——保留的不只是符號，是數值本身。 | `tests/test_stage4_comparison.py` |
| **Stage 4 結論的上限：regularization 之適用性** | **【本專案推論／公平性上限】** | 對 Track B 套用 BBMM Eq.(5) 是**本專案推論**，依據為兩 operator 之 $g$ 在 UV 皆飽和至常數 $a=-2$，故 Green function 有相同的 coincidence-limit delta 發散，BBMM 的正則化動機原封不動適用。**arXiv:1502.01655 既未 regularize、亦未計算 spectral dimension。** 整個 Stage 4 比較的公平性以此推論為上限，已寫入 adapter 與測試 docstring。 | `analysis/track_b_spectral_dim.py` |
| **Track B 中尺度 overshoot** | **【數值觀察／非驗收條件】** | 連續搜尋得峰值 $d_s^{\max}=4.53655$ 於 $s_{\rm peak}=2.42149$（log 網格會讀成 4.531@$s{=}3.16$ 並錯過真峰）。**無文獻值可對**，且依賴上列 regularization 推論。峰值高度與位置**不得**引為與任何文獻之一致性。另註：Track A 峰在 $s\sim10$、Track B 在 $s\sim2.4$，測試已鎖定 Track B 峰位嚴格小於 Track A，以防日後有人因「兩者皆 overshoot」誤判行為類似。 | `tests/test_stage4_comparison.py` |
| **不得寫成已證明：positivity $\Rightarrow$ 不降維** | **【紀律／未決】** | 本專案證明的是：在這兩個 concrete operators 上，UV subleading power 不同（$Z^{-D/2}$ vs $Z^{-1}$），且此差異**伴隨**不同的 spectral-positivity 性質。**因果必然性尚未證明。** 不得由 Stage 4 結果推出「spectral positivity 已被證明造成 $d_s$ 不降維」。 | — |
| **minimal 4D operator 的不穩定性** | **【已知】** | ASS §2.2 與 §3.5：以 argument principle 數值計數，minimal 4D $\Box^{(4)}_\rho$ 的 $\tilde g(Z)$ 在複平面上存在**兩個非零的 unstable zeros**（虛部類時且指向未來），即存在指數增長模；2D 對應物則被解析證明穩定（$\tilde g$ 僅在 $Z=0$ 有零點）。ASS 亦稱未能找到任何穩定的 4D GCB 參數選擇。此為獨立於負模問題的**第二個病態**，且 BBMM 的 4D $d_s$ 正是建立在這個不穩定算子上。 | ASS §2.2, §3.5 |
| **Pure-order 診斷 (Myrheim-Meyer Profile)** | **【未證明增量價值／輔助診斷】** | 單一維度估算量不足以證明 manifold-likeness。KR 類結構的 global MM 維度可給出約 2.37 的漂亮數值，但結構非 manifold-like。scale-resolved/local MM profile 雖可做跨尺度穩定性診斷，但尚未證明其相較於 interval abundance 具有額外辨識價值。 | `benchmarks/order_bench.py`, `benchmarks/run_order_bench.py` |
| **Q_test squared diffusion recipe** | **【已否定作為 physical diffusion generator】** | 目前無物理推導支持 $L_Q = Q_{\text{test}}^2 - m^2 I$ 可直接解釋為 causal-set geometry 的 diffusion generator。此外該構造會使數值條件數平方，嚴重破壞低端譜的浮點解析。但 $Q_{\text{test}}$ 本身仍保留為 Gate A 結構診斷工具。 | `tests/test_gate_a_testbed.py` |
| **Hasse/link graph diffusion** | **【已否定作為目前的 continuum dimension probe】** | 全因果集 Hasse/link 圖上的擴散過程無法在閔考斯基撒點上可靠重現連續維度，此與 Lorentzian 因果集的固有非定域性相容，表明該 probe 本身不適用，而非撒點或因果集主線失敗。 | `benchmarks/order_bench.py`, `benchmarks/run_order_bench.py` |
| **Stage 5A：sector-pair quotient observable $\kappa(P)$** | **【已確認／本專案解析導出＋CI 窮舉驗證】** | 對 1+1D order-dimension-2 poset，定義 $\kappa(P)=|\mathcal R_2(P)/(\mathrm{Aut}(P)\times S_2)|$，其中 $\mathcal R_2(P)$ 為二元 realizer 集，$S_2$ 為全域 $U\leftrightarrow V$ 交換。將 realizer $(L_1,L_2)$ 編碼為 permutation diagram $\pi$：元素重新標號不改變 $\pi$；反之相同 $\pi$ 的 realizers 由等 $L_1$-rank 配對所誘導之 poset automorphism 相連；交換兩個 sectors 對應 $\pi\mapsto\pi^{-1}$。故 $\kappa$ 可由 $\pi$ 的 orbit 直接計算，無須顯式求 $\mathrm{Aut}(P)$。實作以 forcing/implication classes 列舉 transitive orientations，並以獨立 brute-force transitive-orientation + 全 automorphism + $\mathrm{Aut}\times S_2$ orbit 計數之小樣本 regression 交叉驗證；固定 $\kappa=1,2,3$ 例子皆鎖入測試。 | `analysis/stage5a_kappa.py`, `tests/test_stage5a_realizer.py` |
| **Stage 5A：1+1D global null-order sector pair 的 finite-$N$ canonicity** | **【本專案數值結果】** | 固定獨立 RNG stream 的 source-of-record：$P(\kappa=1)$ 在 $N=20,50,100,200,400$ 分別為 $153/200=0.765$、$136/150=0.907$、$77/80=0.963$、$40/40=1.000$、$39/40=0.975$；每個 $N$ 的 Clopper–Pearson 區間獨立報告，**不得**把不同 $N$ pooled 成一個共同機率，也**不得**寫成 asymptotically almost surely。單元素刪除之穩定性以 parent 為獨立統計單位：$N=50$ 為 29 個 eligible parents、145/145 children 保持 $\kappa=1$；$N=100$ 為 20 parents、100/100 children 保持；child counts 只作描述，不套 child-level binomial CI。**物理解讀上限**：所得只是 $(\mathcal C,\prec)\to\{U,V\}/S_2$ 的兩個 canonical **global** null orderings（candidate chiral precursor），**不得稱為 chirality**，更不得等同每個 event 的 local two-state spinor fiber。 | `analysis/stage5a_kappa.py`, `tests/test_stage5a_realizer.py` |
| **Stage 5A small-$N$ dimension-2 假陽性警告** | **【本專案數值警告】** | 以相同 Alexandrov interval/causal-diamond 幾何做 matched higher-dimensional negative controls，order-dimension-2 在很小 causet 上具有高假陽性：固定 source-of-record 於 $N=10$ 得 $D=2/3/4$ 比例 $1.000/0.825/0.958$，$N=20$ 為 $1.000/0.075/0.300$；到 $N=40,80$ 才在目前樣本中對 $D=3,4$ 皆降為 0。故 **$N\lesssim20$ 的 realizer/dimension-2 診斷不得當作 1+1D 特殊性的可靠證據**；目前清楚判別力只在較大 $N$ 出現。 | `analysis/stage5a_kappa.py` |
| **Stage 5B-2：三值 rank-based link channel $\chi\in\{U,V,\bot\}$** | **【本專案數值結果／診斷工具】** | 對 link $x\lessdot y$ 定義 $\Delta r_U=r_U(y)-r_U(x)$、$\Delta r_V=r_V(y)-r_V(x)$；$\Delta r_U>\Delta r_V$ 記 $U$、反之記 $V$、相等必須記 $\bot$。tie 若硬塞進任一 sector 會破壞全域 $U\leftrightarrow V$ covariance。固定 source-of-record（$N=300$, seed 55002）共有 1328 links、16 ties（1.20%）；非 tie 的 rank 診斷與 sealed continuum $\mathrm{sign}(\Delta u-\Delta v)$ 一致率約 97.4%。此結果只證明 $\chi$ 是有用的 **global order+number diagnostic**，不得稱為 local chirality。 | `analysis/stage5b_link_channel.py`, `tests/test_stage5b_link_channel.py` |
| **Stage 5B-2：rank-based $\chi$ 不是 microscopic link-local rule** | **【已確認／本專案構造性介入】** | link 的 open Alexandrov interval 依定義為空，但 $\Delta r_U,\Delta r_V$ 會計數 interval 外的 null-coordinate strips。修正版固定介入不再把「interval 外」與 `link_preserved` 當成兩項獨立證據，而另以純 order 量 $|I(w,y)\cap C_{\rm old}|$ 衡量新增點與端點之間的既有因果深度。source-of-record 只選擇每個新增點該深度皆 $\ge5$ 的 60 條 links：60/60 可翻轉 $\chi$，共加入 320 點、每 link 加入數中位 5.5；全部新增點之深度 min/median/max 為 $5/8/21$，且全部舊元素間 order relation 與原 $x\lessdot y$ link 均保持。故**此 rank-based $\chi$** 明確依賴 order-separated 的 link 外 population，不是 microscopic link-local observable。範圍限定：此結論**不主張任何形式的 local two-state internal space 都不可能存在**；先前「number 是體積量所以任何 order+number 構造必然非局域」之過強說法已撤回。 | `docs/STAGE5B_RESULT_B.md`, `analysis/stage5b_link_channel.py`, `tests/test_stage5b_link_channel.py` |
| **BHS 對 intrinsic nearest-neighbour / finite-valency construction 的限制** | **【已知／Stage 5B 設計約束】** | Bombelli–Henson–Sorkin, arXiv:gr-qc/0605006, Theorem 1：full Minkowski Poisson sprinkling 不存在到 spacetime direction 的 measurable Lorentz-equivariant map；論文並指出有限方向集合與 finite-valency graph 亦無法在保持 Lorentz invariance 下由 sprinkling intrinsic 地選出。因此「每個 event intrinsic 挑一個 $U$ 鄰居與一個 $V$ 鄰居」的 checkerboard 式 nearest-neighbour 主線撤回。**作用域**：定理嚴格針對 full Minkowski sprinkling；有限 diamond 可含 boundary-induced direction，不能把有限區域成功當成 intrinsic full-spacetime local rule 的證據。 | `docs/STAGE5B_RESULT_B.md` |
| **Stage 5C acceptance specification 審計** | **【已確認／規格需修訂】** | 已對 handoff v2.0 的 C0–C11 草案完成獨立審計。結論：研究方向正確，但尚非可執行的 pass/fail specification；五項阻塞為 `K` 物件類型未定、realizer orbit 被誤當成 canonical representative、量子 two-component scaffolding 未完整入帳、驗證流程可循環且無數值門檻，以及 C8 將物理敏感性與任意可區分性混同。審計未提出任何候選 kernel；正式 acceptance specification 必須先修復上述問題。 | `docs/STAGE5C_ACCEPTANCE_AUDIT.md`, `docs/handoff_v2.0.md` |
| **Stage 5C C0–C11 acceptance specification** | **【已確認／規格定稿；Freeze-1a 未完成】** | 審計後經 Claude／GPT 多輪獨立交叉審查，v0.9 已把 C0–C11 升級為具 test／pass threshold／failure meaning／evidence artifact 的驗收契約，並封住 object-type 切換、realizer orbit 任選、L2/L3 容量偷渡、oracle 回流、候選自訂 projector／test space、事後放寬容差、跨 batch 多重嘗試、C4/C8 循環與候選層／規格層過強 No-Go 等漏洞。v0.9 另修正 C3b 的型別錯誤：不具 sector capability 是 program／provenance class，不是 output linear subspace；任意 fixed endomorphism 與 scalar function 的有限和在固定 causet 上張成整個 output space，而單一 $A\otimes f$ 是 rank-one Segre cone、不能取 quotient。C3b 因此改為 source／capability preflight 與 rank-one blind-variety distance 兩個互不替代的必要軸。規格定稿**不等於 Freeze-1a**：附錄 D.1 九項仍須在單一 freeze commit 對接完成；九項完成前不得取得正式候選資格、接觸 holdout 或開始 Stage 5C-1 confirmatory evaluation；另軌紙上設計僅依已生效 ACT-X-0001／E0。已有另軌 X-C 紙上訊號模型，原 Stage5C 正式候選 K 仍未構造；handoff §2.3 的舊候選材料未帶入，也未因 E0 自動准用。 | `docs/STAGE5C_ACCEPTANCE.md`, `docs/STAGE5C_ACCEPTANCE_AUDIT.md`, `docs/handoff_v2.0.md` |
| **Stage 5C C8.4 定義域內困難對照可構造性** | **【CONTROL-VIABLE／matchability 與 bounded residual discriminability 已確認；Freeze-1a 未完成】** | domain-internal control 的 dimension-$\le2$、$\kappa=1$、matching 與 continuum-oracle 可行性均已確認。依 commit `49b5cf32` 凍結的 reference probe 已一次執行：12 blocks 全過 cohort gates，Layer 1、P、N、Q 四 claims 全過 Holm；Q 在 $n=1014$ 得 $d=+0.8510$，N 在 $n=1140$ 得 $d=+0.0015$ 並證成 $\pm0.15$ 等效，adjudicator 判 **CONTROL-VIABLE**。可宣稱的範圍只是在明定 43 維 probe bank 下，matched cohort 仍有 order-only residual information；不得稱為 Dirac propagation、幾何辨識，亦不保證候選 $K$ 可見。全部 48 段 1.1B／1.2B seeds 已 burned。C6/C7/C8 統一 observable／selector／smearing／norm 與全域 multiplicity 仍待完成，故**不是 Freeze-1a 完成**。 | `docs/STAGE5C_C8_4_HARD_CONTROLS.md`, `docs/STAGE5C_D1_3_PROBE_RESULTS.md`, `analysis/stage5c_reference_probe.py`, `tests/test_stage5c_reference_probe.py`, `docs/stage5c_development_log.md` |
| **Stage 5C D.1-3 residual-discriminability reference probe** | **【已確認／CONTROL-VIABLE；前置判決完成，D.1 第 3 項仍 PENDING】** | Protocol 於 `49b5cf32` freeze 後才執行；reserved witness 一次揭露並永久 burned。Layer1 $n=1014,d=+0.3801$；P 每側 $2304,d=+1.1311$；N $n=1140,d=+0.0015$ 且 TOST 等效；Q $n=1014,d=+0.8510$，四 claims 全過 Holm。另做的 baseline-leakage diagnostics 未預登記，故隔離、不公開數值、不參與判決，也不得承重。Monte Carlo 的 $1/200001$ 是 zero-exceedance 下的最小可報估計，不是 underlying $p$ 的精確值或上界。runner 現以 `BlindedCase` API 隔離 feature extraction 並用可執行 adjudicator 覆蓋全部 gates；但此 firewall 只是 API／程序層，公開 seeds 與演算法使 calibration weights 理論上可被刻意重算，未來 construction 必須禁止 import／執行 probe module 並接受 C0 provenance audit。統一 evaluator contract 尚未寫，Freeze-1a 仍為 PENDING。 | `docs/STAGE5C_D1_3_REFERENCE_PROBE.md`, `docs/STAGE5C_D1_3_PROBE_RESULTS.md`, `analysis/stage5c_reference_probe.py`, `tests/test_stage5c_reference_probe.py` |
| **Stage 5C D.1-3 selector／endpoint contract 路線** | **【提案／v0.18 草案；6a-S 11/11 PASS 已封存；6a-E 為 PREREGISTRATION-INCOMPLETE】** | PR #21 的 decision table、PR #22/#23 的 typed continuum pairing/item-1 closeout、PR #24 的 numerical certification／active-support controls、PR #26/#27 的 joint matched law／item-2 closeout，以及 PR #28/#29 的 E4 well-posedness／item-7 closeout、PR #30 的 statistical-region delivery 均已合併，closure items 1–7 在本 state-only closeout 記為 `CLOSED`。items 4／5 以 Bonferroni–Student simultaneous rectangles、directed-outward endpoint-range normalization、E1／E2／E3 strict normalized effect／equivalence boundaries、typed same-target null-pair specs、E3 fixed component rules、source-row-bound producer-sealed CLEAN item-3 provenance、exact-ensemble-fingerprinted aggregation-only numerical width、exact-dyadic matched numerical-error propagation 與解析 df-only oracle 交付；最終 head `2d7f20e` 經獨立 GO、CI #126、automated review，PR #30 merge `f9c3a505`。local $\alpha\le0.01$；自由度只用 independent matching cohorts 的 $B-1$，不用 matched-pair count；每 cohort matched count 須留在 item-2 calibration domain $[192,384]$。items 8–10、12 仍 `OPEN`，item 11 `DRAFT`；不得生成 6a-E seed、開啟 arm numerical fields或形成 arm endpoint，D.1 第 3 項及 Freeze-1a 均維持 PENDING，未設計 $K$。 | `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`, `docs/STAGE5C_6A_E_STATISTICAL_REGIONS.md`, `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`, `docs/STAGE5C_6A_E_JOINT_MATCHED_LAW.md`, `docs/STAGE5C_6A_E_TYPED_PAIRING.md`, `docs/STAGE5C_6A_E_CERTIFICATION.md`, `docs/STAGE5C_D1_3_OBSERVABLE_CONTRACT.md`, `docs/STAGE5C_E3_WRONG_DIRECTION.md`, `analysis/stage5c_statistical_regions.py`, `analysis/stage5c_e4_wellposedness.py`, `analysis/stage5c_joint_matched_law.py`, `analysis/stage5c_continuum_pairing.py`, `analysis/stage5c_numerical_certification.py`, `analysis/stage5c_planted_certification.py`, `analysis/stage5c_primary_invariant.py`, `tests/test_stage5c_statistical_regions.py`, `tests/test_stage5c_e4_wellposedness.py`, `tests/test_stage5c_joint_matched_law.py`, `tests/test_stage5c_numerical_certification.py` |
| **Stage 5C C8 intrinsic selector family** | **【已確認之 candidate-independent 結構交付物／11 members 通過 6a-S prefilter、6a-E prereg PENDING】** | $\Sigma_{C8}$ 的 11 點 family、selector 定義與 numerical gates 均未改。正式 1.3B plus ledger 維持原 verdict，不重判；DEV-0012 rehearsal 只證 runner mechanically clean。replacement combined categorical verdict 為 11/11 `6a-S PASS`，且 schema 不含任何 between-target numerical data；這只解除 11 members 進入 6a-E 的前置阻塞，不是 selector viability、target separation 或 endpoint evidence。三份 raw ledgers 均留在 checkout 外；6a-E 的 $\mathfrak I_G$ 計算路徑、near-zero gate 與 selector 進場規則完成 preregistration 並經獨立 review／merge 前，不得開啟 arm numerical fields。 | `docs/STAGE5C_SELECTOR_FAMILY.md`, `docs/STAGE5C_6A_S_PREREGISTRATION.md`, `docs/STAGE5C_6A_S_RUNNER_FREEZE.md`, `docs/STAGE5C_6A_S_EXECUTION_INCIDENT.md`, `docs/STAGE5C_6A_S_PROTOCOL_AMENDMENT_001.md`, `docs/stage5c_6a_s_burn_registry.json`, `docs/stage5c_6a_s_replacement_plus_attestation.json`, `analysis/stage5c_selector_family.py`, `analysis/stage5c_measure_prereg.py`, `analysis/stage5c_6a_s_runner.py`, `tests/test_stage5c_6a_s_runner.py` |
| **Stage 5C D.1-3 primary invariant endpoint** | **【已確認之 candidate-independent 代數交付物／尚未 freeze】** | 原草案的 universal two-branch collision 命題為假：$Q/N^2-S/N^2$ 即可令 chiral／Jordan 兩支在共同極限外分居正負；四組正權重數值例不能證 universal claim。正確的一維下界來自至少三個連通 planted branches 在 blind 點形成的三叉拓撲。另原三分量只有 coordinate-deletion minimality，非全域極小；顯式二維端點 $\mathfrak I_G=((Q-2\lvert W\rvert)/N^2,S/N^2)$ 已以 `00/+0/-+/0+/++` 分離五個登記代數類別，故最小維度恰為二。兩分量 sharp bounds 為 $[-1,2]$ 與 $[0,1]$。wrong-direction、continuum mapping、thresholds 與 joint-law metric 仍 PENDING。 | `docs/STAGE5C_D1_3_PRIMARY_INVARIANT.md`, `analysis/stage5c_primary_invariant.py`, `tests/test_stage5c_primary_invariant.py` |
| **Stage 5C E3 wrong-direction 邊界** | **【已確認之 candidate-independent active control／CLOSED】** | 全域 $\sigma_x$ sector swap 仍是 $G$-gauge invariance arm。具名 control `sigma-c7-e3-null-support-map-v0.1` 固定 flat unit diamond、canonical output legs、normalization 與 $r_{\lambda,s}=s e^{\lambda(u_x-u_y)}$，只主動反轉 null-support relation；$\lambda\in[2,5/2]$。correct／wrong pairing 有封閉解析式，完整域以 unordered diagonal spectrum 通過 Gate O，primary 第一分量的兩個解析 image 有嚴格正 gap 而通過 pre-execution Gate E；global swap 則以同一 accumulated matrix 的 index permutation、相同 source trace與 canonical endpoint reduction 保證逐位元相等。PR #24 已完成獨立 review、edge-case 修訂後複核、CI #94 與 merge `306ab9a3`。這只關閉 closure item 6，不是 scientific E3 PASS；joint matched law 與 statistical-region form 已交付，power、fresh confirmation 與 runner 尚未完成，D.1 第 3 項及 Freeze-1a 仍 PENDING。未設計候選 $K$。 | `docs/STAGE5C_E3_WRONG_DIRECTION.md`, `docs/STAGE5C_6A_E_CERTIFICATION.md`, `analysis/stage5c_planted_certification.py`, `analysis/stage5c_primary_invariant.py`, `tests/test_stage5c_numerical_certification.py` |
| **Stage 5C §1.4 basis-group／invariant-family 分析** | **【已確認之代數分析／fork B、ambient norm、invariant algebra 與後續 primary 已交付；尚未 freeze】** | fixed-slot 群經一般 noncompact orbit-closure no-go 與 C0 最小 primitive 紀律定為 $h=p\mathbb 1$、$G=T^2\rtimes S_2$、$G_{\rm eff}=U(1)\rtimes S_2$；pairing／adjoint 是 L2，整體尺度才屬 L3 normalization。Frobenius norm 顯式 discharge ambient existence。後續 invariant-algebra review 補入 $Q=|a-d|^2$ 並完成 toric／second-Veronese 解析生成證明；primary 再由獨立交付物選為二維 real vector。C3b 未完成的 capability／calibration 項與 D.1 第 3 項整體仍 PENDING；未設計 $K$。 | `docs/STAGE5C_D1_4_BASIS_GROUP.md`, `docs/STAGE5C_D1_4_INVARIANT_ALGEBRA.md`, `docs/STAGE5C_D1_3_PRIMARY_INVARIANT.md`, `tests/test_stage5c_basis_group.py`, `tests/test_stage5c_invariant_algebra.py` |
| **Stage 5C §1.4 fork-B invariant algebra** | **【已確認／完整生成與 relation ideal 已交付；後續 primary 已選】** | torus 半群 Hilbert basis 為 $u=|b|^2,v=|c|^2,W=bc,\bar W$，其 toric kernel 唯一關係 $uv=W\bar W$。取 swap 後，完整 complexified-real ring 由 $A,P,W,S,Q,R$ 及共軛生成；$Q$ 對 ring generation 必要、對點值 separation 不必要。final presentation 有六條 second-Veronese minors；上游 $uv=W\bar W$ 已在消去 $u,v$ 時吸收。625 點結構化格點的正確 unordered-pair 計數為全純 2950／跨完整 orbit 1000，實族 1950／跨完整 orbit 0；此只作 regression，不代替全域解析證明。E3 承重 primary 必須含實不變量；後續二維 endpoint 已符合此限制，但不倒推本文件曾選定它。 | `docs/STAGE5C_D1_4_INVARIANT_ALGEBRA.md`, `docs/STAGE5C_D1_3_PRIMARY_INVARIANT.md`, `tests/test_stage5c_invariant_algebra.py` |
| **Stage 5C C3b blind-variety distance form** | **【已確認之 evaluator form／尚未 freeze】** | C3b 拆為兩個互不替代的必要軸：(i) program／source／capability preflight；(ii) value-level rank-one Segre blind variety $\mathcal B_1=\{A\otimes f\}$ 的 weighted Frobenius distance。把 $K$ 寫成 $4\times D$ 後，Eckart–Young 給 $d_{\mathcal B_1}^2=\sum_{i\ge2}\sigma_i^2$ 與 $\rho=d/\|K\|_w$；sharp 上界為 $\sqrt{1-1/\min(4,D)}$，不是固定 $\sqrt3/2$。row-major fiber action 是 $B\otimes\bar B$；pair columns 與 weights 必須共置換。精確 $K=0$ 因位於 $\mathcal B_1$ 直接 C3b FAIL；近零才可依事前 scale-aware nontriviality gate 記 INCONCLUSIVE。此 form 只排除 rank-one value degeneracy；rank $>1$ 不證明程式使用 sector，故 source audit 與 C4 仍獨立承重。具體 domain／weights、capability schema、effect-size／noise／continuum calibration 尚未固定，Freeze-1a 維持 PENDING。未設計候選 $K$。 | `docs/STAGE5C_C3B_BLIND_DISTANCE.md`, `analysis/stage5c_blind_distance.py`, `tests/test_stage5c_blind_distance.py` |

跨 items 7／8 的下一輪設計評估見
[可行性與決策草稿](STAGE5C_6A_E_ITEM7_ITEM8_FEASIBILITY_DECISION_DRAFT.md)。
它逐項整理 closure 義務、Gate A/B、效果／條件律與功效前提，並同時檢查
900 s per-call wall、264-call development qualification 的總 CPU 與完整
mixture／subdivision 範圍；這個 development schedule 不代替尚未定案的正式
6a-E 工作量。既有真實接縫另顯示：C8 的 diagonal continuum pairing 令 primary
第二分量恆零，而目前 region builder 拒絕零 marginal variance；應先獨立複核
此 producer／consumer 相容性及統計協定修訂需求，不能靠更密積分或更多 cohorts
解除。本草稿暫保留 v0.2 數值基線，尚未選定可執行資格化方案；不跑新量測、
不產生 seed、不開主機，closure 狀態不變。

PR #68 已以核准 tree squash-merge 為 `dd3323a0`（tree `8ec17408`）；
操作者轉述獨立複核已用真實 v0.1／v0.2 producer 確認 O19，原始試驗檔未交本案。
後續 [結構性座標統計修訂草稿](STAGE5C_6A_E_STRUCTURAL_COORDINATE_STATISTICAL_AMENDMENT_DRAFT.md)
提出保留二維 region／七 claims，以 source-bound identity 承擔 C8 第二座標 `{0}`，
第一座標另審 coverage／效果模型；不刪座標、不改 normalization／margin、不回收 alpha。
有界 random-denominator coverage 候選明列 matched-conditional ratio estimand、
局部 cohort 獨立性與全域 cap conditioning 缺口，未替換實作或證明 item 8 已成立。
本案另外獲准有限真實 selector 的確定性開發 witness；預定 12 點只保存 2 點，
chain/all_relations 的第一分量接近 0、第二為 0，程序 exit 137，kill 原因未獨立確定。
保留 incomplete 證據，不補選／續跑、不推論母體飽和或功效；未產生 seed、未跑 matching、
未開主機、未讀 scientific arm ledger，items 3–5／7／8 與 6a-E 狀態不變。

操作者於 2026-10-11 明確採選項 B：保留現有 witness 的 2/12／exit137／死因未確證，
不重跑、不追加預算、不換案例；本次只補 execution note，不改原結果、plan 或 runner。
已知配置為 12 點共用 process 的 180/180 s CPU；run1 約37–259 s的既有單次紀錄
事前已顯示預算規劃不足，跨profile數字不作本機下界或確證死因。未來診斷須另案
事前審查、逐點子程序且soft<hard、supervisor保存signal與資源帳。本稿明列
`O2/O13-FIRST-COORDINATE-SATURATION` 為 OPEN：兩點皆 u=v 對稱chain，不能代表
一般selector，留到效果模型設計以事前審查方案處理。設計補齊不依賴witness的
operator／scalar pairing／midpoint／primary／matching恆零證明鏈、coverage的條件式推導
與items4–5／8影響；本週主力是協定設計，期限2026-10-17（台北）。PR標記可複核
僅供Claude對新exact head／tree審查，不關閉item8或授權實作／科學執行。

Item 8 的部分審計提案已具名列出七個 regions 與不可回收的 lineage／successor
名目預算；`docs/STAGE5C_6A_E_E5_BUDGET_POWER_AUDIT.md` 另給出不讀 arm data 的
power 充分條件與兩個反例。E1 缺 positive-gap effect model，E2 CLEAN numerical
half-width 缺小於等效 margin 的統一上界，且 E3 finite-cohort effect／null model
尚待證成；item 8 仍 `OPEN`，不得把此提案解讀成 power $\ge0.90$ 或執行授權。
item 8 的下一項 candidate-independent numerical-cap falsifier 使用 item 7 live E4
與 item 3 certification：完整 `CLEAN` 的單列 normalized endpoint errors 可達
$(0.08454,0.10145)$，兩座標皆超過 E2 margin $1/20$。未來若新增 cap，
必須另證完整 split 的 certification 成功機率及通過後 matched-null law；
條件式 CLEAN 的 cohort floor 不等於無條件 $\ge0.90$ power。這只是一個
審查提案，尚未形成任何 6a-E arm endpoint、seed 或 ledger。
後續 candidate-independent scaling audit 另釘住 near-zero ratio 的第二個
`CLEAN` witness：與有顯著 norm 的 atom 混合時誤差可下降，與另一個
near-zero atom 混合時仍很大，atom 數本身不是保證。causal leakage 不直接
進入 ErrorBudget；首例直接阻塞為 frozen causal-boundary／cell enclosure 寬度，
加密 cell 的開發期試探可以縮小它，但不等於已核准的 producer 或全輸入 cap。
item 8 繼續 `OPEN`，沒有設定 $\eta$／$B$ 或解除執行防線。
若要把 cell levels、adaptive 容差或資源上限的改動用於正式 item 8
功效證明，須先對已 `CLOSED` 的 item 7 提交明文 amendment，連同
item 3／items 4–5 的影響一併獨立審查；否則須在既有 E4 下證明完整
split 的 cap 成功機率。§3.1 的固定示例顯示雙臂數值誤差和 cohort
統計半寬共用同一等效 margin；開發期細化的單例改進不能代替正式 floor。
第三條不改 E4 的路徑現已寫出逐 selector／target／$N$ 的無 seed
raw-to-matched 誤差律與 selection-agnostic union bound。item 2 的現有
covariance calibration 沒有評估 E4 的 numerical errors；raw 單 causet
分布也不能直接代替 matching-conditioned 完整 split 分布。這個
推前式與上界目前**沒有數值分位數或機率下界**，不能從 planted witness
或歷史 benchmark 填入 cap、cohort floor 或 $\Pr(C)$。
第三路徑的 independent review 指出：界的主要鬆弛是要求所有 raw
rows 都不超標；若用 hard-control Monte Carlo 填數，須**先**固定
診斷專用 seeds／replications、完整 split 設計、同時信賴界與
$p\to a$ 選取規則，並證明資源可負擔。本輪只寫估計協定的
必備欄位及 fail-closed 映射，未完成估計預登記、未選 cap、
未生成任何 seed。$N\le128$ 足以保證不超 8128-atom cap，
$N>128$ 並非所有 causet 必遭拒；正式 $N,L,B$ 仍待凍結。
PR #35–#45 已依獨立 GO 逐步凍結 screen protocol、runner、候選授權與
single-commit trigger；第一個專用 seed namespace
$[6{,}000{,}000{,}000,6{,}000{,}000{,}023]$ 隨後實際執行並永久
burned。264 次 selector-E4 嘗試全落在 `SELECTOR-OR-ATOM-INVALID`，
六個 CLEAN 分帶皆為零，wall 0.841 秒；attestation 已記錄此機械結果
**在科學上無效**、`e4_completed_evaluations=0`、不適用 protocol
obstruction stop signal。原因是 selector 回傳 `(earlier,later)`，舊 runner
卻未轉成 E4 要求的 `(later,earlier)`；PR #47 以真實 selector→真實 E4、
無 mock／無 RNG／無 seed 的回歸修正接縫，並保持 protocol、authorization、
attestation 與 burned namespace 不變。不得以原 seeds 重跑；任何新 screen
須使用新協定、namespace、授權與逐資料轉手的真實端到端 regressions。

現有全 raw-pool 零超標界若取 $L=768,H=32,c\ge0.90$，即使
$\Pr(G)=1$ 仍要求單列 tail $p\lesssim2.03\times10^{-6}$，普通 Monte
Carlo 的示例資源約為 $4.27\times10^8$ 次 E4 評估。下一個純分析提案
因此不啟動第二輪 screen，而把數值可行性拆成兩個承重 gate：現行
`CertifiedEndpointPool` 對原始 pool 逐列連續且全部 `CLEAN` 的要求，
以及 CLEAN 條件下的 error-size／factor 問題。前者若沒有確定性 CLEAN
證明，rare-tail 負擔原樣保留；後者把 $L/m_{\min}=4$ 的全池 factor 8、
理想 top-$M$ benchmark factor 2 與未知 matching-conditioned factor 分帳。
零 statistical-width 下，共同 per-arm normalized mean 對 factor 8／2
分別至少須低於 $1/160=0.00625$／$1/40=0.025$。這些是指定 bounds 的
必要條件，不是所有 matching 機制的 no-go；任何承重 mean／factor audit
仍須事前固定 generator strata、replications、diagnostic seed provenance、
同時信賴額度與停止規則。本提案不生成 seed、不設 cap 或 cohort floor，
item 8 維持 `OPEN`。

後續無 RNG 的接縫探查確認，Gate A 的 item-3 桶確實會直接碰到 frozen
$\mathtt{atol}=2^{-30}$。在每個登記 $N\in\{64,96,128\}$ 上，一個位於
$R_{\rm geo}$ 內且只有單一 causal relation 的確定性 causet，使真實
`all_relations`／`links`、runner 與 regression 共用的
`build_production_atoms` adapter、frozen E4 與 item-3 串接後
固定回報 `NORM-INTERVAL-TOUCHES-ZERO`；structural leakage 仍通過。
development-only 把同一呼叫的 `atol` 降至 $2^{-50}$ 時，fixed matrix 與
analytic enclosure 不變、adaptive subdivisions 由 0 變 37，certification
轉為 `CLEAN`。這隔離了 absolute-tolerance scale mismatch，但單點不提供
failure-tail 上界，也不構成 item-7 amendment 或 replacement constant。
item-3 bucket、Gate A 與 item 8 均維持 `OPEN`；若不在 frozen E4 下另證
tail，任何正式修正常數都須重開 item 7 並複核 item 3／items 4--5。

後續 amendment feasibility assessment 不修改 producer，只以 deterministic、
無 RNG／seed 的 probes 比較 fixed $2^{-50}$ 與尺度感知 candidate。兩者均讓
已知 Gate-A item-3 witness 轉為 `CLEAN`，並把 Gate-B near-zero witness 的
normalized error 由約 $(3.785,4.543)$ 降至約 $(0.0114,0.0137)$；但
wide-cell witness 不變，且既有 `CLEAN` error／screen band 會改動。因此正式
amendment 仍須完整重審 item 3／items 4--5，不能只查 status transitions。
既有 suite 的真實 converged cases 最大為 480 subdivisions；兩個 8128-atom
deterministic probes 分別為 124／49，均未碰 4096，但這不是完整 support
resource theorem。adaptive backend 與 item-3 proof buckets 繼續分帳 `OPEN`；
assessment 不重開 item 7、不選 replacement criterion、不解除任何 firewall。

後續 combined amendment proposal 現明文重開 item 7 的 amendment track，但仍不修改
v0.1 producer：non-executable JSON candidate 固定 enclosure levels $(64,128,256)$、
由 validated enclosure upper scale 乘既有 $2^{-14}$ 並向零 rounding 的 effective
`atol`、v0.2 identities、zero／underflow fail-closed 與既有 resource caps。三個
deterministic single-atom witnesses 的 normalized error 在 combined candidate 下約為
$(0.00580,0.00696)$、$(0.00279,0.00335)$、$(0.01956,0.02347)$；這只移除已知
pointwise bottlenecks，不是 Gate-A tail 或 Gate-B matched-law 證明。8128-atom
enclosure-only probe 由 frozen levels 的 2.6 s／121036 KiB 增至 141.0 s／470748 KiB，
故 exact v0.2 implementation 必須先證 264-call schedule 符合既有 900 s per-call、
57600 s total CPU 與 target-host memory hard gates。closure item 7 現為
`AMENDMENT-REVIEW-PENDING`；items 3--5 的 v0.1 closure 保留，但 v0.2 payload／seals
為 `REVALIDATION-PENDING`。未生成 seed、未開新 namespace、未授權 runner，item 8
與 6a-E 仍 `OPEN`／`PREREGISTRATION-INCOMPLETE`。

PR #58 的 exact head `3036cda618827ebd07416fc63b72d070d9824754` 經獨立 GO 後
squash-merge 為 `c4e79adcec031038b2fed66915956992b5a3904e`，merge tree 等於受審
`31e72d2792a46d4bd6a0c16b744baf23d16f188f`。另開的 v0.2 implementation 使用
獨立 module，保留 frozen v0.1；real selector→adapter→E4→member 接縫在三個 $N$
及兩個 selectors 上把 skipped-adaptive report 歸為 `E4-OR-ITEM3-NONCLEAN`。
新 rows 重新生成 item-3 source seals 與 items 4--5 matched width／ensemble seals；
這些是 deterministic component fixtures，不能充作 scientific arm samples。九列完整
公開 payload diff 與單次 8128-atom probe 已記錄：CPU 330.30 s、wall 226.51 s、
peak RSS 482721792 bytes。完整 264-call qualification 與指定主機 preflight 尚未完成，
implementation 已由 PR #59 exact-head 獨立複核並合併為 draft；resource qualification
與 closeout 未完成，closure matrix 與所有 execution gates 維持前述狀態。
詳見 `docs/STAGE5C_6A_E_ITEM7_V02_IMPLEMENTATION.md`；candidate JSON 仍為
`executable=false`／`authorization=NONE`。

PR #59 受審 head `53692569` 已 squash-merge `d2c665ad`，merge tree
`971a521fbc18128295878925babf46d38c279868` 與受審 tree 一致。本輪補正 historical
targeted 88 的五檔指令，並明訂低細分 8128-atom probe 不是每 atom 成本上界。
qualification 之前先作單執行緒／單 CPU affinity 的 deterministic resource characterization；
固定 geometry witnesses 顯示 N=128 的 all_relations 可達 8128，links／中央 depth band
可達 4096，四個 interval_exact 可達 3844–4032，不能由 selector 規則排除大 atom 數。
強制 zero-tolerance 的 adaptive stress 只測固定 subdivisions 的成本，不是 production
4096 exhaustion 的可達性或 failure-probability 證據。任何 timeout policy、cap 或 atom
限制變更均須先回到 amendment review；未修改 producer／runner 或建立新 namespace。
詳見 `docs/STAGE5C_6A_E_ITEM7_RESOURCE_CHARACTERIZATION.md`。

Resource amendment framework 已依 exact-head 獨立複核合併：PR #60 merge
`95d0ceaf0e57127046258b9ee7596e05faab2a21` 的 tree 是
`3b515d5da12539589e3c084403167500211e7b79`；PR #61 squash merge
`81f3d70079d32fe989050d4295b0ec2c9084a2e6` 的 tree 是
`2a137a2aac32bb6429447e9c13db9329b1b91765`，均與受審 tree 相同。Closeout引用
merge commits，保留v2.02→v2.03歷史與原evidence JSON blob `54b69083…`。

新的 measurement manifest 為review draft、authorization=NONE：提供39組按完整inventory
count／geometry-strata規則選出的exact-byte fixtures、七列未censored stress／三列
COMPLETED enclosure的44個solver方法reference，以及139項固定diagnostic計畫。
Solver、loss/scaling、regression／held-out門檻、direct-first順序、整體60000 s wall／
57600 s aggregate CPU、censor/abort與memory/host pins均明列；external receipt尚未建立。
本輪只有既有training資料的方法驗證與tests，沒有新timing probes或scientific樣本。
獨立複核指出CPU hard-limit繼承與wall競態阻擋；修訂soft600/hard5001、完整wall admission、
CPU1 supervisor／CPU0 worker及500 ms cadence、E4-only900／child1020 wall／production CPU1100、SIGXCPU flag+SIG_IGN、
identity-verified censored phase下界與逐模型用途；Linux stub end-to-end tests不呼叫producer。
三held-out cells的全部模型10% intervals事前無共同交集，整組INSUFFICIENT必然；仍待新exact-head複核。
Production caps／analysis／custody／burn registry不動；item7 AMENDMENT-REVIEW-PENDING，
items3–5 REVALIDATION-PENDING、item8 OPEN、6a-E PREREGISTRATION-INCOMPLETE。
完整manifest／harness須exact-head review後才另處理resource execution authorization；
resource qualification／下游revalidation之後再另開state-only closeout。
詳見 `docs/STAGE5C_6A_E_ITEM7_RESOURCE_MEASUREMENT_MANIFEST.md`。

Vultr 正式映像與三輪 90 分鐘 survival 原始紀錄已獨立核對。本修訂提議 v0.5
executable manifest host/image pins、OpenBLAS 0.3.30／SkylakeX timing identity，及
create/inspect/start + container effective runtime 的 receipt 前強制驗收。映像 local-only，
未 version-lock 的 apt 套件使其不可逐位元重建；建議 docker save 並存於 VM 外。
新 launcher 待 exact-head 主機 preflight-only 驗收／獨立 review，merge 後新 external receipt
及 60000 秒窗口確認；authorization=NONE，無新 probes，科學 closure 不變。
詳見 `docs/STAGE5C_6A_E_ITEM7_VULTR_CONTAINER_LAUNCH_REVIEW.md`。

---

## 3. 模型演進歷史對照表

本專案經過多次修正，各階段的核心思想與修正原因如下：

| 版本代號 | 核心想法 | 留下的主要成果 | 被修正/否定的原因 |
| :--- | :--- | :--- | :--- |
| **v0 直覺期** | 光折返形成時間與質量。 | 提出了「以零方向重建物質」的基本問題意識。 | 沿路累積時間、客觀折返率等直覺被數學否定。 |
| **v1 Checkerboard** | 光速虛歷史疊加成有質量傳播。 | 釐清了端點類時間隔、質量為振幅耦合參數的物理本質。 | 承認該模型仍預設了連續時空與度規背景。 |
| **v2 因果相位集** | 偏序、計數與相位共同選出時空。 | 意識到 KR 熵問題與背景獨立的嚴格建模要求。 | 不能僅靠「隨機相位會相消」等口號。 |
| **v2.1 現階段** | 分開傳播核與動力算子。 | 抓到了三角行列式的退化漏洞，並設計了 Q_test 診斷算子。 | $Q_{\text{test}}$ 還不是真正的 Dirac 算子，缺乏自旋與手徵結構。 |

---

## 附錄 A ~ D 參考資料與速查手冊

### 附錄 A：關鍵公式與白話解讀

1. **量子機率相干疊加**
   $$P = \left|\sum_k A_k\right|^2$$
   *解讀*：先將所有可能路徑的複數振幅 $A_k$ 相加，再取絕對值平方。相位會決定路徑之間是增強還是相消。

2. **1+1 維有效端點間隔**
   $$\Delta\tau_{\text{eff}} = 2\delta t\sqrt{N_R N_L}$$
   *解讀*：起點到終點的整體類時間隔，由向右與向左行進的步數乘積決定。

3. **高維有效端點間隔（已預設時空）**
   $$\Delta\tau_{\text{eff}} = \delta t\sqrt{2\sum_{i<j}(1 - n_i \cdot n_j)}$$
   *解讀*：各步方向 $n_i$ 越不一致（夾角越大），端點的有效類時間隔越大。

4. **1+1 維手徵振幅翻轉**
   $$A_{\text{flip}} \approx -i\left(\frac{mc^2\delta t}{\hbar}\right)$$
   *解讀*：質量控制左右手徵通道之間的相干混合。

5. **KR 熵尺度**
   $$M_{\text{KR}} \approx \exp\left[\left(\frac{\ln 2}{4}\right)N^2\right]$$
   $$\text{隨機相消後剩餘振幅} \approx \sqrt{M_{\text{KR}}} = \exp\left[\left(\frac{\ln 2}{8}\right)N^2\right]$$
   *解讀*：非時空網絡數量隨 $N^2$ 指數增長，剩餘振幅依然巨大，必須尋求結構性壓制。

---

### 附錄 B：三角行列式失效原理

對任何無回路有限因果偏序集 $\mathcal{C}$，皆能進行拓撲排序（線性延伸），使得若 $j \prec i$，則 $j$ 的編號早於 $i$。在此排序下，若傳播矩陣 $D_C$ 只從過去傳到未來：
$$[D_C]_{ij} \neq 0 \implies j \prec i \implies j < i$$
這意味著 $D_C$ 為**嚴格下三角矩陣**。因此：
1. $D_C$ 的對角線元素全為 0。
2. $D_C$ 為 nilpotent 矩陣（即存在 $K$ 使得 $D_C^K = 0$），所有特徵值均為 0。
3. 當加入相同的質量塊 $-mI$ 後，行列式退化為：
   $$\det(D_C - mI) = (-m)^{rN}$$
此行列式不包含任何非對角元素（即具體的因果網絡關係），因此對鏈、反鏈或 KR 網絡輸出完全相同的定值，無法用於幾何選擇。

---

### 附錄 C：研究紀律與防走偏原則

- **先驗算，再詮釋**：矩陣若退化或不變量失效，再漂亮的物理故事也必須撤回。
- **先分層，再命名**：底層若沒有時空，禁止在底層使用「光線、速度、角度、波長」等宏觀物理詞彙。
- **先比較總量，再談抑制**：面對 KR 熵，必須證明非流形類的「總振幅」被壓低，而不是僅說「隨機相位會相消」。
- **先回復已知物理，再追求新預測**：任何候選算子必須能在合適流形極限下重現 Dirac 傳播與勞侖茲不變性。
- **清楚標示猜想**：「可能」、「我們提案」不得在下一段或下一個文件中悄悄變成「已證明」。
- **保留否證條件**：如果模型必須靠手動塞入幾何方向或人工調參才能成功，即代表該方案失敗。

---

### 附錄 D：白話名詞表

- **事件 (Event)**：底層最基本的一次發生，沒有預設的時空座標。
- **因果關係／偏序 (Partial Order)**：僅記錄事件間的先後影響關係，不能有時間回圈。
- **量子振幅 (Amplitude)**：帶大小與相位的複數權重；所有可能性先相加再平方產生機率。
- **波函數 (Wavefunction)**：在特定描述基底（如位置）下，將量子振幅整理成一個函數。
- **德布羅意物質波 (de Broglie Wave)**：有動量物質在既有時空中的相位規律；不是底層振幅 of same state.
- **虛歷史 (Virtual Histories)**：路徑積分中的數學可能性，不代表粒子真實走過的路。
- **固有時間 (Proper Time)**：跟著有質量物體的理想時鐘量到的時間；光狀路徑的固有時間為零。
- **端點類時間隔 (Proper Interval)**：起點與終點的時空位移長度，可非零，即便每一小段都是光狀。
- **手徵 (Chirality)**：Dirac 粒子的左右手徵性質，質量會相干混合這兩個通道。
- **Dirac 算子**：控制費米子傳播與質量耦合的核心數學算子。
- **譜 (Spectrum)**：矩陣的特徵值集合，用於不依賴事件編號地辨識因果結構。
- **KR 序 (Kleitman-Rothschild Orders)**：數量隨 $N^2$ 指數級增長、不具備時空特徵的三層偏序結構。
- **粗粒化 (Coarse-Graining)**：忽略極小尺度細節，只保留大量事件形成的穩定大尺度幾何規律。
- **背景獨立 (Background Independent)**：幾何本身是動態湧現的結果，不預先設定時空舞台。

---

## 5. 文獻地圖與引用衛生 (Reference Map)

本節用以釐清已確立研究與本專案猜想的邊界。

### 5.1 核心參考文獻
- **Foster & Jacobson**, *Spin on a 4D Feynman Checkerboard*, arXiv:1610.01142。
  *關聯*：高維 checkerboard、自旋投影與質量耦合，但仍在既有時空背景中。
- **Bombelli, Henson & Sorkin**, *Discreteness without symmetry breaking: a theorem*, gr-qc/0605006。
  *關聯*：證明 Poisson 灑點在離散化中不協變地挑出偏好方向。
- **Surya**, *Directions in Causal Set Quantum Gravity*, arXiv:1103.6272。
  *關聯*：因果集基本結構、非局域性與研究綜述。
- **Sorkin**, arXiv:0710.1675。
  *關聯*：宇宙常數裝落預測的啟發式成功論證。
- **Sverdlov**, *Spinor fields in Causal Set Theory*, arXiv:0808.2956。
  *關聯*：因果集上的 spinor 探索；其「費米子促使流形湧現」屬推測，非已證實的行列式抑制。
- **Noldus**, *Free Fermions on causal sets*, arXiv:1305.0443。
  *關聯*：因果集上自由費米子的另一種技術方案。
- **Finster**, *Causal Fermion Systems: Classical Gravity and Beyond*, arXiv:2109.05906。
  *關聯*：概念近親，但基本物理對象與作用量定義不同，不可與本專案直接混同。
- **Loomis & Carlip**, arXiv:1709.00064。
  *關聯*：因果集路徑積分中非流形結構（如 KR 序）的抑制問題。
- **Bernardini**, hep-th/0701091。
  *關聯*：手徵振盪與 Zitterbewegung 關係。
- **Entropy and the Link Action in the Causal Set Path-Sum**, arXiv:2009.07623。
  *關聯*：因果集路徑和中的熵與連結作用量，提及典型 KR 結構之層級分配。
- **Path Integral Suppression of Badly Behaved Causal Sets**, arXiv:2209.00327。
  *關聯*：因果集路徑積分中 Badly Behaved Causal Sets 被重力作用量強烈壓低，降低了單獨靠物質相位壓低 KR 的物理要求。
- **Eichhorn, Mack, Le & Wagner**, *Charting Causal Set Configuration Space with Graph Observables*, arXiv:2605.27514（2026）。
  *關聯*：因果集圖觀察量研究，提供以已發表之因果集算子（如 $B$、$i(B-B^\dagger)$、圖拉普拉斯譜）作為觀察基底的參照。
- **Yazdi, Letizia & Kempf**, *Lorentzian Spectral Geometry with Causal Sets*, arXiv:2008.02291。
  *關聯*：計算因果矩陣衍生算子（含區塊三角算子與伴隨算子組合）的譜，並在最多 9 個事件的所有因果集上測試其分類能力——方法論與 Gate A 現階段工作高度重疊，應優先精讀。
- **Yazdi & Kempf**, *Towards Spectral Geometry for Causal Sets*, arXiv:1611.09947。
  *關聯*：上一篇的前身論文，證明因果矩陣衍生算子的譜具有「重新標記不變性」(relabeling invariance)，與本專案 §9.3 的標籤不變性要求直接對應，是現成的學術先例。
- **Nicholas 2026**, arXiv:2606.25993。
  *關聯*：湧現運動學基準 (emergent kinematics benchmark)。注意其非 pre-spacetime 理論，因為已預設 $\mathbb{R}^n$ 與不變間隔函數 $D$。

### 5.2 已查明並修正之文獻錯配
請確保在後續討論或引用時，**不要混淆以下編號**：
- **arXiv:0910.0673** 是 Sorkin 的 *Light, Links and Causal Sets*，**不是** Foster–Jacobson 的 checkerboard 論文。
- **quant-ph/9503015** 是早期 *HyperDiamond* 模型，**不是** Foster–Jacobson。
- **Phys. Rev. D 87, 063515** 是 *Everpresent Lambda II*，**不是** Bombelli–Henson–Sorkin 的定域性/方向定理。
- **arXiv:1703.07556** **不是** Sorkin 原始的宇宙常數論證論文。
- **arXiv:2111.05659** **不是** Sverdlov 的 *Spinor fields in Causal Set Theory*（該論文為 **arXiv:0808.2956**）。
- **DOI 10.1007/s11005-021-01467-1** 對應因果費米子系統的熵 (entropy) 論文，**不是**一般性理論總覽。
- **arXiv:1611.09947** 是 Yazdi & Kempf 的 *Towards Spectral Geometry for Causal Sets*（2016），**不是** *Lorentzian Spectral Geometry with Causal Sets*；後者的正確編號是 **arXiv:2008.02291**（Yazdi, Letizia & Kempf, 2020）。
- **arXiv:1910.02780**：為 Dragan & Ekert 的 *Quantum principle of relativity*，**禁止**作為能量—動量關係的文獻依據。
- **arXiv:1507.00330 Eq.(15) 的 $\gamma_2$ 與三個獨立來源不一致**：該式印為 $\sqrt{\pi}/4\approx0.4431$，但 (i) 其自身通式 Eq.(3) 在 $d=2$ 給出 $\gamma_2=1/2$；(ii) 來源論文 ASS arXiv:1403.1622 Eq.(3.6) 給 $C_2=1/2$，且其 Appendix C 明文寫出 $\chi=2\int ds\,s\,e^{-\rho s^2/2}K_0(\cdot)$，即 $C_2=1/2$；(iii) ASS Eq.(2.5) 的**精確閉式解** $\rho^{-1}g^{(2)}=-Ze^{Z/2}E_2(Z/2)$ 與 $\gamma_2=1/2$ 的求值在九個數量級上吻合至機器精度，而 $\sqrt{\pi}/4$ 連 IR 符號都錯（$g\to+0.2555$）。**結論**：後續一律採 $\gamma_2=1/2$。此為**本專案的高信度 typo 判定**，數值與解析交叉檢查均支持；在作者發布正式 erratum 之前，**不得**寫成「作者已承認之印刷錯誤」。（見 `analysis/gmom_2d_bbmm.py`, `analysis/spectral_dim_D.py`）

### 版本核對規則

若 GitHub UI 或工具端 retrieval 顯示的內容與 commit SHA 不一致，一律以 GitHub API / raw / tarball 取得的 **main HEAD** 為準；提出「某檔案不存在」之前必須先重抓 HEAD 確認，不得以既有 checkout 為據。

---
*狀態頁更新記錄：*

*v2.45（T6具名義務審計待審，UTC2026-10-20／台北2026-10-21）- #92 r2於CI #290成功後原樣合併865d74a3／tree12634a4a，契約ce332f5f保留，三項開始條件核對後才推導。新稿交條件式CAR／Γ／極限必要界與QO來源表，全部待複核，實際物理對接OPEN；0073逐字本人申報、0074作者scope只追加。T6不具§5.2.1(v)依據資格，A／B管道隔離與全部formal／執行限制不變。*

*v2.44（T6契約r2，2026-10-20）- r1暫不GO，保留aeca9033／530a7d9f；§2點名§5.2.1(v)／D.1第8項A、B管道。T6即使寫入STATUS，handoff／曝光／合資格審查前不具正式依據資格；讀原文不是mapping，不升級文獻。原0068本人原句及0071複核逐字追加、0072作者scope，舊待補行不改；QN／QO與全部formal來源不動，r2待增量GO及合併，不推導。*

*v2.43（T6問題契約，2026-10-20）- 操作者台北11:00選T6；從8fa27315接續0066／0067，新增只定問題的一個ID、六欄與QO1–9全OPEN義務表。正式C9／C10完全隔離，不選test space／projector／evaluator或K／state／pairing；原文只作作用域定位。三帳追加0068保留待補、0069本人原句與0070作者scope；缺項解除／GO／原樣合併前不推導。前份T2／T3、C2與formal／執行限制不改。*

*v2.42（#90原樣合併與T2／T3限定解析升格，2026-10-19）- CI #285 exact-head成功後合併main a5f584a6、tree bc579c93與GO相同。只同步兩稿限定審核狀態並追加紀錄，T2 §2–6及T3 §2–7原樣；STATUS記契約§4.5下界／必要速率提問方向由T2 §4.2釐清，不改契約。EXP-0064本人申報逐字追加、0065作者scope；物理／一般intrinsic可導出性仍OPEN，不另選題／構造／執行，全部formal與隔離限制保留。*

*v2.41（T2＋T3契約定案與紙上審計，2026-10-19）- #89 r2 GO／CI #283後原樣合併cae0f69e、tree3ec33536；0057已補齊。核對合併後才推導兩份獨立稿：T2 measure與相消／分母條件；T3 orbit、two-order作用域及fiber／表示／mass能力。均探索待複核，不構造K／作用量／算子，不改定案契約／凍結來源。三帳追加0062本人原句及0063作者來源，C2與formal限制不變。*

*v2.40（#88定案與T2＋T3問題契約，2026-10-19）- CI #280後原樣合併main b80ef2fd，tree06bae466與GO相同。操作者台北14:44選T2＋T3，C2暫停新增研究。新增一份只定問題的契約、兩個獨立ID與六欄，model ID NONE；固定T3表示／局部性／等變型別與T2 class總量定義，不構造K／作用量／算子或推導。三本帳只追加0056原句、0057保留待補、0058原句及0059作者／文獻接觸；舊契約／證明／凍結來源、程式／JSON／tests／CI不動，全部formal／物理OPEN及執行限制保留。*

*v2.39（PR #87原樣合併與限定解析升格，2026-10-19）- exact head924c90c1／treee7d4c476獲Claude GO，CI #278成功後squash為main6cd3eb43，tree相同。只升格外加線性介面的定案共享配置雙段讀值M／絕對V／P／單次D，保留非最優O(κ⁻¹ᐟ⁸⁰)與所有物理／formal OPEN。三本帳追加EXP-0054原句、0055作者scope、操作者推送批准與本地commit不能公開直接查核的限制；研究§2–8、契約／舊研究／凍結來源、程式／JSON／tests／CI不動，未另選方向或新推導／執行。*

*v2.38（#86定案與共享配置M／V／P／D稿，2026-10-18）- Claude對b4e3deb1／435fc3e8給GO，CI #276綠後原樣merge 7bc202b5，tree相同。新增具名紙上研究，補良定性與一致單段／高階矩／共享Π加權L²證明，分別提出M、V、P、D，全部新解析待exact-head。EXP-0050逐字本人申報、0051作者來源與合併前策略推理的時間偏差只追加並待審。契約、舊證明／凍結來源、程式／JSON／tests／CI不改，四項構造law不作成果，沒有新科學執行、formal資格或scientific PASS。*

*v2.37（PR #86 r2方案b問題修訂，2026-10-16）- r1 head9dd6710e／tree4660f45e未GO。操作者選b，r2校正四項law差異對每個ρ>0按構造成立、不作回訊證據，新增固定a>gC/2判定及兩準備最壞誤判趨零D目標；M／V仍獨立，配對可識別性／穩定性OPEN，不報時間或延遲。未改核／介面／泛函／M／V量詞，不開始推導或科學執行。舊head／所有帳保留，只追加EXP-0048本人原句與0049作者scope及ACT／dev紀錄；r2待新exact-head，未GO。*

*v2.36（EXP-0045原句補齊，2026-10-16）- 操作者台北15:19:00／UTC07:19:00轉交Claude對34bfd9a0的本人申報，接觸帳§22逐字追加於原保留ID，EXP-0047記作者同步scope。舊待補／選題／批准者紀錄全保留；只解除原句待補，不視為PR #86 GO。契約§2–6及原契約／研究／凍結來源、程式／JSON／tests／CI不改，沒有新推導或科學執行。現行狀態改為待新exact-head獨立複核。*

*v2.35（方向1問題契約待審，2026-10-16）- 操作者選定r3回訊與C2串接；本稿只固定共享Π、外加線性回應與零輸出替換、完整紀錄、待檢雙段泛函及M／絕對V／r3量詞，不作矩／極限或物質實現推導。保留4cd99590→34bfd9a0及全部舊句，接觸帳只追加選題／批准者釐清。EXP-0045保留待補本人全文，不以EXP-0043替代；EXP-0046記作者scope，draft仍不可合併。原契約／研究／凍結檔、程式／JSON／測試不改，無新科學執行或scientific PASS。*

*v2.34（原生點校準求和限定複核記錄，2026-10-14）- #84 exact-head GO 577ea0e3／1ddfc5fd經CI #270綠後原樣merge 8839df0e，tree相同。X-C2-NATIVE-MV-v0.1限定升格定案原生點校準求和的M_D／V_D與機率收斂，物理詮釋仍探索；§2–7、附錄A、全部公式及P0.2／P0.3不改。新增Claude本人手算／基線對照scope EXP-0039、GPT文件紀錄EXP-0040；ACT／dev／exposure逐位元只追加，原actor／UNKNOWN與formal／凍結來源、程式／JSON／tests／CI保留。不另選研究、改善速率或構造模型；沒有新推導、撒點／RNG／數值／symbolic診斷、producer／raw／sealed、seed／主機／量測或scientific PASS。*

*v2.33（P0.3定案與原生點M_D／V_D研究，2026-10-14）- #83核准7271b215／aa53f2b1經CI #268綠後原樣merge 8a8524cd，tree相同，P0.3全文不改。定案後交X-C2-NATIVE-MV-v0.1：固定既定求和／核／權重，證Mecke期望橋接與精確二階矩，分同點與有符號阻擋項，完整區間體積給兩項O(κ⁻¹ᐟ²)絕對界，再傳遞原Lebesgue M／V及固定輸入機率量詞。屬校準延伸，全部新解析待exact-head；無器件／物質／c或scientific PASS。新增Claude新對話本人scope／腦中草算來源EXP-0037及GPT紙上推導／有限文獻接觸EXP-0038；ACT／dev／exposure逐位元只追加，原actor、UNKNOWN、契約／原證明、formal／凍結來源、程式／JSON／tests／CI保留。無撒點／新RNG／數值／symbolic診斷、producer／raw／sealed、seed／主機／量測。*

*v2.32（限定M／V複核及P0.3問題規格，2026-10-14）- #82核准1e067c63／3b53b07a經CI #266綠後原樣merge f43762f2，tree相同。僅固定來源augmented-endpoint Lebesgue M／V與機率收斂限定已確認，模型／物理詮釋仍探索；原證明§2–7、P0.2全文不改。新P0.3只固定原生撒點接收點的求和、密度歸一化與M_D／V_D量詞，待exact-head，不作新的矩／收斂推導。新增Claude本人申報EXP-0035與作者有限文獻／契約接觸EXP-0036；ACT／dev只追加，接觸帳除操作者要求EXP-0033「阶」→「階」的一字編輯並記帳外只追加。原actor申報、所有formal／凍結來源、程式／JSON／測試／CI／科學紀錄保留；沒有撒點、RNG、新數值／symbolic診斷、producer／seed／主機／量測。*

*v2.31（P0.2定案及首份M／V研究，2026-10-13）- #81 r2核准b0f53948／3e415ff4經CI #264 556 passed／5warnings及integrity後原樣merge c5bc9c65，tree相同，P0.2原契約全文不改。之後具名實例化固定Johnston無質量link核，M為文獻覆核，提出null座標／來源頂點／平均誤差；V主要義務用共同Π之void-union law、幾何重疊、integrable dominator和近同方向／vertex分割提出方差趨零及粗界，附Chebyshev量詞。全部解析待exact-head複核，不報新知首創或scientific PASS。新增Claude r2本人scope EXP-0033及作者解析／有限文獻接觸EXP-0034；ACT／dev／exposure只追加，UNKNOWN／原actor、P0.1／P0.2／r3與兩舊模型、formal／凍結來源、全部程式／JSON／tests／CI／科學紀錄不改。無撒點／RNG／數值／symbolic診斷、producer／seed／主機／量測。*

*v2.30（PR #81 r1 退回與模型前改題，2026-10-13）- Claude對02645cae／6d4436e7不給GO，指出星形自同構反例；P0.1原稿逐位元保留並尾部追加限定否定與來源，不將簡單no-go當新主要研究。操作者選方向1，P0.2先固定3+1維無質量光錐分布、文獻link-path權重與無擬合參數、背景Poisson／固定端點／共同撒點讀值、平均與方差的獨立量詞。Johnston2008全文核對表明1+1維有限密度平均、3+1維無限密度平均與未完成漲落義務；補讀後續原文僅核對慣例。全部是問題規格，不構造新模型、不求解或執行。新增Claude兩階段本人scope與作者文獻接觸EXP-0031–0032，只追加；#80補記／公式、r3、E0／formal／凍結來源及舊歷史不改。*

*v2.29（PR #80 限定解析 GO 與 C2 問題契約，2026-10-13）- CI #261 綠，556 passed／5既有warnings及integrity通過；f1017f88／429da9a1原樣合併0f88bf2e，tree相同。Claude逐式核對及review-only確定性窮舉11,776情形0不符；只將C1–C6下主模型滿足r3及信標無串接兩項解析限定升格，物理詮釋仍探索。補明C4可選b、靜默η與無回應替換，更新README現行ACTIVE。操作者選C2，新增只定問題契約，區分統一有限出支持／方向與動力學／clock／physical c；無新模型、選法、反例、執行或seed。EXP-0029–0030、開發登記與ACT後續事實只追加，原UNKNOWN／formal／凍結來源保留。*

*v2.28（定案契約與首份 X-C 紙上研究，2026-10-13）- CI #259 綠（556 passed／5 warnings），PR #79 r3的ea487295／312e3142原樣merge ac2226ee，tree相同，問題契約定案；ACT生效仍0c386716。之後才構造X-SIGNAL-DELAY-RELAY-v0.1與負模型X-SIGNAL-BEACON-CONTROL-v0.1，外加tick／移位結構／XOR／理想無串音，純解析歸納，無執行。H≥T時主模型滿足兩段／同一靜默對照／串接，獨立信標無串接；均待限定數學複核，不稱物質／時空湧現或scientific PASS。現在有紙上model，formal K仍無；新Claude局部申報與作者來源／選law記為EXP-0027–0028，舊紀錄不覆寫。*

*v2.27（訊號回應契約 r3，2026-10-13）- PR #79 r2 未獲 GO：兩條獨立單向通道可滿足兩段，但不保證 B 回應 A。模型前追加 A 回訊暫存欄位／準備記憶來源分隔與串接條件：固定 B 設定，正常時回訊欄位隨 A 準備不同，同一無回應對照中相同；無串接不構成回訊。兩段與舊限制全保留，不要求統計獨立；EXP-0025–0026與開發理由只追加。model ID NONE，無模型、參數、raw／producer／RNG／新計算，E0／正式判準與生效身分不變。*

*v2.26（訊號回應契約 r2，2026-10-12）- PR #79 r1 的 A 回讀依賴條件可被 A 本地記憶滿足，未獲 GO。依 Claude 複核在模型構造前修正為 A→B 的 B 接收分布依賴 A 合法準備干預，及 B→A 的 A 回讀依賴 B 回應、在合法無回應對照中消失；記「非訊號」語意，排除共同初態／事後挑選。窗口型別、B 固定自動／可選回應需申報。接觸帳原句保存 Claude 的局部閱讀申報，追加 EXP-0023–0024與開發修訂記錄；model ID NONE、無新 law／模型／計算，formal criterion／E0／生效身分不變。*

*v2.25（紙上 activation 生效與訊號回應契約，2026-10-12）- CI #255 為556 passed／5 warnings；#78 核准69e57e41／c8e4e6ff原樣合併0c386716，tree完全相同，Git committer UTC09:57:23／台北17:57:23為ACT-X-0001生效。範圍僅紙上，formal／資料／執行限制不變。操作者選訊號回應，交付X-SIGNAL-RESPONSE-P0.1只定問題契約（待複核），引用實際生效SHA，EXP-0022及問題登記只追加；model ID NONE，未構造／執行新模型或生成seed。*

*v2.24（僅紙上 activation 提交，2026-10-12）- 操作者於09:46:37明確批准 ACTIVE-PAPER-ONLY，以ACT-X-0001記錄；核准 activation PR 合併 main 才生效，批准／分支時間不倒填生效。逐文件同步 E0 作用域，保留 formal freeze／core／oracle／資料／執行限制與歷史。承接 PR #77 事實補充一併交審；新增權限決策接觸 entry，不新建模型、seed、主機、科學結果或空confirmatory ledger。*

*v2.23（PR #76 核准合併與已知接觸追加，2026-10-12）- reviewed head 450a7cfd／tree 4c198ce7 原樣合併 main 8d16f9b2，merge tree 相同，CI #251 為556 passed／5 warnings，仍 REVIEWED-NOT-ACTIVE。依操作者轉交的 Claude 事實補充，追加具名資料轉交與部分終端輸出閱覽為 EXP-0020；本人原句、原表與UNKNOWN歷史不覆寫，未聲稱開過 raw、已見全 records 或全歷史完整。其餘未知隔離，沒有 activation、實現目標選擇、新模型、seed、主機或量測。本次只改四份 Markdown。*

*v2.22（操作者有界申報收件，2026-10-12）- 操作者以本人文字及截圖申報下載四份具名證據包、沒有打開 raw 檔，其他 UNKNOWN；原句收存，接觸帳追加 EXP-0019，不覆寫收件前 PENDING 歷史。GPT 只核對截圖檔名，不開包、不推定下載副本 hash 或 image zip 與 tar.gz 相同。三方有界申報已收到，未知保守隔離與 exact-head 複核仍待處理；本次僅四份 Markdown 更新，無 activation、模型構造、seed、主機或量測。*

*v2.21（探索審查工具、禁令定位與actor申報補充，2026-10-12）- PR #75 的d57d3cb6／4353c6f0獲Claude exact-head GO與操作者合併授權，原head squash為83b54e05，merge tree相同，狀態REVIEWED-NOT-ACTIVE。逐位元保存Claude本人申報（SHA-256 20f79f3b…1edb23），追加EXP-0016–0018，分開資源證據包與人工E4 endpoint接觸，歷史UNKNOWN不刪；GPT提交目前可回溯scope的本人申報，操作者scope仍待本人提供。新禁令定位列原文、章節／基線行號及48份keyword來源blob；特別保留hard controls、results README、reference probe禁回流。草案釐清固定命題的有限review-only numerical／symbolic／RNG檢查與模型探索執行的差別，不開producer或禁止資料例外；新條款待複核。僅Markdown，未開始模型、未新跑診斷／RNG／sampling、未生成seed／主機／formal attempt，無activation；operative acceptance／prereg／roadmap、closure、科學JSON、tests／CI／source／原log與burn registry保留。*

*v2.20（探索軌道協定修訂決策草案，2026-10-12）- PR #74 核准 head 5b4c0127／tree 91aa8411 依操作者授權原樣 squash-merge 為 87ff77a1，merge tree 與核准 tree 相同；只將 B4/B6 受審限定解析升格，裝置實現與物理橋接 OPEN。操作者選 B，交付紙上 X-I/X-C 權限、oracle／output-only／資料隔離、接觸初盤、標記升格、X→F freeze／criterion 污染與 fresh-data 義務、逐項 operative 修改方案及停止規則。草案待 Claude exact-head 複核與操作者另案 activation；merge／CI／GO 不自動生效，現行 K 禁令仍有效。初盤區分公開可達／實際讀取／轉述 review／UNKNOWN，不聲稱 actor-complete 或盲性；原 DEV／AMEND／burn／evidence／witness 保留。僅 Markdown，未構造模型、未執行新診斷／抽樣／量測、未生成 seed／開主機／讀 arm ledger；Gate0、B1–B7、item7 不可 ADOPT、item8 OPEN、6a-E PREREGISTRATION-INCOMPLETE 與 Freeze-1a PENDING 不變。*

*v2.19（B4＋B6 紀錄與實現必要條件審計草稿，2026-10-12）- PR #73 的 9e86874e／8d6e584a 獲獨立數學 GO；依授權僅補正限定解析狀態／provenance 四份 Markdown，6cac0553／e6cec988 經 CI #244 556 passed／5 warnings 後 squash-merge 4ff0227e，merge tree 相同，受審解析 §0–8 不變。新稿給出紀錄 factorization 判準、tick 標記反例、standard parameter 的 affine 唯一性與兩端 calibration 不足、單 Poisson interval count 的 exact readout 障礙、full homogeneous Poisson 無 exact null pairs 的同時性證明，以及 ideal rest echo／未知 latency 的 identifiability 和 error bounds。全部新解析待 exact-head 複核，不報物理鐘／尺／signal 已實現；B4／B6 和其他橋接仍 OPEN。建議下一份探索軌道協定決策草案，未啟動或更改 operative 禁令。僅四份 Markdown，無程式／tests／CI／manifest／registry／證據改動，無抽樣／量測／seed／host／ledger／K；Gate 0 OPEN、Freeze-1a PENDING、6a-E PREREGISTRATION-INCOMPLETE 與既有 closure 保留。*

*v2.18（B3＋B4 時計與觀察者等價前提審計草稿，2026-10-11）- PR #72 核准的 9a4c219a／fdeb9edb 僅補正三處現行文獻讀取說明，36b3bb4e／7c4341e2 經 CI #241 556 passed／5 warnings 後 squash-merge 044879b8，merge tree 相同。Nicholas 的有限引用現由 Claude 獨立核對，Anker–Ziegler 仍未讀取，歷史紀錄及數學未重寫；B2＋B5 僅已核對解析升格。新稿給出時計非唯一、tilted-clock 反例、已給 Lorentz cone＋fixed volume 的最大 affine 群、boost invariant clock 障礙及 calibrated 等變族；明列 device／law／signal／scale 的未證義務，BHS 保留 full Minkowski Poisson scope。新解析待 exact-head 複核，不稱 pre-spacetime 或 operational 物理結果。僅五份 Markdown，無程式／tests／CI／manifest／registry／證據改動，無抽樣／量測／seed／host／ledger／K；B1–B7、Gate 0 OPEN、Freeze-1a PENDING、6a-E PREREGISTRATION-INCOMPLETE 及既有 closure 不變。*

*v2.17（B2＋B5 有限區間體積與錐體前提審計草稿，2026-10-11）- PR #71 的 a7388292／7e5c18a3 解析內容獲獨立 GO；依授權只補回歷史原文與註記兩行，0d7015b2／d54d3f2b 經 CI #238 同 head rerun 556 passed／5 warnings 後 squash-merge f574e06b，merge tree 相同。首次 CI 的既有 /proc exists/read 競態與重跑結果保留於 PR。續篇給出限定 cone／Poisson 類別中的 FV／pointed／LF_o 等價、positive functional existence、兩個 measure／clock countermodels 與明訂 spatial isotropy 下的 cone 形狀；全部新解析待獨立複核，不宣稱 physical c、observers、dimension 或 dynamics 已湧現。T1＋T5 狀態只升格已核對的限定數學，兩篇作者文獻仍非雙方全篇認證。本輪五份 Markdown，無程式／測試／CI／manifest／registry／證據變更，無抽樣／量測／seed／host／ledger／K；G0-B／G0-C OPEN、Freeze-1a PENDING、6a-E PREREGISTRATION-INCOMPLETE 及既有 closure 不變。*

*v2.16（T1＋T5 前提、公理與反例審計草稿，2026-10-11）- PR #70 已 squash-merge 為 92bbc473，tree 5e150413 與核准 head 相同。新增第一份純紙上交付，分帳 primitive／oracle／emergence，明定 LF_o／LF_top／FV／NV_P；列出三個 countermodels、scale／density 識別缺口、兩個 narrow conditional exclusions 及 B1–B7 未證橋接。核對原作者文獻作用域，不把重建／分類當生成定理。同步校正 Gate 0 的弱前提語句與 README 過時進度，G0-B／G0-C 總目標仍 OPEN；解析內容待獨立 exact-head 複核。僅四份 Markdown，無程式／測試／CI／manifest／registry／證據變更，無抽樣／量測／seed／host／ledger／K；Freeze-1a PENDING、6a-E PREREGISTRATION-INCOMPLETE 與既有 closure 不變。*

*v2.15（理論優先路線圖草稿，2026-10-11）- PR #69 已合併為 main 1839f6bb，tree dc895f8f 與測試通過的 head 相同；§5.1 記錄約 129 萬 E4／2.3 CPU 年的條件式 sufficient-bound 成本示例，非必要下界。依操作者選擇新增理論優先草稿，先做 primitive／公理／反例審計及既有 no-go 作用域，新增【探索】證據標記；區分完整解析證明與未證物理橋接。候選探索 amendment 僅為後續提案，operative K 禁令、Freeze-1a PENDING、6a-E PREREGISTRATION-INCOMPLETE、item 7 不可 ADOPT 與其餘 closure 不變。提醒 matched pairs 不能未證依賴界就採 variance/m，正式 workload 應核 cohort variance 與合法 endpoint 重用。本輪只改兩份 Markdown，無程式／測試／CI／manifest／registry／證據變更，無量測／seed／host／ledger／K。*

*v2.14（選項 B：停止 witness、交付統計協定設計複核，2026-10-11）- 操作者選 B：不重跑、不追加預算、不換案例，原2/12、exit137/signal9、kill_cause未獨立確證及rows／cases／plan／runner／runtime不變，只補execution note。明列12點共用process 180/180秒CPU的既有配置，run1約37–259秒單次觀察事前顯示預算規劃不足；這是跨profile規劃參考，非本機CPU下界或死因確證。未來診斷另案審查、逐點子程序soft<hard、supervisor記start/result/signal/資源。O2/O13-FIRST-COORDINATE-SATURATION保持OPEN，兩筆皆u=v對稱chain，不代表一般selector，不承重任何coverage／效果／variance／cap／B。結構協定草稿補齊固定operator→scalar pairing→actual np.diag/midpoint→primary→matching/CR1的零座標證明、作用域與保留raw error的規則，明列第一座標coverage條件及items4–5／8影響；待新exact-head複核，本週設計期限10/17（台北）。本次無producer重跑，analysis／benchmarks／tests／既有manifest、run1 evidence、assessment、pins、registry不改，無seed／matching／host／scientific arm ledger／K；closure與6a-E狀態不變。*

*v2.13（結構性座標統計協定修訂設計，2026-10-10）- PR #68 已合併為 dd3323a0，tree 8ec17408 與核准 head 相同；操作者轉述真實 producer 獨立確認 O19。本案保留二維 primary／七 claims／D=diag(3,1)／原 strict margins，提出 source-bound structural certificate 與 C8 R1×{0}，E3 diffusion 保留兩個隨機座標，blind-null 完整 sI 身份下兩個結構座標。給出 independent local-conditioned cohorts 的 pair-weighted ratio-estimand Hoeffding coverage 候選與完整推導，明列實際 law／null symmetry／全域 cap conditioning／科學目標橋接及保守成本未證，不替換 region 實作。本案另獲准確定性真實 selector 開發診斷：事前12點只保存chain/all_relations兩theta共2個CLEAN點，I1近0、I2/offdiag零；exit137／signal9、kill原因未獨立確定，無追加預算／補選／續跑。新增incomplete JSON不屬target-law樣本，不推母體分布／效果／功效。analysis／benchmarks／tests／既有manifest、evidence、assessment、pins、registry不改；無新seed／matching／host／scientific arm ledger／K，items3–5／7／8與6a-E狀態不變。*

*v2.12（items 7／8 可行性與決策設計草稿，2026-10-10）- 以 PR #67 合併後 main 6941b97b／tree 0b757fdc 為基線，新增19項義務、Gate A/B及effect／reference／conditional-law／power缺口、完整production mixture／subdivision與900 wall／264-call aggregate CPU的紙上檢查。只讀既有run1 JSON做描述性算術：whole-child production CPU mean 56.435874 s、nearest-rank p90 146.149988 s、6筆超過忽略其他成本的174.545455 s/call規劃量；分清E4 phase與真正6a-E工作量，不能據此合格或否決。新增O19設計推導：既有diagonal C8 continuum pairing／primary公式與real-seam regression支持第二分量恆零、目前region builder拒絕零marginal variance，應先獨立複核此接縫及統計協定amendment需求；不因缺界宣布整體no-go，也不默改reference或刪座標。E4暫保留v0.2，資源資格化延後；一週設計窗口不承諾全部proof可解，不開host／不跑新measurement／不生成seed，無candidate K／arm ledger／endpoint access。analysis／benchmarks／tests／manifest／run1 evidence及assessment／pins／registry皆不變，items7／3–5／8及6a-E狀態不變。*

*v2.11（Vultr run 1 結果草案，2026-10-09）- 原包 SHA-256 8c26b6574ce12956474779434f24ad54e940584dbf3ecc43c9c582fd792b06bf 已直接核對：receipt／run-mode stopped proof／final inspect 身分一致，method_verified true；280 records 中 139 對 start/result 與 manifest 同序，78 production CLEAN、61 stress FORCED-BUDGET-EXHAUSTED，PLAN-COMPLETE／exit 0／無 OOM 或 restart。以原始 records 重播既有 assess_held_out，與原 assessment 完全一致：34 模型全 MODEL-INVALID，整組 INSUFFICIENT-EVIDENCE，六個 agreement_possible 均 false。CPU 帳差 2.191228 秒、RSS peaks 與逐筆 stdout／stderr 均吻合；獨立 pf3 包已由 Claude 於 2026-10-08 核對（原包不在本 PR 作者手上）；操作者回報 Vultr 主機已刪除，local-only cf5c2502 映像隨之消失，重跑須重建並重新審核。約 0.76 比值僅為 cross-profile 診斷，不 refit／不選模型／不資格化上限，item 7 仍不可 ADOPT。見 [run 1 結果草案](STAGE5C_6A_E_ITEM7_RESOURCE_RUN1_RESULTS.md)；凍結 manifest／35 input pins／判讀方法／registry 不變，未授權新 campaign 或 confirmatory 工作。*

*v2.10（PR #66 lazy OpenBLAS import修正，2026-10-08）- 操作者回報79e8c4d的Vultr preflight在receipt read前因只載入NumPy BLAS而拒跑；fresh interpreter已重現。檢查前明確載入scipy.linalg／integrate／optimize。Supervisor的package/pool檢查與receipt後既有training method驗證改在fresh exec短命子程序，supervisor不載入NumPy／SciPy，child CPU仍納入aggregate帳；139 jobs、既有caps、方法／fixtures／reference／analysis／registry及host/image pins不變。新增真實pool數量／prefix與supervisor import隔離回歸；新head須獨立複核及fresh preflight-only驗收，舊失敗容器保留診斷，不讀真實receipt／不啟動campaign，authorization NONE。*

*v2.09（Vultr image／launch review draft，2026-10-08）- 正式映像 smoke 及原套件8 hashes已獨立核對。提議將Sep 29 Python build、Turin SMT、6 GiB與local image digest寫入實讀manifest，固定兩套OpenBLAS 0.3.30／SkylakeX／single-thread；加入host stopped-create/inspect/reinspect/start與container effective-runtime檢查，任一失敗於receipt read之前拒跑。新receipt另釘tree／image／host-profile hash。文件明列未鎖apt套件、local-only／不可逐位元重建、docker save備份及新launcher主機preflight待辦。139 jobs與全caps／fixtures／reference／analysis／registry不變；新launcher pin加入、campaign pin更新，authorization NONE；待exact-head review／merge，不授權執行。*

*v2.08（Vultr host candidate，2026-10-08）- 原始 archive 已收件並獨立核對 SHA-256、frozen source pins 與三輪 Docker 90 分鐘 stub PASS；每輪 541 筆連續心跳與不變 boot ID 為主要存活依據，早期跨回合 live observation 符合形式標準，VM 程序生命週期不依賴對話。summary 與 candidate 已補 archive hash；Claude 複核 8b20a15d 無阻擋問題，本修訂待 exact-head 複核。新增非執行 host manifest candidate 與 review：EPYC-Turin、Sep 29 Python build、CPU quota 2、6 GiB cgroup、CPU0/1 SMT siblings；保留 2.5 GiB aggregate RSS／3 GiB preflight 餘量及全部 139 jobs／34 source pins。正式 campaign image digest 尚未固定，candidate 不可 promote；runner 實讀 manifest 與所有 executable 不變，authorization NONE。舊 receipt 不用於新主機，新 executable manifest 合併後作廢重簽。三次存活觀察不等於 60000 秒窗口或 cross-profile 數值可比性；6a-E PREREGISTRATION-INCOMPLETE，科學篩檢未授權。*

*v2.07（manifest execution前記錄清理，2026-10-06）- PR #62已合併為`e77515a8`，tree `227b03a9`與獨立複核版本一致，既有451 passed／5 warnings及A／B／C結論適用。新增v0.4 review draft：terminal summary revision與supersedes標記、最後summary權威規則、末次flag檢查後的殘餘窗口說明，以及preflight結構化stderr／finally還原handler；加入隔離stub錯誤與訊號測試。Jobs、caps、方法／fixture／solver artifacts與原evidence不變，待新exact-head複核。仍authorization=NONE，無receipt、新research probes或scientific執行授權。*

*v2.06（manifest小幅複核修訂，2026-10-06）- Production child CPU由1000增為1100，保留E4-only900／child wall1020與setup120；supervisor SIGXCPU改stop flag＋SIG_IGN，由checkpoints停止與cleanup，避免任意位置拋例外；更正evaluate-only timeout witness措辭。總60000 wall／57600 CPU不變，無新research probes／receipt，待新exact-head複核。*

*v2.05（manifest harness review fixes，2026-10-06）- 修正CPU hard-limit繼承、global wall admission/deadline分類、supervisor輪詢與CPU/affinity預留、E4-only timer及stress censor下界；新增真實Linux limits/signals/kill與PID-identity stub tests，無numeric producer。量測前固定primary stress_affine與全部power scenario用途，明列整組model agreement不可能及cross-profile timing限制。仍review draft、authorization=NONE；無新research timing probes／scientific樣本。*

*v2.04（measurement manifest review draft，2026-10-05）- 記錄 #60/#61 merge commits與受審tree一致，補兩處非阻擋措辭；新增version-pinned NNLS方法regression（只重用既有training資料）、完整exact-byte fixture選擇artifact、固定139-job計畫與review-gated diagnostic harness。Direct-first；censored續跑、fatal/global-budget停止；60000 s wall／57600 s aggregate CPU，10% held-out residual門檻與1e-8/1e-10 method regression tolerances均為待本manifest複核的固定判準。未執行新timing probes，無production code／caps／gates／namespace變動，authorization=NONE。*
*v2.03（resource amendment decision-rule review draft，2026-10-04）- 依 freeze 前複核補齊全部十個 probes 為 training、錨定與 fitted-offset 方法、production subdivision 可達性與直接 (8128,4096) diagnostic probe 計畫；新增維持現行 caps 與組合選項的固定判定順序，分列 schedule CPU 與 worker aggregate memory。PR #61 疊在修訂後的 draft #60 上，合併順序為 #60→#61，保留 v2.02 記錄；引用 evidence blob 不變。1.25／1.10 仍待審，沒有新量測或 production code／caps／gates／namespace／authorization 變動；item 7 closeout 另案辦理。*
*v2.02（resource characterization，2026-10-03）- PR #59 exact head `53692569` 經獨立 GO 後 squash-merge `d2c665ad`，tree 與受審 implementation tree 相同；此合併只是 implementation draft。補正 88-test 指令與低細分 probe 限定，新增釘選 OMP／OpenBLAS 等六個 thread env 為 1、single-CPU affinity 的固定成本曲線與無 RNG selector count witnesses。這不是 full schedule／target-host qualification、正式分布或 failure tail；任何資源政策修正須 amendment review，items 7／3–5／8 與 6a-E gates 維持 pending／open，沒有新 seed／namespace／authorization。*
*v2.01（v0.2 implementation draft，2026-10-02）- 首先更正 v2.00 的 nonfinite 敘述：zero／underflow fail closed，非有限或不符次序的 enclosure 沿用 `E4ProtocolError`。PR #58 exact head `3036cda6` 已 squash-merge `c4e79adc`，merge tree 與受審 tree 相同。新增 versioned v0.2 producer、nullable-safe member consumer、無 seed 的 real-seam／seal regressions 與 development payload／單次 resource evidence。完整 schedule／target-host qualification 尚未完成；item 7 AMENDMENT-REVIEW-PENDING，items 3--5 CLOSED-v0.1／REVALIDATION-PENDING，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE，沒有新 namespace 或執行授權。*
*v2.00（combined amendment proposal，2026-09-30）- PR #57 exact head `58fa99df` 經獨立 GO 後 squash-merge `d02a800c`，merge tree 與受審 assessment head 逐位元相同。在該 item-7 feasibility assessment 後，現明文重開 item 7 的 amendment track，新增 non-executable v0.2 candidate：enclosure levels 固定為 $(64,128,256)$，effective `atol` 由新 enclosure upper scale 乘既有 $2^{-14}$、exact dyadic 向零 rounding 並由 $2^{-30}$ cap 截斷；zero／underflow 在 adaptive 前 fail closed；非有限或不符次序的 enclosure 沿用 `E4ProtocolError`、不建立 report。contract、enclosure 與兩個 implementation identities 全部升版，topology／leakage identities 保持 v0.1。三個 deterministic single-atom witnesses 均低於理想 top-$M$ 的 $1/40$ benchmark，但不是 uniform cap、matched-law、tail 或 power 證據；8128-atom enclosure-only probe 顯示新 levels 約 141 s／470748 KiB，故 900 s per-call、57600 s total CPU、32 GiB address-space 與約 7 GB target-host memory 均列為 implementation 前置硬門。v0.1 producer、frozen protocol 與 custody 不動；item 7 為 `AMENDMENT-REVIEW-PENDING`，items 3--5 保留歷史 v0.1 closure但 v0.2 revalidation pending，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE，無新 seed／namespace／authorization。*
*v1.99（amendment feasibility assessment，2026-09-30）- PR #56 受審 head `66de8a24` 已 squash-merge `15b228de`，merge tree 與受審 head 逐位元相同。後續不改 frozen producer，以 deterministic、無 RNG／seed probes 比較 fixed $2^{-50}$ 與尺度感知 effective tolerance；兩者均改善已知 Gate-A item-3／Gate-B near-zero witnesses，但也改變既有 `CLEAN` numerical error／screen band，且不改善 wide-cell enclosure。完整 suite 的差異只落在預期凍結契約／witness／screen assertions；真實 suite inputs 與兩個 8128-atom probes 未見 4096 cap hit，但不足以關閉 adaptive-resource tail。故本交付只評估正式重開 item 7 的可行性與 items 3–5 重審範圍，不是 amendment、replacement constant、cap、power 或執行授權；所有 Gate-A buckets、item 8 與 6a-E 均維持 OPEN／PREREGISTRATION-INCOMPLETE。*
*v1.98（審查提案，2026-09-26）- PR #54 exact head `e91a90d3` 經獨立 GO 後 squash-merge `dbd7dcc3`，merge tree 與受審 head 逐位元相同。後續無 RNG／seed 的 deterministic 接縫探查在登記 $N=64,96,128$ 上構造位於 $R_{\rm geo}$、僅有單一 causal relation 的 causet；真實 `all_relations`／`links`→production adapter→frozen E4→item-3 均重現 `NORM-INTERVAL-TOUCHES-ZERO`。analytic enclosure 寬僅 $8.83\times10^{-14}$，但 frozen $\mathtt{atol}=2^{-30}$ 大於 pairing scale，使 adaptive backend 零 subdivision；只供歸因的 $2^{-50}$ sensitivity 保持 fixed matrix／enclosure 不變並把 certification 轉為 CLEAN。這證明同一 frozen absolute tolerance 可直接影響 Gate A 與既知 Gate B witness，但單點不量化 failure tail，也不是 item-7 amendment、replacement constant、cap 或 power 證據；item-3 bucket、Gate A、item 8 及 6a-E 均維持 OPEN，producer／protocol／custody 未動。*
*v1.97（審查提案，2026-09-25）- PR #53 exact head `26dc0bb2` 經獨立 GO 後 squash-merge `0f7ff060`，merge tree 與受審 head 逐位元相同。後續純分析以 Hölder likelihood moments 改善 selector bucket 的 target-law 轉移：對任何 order-chamber event，以 exact rational $M_r(\theta)=E_0[(1+\theta q(U)q(V))^r]$ 證明 $\Pr_\theta(E)\le M_r(\theta)^{N/r}\Pr_0(E)^{(r-1)/r}$，並事前固定 integer powers 與向下取整的 uniform-event targets。六個 $(N,\theta)$ 目標由粗糙 pointwise $p_{\max}^N$ 下的 $9.88\times10^{-26}$–$4.28\times10^{-12}$ 放寬到 $2.30\times10^{-9}$–$1.56\times10^{-8}$；exact-arithmetic regression 直接驗證每格的冪次不等式，不以浮點開根承重。這只移除 pointwise density envelope 的巨大損失，不是 avoidance／concentration tail 證明：四個 interval 與五個 depth-band events、selector bucket、Gate A、item 8 及 6a-E 均維持 OPEN。沒有呼叫 generator、RNG、seed、arm data 或候選 $K$，亦未修改 frozen selector／producer／custody。*
*v1.96（審查提案，2026-09-25）- PR #52 exact head `5ba35fc8` 經獨立 GO 後 squash-merge `cc92ecdf`，merge tree 與受審 head 一致。後續純分析把 selector empty bucket 化約為 finite permutation problems：按 $u$ 排序後，`interval_exact(m)` empty 等價於 rank permutation 中不存在 rectangle occupancy $m$ 的 comparable pair，並有 $\Pr_\theta(E)\le p_{\max}(\theta)^N A_{N,m}/N!$；depth-band empty 則必有 boundary／相鄰 score blocks 合計至少佔 pair mass 的 $2/5$。無 RNG 的 $N=6$ 全 chamber regression 驗證 rectangle 對應、四個 empty counts $194/439/614/696$ 與 $2/5$ certificate，另以 height-two order 鎖定「bands 分割 $[0,1]$ 不保證逐 band 非空」。這些只縮小證明義務：小 $N$ counts 不外推 registered tail，九個 strata 仍各缺 $\le\beta_*$ 的解析或 validated bound；selector bucket、item 8 與 6a-E 均維持 OPEN。沒有呼叫 generator、生成 seed、開新 namespace或修改 frozen selector／producer／custody。*
*v1.95（審查提案，2026-09-24）- PR #51 exact head `e6c6cbcd` 經獨立 GO 後 squash-merge `6d1a074d`，merge tree 與受審 head 一致。為避免 Gate-A 前兩項證明事後耗盡第三項額度，後續純分析提案先凍結 proof-development ledger：在樂觀 $c_{\rm clean}=0.90,L=768,H=32$ 的單列 envelope $1/491520$ 內，保留已證 $R_{\rm geo}^{c}\le3.3024\times10^{-8}$，其餘精確四等分為 selector、adaptive backend、item-3 certification 三個不可互借桶與一個未分配 reserve，每份 $48035549/96000000000000\approx5.004\times10^{-7}$。九個 selector strata 各自須滿足同一單列上限；抽樣 simultaneous-confidence multiplicity 另記，不把物理 failure probability 錯除以九。較小 $N$ 或更緊解析界所得 slack 先回 reserve；任何轉移、縮小 $\rho,\gamma$ 或新增 failure event 均須事前 amendment／複核。此帳本不是 cohort floor、完整 power allocation 或執行授權；沒有呼叫 generator、生成 seed、開新 namespace或修改 frozen producer／custody，item 8 維持 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*
*v1.94（審查提案，2026-09-24）- PR #50 exact head `501988e2` 經獨立 GO 後 squash-merge `b3ca6742`，merge tree 與受審 head 逐位元相同。後續 Gate-A 高機率 partial rule 取 $\rho=\gamma=10^{-12}$：利用 $p_\theta$ 精確 uniform 一維 marginals，解析得最壞 $N=128$ 的 boundary／pair-near-tie complement 不超過 $3.3024\times10^{-8}$；並窮舉 $1\le m\le8128$ uniform binary64 weights，最壞 exact deficit 為 $m=3987$ 的 $1987/2^{64}$，仍由 frozen box／causal mixture excess 壓過。因此 selector 成功時，input schema、atom cap 與兩個 structural leakage gates 在此規則集上確定通過；`all_relations`／`links` 的 selection failure 另由 $p_{\max}^N/N!$ antichain 上界控制。這只是 partial Gate A closure：九個 `interval_exact`／depth-band strata 的 empty selection、adaptive finite-output／resource 與 item-3 certification 仍缺解析或 validated tail 上界。沒有呼叫 generator、生成 seed、開新 namespace或修改 frozen producer／custody；item 8 維持 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*
*v1.93（審查提案，2026-09-24）- 在不呼叫 generator、生成 seed 或修改 frozen producer 的前提下，完成 item-8 Gate A／factor 純分析界線。完整 iid $p_\theta$ support 上，antichain 是 positive-probability selector-domain failure；即使條件化在 selector 成功，靠近 open box boundary 的 strict total-order chamber 仍給出 positive-measure `STRUCTURAL_LEAKAGE_INVALID` set。因此 pointwise／almost-sure deterministic `CLEAN` 捷徑不可用，但此結論只證 $p_{\rm fail}>0$，不證其超過 $2.03\times10^{-6}$；Gate A 仍須把 selector、E4 structural／backend 與 item-3 failure 分層取得解析或 validated tail 上界，或另走明文 amendment。另證在只知非負 error、matched subset 與 $M_h\ge m_{\min}$ 時 factor 8 為 sharp：error 全落在 matched $M$ rows 即取等號，故純組合學不能把它收向 2；任何較小承重 factor 均須新增 error／feature／matched-index joint law 或 deterministic restriction。同步把截斷均值段殘留的 $E[x]$ 記號改為 $E[x_k]$。closure matrix 狀態不變，舊 namespace 永久 burned，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*

*v1.92（審查提案，2026-09-24）- 第一個 E5 audit screen namespace 已執行、burn 並由 PR #46 attestation 封存；264 次呼叫全為 atom 方向錯置造成的 `SELECTOR-OR-ATOM-INVALID`，frozen E4 實際完成零次，故機械 `SCREEN-OBSTRUCTION` 不構成 protocol stop signal 或 numerical-cap 證據。PR #47 以真實 selector→真實 E4 regression 修正 `(earlier,later)`／`(later,earlier)` 接縫並 squash-merge `05818223`，不修改任何歷史 custody。後續暫緩第二輪 screen，改提兩層 feasibility audit：Gate A 必須先證完整 raw pool 逐列 `CLEAN`，否則 $p_{\rm fail}\lesssim2.03\times10^{-6}$ 的負擔不變；Gate B 再研究 factor 8 的全池界、理想 factor 2 的 top-$M$ benchmark 與 matching-conditioned factor。對任何承重 mean／factor estimate，須先固定真實 generator strata、replications、diagnostic seed provenance、simultaneous confidence 與停止規則；本提案不生成 seed、不開新 namespace、不設 cap／cohort floor，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*

*v1.91（審查提案，2026-09-21）- PR #41 exact head `6cec3b36` 經獨立 GO、CI #160（372 passed／5 warnings）後 squash-merge `a5cf4dd6`；merge tree 與受審 head 逐位元相同，協定 blob `59c23e2c` 因合併事件成為 `FROZEN-PROTOCOL`，檔內 `FREEZE-REVIEW-PENDING` 狀態字樣維持不動。後續審查指出 runner 的 post-burn RSS 檢查把 `ru_maxrss` 乘以 1024，只在 Linux 的 KiB 語意下正確；macOS 以 bytes 回報，可能在 seed 已 burn 後誤觸 32 GiB cap。因此下一個最小 hardening 提案在 preflight 明確要求 `sys.platform == "linux"`，並新增非 Linux 在 generator／burn 前 fail closed、零輸出的回歸；候選 JSON 只更新 runner blob，協定、七個 frozen sources、registry、seed、resource 與 output paths 不變。尚未建立 trigger、執行 runner 或 claim seed；item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*
*v1.90（審查提案，2026-09-21）- PR #40 exact head `2c64bf62` 經獨立 GO 後 squash-merge `d0c485b8`，merge tree 與受審 head 逐位元相同；同一 trigger commit 內替換不存在性回歸及保留 `_DRAFT` 協定檔名的義務已寫定。下一個純文件提案把 audit-only 篩檢協定改為 `FREEZE-REVIEW-PENDING`，不改任何設計常數或 executable，並把候選 JSON 的協定 pin 更新為新 blob；只有本 exact head 經 CI、獨立 GO 及合併後才可稱 `FROZEN-PROTOCOL`。目標主機 exact build／資源與 repo 外 custody 仍未驗收，真實授權檔／trigger／attestation 均不存在；不得執行、生成或 claim seed。item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE，無 arm ledger／endpoint 或候選 $K$。*
*v1.89（審查提案，2026-09-21）- PR #39 exact head `25733f17` 經獨立 GO、CI #154／#155（372 passed／5 warnings）後 squash-merge `cab6c344`；merge tree 與受審 head 逐位元相同，真實授權路徑仍不存在且在 `main` 歷史觸碰數為 0，候選 JSON blob 維持 `bf3757e0`。後續 trigger 必須在新增真實檔的同一 commit，把 review 階段的不存在性回歸替換為真實檔／候選檔逐位元相同回歸；協定凍結須保留含 `_DRAFT` 的既有檔名，只改內文，避免連帶修改 runner `PROTOCOL` 常數與 executable blob。這只是未來 trigger 的純文件義務，不建立授權、不改候選 JSON／runner／協定，不執行篩檢或生成 seed；item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE，無 arm ledger／endpoint 或候選 $K$。*
*v1.88（候選審查，2026-09-21）- PR #38 exact head `e4347944` 經獨立 GO、CI #150（369 passed／5 warnings）後 squash-merge `09c61cd4`；四個變動檔案的 blobs 與受審 head 相同。item-8 篩檢的九類候選授權內容中，runner、協定、七個來源檔與 burn registry 的十個 Git blob 均對回已合併的 HEAD；CI 僅做純檔案／常數檢查，不觸發 generator。獨立 review 指出若真實授權路徑在審查分支被多次修改，runner 的歷史計數會依 GitHub merge mode 而不可逆失效；因此本 PR 改為只交付 `stage5c_e5_screen_authorization.candidate.json`，並以回歸要求 runner 實讀的授權路徑不存在。候選可安全合併；九類內容定稿且三個阻塞解除後，才另以單一 commit trigger PR 建立與候選逐位元相同的真實授權檔。目標主機 Python 3.12.13 完整 build、repo 外持久目錄與 16 core-hours／32 GiB 資源仍無驗收證據，原篩檢協定仍為 `DRAFT／不得執行`；沒有生成診斷 seed 或 E4 輸入，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE，無 arm ledger／endpoint 或候選 $K$。*
*v1.87（審查提案，2026-09-21）- PR #37 exact head `1d6c2f69` 經獨立 GO、CI #148（368 passed／5 warnings）後 squash-merge `67d89b69`；四個變動檔案與受審 head 的 blobs 相同。下一個獨立提案為 runner preflight 增加授權檔 git 歷史提交數必須精確為 1 的檢查，避免第一次執行後事後修改授權路徑繞過 one-shot；測試只建暫存 git repo，不呼叫 generator。授權／attestation 仍不存在，沒有生成診斷 seed、沒有 E4 篩檢或 arm endpoint，item 8 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*
*v1.86（審查提案，2026-09-20）- Draft PR #37 原 head `0c493a47` 經獨立條件式 GO 查出 one-shot 缺口：缺乏已執行痕跡時，可換 repo 外路徑再次使用相同 seeds。修訂提案強制授權檔固定兩個外部絕對路徑、拒絕已存在的 burn log／report 與 main 上的 attestation；一次嘗試後，先獨立審查並合併只載 status／report digest 的 attestation，才可繼續 item-8 工作。另將 count／category 邏輯錯誤單列 `SCREEN-INTEGRITY-FAILURE`，與資源中斷同樣燒掉已 claim 區間；記錄 `CLEAN-NEAR` 佔多數時的 `NO-OBSTRUCTION` 對 cap 仍很弱。此次 head 須重新完成獨立複核與 CI；沒有授權檔、沒有執行或生成診斷 seed，item 8 仍 OPEN、6a-E PREREGISTRATION-INCOMPLETE。*
*v1.85（審查提案，2026-09-20）- Draft PR #36 head `8a52c758` 經獨立 GO 與 CI #145 後合併 `6a4c1b22`，完整樹與受審 head 相同。後續獨立 runner 提案採用事前 fixed $v=\max(e_1/3,e_2)$ 的四個 CLEAN 分帶，保持 invalid／nonclean 計數與六欄逐 stratum 總和為 4；來源比對、外部 burn log、runtime／資源 preflight 設計皆等待獨立複核，缺失另行 review／merge 的授權檔必須拒絕執行。目前仍未生成任何診斷 seed 或 E4 輸入，沒有 cap、cohort floor、arm ledger／endpoint 或候選 $K$；item 8 繼續 OPEN，6a-E PREREGISTRATION-INCOMPLETE。*
*v1.84（審查提案，2026-09-20）- PR #35 exact head `69b559eb` 經獨立 GO、CI #142（358 passed／5 warnings）後 squash-merge `366ea423`；merge tree 與受審 head 一致。item-8 後續新起 hard-control frozen-E4 screening 草案，事前限定 3 個 $N$ × 2 targets × 4 causets、11 個 selector、診斷專用且不得復用的 seed 區間與只含分層計數的非承重輸出；尚未有 runner、seed 或篩檢資料。分析指出先前的 $R\sim2\times10^4$／stratum 只讓單 cohort union 界可能非空，對至少 32 cohorts、$c\ge0.90$ 的完整 split，最有利假設下仍需 $p\lesssim2.03\times10^{-6}$，66 strata × 8 grid 的零超標 exact-binomial 證據約需 $4.27\times10^8$ 次 E4 評估；小型篩檢不能代替此 tail 證明。item 8、9、10、12 仍 OPEN，item 11 DRAFT，6a-E PREREGISTRATION-INCOMPLETE；未生成 seed、ledger、arm endpoint 或候選 $K$。*
*v1.83（審查提案，2026-09-20）- 依 PR #35 初輪獨立 GO 更正 frozen E4 error-tail 橋接的適用範圍：$N\le128$ 是 8128-atom cap 的全輸入充分條件，非 $N>128$ 的一律失敗判決；釐清 union bound 的主要損失來自全 raw-pool 零超標要求、$L$ 與匹配／tail 的設計張力，並記錄有限 $a_{\max}$ 路線必須分開處理 producer 失敗。於 item-8 交付義務加上任何 $p$／$\Pr(G)$ 估計前的獨立 review／merge 先決條件，明示需事前固定診斷設計、seed 互斥、replications、同時信賴界與 $p\to a$ fail-closed 規則。這只是未授權執行的協定骨架；沒有填 $N,L,B$、grid、replications 或 seeds，沒有計算 $p$、cap 或 power，item 8 繼續 OPEN。*
*v1.82（審查提案，2026-09-20）- Item 8 第三條路徑把已凍結的 C8 $p_\theta$ generator、order-only selector、Gaussian-mixture E4 producer 與 full-pool C8.1 matching 接成未執行的數學推前映射；給出對兩臂 raw numerical-error tail 和 matching 成功率的保守 union bound。辨明 $N$、raw pool 大小和 cap 尚未作 6a-E freeze，並明示既有 item-2 covariance calibration 不測 frozen E4 誤差。沒有生成 seed 或任何 arm row／endpoint，沒有得到 $p_{j,N,\theta}$ 分位數、$\Pr(C)$ 下界或 power／cohort floor；item 8 仍 OPEN。*
*v1.81（審查提案，2026-09-20）- PR #34 的獨立複核確認兩種數值誤差歸因；後續文件補上 item-7 frozen producer amendment 對 item-8 cap 改善的必要審查順序、§6 對 adaptive 自評誤差 undercoverage 的防護，以及 cell/refined-error/兩臂 numerical width／cohort power 之固定 planted 示例與環境成本觀察。另一途徑是保持 item 7 不變，事前證明現有 producer 的 cap 成功機率與 conditioned matched-null law；兩途徑均未在本提案完成，item 8 仍 OPEN，6a-E firewall 不變。*
*v1.80（審查提案，2026-09-20）- Item 8 補上 near-zero ratio 第二單 atom 與多 atom 混合對照的回歸：混入顯著 pairing norm 的 atom 可稀釋此個案，混入另一 near-zero atom 則不可，不能由 atom 數直接推 cap。釐清 causal leakage diagnostic 未直接列入 E4 ErrorBudget，首例的 cell／causal-boundary enclosure 寬度是直接數值阻塞；開發期額外 cell level 試探顯示可縮小該個案誤差，但不構成已 review 的正式 producer、uniform cap 或 power。item 8 仍 OPEN、6a-E prereg 仍未完成，未生成 seed、ledger、arm endpoint 或候選 $K$。*
*v1.79（審查提案，2026-09-20）- Item 8 的首個 numerical-cap 可行性 falsifier 以已封存 live E4 strict-interior Gaussian mixture 證明 `CLEAN` 仍可有大於 E2 $1/20$ margin 的單列 normalized endpoint-error；E5 audit 與 closure matrix item 8 增列 cap 可行性、certification 成功機率與 conditioned matched-null law 的交付義務。沒有配置新的 cap、cohort floor、正式 seed 或 arm data；item 8 與 prereg firewall 狀態不變。*
*v1.78（審查提案，2026-09-19）- 在 PR #31 closeout 合併後，item 8 提議七個 region 的 exact-rational lineage spending／幾何 successor reserve 與不讀 arm data 的 power feasibility audit；E1 effect gap、E2 numerical cap、E3 finite-cohort model 尚缺，故 item 8 仍 OPEN，6a-E execution firewall 仍生效。*
*v1.77 (2026-09-19) - PR #30 最終 head `2d7f20e` 經 Claude 獨立抓取並與 main 完整樹比對，確認封存後改寫、聚合前 row seal 重驗、Student 臨界值 interval 上界三組修正且給予 GO；CI #126 通過（345 passed／5 個既有 warnings），exact-head automated review 未發現 major issues，19 條 inline threads 已全部 resolved，expected-head squash-merge 為 main `f9c3a505`。本 state-only closeout 將 closure items 4／5 從 `REVIEW-PENDING` 記為 `CLOSED`，連同 E3 statistical-region 子項；不改實作、統計公式、數值常數、manifest、registry 或 ledger。items 8–10、12 維持 `OPEN`、item 11 維持 `DRAFT`，6a-E 仍 `PREREGISTRATION-INCOMPLETE`，D.1 第 3 項／Freeze-1a 仍 PENDING；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.76 (2026-09-19) - PR #30 head `bcdaba09` 自動審查提出一個 post-adapter row 改寫 P1，已在 `c49a0883` 的 matched-error 聚合入口重驗全 pool rows；CI #125 成功（341 passed／5 warnings）。該 exact-head 自動審查另發現 Student 臨界值 `t.ppf(1-alpha/(2p))` 的 binary64 tail probability 可能向下捨入、分位數亦無向上保證，可在嚴格判決邊界造成過窄 region。現在以 interval Student tail 遞推對輸入 binary64 alpha 的 exact-dyadic target 驗證 critical 向上 enclosure，無法驗證就 fail closed；增加 near-boundary alpha／不同 df 的高精度回歸。items 4／5 仍 `REVIEW-PENDING`，等待新 head 的獨立複核／CI／automated review；正式 custody item 9 與 multiplicity item 8 仍 `OPEN`，6a-E `PREREGISTRATION-INCOMPLETE`；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.75 (2026-09-19) - PR #30 head `0b5f6437` 的 CI #123 成功（338 passed／5 warnings），但 exact-head automated review 再提出四個 P1：聚合器會接受手造或被改寫的 joint law；numerical width、region input、certification result 的 token 不綁定完整 payload，可在產生後被 `object.__setattr__` 更換 radius、估計量、endpoint error。現將各 producer 的完整承重資料封入指紋並在每次消費前核對；聚合器拒絕非 `form_joint_matched_law` 所產生的 law。另於 pool 建立後、matched-error 聚合消費前重驗每個 row，封住 postproduction 誤差縮小路徑。增加 forged-law 與封存後改寫回歸，保留 items 4／5 `REVIEW-PENDING`；仍待新 exact-head 獨立 review、CI 和 automated review。items 8–10、12 `OPEN`、item 11 `DRAFT`，6a-E `PREREGISTRATION-INCOMPLETE`；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.74 (2026-09-19) - PR #30 head `ba0558dc` 的 CI #122 成功（336 passed／5 warnings），但 exact-head automated review 提出三個新 P1：直接建構的 item-2 `MatchedLawEnsemble` 可偽造 aggregate estimate／covariance 並取得 region input seal；直接手造的 CLEAN `RegionBuildResult`／`SimultaneousRectangle` 可繞過 builder 判決；公開 `EQUIVALENCE_MARGIN` 可重新啟用寫入而擴大 E2／E3 等效界線。現由 `aggregate_joint_matched_laws` 對 aggregate estimate／covariance／count 與承重 cohort endpoint／delta／matching 身分／index 綁定 producer token＋canonical fingerprint，region input 消費前重驗；builder 對 CLEAN result 的八組 arrays 與 scalar 判決資料作 fingerprint seal，三個 scientific evaluator 都驗 seal；equivalence／range／ratio constants 改為 bytes-backed。新增假 ensemble／封存後改寫、偽造 CLEAN region 與常數改寫之回歸測試。items 4／5 仍為 `REVIEW-PENDING`，等待新 exact head 的獨立 review、CI 與 automated review；items 8–10、12 仍 `OPEN`、item 11 `DRAFT`，6a-E 仍 `PREREGISTRATION-INCOMPLETE`。未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.73 (2026-09-19) - PR #30 head `64f36b14` 通過 CI #121（335 passed／5 warnings），但 exact-head automated review 新增一項 P1：CLEAN `SimultaneousRectangle` 的 raw／normalized bounds 仍是可重新啟用寫入的 owning arrays，能在 E1／E2／E3 判決前改寫為假 PASS。現把 region 的八組承重 arrays 都複製入 bytes-backed storage，新增 E1／E2／E3 各自的改寫嘗試回歸；items 4／5 繼續 `REVIEW-PENDING`，等待再次 exact-head review／CI。其餘 closure matrix、region 常數、df oracle、item-8 義務與 execution firewall 不變；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.72 (2026-09-19) - PR #30 head `368c3624` 的 exact-head automated review 提出三項 P1：sealed source matrices 仍可由 owner 重新啟用寫入造成 fingerprint 過期、validated width 的 `values` 可被重新啟用寫入而縮小、`StatisticalRegionInput` 公開 constructor 可偽造 ensemble fingerprint。現於同一 `REVIEW-PENDING` delivery 將承重 arrays 複製到不能重新啟用寫入的 bytes-backed storage，certifier 消費 bound row 前重算完整 source-row fingerprint，region input 改為 matched-ensemble producer-only 並檢查 seal；新增三條具體 bypass regressions。items 4／5 尚待新 exact head 的獨立 review、CI 與 automated review；items 8–10、12 維持 `OPEN`、item 11 `DRAFT`，6a-E 仍為 `PREREGISTRATION-INCOMPLETE`。未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*
*v1.71 (2026-09-16) - PR #30 head `e10c6d37` 的獨立複核確認三個前輪 P1 修正並給予 GO，但同一 exact-head automated review 再指出兩個 P1，故該 GO 被 supersede、PR 不合併且 items 4／5 維持 `REVIEW-PENDING`。第一，`certify_pairing` 原可把 caller 與任意 estimates 並列提供的 arm／pool／row keywords 封成 authenticated provenance；現移除該入口，完整 implementation pool 必須先由 `bind_endpoint_certification_rows` 一次綁定，producer 枚舉 row index，並把兩個實作 payload、完整 error budgets、implementation IDs 與 identity 的 canonical SHA-256 封入不可公開建構的 `EndpointCertificationSourceRow`，certifier 只能從該 row 取值。第二，aggregation-only width 原只綁 IDs／arms／$B$／$M$；現另綁 exact source-ensemble SHA-256，canonical digest涵蓋逐 cohort matching pool／calibration identity、matched indices、逐位元 endpoints，以及 ensemble estimate／covariance／counts，region input 與 width fingerprint 不同即拒絕。新增任意 provenance keyword／直接 source-row 建構與相同 arms／$B$／$M$／law ID 但不同 pool ensemble 的 cross-reuse regressions；item 9 仍須把 source-pool identity 與正式 custody manifest 鎖定。不改 item-3 error calculus、region constants、df oracle、closure matrix、item-8 義務或 execution firewall，未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.70 (2026-09-13) - PR #30 head `42cc356f` 的獨立複核確認三個前輪 P1 修正並給予 GO，但 exact-head automated review 再指出三個 P1，故該 GO 被 supersede、PR 不合併且 items 4／5 維持 `REVIEW-PENDING`：其一，`ValidatedNumericalHalfWidth` 的公開 dataclass constructor 仍可手造吻合 labels 的零 radius；現改為無公開建構路徑、只允許 matched aggregation 以 module-private producer token 產生。其二，`CertifiedEndpointPool` 的 arm／pool／row labels 原為 caller 事後附加；現由 `certify_pairing` 把 `EndpointCertificationProvenance` 與結果同時 producer-seal，pool adapter 只從 sealed rows 推導 identities，直接建構 CLEAN result 或把別 pool result relabel 均拒絕。其三，E3 direction-zero 分量原以 round-to-nearest 的 raw $D_{jj}/20$ margin 比較；現直接使用 directed-outward normalized bounds，鎖定 binary64 upper `0.15` 雖小於 `3*0.05`、但 normalize 後恰觸 `0.05` 必須 `FAIL`。新增 producer seal／relabel／aggregation-only／E3 raw-rounding-gap regressions；不改 region constants、df oracle、closure matrix、item-8 義務或 execution firewall，未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.69 (2026-09-13) - PR #30 initial head `2f97f84e` 經獨立複核給予 GO，但 exact-head automated review 另指出三個 P1，故不合併並維持 items 4／5 `REVIEW-PENDING`：region 的 statistical width、total width、endpoint 加減與 range normalization 改以 exact-dyadic intermediate及逐向 directed rounding，避免 raw $3\times0.05$ boundary 被 round-to-nearest normalization 翻成 strict PASS；item-3 error input 改為 `CertifiedEndpointPool`，逐 row 驗證 CLEAN `CertificationResult`、frozen certification ID、matching pool、ordered arm與 joint-law matched endpoint逐位元相同；numerical radius 的 pair addition、全體加總與除以 $M$ 改為 exact rational，最後才向上捨入，並以綁定 IDs／arms／$B$／$M$ 的 `ValidatedNumericalHalfWidth` 送入 region builder，禁止裸零 vector或跨 comparison 移用。新增 raw-boundary、reviewer 指定 192-pair rounding、failed／錯 ID／錯 pool／錯 arm／錯 endpoint provenance regressions。原 head 的 GO 已被 supersede；修訂 head 必須重新接受獨立複核、CI 與 automated review。execution firewall、region constants、df-only oracle與 item 8 義務不變；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.68 (2026-09-12) - 依 prereg §9 的合法順序，現提議交付 closure items 4／5 為 `REVIEW-PENDING`。新增二維 Bonferroni–Student simultaneous rectangle：以 primary endpoint sharp widths $(3,1)$ 作 candidate-independent normalization，E1 region 必須嚴格離開 closed $1/20$ effect box，兩個 E2 target-null regions 必須各自嚴格落入 open $1/20$ equivalence box；兩組 null pair 都固定為同一 item-2 generator／同一 target $\theta$、但 A/B future pool identities 必須互異。E3 chiral／diffusion／active-wrong-support／sector-blind-null claims 的 ordered arms、component directions 與解析 effect floors亦固定；active wrong support 將 item-6 早期的 marginal-region 不相交寫法具體化為保留 item-2 cross-arm covariance 的直接 paired-contrast region，完整第一分量下界須嚴格清除 $g_*/2$。region 只用 independent matching cohorts 的 $B-1$ df，$B\ge32$，每 cohort matched count 限於已校準的 $[192,384]$，local $\alpha\le0.01$；item-3 endpoint error 依 frozen match indices與總 pair 權重作 componentwise outward propagation。另以 exact Gaussian Student CDF oracle 固定 df-only falsifier：保持 covariance target 不變，只把 $31$ df 錯置為 $6143$，per-component coverage 由 $0.995$ 降至約 $0.991453$，無 RNG／seed。item 8 的 exact multiplicity／power-derived floors仍 `OPEN`；本 delivery 待獨立 review／CI／merge，不解除 execution firewall，未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.67 (2026-09-10) - PR #28 final head `81b926cc` 經獨立完整樹複核確認 causal normalization gate、exact-dyadic weight-sum／mixture-excess 判號、高精度 oracle、狀態與 firewall 均一致並給予 GO；CI #113 通過，恢復後的 exact-head automated review亦回報無 major issues，遂以 expected-head 鎖定 squash-merge 為 main `59c78c64`。closure item 7 因文件、source-of-record、boundary／normalization／non-finite／resource-cap regressions、獨立 review、CI、automated review 與 merge 證據全數到位，正式由 `REVIEW-PENDING` 轉為 `CLOSED`。items 4–5、8–10、12 仍為 `OPEN`、item 11 `DRAFT`，6a-E 整體仍為 `PREREGISTRATION-INCOMPLETE`；df-only falsifier 義務與 execution firewall 不變，未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.66 (2026-09-09) - PR #28 head `8b4e5009` 的 CI #111 成功，但 exact-head automated review 指出 `math.fsum` 仍只回傳單一 binary64：例如 weights `[0.5, nextafter(0.5,0)]` 的精確總和為 $1-2^{-54}$，`fsum` 卻捨入為 1，使 causal normalization deficit 消失。現將 probability-sum validation，以及 box／causal mixture excess 的 weights、computed atom excess 與 normalization offset，改以輸入 binary64 的精確 dyadic rational 值加總後直接判號；新增兩個相同 one-ULP causal atoms 的 regression 與高精度 oracle，固定普通 sum 為 1、精確 retained mass 低於 $1/4$ 時仍須 fail closed。不改 weight tolerance、box／causal gate、其他 E4 常數、closure matrix、execution firewall 或 df-only falsifier 義務。item 7 仍 `REVIEW-PENDING`，等待再次修訂 head 的獨立 review／CI；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.65 (2026-09-09) - PR #28 head `f622404f` 的 CI #109 成功，但 exact-head automated review 指出同一 normalization 問題尚未覆蓋 causal $<3/4$ gate：strict gaps 保證每個 atom retained mass $>1/4$，卻不能在容許 $\sum_iw_i<1$ 時自動保證 mixture $>1/4$。現新增 cancellation-safe causal excess，以 `erf(gap/(2\epsilon))`、`log1p`／`expm1` 保存 one-ULP gap，並將 $(\sum_iw_i-1)/4$ 納入 compensated sum；新增 regression 固定 box gate 通過但 underweight causal retained mass 不大於 $1/4$ 時必須 `STRUCTURAL_LEAKAGE_INVALID`。不改 weight tolerance、box／causal gate、其他 E4 常數、closure matrix、execution firewall 或 df-only falsifier 義務。item 7 仍 `REVIEW-PENDING`，等待再次修訂 head 的獨立 review／CI；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.64 (2026-09-09) - PR #28 head `996ceb24` 的 CI #108 成功，但 refreshed automated review 找到 normalization P1：probability validator 容許 $|\sum_iw_i-1|\le10^{-12}$，而 cancellation-safe box gate 若只算 $\sum_iw_i(B_i-1/16)$，會漏掉 $(\sum_iw_i-1)/16$，使略 underweight、實際 retained mass 不大於 $1/16$ 的 mixture 仍可能誤過。現將該 offset 納入同一 compensated sum，並新增精準 regression：同一 boundary-near atom 在 unit weight 時過 gate，但容許範圍內的 underweight input 必須 `STRUCTURAL_LEAKAGE_INVALID`。這是 fail-closed 完整性修正，不改 weight tolerance、$15/16$ gate、其他 E4 常數、closure matrix、execution firewall 或 df-only falsifier 義務。item 7 仍 `REVIEW-PENDING`，等待再次修訂 head 的獨立 review／CI；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.63 (2026-09-08) - 在 v1.62 解析更正後再作 constraint audit：若直接以較大的 universal boundary-limit 界取代原本 box leakage $<15/16$ gate，雖只放寬約 $3.2\times10^{-58}$，仍屬約束變更。現保留原 gate，新增 cancellation-safe 驗證：以 nearest-boundary `erf` gain 減 opposite-boundary `erfc` tail 保留每個 coordinate 相對 $1/2$ 的微小偏差，再用 `log1p`／`expm1` 與 compensated weighted sum 判 mixture retained mass 是否嚴格大於 $1/16$。sub-ULP plant 仍通過 strict topology validator，但因 exact box leakage $>15/16$ 而固定 `STRUCTURAL_LEAKAGE_INVALID`；不再把 rounded $1/16$ 誤當通過，也不放寬原約束。item 7 維持 `REVIEW-PENDING`，等待再次修訂 head 的獨立 review／CI；closure matrix、execution firewall、df-only falsifier 義務不變，未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.62 (2026-09-08) - PR #28 revised head `1bed3a5c` 獲獨立複核 GO 後，exact-head merge 前的 refreshed automated review 指出更深的解析錯誤：有限 unit box 的 opposite-boundary Gaussian tail 非零，故 strict interior 並不普遍推出 box leakage $<15/16$；在 positive sub-ULP boundary displacement 下，exact retained mass 其實略低於 $1/16$，只是 binary64 CDF 捨入成 $1/16$。因此再次停止合併，將正確界改為 $1-[\Phi(16)-1/2]^4$，保留 causal leakage $<3/4$，並以 400-digit oracle 鎖定「exact box leakage $>15/16$ 但小於正確 boundary-limit 界」。這是解析契約更正，不改 $\epsilon$、topology、enclosure、quadrature、closure matrix、execution firewall 或 df-only falsifier 義務。item 7 仍為 `REVIEW-PENDING`，等待再次修訂 head 的獨立 review／CI；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.61 (2026-09-08) - PR #28 head `194498fb` 在獨立複核 GO 後收到兩項 automated review finding，故不予合併並在同一 `REVIEW-PENDING` delivery 修正：adaptive backend 的完整有限性現在同時涵蓋 matrix 與 algorithm-error diagnostic，finite matrix／non-finite diagnostic 固定為 `INCONCLUSIVE/NONFINITE_BACKEND`；leakage 的 strict admissibility 改由 pairing 前已驗證的 strict-interior／strict-ordering geometry 承重，避免 positive sub-ULP 座標或 gap 被 binary64 CDF 捨入至 limiting values 後誤判。新增兩個精準 regression 並同步 E4 文件；不改 $\epsilon$、enclosure、quadrature、closure matrix、execution firewall 或 df-only falsifier 義務。item 7 維持 `REVIEW-PENDING`，等待修訂 head 的獨立 review／CI；未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.60 (2026-09-07) - PR #27 的 item-2 state-only closeout 經獨立完整樹複核、CI #103 與 expected-head merge 成為 main `8c980b0d`；依 §9 唯一合法順序，現交付 closure item 7 為 `REVIEW-PENDING`。新增 E4 fixed-$\epsilon$ finite Gaussian-mixture topology、解析 box／causal leakage與 no-contact-atom statement、使用原 $-1/4$ biweight及 $\delta_g$ normalization 的 order-zero existence bound，以及 $n=16/32/64$ positive-cell continuum enclosure。GL32 與另建 integrand 的 adaptive Genz–Malik 各自求值，validated $\eta_Q$ 取值點到解析 enclosure 最遠 corner 的 Frobenius distance；SciPy estimated error 只留 diagnostic，不得進 `ErrorBudget`。三個 $\theta$ controls、near-boundary／near-contact、非法 topology 與 resource-cap fail-closed regressions 均不使用 RNG。此 delivery 待獨立 review／CI／merge，不自行把 item 7 關閉；items 4–5、8–10、12 仍 `OPEN`、item 11 `DRAFT`，execution firewall 與 df-only falsifier 義務不變。未生成 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.59 (2026-09-07) - PR #26 final head `f7dc1706` 經獨立完整樹複核確認只變更兩份文件、N1 已進入 prereg §9 structured remaining-work、closure matrix／execution firewall 未漂移，並給予 GO；CI #101 通過後，以 expected-head 鎖定合併為 main `93b1cd19`。closure item 2 因文件、generator／matcher source-of-record、paired covariance schema、null calibration／falsifier suite、獨立 review、CI 與 merge 證據全數到位，正式由 `REVIEW-PENDING` 轉為 `CLOSED`。該狀態轉移不擴張 falsifier 能力：df-only falsifier 仍是 items 4／5 scientific-region freeze 的結構化義務。items 4–5、7–10、12 仍 `OPEN`、item 11 `DRAFT`，6a-E 整體仍為 `PREREGISTRATION-INCOMPLETE`；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.58 (2026-09-07) - PR #26 修訂 head `04045c5d` 經獨立複核確認 M1 的 falsifier 能力邊界準確、closure matrix 不變並給予 GO；複核另指出 df-only falsifier 義務只存在於會被 closeout 重寫的 item-2 狀態散文，未進入 structured remaining-work。現將「items 4／5 凍結 statistical regions 時，必須登記具事前 power 或解析 oracle 的 df-only falsifier」加入 prereg §9 step 3，並固定一般規則：review 新增的強制義務必須進 closure matrix 或 structured remaining-work，狀態散文單獨記載不構成 freeze obligation。這只修正結構化追蹤，不改 code、registry、數值常數、closure 狀態或 execution firewall；item 2 維持 `REVIEW-PENDING`，等待本修訂 head 的獨立確認與 CI。未生成正式 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.57 (2026-09-07) - PR #26 初始 head `46bfa9e7` 經獨立複核給予 GO；複核以獨立重寫的 200,000-rep exact-Gaussian Hotelling simulation 確認 correct paired schema 的 coverage 收斂至 0.95，也指出 registered `independent-marginals` falsifier 的能力邊界：它在 $|\rho|>0$ 檢出被刪除的 nonzero cross-arm blocks，但 $\rho=0$ 時 covariance target 本來相同，只剩 reference-law／degrees-of-freedom 錯置；現有 2048 replications 未針對約 0.009 的保守 coverage shift 配置檢定力。因此本修訂明定 $\rho=0$ 未拒絕不是 falsifier-success 證據，且 items 4／5 凍結 scientific regions 前必須另交付具事前 power 或解析 oracle 的 df-only falsifier。這是文件與 append-only audit 的能力邊界更正，不改 code、數值常數、registry 或 closure matrix；item 2 維持 `REVIEW-PENDING`，等待修訂 head 的獨立複核與 CI。未生成正式 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.56 (2026-09-06) - PR #25 修訂 head `26228d93` 經獨立複核 GO、CI 後已合併為 main `da5d05a3`，items 1／3／6 的 `CLOSED` 記帳因而完成。依此唯一 source of truth，現交付 closure item 2 為 `REVIEW-PENDING`：以既有 `sprinkle_control`／11 維 baseline／C8.1 matcher 作 generator／matcher source-of-record；matching certification 在 endpoint input 前執行 scale、cohort、coverage、SMD、KS fail-closed gates；joint empirical law保存一對一 uniform pair weights與完整 $4\times4$ covariance blocks，paired delta covariance 明確扣除兩個 cross-arm blocks。因 Hungarian matching 是 pool-global operation，inferential mean covariance 不假設同 cohort pairs 獨立，而以不同 calibration／evaluation identities 的完整 matched cohorts 作 clusters，採 CR1 sandwich且以 cluster 數記自由度。candidate-independent suite 分開驗 covariance consistency 與 finite-sample 0.95 coverage／type-I calibration，並以刪除 cross-arm covariance 的 falsifier 證明檢查非恆真；matching attrition、coverage、zero-match、zero-scale 全有 typed failure。此狀態只表示待獨立 review；items 4–5、7–10、12 仍 `OPEN`、item 11 `DRAFT`，不解除 execution firewall。未生成正式 6a-E seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.55 (2026-09-06) - PR #25 獨立複核給予 GO 後，GitHub automated review 指出 prereg §9 的 remaining-work sequence 仍列入已由 items 1／3／6 關閉的 typed pairing、planted certification 與 active wrong-support control，並保留「上述任何一項尚未轉移」的過期敘述。現把 §9 限定為仍 `OPEN`／`DRAFT` 的 items 2、7、4–5／E3 statistical region、8、9、10、11、12 之依賴順序，並明定本 closeout 不改變其中任何狀態。這只消除狀態與工作指令的矛盾，不改公式、常數、code、registry 或 execution firewall；items 3／6 的 `CLOSED` 提案仍等待修訂 head 複核與合併。未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.54 (2026-09-06) - PR #24 修訂 head `6fab7de7` 經獨立邊界複核確認 exact-rational midpoint 在 subnormal／overflow 兩端 enclosure 正確，error-sum 與 ratio-error 兩條 short-circuit 均 fail closed，且 135 個 shared planted cases 的最差 $L/U$ 與最大 endpoint 不確定度逐位維持不變；CI #94 通過後，以 expected-head 鎖定合併為 main `306ab9a3`。closure items 3／6 因文件、source-of-record、boundary／planted tests、獨立 review、CI 與 merge 證據全數到位，正式轉為 `CLOSED`。items 2、4–5、7–10、12 仍為 `OPEN`、item 11 `DRAFT`，6a-E 整體仍是 `PREREGISTRATION-INCOMPLETE`；未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。後續 item 10 必須把 certification／trace ID 字串相符與 ID 所宣稱行為的 executable regression 相符拆成兩個檢查，並量測 exact-rational midpoint 的 runner 成本但不得以效能理由退回不涵蓋 subnormal 的相對誤差模型。*

*v1.53 (2026-09-06) - PR #24 的獨立複核雖給予 GO，GitHub 同一 reviewed head 的 automated review 另指出兩個 fail-closed 缺口，故未合併並留在 `REVIEW-PENDING`：matrix midpoint 原以 `0.5*M1+0.5*M2` 配相對 $\gamma_n$ bound，不能涵蓋 gradual underflow；現改為逐 binary64 component 的 exact-rational midpoint、單次 rounding 與 exact residual outward Frobenius enclosure，並把 ratio-denominator short-circuit 移到 endpoint 形成之前。兩個各自 finite 的 implementation error totals 若加總 overflow，現型別化為 `INCONCLUSIVE/ERROR-BUDGET-UNBOUNDED`，不再拋出未捕捉例外。新增 subnormal 與 cross-budget overflow regressions；items 3／6 仍非 `CLOSED`，等待修訂 head 的獨立複核與 CI。未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.52 (2026-09-05) - 依唯一 source of truth，在 item 1 `CLOSED` 後共同交付 closure items 3＋6 為 `REVIEW-PENDING`：新增五來源 validated Frobenius error schema、scale-aware binary64 accumulation bound、雙實作 closed error-ball agreement、strict nonzero lower bound、二分量 ratio enclosure與 analytic ground-truth guard；near-zero 與 swap trace 共用由 binary64 exponent、pair-count、matrix condition及 cancellation 推出的 planted domain。另具名 $\Sigma_{C7/E3}$ active wrong-support mapping並在完整 $\lambda\in[2,5/2]$ domain 解析通過 Gate O/E；global swap 只作已累加 matrix 的 exact index relabel，primary endpoint 採 canonical operation order，planted grid 與 fixed-seed regression 要求逐位元相等。此狀態只表示待獨立 review；items 2、4–5、7–10、12 仍 `OPEN`、item 11 `DRAFT`，不解除 execution firewall。未生成 seed、未開 arm ledger、未形成 arm endpoint、未觸及候選 $K$。*

*v1.51 (2026-09-05) - PR #22 修訂 commit `49306d9a` 經第二輪獨立 code review 確認 J1–J3 全數落實、無新發現並給予 GO；CI #89 通過後，以 expected-head 鎖定合併為 main `1acd1771`。closure item 1 因文件、兩個 implementations、mapping tests、獨立 review、CI 與 merge 證據全數到位，正式由 `REVIEW-PENDING` 轉為 `CLOSED`。此狀態轉移不擴張作用域：items 2–10 仍為 `OPEN`、item 11 `DRAFT`、item 12 `OPEN`，6a-E 整體仍是 `PREREGISTRATION-INCOMPLETE`；未生成 seed、未開 raw ledger、未形成 $\mathfrak I_G$ 或 endpoint、未觸及候選 $K$。後續 runner 須把 basis 型別違規映為 custody／schema 層 `PROTOCOL-INVALID`；item 7 若採非 degree-zero well-posedness 量，須把 biweight 指數與 $\delta$ normalization 明列為承重 prescription。*

*v1.50 (2026-09-05) - PR #22 第一次獨立 code review 給予 GO 並提出 J1–J3。現已把同義反覆的 adjoint test 改成直接在 $u_y\ge u_x$／$v_y\ge v_x$ advanced support 上獨立參數化的 oracle，並以非對稱 complex density 跨四個 $\theta$ 驗證；明定兩個 retarded implementations 的 agreement 只認證 quadrature／accumulation，共用 geometry、Jacobian、boundary、support 與 biweight 另由封閉解析值、curved／flat、direct-advanced 與 planted regressions 錨定；global basis transform 不再使用 `det == 0`，而是限為 $T^2\rtimes S_2$ unitary monomial type，採 scale-aware unitarity與 reciprocal-condition checks且拒絕 non-finite output。item 1 仍為 `REVIEW-PENDING`，等待修訂後的獨立複核與 merge；items 2–10 `OPEN`、item 11 `DRAFT`，未生成 seed、未開 raw ledger、未形成 $\mathfrak I_G$ 或 endpoint、未觸及候選 $K$。*

*v1.49 (2026-09-05) - PR #21 已在第四輪獨立 review GO 與 I1 修正後合併。依唯一 source of truth 的合法順序開始 6a-E closure item 1：新增 `STAGE5C_6A_E_TYPED_PAIRING.md`，固定 1+1D null-sector propagation representation、$S_\theta=p_\theta(x)^{-1/4}S_0p_\theta(y)^{-1/4}$、global spin-frame identification、$h=I$ Hermitian adjoint、retarded zero-incoming／no-reflection／zero-extension boundary prescription及 linear test-density pairing；另交付 characteristic-cube Gauss–Legendre與 adaptive Genz–Malik characteristic cubature兩條 independent implementations，以及 flat analytic、conformal reweighting、support、adjoint、basis covariance與 planted Gaussian mapping tests。此項狀態為 `REVIEW-PENDING`，須待獨立 review／CI／merge才可 `CLOSED`；E4 error／leakage／agreement thresholds仍屬 item 7，items 2–10 仍 `OPEN`，未生成 seed、未開 raw ledger、未形成 $\mathfrak I_G$ 或 endpoint、未觸及候選 $K$。*

*v1.48 (2026-09-05) - PR #21 第四輪獨立 review 給予 GO，並指出唯一的 closed-enumeration drift：§6.1 stage 2 已納入 global-swap exact-relabel／operation-trace certification，但 `INCONCLUSIVE` 的「只限」列舉漏列此原因。現已把該 certification failure（含 `SWAP-NUMERICS-UNCERTIFIED`）補入合法 `INCONCLUSIVE` 成因；與 stage 2、§7 三分表及 closure items 6／10 完全對齊。此為文件層最小修正，不改 code、registry 或任何 numerical constant；6a-E 仍為 `PREREGISTRATION-INCOMPLETE`，items 1–10 全部 `OPEN`、item 11 維持 `DRAFT`，未生成 seed、未開 raw ledger、未計算 contrast／endpoint、未觸及候選 $K$。*

*v1.47 (2026-09-05) - PR #21 第四輪前依獨立 reviewer 的 H1／H2 補上 criterion 可達成性與 closure coverage。global sector swap 仍是 exact gauge arm，但逐位元判準只在 canonical exact relabeling、相同 canonical ordering、identical arithmetic operation trace 與 runtime trace certification 全部 `CLEAN` 後才可進 scientific stage；未證成或差異仍可能來自 floating-point evaluation order 時，記 `INCONCLUSIVE`／`SWAP-NUMERICS-UNCERTIFIED`，scientific gate 為 `NOT-EVALUATED`，不得把數值假陰性歸為物理 `FAIL`。closure item 6 現具名要求 $\Sigma_{C7/E3}$／test-function support mapping source-of-record 與 swap construction／trace proof；item 10 具名要求 gate-router typed identity record 與 runtime trace certification。item 11 明定在 item 10 runner 尚未交付時必須維持 `DRAFT`。所有項目仍為未授權執行的 closure obligation；PR 待第四輪獨立複核，不自行合併，未生成 seed、未開 raw ledger、未計算 contrast／endpoint、未觸及候選 $K$。*

*v1.46 (2026-09-05) - PR #21 第三輪前依獨立 reviewer 的 G1–G3 修訂 decision lifecycle。G1：certification 未 clean 時在計算階段 short-circuit，$\mathfrak I_G$ ratio、endpoint law、effect、region 與 E1–E4 scientific comparisons 均不形成、不保存、不顯示，ledger 只記 `NOT-EVALUATED`，封住失敗 instance 向 successor 洩漏數值的路徑。G2：member 11 的 selection／confirmation `FAIL` 均不授權不存在的 member 12，直接終局為 `BOUNDED-SEARCH-EXHAUSTED`。G3：successor 從 lineage 最早未解決（或因 amendment 最早失效）的 operation 以 fresh streams 重啟，承接仍有效的 committed categorical transitions但不承接 scientific numerical output；所有已完成或已進入 scientific stage 的 allocation 永久 spent，重作只能用 genesis 前預留的 lineage-wide successor reserve，額度不足即不得執行。exact spending／reserve 仍為 closure item 8 `OPEN`，故沒有新增執行授權。PR 仍待第三輪獨立複核，不自行合併；未生成 seed、未開 raw ledger、未計算 contrast／endpoint、未設計／import／執行候選 $K$。*

*v1.45 (2026-09-05) - PR #21 第二輪 review 的兩項 P1 與一項 P2 已在同一 branch 修正：6a-E gate router 明確令 E1／E2／E4 使用當前 $\Sigma_{C8}$ member，而 E3 discrimination arms 使用另行事前登記、不得回流 construction 的 $\Sigma_{C7/E3}$ evaluator-side support mapping；global sector swap 因為是 gauge operation，固定要求逐位元完全相等，不得套用 E4 implementation-agreement tolerance；unlisted runtime branch 映為既有 `PROTOCOL-INVALID`，並另記 `PREREGISTRATION-UNSPECIFIED` specification-defect reason code，不再創造第五種 split verdict。PR 仍待下一輪獨立複核，不自行合併。文件仍為 non-executable `PREREGISTRATION-INCOMPLETE`；所有 closure 禁令不變，未生成 seed、未開 raw arm numerical fields、未計算 endpoint、未設計／import／執行候選 $K$。*

*v1.44 (2026-09-05) - PR #20 經獨立 reviewer 以公開 categorical facts 與 frozen writer 逐位元重建 combined ledger，4,718 bytes／SHA-256 `3bc4c643…02b20` 完全相同，確認 combine 為 deterministic categorical-only、`between_target_numeric_data=ABSENT_BY_SCHEMA`；PR #20 隨後合併，Stage 5C 6a-S 正式完整封存為 11/11 `6a-S PASS`。重新以 GitHub API／raw 核對 main `3397940b751870aae8ab83a99d503cb48b3e393c`、98 tracked files 與 STATUS 指向文件後，新增 non-executable `STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`。初輪獨立 review 給予 draft GO 並找出六項 decision-closure 缺口；同一 PR 已補成 certification-first staged adjudication（未認證 numerical output 不得以 provisional scientific FAIL 覆蓋）、`INCONCLUSIVE`／execution interruption 的 current-instance stop 與 fresh-successor 路徑、E5-D／E5-E 無裁量 mapping、candidate-independent planted certification feasibility，以及逐 member committed-ledger prerequisite ratchet；第二輪複核尚待完成。typed $S_\theta$ pairing、active wrong-support、E4 numerical certification、near-zero formula、joint regions、power／multiplicity、fresh manifests 與 runner 仍逐項 `OPEN`，故狀態為 `PREREGISTRATION-INCOMPLETE`；closure 前不得生成 6a-E seed、開啟既有 arm numerical fields 或計算 endpoint。本輪未開 raw ledger、未形成數值 contrast、未計算 $\mathfrak I_G$、未設計／import／執行候選 $K$。*

*v1.43 (2026-09-05) - DEV-0014／final registry 經獨立 review、CI 與 merge 後，於 clean main `4342b6af2917373ff549cc9084e6cb7966c431ea` 手動重算 plus／minus registered input SHA-256 為 `1e515ca8…696cc`／`61139d83…d853`，再一次執行 frozen categorical-only combiner。external combined NDJSON 為 4,718 bytes、SHA-256 `3bc4c643aca21fd7f8cf7695fe0af0720ddd0c760b78830bf1cfb0101cf02b20`；12 records 為 header 1＋selector verdict 11，hash chain 通過，final categorical verdict 11/11 `6a-S PASS`。header 為 `target=categorical-verdicts-only`、`between_target_numeric_data=ABSENT_BY_SCHEMA`，沒有 numerical contrast。此結果只完成 6a-S batch prefilter、讓 11 members 可進 6a-E，不是 `SELECTOR-VIABLE` 或 primary-endpoint evidence。沒有生成／重用 seed，未直接檢視 arm numerical fields，未計算 $\mathfrak I_G$ 或設計候選 $K$。DEV-0015 尚待 CI、獨立 review／merge；下一步必須先凍結 6a-E preregistration（完整 endpoint 路徑、near-zero gate、selector 進場規則），之前不得開啟 arm numerical fields。*

*v1.42 (2026-09-04) - 在 DEV-0013 經獨立 review、CI 與 merge 後，依 main `ce8bd8b0fd2930ddc746604588e807c79825e8be` 與 frozen runner v2 一次執行 1.4B replacement-reserved minus。全部 768 seeds 均先 durable claim 再生成並永久 burned；外部 NDJSON 為 6,851,483 bytes、SHA-256 `61139d83b2ad361073150c293b87883e12cdc6a148e49de72cb3eb9e9944d853`，hash chain／schema 重驗通過。10,196 records 完整；minus arm 自身 categorical adjudication 為 11/11 `6a-S PASS`、0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。header 的 protocol digest／start-registry hash 為 `1343eb8e…29707`／`f8026722…fc77`，runtime 與 DEV-0012／0013 逐字相同。兩臂皆通過臂內 6a-S 不預示 contrast 方向或大小；未執行 combiner，未公開或討論 per-causet／block-pair 數值，也未比較兩份 ledger 的 bytes／size。沒有 between-target numerical contrast、combined verdict、primary endpoint 或候選 $K$。DEV-0014／final registry 尚待 CI 與獨立 review／merge；之前不得執行 combine。*

*v1.41 (2026-09-04) - 依 main `1e867e7a86640afd963f362482acf69ef3605823` 與 frozen runner v2 一次執行 1.5B replacement-reserved plus。全部 768 seeds 均先 durable claim 再生成並永久 burned；外部 NDJSON 為 6,843,989 bytes、SHA-256 `1e515ca81c3e32fb11ff7e3a90d810a1e5264ce5217fc722775f3765165696cc`，hash chain／schema 重驗通過。10,196 records 完整；本 arm 自身 categorical adjudication 為 11/11 `6a-S PASS`、0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。header 的 protocol digest／start-registry hash 為 `1343eb8e…29707`／`cb18709d…abda`，runtime 與 DEV-0012 逐字相同。未引用 3.1B pattern 解釋或重判，未公開或討論 per-causet／block-pair 數值；沒有 target contrast、combined verdict、primary endpoint 或候選 $K$。DEV-0013／registry／plus attestation 尚待 CI 與獨立 review／merge；之前不得 claim 1.4B。*

*v1.40 (2026-09-04) - 1.5B 執行前 interpretation firewall：replacement plus 的 categorical verdict 必須只依自身 frozen ledger 與 adjudicator 獨立成立；無論其 PASS／FAIL pattern 是否與 3.1B DEV-0012 相同，均禁止引用 rehearsal 的 11/11 PASS 作 seed-fluctuation 解釋、語意重判、threshold calibration、重跑理由或「本來應該通過」的脈絡證據。本次只補文件，沒有修改 protocol-invariant files、runtime、registry、scientific gates 或 manifests，也未生成 1.5B／1.4B、形成 contrast、primary endpoint 或候選 $K$。*

*v1.39 (2026-09-04) - 依 main `9504abf3989a57a75ebb1359c872a36ba4190549` 與 runner v2 一次執行 3.1B plus-target full-arm development dress rehearsal。全部 768 seeds 均先 durable claim 再生成並永久 burned；外部 NDJSON 為 6,842,118 bytes、SHA-256 `cf5f3584f3a8e193f0ef49a812c8acd41c1250c982581acb256ae7cbe03e352c`，hash chain／schema 重驗通過。10,196 records 完整；categorical adjudication 為 11/11 `6a-S PASS`、0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。header 的 protocol digest／start-registry hash 分別為 `1343eb8e…29707`／`cfea86cf…f2f2`，實際 runtime 為 Python 3.12.13 build string、NumPy 2.3.5、SciPy 1.17.0。此結果只證 runner v2 mechanically clean；未公開或討論 per-causet／block-pair 數值，不得形成 target contrast、selector viability、threshold feedback、primary endpoint 或候選 $K$。DEV-0012／registry／attestation 尚待 CI 與獨立 review／merge；之前不得 claim 1.5B，1.4B 亦未生成。*

*v1.38 (2026-09-04) - 3.1B 執行前 custody clarification：CI dependency pin 只驗證程式與測試，不等於 formal `run-arm` 的實際本機環境；DEV-0012 必須逐字記錄 ledger header 的 `sys.version`／NumPy／SciPy strings。3.1B→1.5B→1.4B 必須維持同一 runtime identity；rehearsal 後若四個承重 code files 或三個 runtime strings 任一漂移，均不得重跑 3.1B、改寫環境紀錄或直接進 1.5B，唯一出口為 AMEND-0002＋全新 dress profile／未使用 seed base。本次只補文件，四個 protocol-invariant files、digest、burn registry、S1/S5/S6 gates 與 manifests 均未改；未生成 seed、未形成 contrast、primary endpoint 或候選 $K$。*

*v1.37 (2026-09-03) - AMEND-0001 凍結 DEV-0011 後的 6a-S runner v2 與 fresh lifecycle；本 commit 不生成任何 seed。唯一有問題的 `kish_ess` 對 selected integer 之 $10^{-12}$ 有因次絕對比較已刪除，改沿用事故前既有的無因次 `ess_fraction` relation／$\varphi=1$ identity；coverage／normalization／signed-U transform 採 deterministic exact recomputation，三類 mismatch 保存不同 protocol reason。S1/S5/S6 floors、margins、selector family、smearing 與 sample grid 均未改。新增硬性順序：3.1B full-arm dress rehearsal 必須先 clean adjudicate 並以 DEV-0012＋committed hash attestation 封存，才能 claim 1.5B replacement plus；plus 再以 DEV-0013＋attestation 證明無 `PROTOCOL-INVALID`／`INCONCLUSIVE` 後，1.4B minus 才解鎖。每臂 header／attestation 保存四個承重 code files 的 protocol-invariant digest 與 `sys.version`／NumPy／SciPy versions，prerequisite 與兩臂 combine 都要求相同；CI dependencies 已 pin。claim 前另驗證 DEV-0011→0014 committed append-only burn-registry prefix 並拒絕已 burned profile／target；rehearsal 後若需改四檔只能另立 AMEND-0002＋fresh dress profile／base。3.1B 明禁與任何 minus ledger 配對或回流成 replacement input。1.3B formal verdict 不重判且永久 retired；未形成 contrast、primary endpoint 或候選 $K$。*

*v1.36 (2026-09-02) - DEV-0011 記錄依 runner freeze merge commit `3bdc062a` 首次執行 reserved 6a-S plus arm。全部 768 個 1.3B seeds 已 durable claim、生成並永久 burned；完整 ledger 經使用者明確授權公開，counts、SHA-256 hash chain 與重組 hashes 完整。凍結 adjudicator 因 uniform-weight Kish ESS roundoff（最大約 $1.86\times10^{-11}$）超過共用 $10^{-12}$ 絕對容差，正式輸出六點 `PROTOCOL-INVALID`、五點單臂 PASS。為避免 precedence 隱藏 scientific failure，另由 raw fields 對六點完整重算：S1／S5／S6 failures 全為 0，無 non-finite 或 S2／S3／S4 false row；因此 defect 位於 runner identity check，但不得據此事後改判。發現後停止，1.4B minus manifest 未 claim／未生成，沒有 combined verdict、target numerical contrast、primary endpoint 或候選 $K$。6a-S 未完成；下一步改為先做顯式 protocol amendment 與 fresh seed lifecycle。*

*v1.35 (2026-09-02) - DEV-0010 完成 6a-S runner freeze，reserved execution 仍 PENDING。外部 3.0B development-only audit 將 $N=64$ 的 `endpoint_depth_mass_band(0.8,1.0)` 登記為 $d_{\rm mean}$ binding cell：兩 targets null p99 約 0.122／0.123、p99.9 約 0.146／0.151、5000 draws maxima 0.172／0.171，未超過 0.20；不改 margin，正式超標仍 FAIL，3.0B segment 全部 burned。新增 one-arm-only runner、exclusive-create append-only NDJSON ledger、generator 前 append＋fsync burned claim、SHA256 hash chain、完整 per-causet／block-pair raw schema與 signed $\widehat E_U$、重算 S1–S6 的 adjudicator，以及只接收 categorical arm verdicts 的 cross-arm combiner。verdict precedence 固定為 `PROTOCOL-INVALID > FAIL > INCONCLUSIVE > PASS`；runner import／tests 未生成 1.3B／1.4B reserved samples，未形成 contrast、primary endpoint 或候選 $K$。*

*v1.34 (2026-09-02) - DEV-0009 收入 correction head 的獨立 2.9B development-only audit：全部 11 點 × 3 個 $N$ × 2 targets × 64 causets 共 4224 次逐 causet 檢查為 0 floor／coverage violations，確認 order-dual pair-mass family 已解除原 structural failure；2.9B segment 全部 burned。signed U-statistic 的 null bias 已歸零，但 cross-$N$ stress 顯示 $d_{\rm law}\le0.20$ 缺乏 law-difference power，故不改 threshold、只把 claim 限縮為 gross-breakage tripwire，通過不構成 law-stability 獨立證據。另事前登記 `interval_exact(4)`, $N=64$ 為 floor-binding cell：development minima 38／43，常態近似估正式 512 causets 至少一次觸底約 3%；若發生仍依原規格判 FAIL，不得改 floor、排除 sample 或轉為 INCONCLUSIVE。reserved 1.3B／1.4B 未生成，未形成 target contrast、primary endpoint 或候選 $K$。*

*v1.33 (2026-09-01) - PR #12 pre-execution 獨立審查確認三項承重問題，於 reserved 1.3B／1.4B streams 尚未生成時修正。DEV-0008 以獨立 2.7B／2.8B development-only streams 重現原 `source_depth_band` 的結構性 floor failure，改為 order-dual、pair-mass-balanced `endpoint_depth_mass_band`，capacity 仍為 11；S5 law metric 由帶 positive null bias 的 V-statistic 改為保留符號的 unbiased U-statistic；完整 80 shell 改存 40 complex／80 real nonredundant half-shell；並明定 S5 不驗證 $\epsilon=1/16$，Gaussian 只在 ambient $\mathbb R^4$ mass-preserving，scale 與 box-boundary leakage 留給 E4。外部 2.6B 與本輪 2.7B／2.8B development ranges 全部 burned；未碰 reserved streams、target contrast、primary endpoint 或候選 $K$。6a-S 仍未執行。*

*v1.32 (2026-09-01) - 完成 C8 smearing／normalization／6a-S numerical prereg，observable contract 升至 v0.12。固定 $\varphi=1$、$\mathcal N_C=|\Sigma(C)|$、$\epsilon=1/16$ mass-one Gaussian、80-mode Fourier signature、同 target mean／energy distances 各 0.20、selected pairs／Kish ESS 32、coverage 0.005、$N=64,96,128$、4 blocks × 64 causets 與 `1.3B/1.4B` 專屬 seed manifest。新增 executable primitives 與 10 項結構 regression。reserved streams 尚未生成，故 6a-S 仍未執行；6a-E、active wrong-support、C6/C7 instances、D.1 第 3 項及 Freeze-1a 仍 PENDING。未設計或接觸候選 $K$。*

*v1.31 (2026-09-01) - 收入 C8 intrinsic selector family 的 candidate-independent 結構交付物，observable contract 升至 v0.11。獨立審計裁決 active wrong-support 不要求 C8 selector sector-aware：E3 應使用獨立且事前登記的 L4 evaluator tuple，故 handoff §2.3 的 $\Delta r_U,\Delta r_V$ 不獲默示豁免。C8 family 固定為 11 個 ordered parameter points 並關閉 capacity；修正原草案裸 ndarray API、relabel inverse、無 provenance coverage cap、concentration 必要條件與 reference-probe-derived member。新增 13 項純結構 regression；$\varphi/\mathcal N$、measure／ESS、數值門檻與 seeds 尚未固定，未執行也不得宣稱 6a-S PASS。D.1 第 3 項及 Freeze-1a 仍 PENDING，未設計候選 $K$。*
*v1.30 (2026-08-31) - 收入 E3 wrong-direction 邊界的部分交付，observable contract 升至 v0.10、basis-group 文件升至 v0.7。全域 sector swap 確認為 $G$-gauge invariance arm；獨立 review 撤回原草案「軌道外 iff 可作 discrimination class」與「方向在 smearing 後完全不可見」兩個過強命題。修正版把 Gate O orbit-admissibility 與 Gate E endpoint-law separation 分帳，並以軌道不同但二維 endpoint 完全碰撞的矩陣作 executable falsifier。真正方向控制改為完整 typed evaluator tuple 上的 active wrong-support intervention；兩個 matrix proposals 不採納、不偷渡進 C7/E3。新增 7 項 regression；selector／continuum mapping／完整參數域／joint-law regions／power 仍 PENDING，故 D.1 第 3 項及 Freeze-1a 未完成；未設計候選 $K$。*
*v1.29 (2026-08-31) - primary endpoint provenance 補強：修正 sharp-bound 公式遺漏的 `\\qquad`；明定第一分量 $Q-2\lvert W\rvert$ 的係數 $2$ 是 O(1) evaluator convention，不由 invariant algebra 或 planted separation 推導。任意 $c>0$ 對五個已登記代數類別保留同一符號樣式；選 $c=2$ 只為使 sharp lower bound 為 $-1$、與第二分量上界對齊，日後更改須走 protocol amendment。另明禁把第一分量正／負號解讀為物理傳播方向或用來預判 wrong-direction E3；其餘 Freeze-1a blockers 不變。未設計候選 $K$。*
*v1.28 (2026-08-31) - 收入 D.1-3 primary invariant endpoint，observable contract 升至 v0.9。獨立 review 否定原草案兩項承重結論：兩支共享極限不推出任意連續純量必在兩支非零參數處碰撞，$Q/N^2-S/N^2$ 是直接反例；三個原座標各自不可刪也只證該三向量的 coordinate-deletion minimality，不證全域三維下界。正確的一維 no-go 改由至少三個 connected planted branches 在 blind 點形成的三叉拓撲證明；並構造更小的二維 real invariant endpoint $((Q-2|W|)/N^2,S/N^2)$，以 `00/+0/-+/0+/++` 分離五個已登記代數類別，sharp bounds 為 $[-1,2]\times[0,1]$。新增 source-of-record 與 10 項 regression；wrong-direction E3、selector／smearing／normalization、continuum mapping、joint-law metric 與門檻仍 PENDING，故 D.1 第 3 項及 Freeze-1a 尚未完成；未設計候選 $K$。*
*v1.27 (2026-08-30) - 收入 C3b blind-variety distance evaluator form，observable contract 升至 v0.8、acceptance specification 升至 v0.9。獨立 review 修正九個承重問題：program／API blindness 不是 output linear subspace；任意 fixed endomorphism 有限和在固定 causet 上張成整個 output space；單一 $A\otimes f$ 是 rank-one Segre cone、不能取 quotient；純 fiber／pair 線性作用皆保持 rank one，只有不可分離 slot–pair weighting 會破壞；row-major fiber action 為 $B\otimes\bar B$；relabel 時 columns 與 weights 必須共置換；$\rho$ 上界依 $D$ 為 $\sqrt{1-1/\min(4,D)}$；精確零 kernel 位於 blind variety、直接 C3b FAIL；非零 noise null 只有在事前 planted family 與 discretizer 下才有定義。新增 source-of-record evaluator 與 12 項 regression。具體 domain／weights、capability schema、nontriviality／effect-size／noise／continuum calibration 仍 PENDING，故 C3b 與 Freeze-1a 尚未完成；未設計候選 $K$。*
*v1.26 (2026-08-30) - 收入固定 fork B 的完整 invariant-algebra 交付物，observable contract 升至 v0.7、basis-group 文件升至 v0.5。獨立 review 修正三個承重問題：其一，$uv=W\bar W$ 是消去前 torus presentation 的 relation，不是 final generating set 的第七條 syzygy；final ideal 由 symmetric rank-one $3\times3$ matrix 的六個 $2\times2$ minors 生成，並補 toric height-one 與 second-Veronese 的完整性證明。其二，holomorphic-only endpoint 只是在 invariant-information 層退化成與 fork C complexification 相同的 quotient，不會真的改變 basis group，也不會使已構造的 Frobenius norm 消失。其三，原格點表的 550／525／200 是 excess-entry counts，不是 pairs；改為逐 unordered pair 的 2950／1950，跨完整 $G$-orbit 為 1000／0，並證明 full $G$ 在該格點的 orbit intersection 由 finite $C_4\rtimes S_2$ subgroup 完整實現。新增 8 項 regression；primary $\mathfrak I_G$、當時所稱 C3b quotient contract 與 D.1 第 3 項仍 PENDING（C3b 命名與型別已由 v1.27 修正），未設計候選 $K$。*

*v1.25 (2026-08-29) - fork B 的 ambient invariant norm 由顯式 Frobenius 見證構造性 discharge：$\|M\|_F=\sqrt{\operatorname{tr}(MM^\dagger)}$ 在 $G=T^2\rtimes S_2$ 下因 unitary conjugation 與 trace cyclicity 保持不變，且在完整 $M_2(\mathbb C)$ 上連續、正定。新增 deterministic regression 鎖住 identity、relative phases、swap 及非零／零 cases。作用域明確限為 ambient-norm existence；當時所稱 sector-blind quotient／projection、aggregate norm 與 effect-size threshold 尚未完成（其 quotient 型別已由 v1.27 撤回），故不得宣稱 C3b 或 D.1 第 3 項已交付。另於下一輪 invariant-algebra brief 預先標出：$a+d,ad,bc,|b|^2+|c|^2,(a-d)(|b|^2-|c|^2)$ 及共軛即使能作 orbit-separating family，也不足以生成完整實不變量環；ring-generation proof 還須處理 $|a-d|^2$。未設計候選 $K$。*

*v1.24 (2026-08-29) - §1.4 basis-group fork B 定案，observable contract 升至 v0.5。決議具名採兩項現行 acceptance 前提：C3b 的 norm 是完整 object domain 上連續正定的 invariant norm；C0 最小 primitive 紀律要求只宣告 norm 所需結構並取完整 stabilizer。review 的 closed-subgroup 簡化清單不完整，故改以一般非緊軌道閉包論證排除所有非緊有效對角子群；再證明 swap-compatible Hermitian form 的非零 cross term 會加入 Stage 5A 未導出的 relative-phase primitive，故 $h=p\mathbb 1$、$G=T^2\rtimes S_2$、$G_{\rm eff}=U(1)\rtimes S_2$。依 frozen provenance table，$h/\mathbb R_{>0}$ 登記為 declared L2 pairing scaffold；整體尺度吸收進 L3 normalization，不列 L4。新增 3 項 regression；未選 primary invariant、未設計候選 $K$，D.1 第 3 項與 Freeze-1a 仍 PENDING。*

*v1.23 (2026-08-28) - 收入 §1.4 basis-group／invariant-family 的 PENDING-fork 交付物，observable contract 同步升至 v0.4。獨立 review 修正四個實質問題：區分一般被動 $GL(2)$ 換基與 fixed-slot stabilizer；撤回「A/B/C 窮盡所有 fork」及「C 只稍弱」；以 orbit-closure no-go 指出非緊 C 在完整 domain 不存在 continuous positive invariant norm；並把 $\Delta$ 的 C3b 邏輯改為「非零是非純量的充分 witness，而非 non-degeneracy 必要條件」。另修正 planted-class 表：monomial 全純 invariants 無法把 blind／chiral 代表與單側 triangular degeneration 分離。新增 13 項無額外 dependency 的代數 regression；未選 $G$、未設計候選 $K$。*

*v1.22 (2026-08-28) - observable contract 升至 v0.3。E3 明定 oracle-built planted controls 只驗 evaluator、對 order-only $K$ 存在性零蘊涵；E2 等效性 power 與 detection power 分帳並須反推獨立 cohort floor；6a-S 限為同 target、contrast-free batch prefilter，6a-E 才能讀 target contrast 並受序列 FPTP／fresh confirmation／family-wise spending 管制。另以完整 candidate-independent induced-measure law $\Pi_{\theta,g}$ 固定 continuum target，只有 theorem 條件成立才容許 invariant-of-mean 簡化，封住 Freeze-2a 依候選 concentration 靜默換端點的循環。Freeze-1a 九項仍無完整 DELIVERED 項目；未設計候選 $K$。*

*v1.21 (2026-08-28) - 收入 D.1 第 3 項 observable contract v0.2 草案。獨立 review 撤回 trace／determinant 的過強 invariant claim、pointwise nonlinear operation on distributions、$\mu$ divergence 必要性與 constant-conformal-factor 不可觀測說，並補 global/local basis 型別分流、weighted test measure、C8 matched-cohort joint law、selector 成員容量帳、fresh confirmation，以及候選前的完整 endpoint／planted-alternative feasibility；新增兩項代數 regression 鎖住 invariant／cross-fiber 反例。草案仍缺多項 candidate-independent form 與數值預登記，不是 Freeze-1a 交付完成；未設計候選 $K$。*

*v1.20 (2026-08-28) - 補上 post-hoc falsification 的不對稱例外：與 verdict 相容的未登記診斷仍隔離，不得作 `NO-CONFLICT` 正面佐證；一旦診斷與 verdict 的必要前提衝突，必須只公開 `POSTHOC-CONFLICT`、暫停 verdict 承重並以 fresh protocol／fresh seeds 解決。D.1 第 3 項暫採 distributional selector 起草路線，但明確不由 reference probe 推出合格 $\Sigma$ 存在，也不把固定端點路線誤寫成 no-go；selector feasibility 仍是 Freeze-1a blocker。未設計候選 $K$。*

*v1.19 (2026-08-28) - 依 commit `49b5cf32` 的 frozen protocol 執行 D.1-3 reference probe，12 blocks 與 Layer1/P/N/Q 四 claims 全部通過，adjudicator 判 CONTROL-VIABLE；48 段 1.1B／1.2B seeds 全部 burned。獨立審計補正 Monte Carlo floor 的語意，補上 `BlindedCase` payload boundary 與全 gate adjudicator；確定性重跑逐項重現。兩項事後 baseline diagnostics 因不在預登記公開輸出內而隔離，不得承重。此結果只證明明定 bank 下存在 order-only residual information，不是 Dirac／幾何 claim，也不完成 D.1 第 3 項的統一 evaluator contract。未設計或接觸任何候選 $K$。*

*v1.18 (2026-08-27) - 完成 D.1-3 執行前 power audit。like-for-like 比較更正了「matching 大量吃掉 local contrast」的錯誤：三個 burned development blocks 上 oracle effect 平均僅衰減約 $1.4\%$；原 $0.552$ unpaired Cohen's $d$ 與 $0.386$ paired $d$ 的跨尺度比較作廢。Layer-1 $\widehat L$ 因低 counts／Jeffreys smoothing 相對 $L_\theta$ 向零收縮約 $38\%$，只許作 diagnostic。Arm N 在 $n=576,\delta_N=0.15$ 的最保守 TOST power 僅約 $0.572$，故新增 $n_N\ge900$ gate（約 $0.910$ power），不放寬 equivalence margin。新增 DEV-0005；未執行 probe，1.1B／1.2B reserved ranges 完全未動。*

*v1.17 (2026-08-27) - 完成 D.1 第 3 項 residual-discriminability reference probe 的執行前預登記，未執行 probe。修正草案的四類缺口：刪除會縮小候選搜尋空間的 binary 回流；精確固定 Layer-1 box kernel、boundary correction 與 zero-count handling；把 P/Q/N 的資料生成、calibration/witness split、ridge score、未匹配與配對 randomization、N 等效性、Holm family、power floor、seed ranges 與 Monte Carlo streams 全部釘死；將所有失敗限制為 control/protocol 層判決，不得轉嫁為候選 FAIL。Freeze-1a 仍為 PENDING，候選設計禁令不變。*

*v1.16 (2026-08-27) - 修正 C8.4 證據 provenance：曾用於選擇 raw pool 768 的 `910–943M` blocks 降級為 exploratory，改由設計固定後才抽取的三組 `960–983M` out-of-sample blocks 承重，且全部通過 matching gates。匹配前 signed-SMD 稽核推翻「global matching 不會吃 local signal」的過強推論：local density 差異會洩漏進 height／interval statistics，故目前只確認 matchability，residual discriminability 必須在任何候選前另以已凍結的 candidate-independent reference probe 檢驗。新增 DEV-0004；新 seeds 全部 burned。未執行 reference probe、未設計候選 kernel、未接觸 candidate holdout。*

*v1.15 (2026-08-27) - Stage 5C C8.4 獨立 robustness review：確認原 $\kappa=1$ 256-pool 負結論被 pool size 混淆，且 512 source run 跨 seed 不穩（僅 2/5 blocks 同時通過 pairs／coverage）。在不改 $N$、$\theta$、11 維 baseline、calipers 或門檻下把 raw pool 提升為 768，source-of-record 與四組獨立 replications 全數通過；$\kappa=1$ 的 512／768 filter-then-match 亦通過。Acceptance spec 升至 v0.8，新增 global-scalar／provenance／power-preservation qualification，禁止用 local target proxy 合法殺掉 Axis B。C8.4 對照族可構造性已確認；D.1 第 3 項 basis-invariant evaluator mapping 與第 6 項 multiplicity 整合仍待完成，Freeze-1a 保持 PENDING。未設計候選 kernel、未接觸 confirmatory holdout。*
*v1.14 (2026-08-26) - 完成 Stage 5C C8.4 最高風險項的第一段 candidate-independent 可行性驗證：解析構造兩個皆位於 order-dimension-$\le2$ 的 conformal-volume controls，精確匹配總體積、marginals 與 ordering-fraction expectation，並以固定 11 維 C8.1 nuisance vector（含 $H/\sqrt N$ 絕對高度尺度）、maximum-cardinality optimal matching、power 下界及 RNG/hash manifest 驗證完整 dim-$\le2$ domain 的低階匹配可行。核心 control family 已找到，故不觸發 bounded-search exhaustion；但 $\kappa=1$ 限縮 domain 的小池 audit 未達 matching gate，另有 C6/C7/C8 basis-invariant primary-observable mapping 與全域 multiplicity rule 尚待整合，Freeze-1a 仍為 PENDING。新增 development log；未設計候選 kernel、未接觸 holdout。*
*v1.13 (2026-08-26) - Stage 5C C0–C11 acceptance specification v0.7 定稿（`docs/STAGE5C_ACCEPTANCE.md`）。經多輪交叉審查後，完成 verdict／object／provenance／continuum／statistical contracts，加入 candidate-independent Freeze-1a 與 candidate-specific Freeze-2a、quantum/mixing 的 staged freeze、全域 confirmatory budget、development／protocol-amendment logs、immutable C9/C10 core，以及防 projector／test-space／tolerance 吞掉 core 的規則。規格定稿不等於 Freeze-1a；附錄 D.1 九項仍待完成，故候選設計與 confirmatory evaluation 仍禁止。未設計候選 kernel。*
*v1.0 (2026-08-23) - 初始化狀態總表與附錄速查。*
*v1.1 (2026-08-24) - 新增 Gate 0 運動學選擇狀態與 Nicholas 2026 文獻、修正 arXiv:1910.02780 引用錯配。*
*v1.2 (2026-08-24) - 修正 arXiv:1611.09947 / 2008.02291 引用錯置（見附錄 5.2）；為「物質選幾何核心假說」補上因 Q_test 相位固定而受限的範圍註記。*
*v1.3 (2026-08-24) - 解除 Gate B 阻塞：以 BBMM (arXiv:1507.00330) 原始處方確立 regularization / Wick rotation / P(s)，完成 2D spectral dimension 並通過五項文獻自述檢查。*
*v1.12 (2026-08-26) - 完成 Stage 5C C0–C11 acceptance-specification 獨立審計（`docs/STAGE5C_ACCEPTANCE_AUDIT.md`）。判決為「規格需修訂」而非物理 No-Go：確認五項阻塞、七條循環驗證路徑與隱藏 primitive 類別；尤其要求先固定 `K` 的物件類型、對 realizer orbit 而非任選代表下降、把 C8 拆為 universality 與 sensitivity、並在 mass mixing 後重新執行量子可行性驗收。全程未設計候選 kernel，handoff §2.3 的候選材料未帶入規格架構。*
*v1.11 (2026-08-26) - 補入 Stage 5C 準備狀態與 `docs/handoff_v2.0.md` 索引；明確標示 C0–C11 尚為待獨立審查草案、替代 primitive 評估只作交接記錄，且「待評估候選材料」不得進入 acceptance specification 或提前成為 kernel 設計。同步將 handoff 檔頭改為歷史快照式表述，避免 HEAD／檔案數自我指涉過期。*
*v1.10 (2026-08-26) - Stage 5B-2 封存 limited Result B：將 link-channel 診斷改為 $U/V/\bot$ 三值以保持 sector-swap covariance；固定 $N=300$ source-of-record 顯示 rank-based $\chi$ 為高相關 global diagnostic，但修正版構造性介入以 $|I(w,y)\cap C_{\rm old}|\ge5$ 作獨立 order-depth 門檻；60/60 可翻轉 $\chi$ 且保持舊 order relation 與 link 本身不變，故此 $\chi$ 不是 microscopic link-local rule。共形論證之作用域收窄為「metric link-direction 不是 pure-order data，需 number/volume 補足」，不再誤寫成 channel 概念不存在。另正式記入 BHS full-Minkowski no-direction / finite-valency 約束，checkerboard nearest-neighbour 主線撤回；明確不宣稱任何 local two-state internal fiber 皆不可能。*
*v1.9 (2026-08-26) - Stage 5A 完成：以 $\kappa(P)=|\mathcal R_2(P)/(\mathrm{Aut}(P)\times S_2)|$ 取代過強的 labelled-UPO 唯一性，解析建立 permutation-diagram 計算法並以獨立 brute-force orbit regression 驗證。1+1D finite-$N$ sprinkling 顯示 global null-order sector pair 在商掉 automorphism 與全域交換後高度 canonical，但仍有 finite-$N$ 反例；單元素刪除以 parent-level 統計高度穩定。matched higher-dimensional controls 同時鎖定 small-$N$ 假陽性警告。所得僅為 candidate chiral precursor，明確不等同 local chirality。*
*v1.8 (2026-08-25) - Stage 4 完成：Track A vs Track B 公平 spectral-dimension 比較。新增通則 $d_s=D/\alpha$（寫在 $g_{\rm reg}$ 上，兩端統一）、BBMM universal 2 之代數來源（ASS Eq.3.16 的 $D/2$ 指數，措辭已收窄）、「共用 asymptotic 非公平控制」之 executable counterexample、regularization 保留 spectral-weight factor 之代數恆等式。`spectral_dim_D.py` 重構為 `build_operator`（Track A 行為數值不變）。全庫 90 passed。*
*v1.7 (2026-08-24) - 外部審閱修訂：(1) sum rule 證明補上其對 Stage-2 no-extra-zeros 的依賴；(2) positivity 承重之主張收窄為條件式；(3) $\tilde\rho$ 單調性降級為掃描範圍內之數值觀察；(4) 修正 $d_s^{UV}\to4$ 的來源歸屬——1502.01655 未計算 spectral dimension，該預期為本專案解析預測，待 Stage 4 驗證。*
*v1.6 (2026-08-24) - Track B Stage 3 完成：Eq.(55)/(56)/(85)/(86) quantum positivity 與 continuum spectral density 重現，$\tilde\rho>0$ 解析可見。新增三項本專案導出結果（總權重 $b/a^2-1$、positivity 承重點 $x_0=2.6943$、$\tilde\rho$ 單調性），皆明標非原文陳述。SJ 交叉檢查刻意未實作。*
*v1.5 (2026-08-24) - Track B Stage 1–2 完成：source-faithful operator、physical branch prescription（Eq.12）、A37 stability（argument principle $N=0$ + 割線 $\mathrm{Im}\,g\ne0$）、深 IR catastrophic cancellation 修復並封住。新增跨文獻解析識別一列（本專案導出，非原文陳述）。*
*v1.4 (2026-08-24) - 外部審閱回饋修訂：(1) $\gamma_2$ 改記為「三方來源不一致 + 本專案高信度 typo 判定」，並補入 ASS Appendix C 與 Eq.(2.5) 閉式解佐證；(2) Wick rotation 補回完整 analytic continuation + Feynman prescription 鏈條；(3) Fig.2 極大值降級為數值觀察，非驗收條件；(4) 降維與負模關係改記為【已知警告／未決】。新增 4D Track A replication 與 ASS 4D 不穩定性兩列。*
