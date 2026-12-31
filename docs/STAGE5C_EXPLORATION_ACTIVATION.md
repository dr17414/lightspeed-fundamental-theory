# ACT-X-0001 — 僅紙上探索的批准與 activation 記錄

本記錄是**activation PR 的生效條件**，不是先行執行的憑證。它只在本 PR 的 exact
head／tree 獲 Claude 獨立複核、且核准內容合併到 `main` 後成為
**ACTIVE-PAPER-ONLY**。在分支、draft PR 或未核准版本中仍為 **NOT-ACTIVE**。
一般文件 PR 的 merge、CI 綠燈與草案 GO 不啟動本軌；此處特指經核准的 activation merge。

## 1. 操作者批准、受審版本與實際生效身分

| 欄位 | 記錄 |
| :--- | :--- |
| 決策 ID | `ACT-X-0001` |
| 操作者原句 | 「啟動」 |
| 批准時間 | 2026-10-12 09:46:37 Asia/Taipei；UTC 2026-10-12 01:46:37 |
| 批准範圍 | 前述對話具名的 `ACTIVE-PAPER-ONLY`；批准起草 activation PR 並送 exact-head 複核，合併前不開始構造 |
| 已審核的權限來源 | PR #76 head `450a7cfdd9c6a844a9dd08993ea8f7d196ab440d`、tree `4c198ce75bfee1f92fb59e417b75ba116bdc9c12`；原樣 squash main `8d16f9b2ccbbcd74d727694b2770024a91f30616` |
| 條款來源 | 該受審 tree 的 [決策草案](STAGE5C_EXPLORATION_TRACK_DECISION_DRAFT.md) §1–6、§8 E0、§9 停止條件；不是依日後任意修改的同名檔取得擴張權限 |
| 接觸補充 | 本 PR 包含 PR #77 head `023e18a0a844614ac9d79ba54b443744b48ac54d`／tree `7ea3f4e7c2dc531f0af8ee339602d335fcadd077` 的事實性 EXP-0020；該補充與本 activation 同交新 exact-head 複核，不稱已由 #76 GO 核准 |
| activation 的 exact head／tree | 以本 activation PR 的最終獨立 GO 所具名 head／tree 為準；目前未取得，不能用一般草案 GO 代替 |
| 生效 commit／時間 | **首次把該核准 activation tree 合併到 main 的 commit 與 Git committer 時間**；不得使用批准時間或分支 commit 時間倒填。合併前不存在已生效 commit |
| 首次研究開始前 | 從 main 取得上述 merge SHA／tree，核對與 GO 相同，將 SHA 記入首次問題契約及接觸／決策追加紀錄。找不到證據或文件衝突即 NOT-ACTIVE／停止 |

commit 無法包含自己的 hash；因此 ACT-X-0001 是文件中的穩定識別碼，**不是**
用來替代 Git SHA 的任意別名。所有 E0 引用指向同一記錄；只有可回溯至獨立 GO
及 main merge 的那個 activation commit 有效。後續 PAUSED／CLOSED 或實質修訂須
另案記錄，不能只引用歷史 ACTIVE 繼續工作，也不能追認批准前的模型構造。

## 2. E0 — 統一作用域條款

> Freeze-1a 完成前，原 Stage 5C 正式候選資格與 confirmatory evaluation 仍不得開始。
> 僅已生效的 X 探索軌道可在其紙上範圍內設計探索模型／探索 K；這些不是正式
> 候選，不產生 scientific PASS，不修改任何正式 gate／core，不授權資料或執行。
> X 權限、來源隔離、接觸帳與回到正式驗證的條件以具名 activation commit 為準；
> 沒有 ACTIVE 記錄，沿用原 Freeze-1a 前全面候選設計禁令。

E0 只調整「正式 freeze 前一律不得設計」的時序範圍；**不**豁免本文以下限制或
各 evaluator 的 output-only／禁止資料／no-oracle／candidate-independent 條款。
被探索影響的 mapping／core／projector／test-space／margin 不能仍聲稱候選獨立，
也不能只把「候選前」改成「正式候選前」來延用舊資格。

## 3. 有效時的紙上權限與執行邊界

| 類別 | 允許的紙上工作 | 限制 |
| :--- | :--- | :--- |
| X-I | 另軌文件中的 order-only 模型、探索 K 的定義／材料／參數化、解析存在性或 no-go | 明列 L0–L3、容量、非 canonical 選擇及來源；不是 F 候選，不進 C0–C11 評測 |
| X-C | 明示背景、度規、邊界、狀態／物質前提下的鐘、尺、訊號模型與解析性質 | 每個新 primitive 都是條件式前提；不稱由 L0 湧現、不改原 S5C-Claim 或 3+1D firewall |
| 解析比較／撤回 | 文件中的有限 toy 定義、精確反例、符號推導、具名文獻的條件分析，保存選擇與失敗版本 | 不執行 toy ensemble；文獻承重須 convention／適用域 mapping；有限例不證典型性 |

沒有授權新的程式模型、模型探索／篩選用 symbolic／toy 執行、研究 RNG／seed、
selector／E4 witness、抽樣、量測、雲端主機、消費、receipt、正式 runner／arm 或
scientific PASS。這些都需另案具名計畫、預算、來源隔離與事前審查／授權。

原決策 §1.1 的有限 review-only numerical／symbolic／review RNG 可檢查**已寫出**的
具名固定命題及前提；先固定 source version、有限 cases／draw policy、算法、精度與
資源邊界，記錄全部嘗試。它不證普遍性、coverage／power 或裝置實現。
審查不呼叫新 causet、selector、E4 producer，不讀禁止資料或重算 probe。
若結果用於新的模型／參數／criterion 選擇，即停止回用，先記曝光與決策，再另案
授權所需執行；歷史 Claude 人工 E4 接觸仍屬 evaluator-development，不倒改。
既有 regression suite 只作 repo 檢查，不是新科學樣本或正式 attempt。

## 4. 來源隔離與三方有界申報

申報來源為 [接觸帳](stage5c_exploration_exposure_log.md) EXP-0016–0020、
[Claude 原申報](claude_exposure_declaration_2026-10-12.md)、
[GPT 申報](gpt_exposure_declaration_2026-10-12.md)、
[操作者原句與追加](operator_exposure_declaration_2026-10-12.md)。
原 Claude 檔 SHA-256 為 `20f79f3b3ad0201dc42c9dab4d68f696543560ebf663f11c9465a7a62b1edb23`。
三方有界申報已收件；沒有全歷史完整或 blind／fresh attestation。

- 6a-S 四份 raw arm ledgers／數值，reference probe sealed features／weights／scores／
  有效模式、post-hoc diagnostics、未揭露 formal holdout／保留資料仍禁止
  X 使用；不能以摘要、轉換、公開 seed 重算或 lookup 繞過。
- 正式／planted evaluator 的 L4 payload、support mapping、gamma／metric／target
  不作 X-I 的設計／調整輸入；不執行 probe／control generator 取得構造材料。
  X-C 可以在獨立條件文獻或明寫公理下給定通用背景，但不能開 sealed／抄成功模式。
  若受已見 evaluator 內容影響，記為 evaluator-informed conditional branch，禁止
  轉成原 S5C-Claim 構造；其條件式意義只能另立主張／新版 prereg 審查。
- 只用原決策 §2 已允許的公開解析／合法 development 材料；burned 不解除禁回流。
  planted 控制與 oracle 可達，不代表可拿來構造模型。
- Claude 人工 E4 endpoint、witness 2/12、run1 outcomes／stress 結果均已暴露，不能
  稱新確認或用來 refit／挑模型／cap。任何受第一分量觀察影響的分支都須引用
  EXP-0016/C1、0017 及相應血緣，先釐清回流；無法排除即暫停。
- 舊工作階段／私人材料未知保留 `QUARANTINED-UNKNOWN`；公開基線保守視為可能
  已暴露。申報收件只完成有界來源紀錄，不准任意使用未知材料；受其影響的分支
  在釐清前不得開始／繼續，不能以更換 ID 續行。
- 操作者未開 raw 的本人申報與已看部分終端截圖分開；轉交不推定已讀內容。
  不為清除 UNKNOWN 新開禁止包或重放 producer。

每份新問題契約先列研究 ID、命題／定義域、輸入前提、證據、未證橋接、否定條件、
後續驗證，附 actor／來源／接觸依賴及 active SHA。每次新接觸、模型選擇、失敗、
撤回皆 append；未知隔離的審查是 claim-specific，不能靠本記錄一概判定污染已消除。

## 5. 標記、正式軌道與停止規則

模型及選擇標【探索】，未有支持的想法標【提案】。完整證明／精確反例經獨立
exact-head 複核只升格具名命題的限定解析結果；物理實現／湧現／未證橋接不升格。
X 永不產生 scientific PASS、C0／6a-E PASS、item7 ADOPT 或 Freeze 完成。

回 F 須另案 handoff，逐項遵守原決策 §5：主張與 provenance／capacity／oracle 審計、
D.1 九項及 closure mapping、完整 candidate／evaluator／estimand／law／matching／
gate／margin／power／failure／資源／spending freeze、真正 fresh 資料與另授權執行。
若探索影響 core／projector／test-space／margin 等，舊資格不沿用；須新版 prereg、
exposure mapping、external／mathematical justification 與合資格獨立／blinded review。
換 seed 不補救 criterion 污染；core 不可放寬、holdout 一次揭露、burn／spending 繼承。

禁止來源／未知回流、criterion 污染、精確反例、scope 超界、沒有實現論證，或操作者
要求停止時，依原決策 §9 暫停／關閉相關分支、封存版本與紀錄；恢復需具名審查。
Gate0／B1–B7 OPEN、item7 不可 ADOPT、item8 OPEN、6a-E PREREGISTRATION-INCOMPLETE、
Freeze-1a PENDING 與既有科學結果／數值契約不因 activation 改變。

## 6. 同步驗收與下一步

[逐文件同步驗收](STAGE5C_EXPLORATION_ACTIVATION_SYNC_AUDIT.md) 對原禁令定位的每一
來源列 E0-scope／KEEP／HISTORY、基線 blob 與 diff 處置。正式規格實質時間條款須
改為 E0 作用域；禁止資料、core、controls、舊審計證明與歷史快照不改寫。
任何新發現限制仍須追加審查，不能以 keyword 計數當完整性證明。

本記錄不占 AMEND-0001 的 implementation scope，不建造空 confirmatory ledger，
不虛構 DEV 科學結果、candidate attempt 或 burn。權限決策、接觸、模型決策及正式
attempt 各帳分開。實質權限擴張須新版本與獨立複核，不能只改此檔原地生效。

本次 **X model ID NONE、實現目標尚未選定**。生效後由操作者從 B4／B6 選一個
目標（tick／signal response／rod comparison），再寫只定問題的契約；本 PR 不選
算子形式、不指定 order ansatz／weight／phase，不構造模型。

## 7. 生效核對與首個目標追加（2026-10-12）

前述「尚未取得 GO／未選目標」是 activation PR 提交時點。其後操作者轉交 Claude
對 PR #78 head `69e57e4183792c02ba17615b1afce89ee2c71e57`、tree
`c8e4e6ffae89718f77cc70431423244b88b53e79` 的獨立 GO；CI #255 為
556 passed／5 個既有 warnings，integrity 通過。

原 head squash 合併 main **`0c386716701589c9a6b0b799636a808aacb9ade5`**，
merge tree **`c8e4e6ffae89718f77cc70431423244b88b53e79`** 與核准 tree 相同。
Git committer 時間為 **2026-10-12 09:57:23 UTC／17:57:23 Asia/Taipei**；
這是 ACT-X-0001 的生效 commit／時間，現為 **ACTIVE-PAPER-ONLY**。
後續工作引用此 immutable SHA／E0；本次事實性追加不是新的 activation，亦不擴張權限。

操作者在本輪選擇「訊號回應」。首份交付為
[X-SIGNAL-RESPONSE-P0.1 問題契約](foundations/signal_response_problem_contract_v0_1.md)，
只定問題、不構造模型，另交 exact-head 複核。Problem ID 不是 model ID；model ID
仍為 NONE。tick／rod comparison 未加入，資料／執行限制與所有 OPEN 義務不變。

## 8. 問題契約定案後的模型登記（2026-10-13）

PR #79 r3 核准 head `ea48729578941cf6938699a9d2fe6698989a7398` 原樣合併 main
`ac2226ee08a8babf71e326a7aabcd71388e24515`，tree `312e3142add7460ddeab129bc8c090bf4b8f1f7e`
與 GO 相同；CI #259 為556 passed／5既有warnings。契約此時定案，ACT-X-0001
生效身分仍是 `0c386716701589c9a6b0b799636a808aacb9ade5`，不是這個後續文件merge。

其後才構造 [首份 X-C 紙上研究](foundations/conditional_delay_relay_signal_study_v0_1.md)：
`X-SIGNAL-DELAY-RELAY-v0.1` 與限定負模型 `X-SIGNAL-BEACON-CONTROL-v0.1`，待獨立
解析複核。前節 model ID NONE 為模型前歷史，現在已存在紙上模型；仍未有正式候選K。
這是原有 ACTIVE-PAPER-ONLY 範圍內的工作，不擴張 E0／formal／資料／執行權限。


## 9. PR #80 限定複核與 C2 目標追加（2026-10-13）

Claude 核准 PR #80 head `f1017f88f94d2c4c10f6af7d8ce89b6a08650dc7`／tree
`429da9a1282369b3b6039fdf53d4e74119546177`；CI #261 綠（556 passed／5既有warnings、
integrity通過）後原樣合併 main `0f88bf2e46e0864bdffba865e81eeefce0cc428f`，tree相同。
ACT 生效 commit 仍是 §7 的 `0c386716701589c9a6b0b799636a808aacb9ade5`。
在 C1–C6 與 H≥T 子域，主模型滿足 r3 及獨立信標無串接的解析結果限定已確認；
不升格物理實現、湧現或 formal 科學判決。本人 review-only 窮舉申報原句見 EXP-0029。

操作者本輪另選 C2 因果傳輸；[支持問題契約](foundations/causal_transport_c2_problem_contract_v0_1.md)
只定問題、待 exact-head 複核，不構造新模型／law／反例。本問題 model ID NONE；
原兩個紙上模型仍存在。E0、資料與執行限制、停止規則及回 F 條件均不改。


## 10. C2 原題退回與方向1追加（2026-10-13）

PR #81 r1 head `02645caed8bfbb98ca89fdc19c94c4fa22c33d9e`／tree
`6d4436e75f1ffc979f9e7b1816656f9438028630` 未 GO、未合併。§9 的待審原題是
該時點紀錄；Claude 提出星形反例，P0.1 限定否定與來源保存在原稿尾部。
操作者選方向1；[P0.2 契約](foundations/causal_transport_c2_problem_contract_v0_2.md)
只固定文獻參照／背景、目標、參數與量詞，另待 exact-head 複核。
沒有構造新模型、求解傳播子或執行；本問題 model ID NONE，不改原兩模型。
ACT生效仍 `0c386716701589c9a6b0b799636a808aacb9ade5`，E0／formal／資料及執行
限制全保留；本次不是新的activation，也不取得科學PASS或量測授權。


## 11. P0.2定案後的文獻核實例與M／V研究（2026-10-13）

Claude對PR #81 r2 head `b0f53948747e8770f79519396d5bce1ebbee03c6`／tree
`3e415ff465eb08ff9c75724ee1d8e7678f579d00` GO；CI #264綠（556 passed／5既有
warnings、integrity通過）後原核准tree合併 main
`c5bc9c6533f34c3121f793e68e3710cc9f67f6e5`，tree相同。契約此時定案。
ACT生效身分仍 `0c386716701589c9a6b0b799636a808aacb9ade5`，不是這份後續merge。

定案後才交 [X-C2-LINK-MV-v0.1 紙上研究](foundations/c2_johnston_link_mv_study_v0_1.md)，
具名參照實例 `X-C2-JOHNSTON-LINK-v0.1`：固定文獻無質量link核，沒有新權重，
提出M與V完整短證明／界，待獨立exact-head。前節model ID NONE為問題前歷史，
現在有此文獻核紙上實例；原兩模型保留，正式K未構造，沒有執行或scientific PASS。
本追加不改E0、formal、資料／執行限制或停止／回F規則。


## 12. PR #82 限定解析核准與 P0.3 問題追加（2026-10-14）

Claude核准PR #82 head `1e067c63e34e9afa8909f6604698beeff8b1f80e`／tree
`3b53b07af0691de2b2d19056afc17469b698761b`，CI #266綠（556 passed／5既有
warnings、integrity通過）後原樣合併 main
`f43762f2917a3b2ce86782d1b4de033b2075da3f`，tree相同。
merge Git committer UTC 2026-10-14 01:50:55／台北09:50:55；
這不是activation，生效SHA仍 `0c386716701589c9a6b0b799636a808aacb9ade5`。
前節待審是歷史；現僅確認固定來源augmented-endpoint Lebesgue M／V及機率收斂，
不確認原生點讀值、物理訊號／器件／物質或L0湧現，formal OPEN不改。

承接操作者轉交的reviewer建議，追加[P0.3問題契約](foundations/causal_transport_c2_problem_contract_v0_3.md)。
僅固定同一Π的原生接收點求和、既有核／權重、ρ⁻¹及M_D／V_D量詞，待exact-head；
不開始推導、新構造或執行。本問題新model ID NONE，既有三個參照／模型ID保留。
本人申報與作者來源見EXP-0035–0036；不改E0／formal／禁止資料、停止／回F條件、
seed／producer／主機／量測限制或原r3。


## 13. P0.3定案後的原生點M_D／V_D登記（2026-10-14）

Claude對PR #83 exact head `7271b215ab630b6b892ddc9886aab974b40a272c`／tree
`aa53f2b1111064f6fc0efd0815576eefd956b1ce` GO，CI #268綠（556 passed／5既有warnings、
integrity通過）後按原核准tree合併main
`8a8524cdfdd34934d629547449c92d0668a34cc6`，tree相同。
Git committer UTC 2026-10-14 03:26:52／台北11:26:52；P0.3此時定案，
前節未定案／不開始推導為歷史。ACT生效commit仍
`0c386716701589c9a6b0b799636a808aacb9ade5`，本次不是activation或權限擴張。

合併後才交[X-C2-NATIVE-MV-v0.1紙上研究](foundations/c2_native_detector_mv_study_v0_1.md)，
Readout ID `X-C2-NATIVE-READOUT-v0.1`，原核仍 `X-C2-JOHNSTON-LINK-v0.1`。
現在有具名讀值實例，不再把本輪全部實例稱NONE；沒有新kernel／物質／裝置law。
M_D／V_D新解析待exact-head，屬校準延伸，不確認器件、r3回訊或c／L0湧現。
來源見EXP-0037–0038，原本人申報／UNKNOWN／禁止資料保留；E0／formal／seed／
producer／主機／量測限制、停止／回F條件、原r3與全部OPEN不改。


## 14. PR #84 原生點校準求和的限定複核（2026-10-14）

Claude核准exact head `577ea0e3ab687f39b820ee895c59ee5659cee250`／tree
`1ddfc5fda603985712fe9eb41e644db4b39d32f7`，CI #270綠後原樣合併main
`8839df0eb8bff88dd6e040b8c81ee60117932445`，tree相同；556 passed／5既有warnings、
integrity通過。Git committer UTC 2026-10-14 05:14:55／台北13:14:55。
前節待審是提交時點；現在只限定確認定案P0.3原生點校準求和的M_D／V_D與機率收斂。
物理詮釋仍探索，不確認器件／r3回訊、c／L0湧現或formal資格。

ACT生效commit仍 `0c386716701589c9a6b0b799636a808aacb9ade5`，本次不是activation，
不改E0、formal／禁止資料、停止／回F、seed／producer／主機／量測限制或原r3。
本人申報及作者文件scope見EXP-0039–0040；全歷史UNKNOWN保留。
原生點研究只更新審核狀態／追加記錄，原契約、全部證明／公式不改；
本次沒有新研究、構造或執行授權。


## 15. 方向1的問題契約登記（2026-10-16；未擴張權限）

#85已原核准tree合併main `f1a33070cf1c3bc1153e870e12cb34993ca92069`；
其後申報鏈4cd99590→34bfd9a0併入本交付，舊帳不覆寫。
操作者本輪明示選定「r3回訊與C2串接」，時間與本地版本批准者分開記在接觸帳§21。
新增[X-C2-R3-BRIDGE-P0.1問題契約](foundations/c2_r3_response_bridge_problem_contract_v0_1.md)，
只固定待檢驗的雙段原生點泛函、共享Π、外加線性回應與零輸出替換、完整紀錄及量詞。
這些介面是GPT的待審規格，不是物質實現或已證的r3回訊；不自動轉用P0.3方差界。
本問題尚無新的具名完整裝置實現；既有模型／核保留，沒有新矩／極限推導。

申報EXP-0045全文未取得，保留PENDING-VERBATIM，不能代填；EXP-0046為作者scope。
契約PR維持draft，須補齊本人原句並取得exact-head GO後才可合併、開始下一份紙上研究。
ACT-X-0001生效SHA、E0、formal／禁止資料／UNKNOWN、停止／回F與執行限制不改。
未授權RNG、撒點、新數值／符號診斷、producer、seed、主機、量測或receipt。


## 16. EXP-0045原句收錄（2026-10-16；權限不變）

操作者於台北15:19:00／UTC07:19:00轉交Claude對紀錄commit34bfd9a0的完整本人申報。
接觸帳§22已逐字追加為原保留ID EXP-0045；前節及§21的待補描述保留為歷史。
本人事前沒有批准本地版本，不影響操作者事前批准的事實；此申報不等於PR #86複核GO。
僅解除原句待補項，EXP-0047登記作者同步scope；問題契約仍待新exact-head複核與CI。
ACT生效SHA、E0、所有formal／資料／執行限制不變，不授權開始推導或任何科學執行。


## 17. PR #86 r1未GO與r2方案b（2026-10-16；權限不變）

Claude對r1 head9dd6710e／tree4660f45e未GO，要求在推導前校正四項law差異的地位。
操作者本輪明選方案b；[問題契約r2](foundations/c2_r3_response_bridge_problem_contract_v0_1.md)
把四項只記為介面構造下成立，另固定單次判定a>gC/2及最壞誤判機率趨零目標。
不改原核／回應介面／泛函／M／V量詞；補明r3配對可識別性、穩定性／failure OPEN，
本題不報時間或延遲。r1原head與未GO理由保留，沒有開始矩／極限或單次判定證明。
本人申報EXP-0048及作者修訂scope EXP-0049只追加於接觸帳§23。
這次操作者選b不是r2 exact-head GO；仍須獨立複核與CI後才可合併。
ACT生效SHA／E0、formal／資料隔離、停止條件及全部執行限制均不改。


## 18. PR #86 r2定案與具名共享配置研究（2026-10-18）

Claude對head b4e3deb1／tree435fc3e8給GO，CI #276 success後原樣合併main
`7bc202b586167ac2eb15a12a8846ec59e90d2a9f`，tree與核准版本相同。
Git committer UTC 2026-10-18 15:34:54／台北2026-10-18 23:34:54；契約此時定案，舊待審列保留為歷史。
ACT生效commit仍0c386716，本次不是activation或執行／formal權限擴張。

新增[X-C2-R3-SHARED-MVPD-v0.1](foundations/c2_r3_shared_mvpd_study_v0_1.md)，
Readout ID X-C2-R3-RELAY-READOUT-v0.1；同一契約介面與泛函，不換核、窗口或判準。
新稿補良定性及M／V／P／D的紙上證明，全部探索／待exact-head，不先升格或稱物理回訊。
EXP-0050本人申報、0051作者來源與合併前已有紙上策略推理的時間偏差，只追加於接觸帳§24；
不把具名文件合併後建立說成所有推理都在合併後，留待reviewer判斷。
原契約、r3／P0.2／P0.3、既有證明、formal／資料／執行限制與停止條件不改。


## 19. PR #87原樣合併與限定解析確認（2026-10-19；權限不變）

操作者於台北14:00:20／UTC06:00:20轉交Claude對head
`924c90c1bb89d887fd140d3795c6bec147c6f865`／tree
`e7d4c476e762d2b091c010e5f2d8a19269ed1233` 的exact-head GO。
CI #278 success後原樣squash為main `6cd3eb4386582eb80e528b631673b6b8aebca647`，
tree相同；Git committer UTC06:00:56／台北14:00:56。
[X-C2-R3-SHARED-MVPD-v0.1](foundations/c2_r3_shared_mvpd_study_v0_1.md)限定升格為
【已確認／定案共享配置雙段讀值（外加線性介面）的M、絕對V、P與單次判定D】；
物理詮釋、r3配對可識別性／穩定性與器件實現仍OPEN。

本人申報EXP-0054與作者同步scope EXP-0055只追加於接觸帳§26。
公開推送批准人是操作者，Claude只作預讀及後續複核；舊本地commit未公開，
不能把上傳檔比對說成外部直接驗證了本地tree；原時間偏差及reviewer不阻擋裁定並存。
本次不是activation，不改E0、生效SHA、formal、禁止資料／UNKNOWN、停止及回F條件。
沒有新研究選題、模型／窗口／權重／判準、新推導或任何科學執行授權。


## 20. PR #88定案、T2＋T3選題與只定問題（2026-10-19；權限不變）

操作者於台北14:46:13／UTC06:46:13轉交#88 GO；核准head
`bde2ca038b0170692048fc0ee04528b8f933e6cf`／tree
`06bae466a0c3b71551664c994a260fec63f51ef9`，CI #280 success後原樣squash為main
`b80ef2fd566ffabb43b5a77581087ef37938ebc7`，tree相同；
Git committer UTC06:47:32／台北14:47:32，不是新的activation。

操作者另於 **2026-10-19台北14:44／UTC06:44** 選路線圖T2＋T3，
只知分鐘不補秒；採Claude方向建議，操作者為決定人，選題早於#88合併。
C2暫停新增研究，三項既有校準確認與全部物理／r3 OPEN保留。
新增[只定問題契約](foundations/t2_t3_problem_contract_v0_1.md)，
Problem IDs X-T2-MATTER-GEOMETRY-P0.1、X-T3-SECTOR-SPINOR-P0.1，
新model ID NONE，各有六欄；沒有K／作用量／operator構造或新推導。
原文文獻只作作用域核對，不採用其構造、不擴張為L0湧現或formal資格。

接觸帳§27逐字追加EXP-0056與0058、0059作者scope，0057保留上一則方向建議待本人原句；
未取得全文不代填，未宣稱全申報已齊。契約須exact-head GO、原樣合併，
且0057原句與來源審查完成後，才開始具名紙上研究。
本次不改E0／生效SHA、formal、禁止資料／UNKNOWN、停止／回F及全部執行限制。


## 21. PR #89定案與T2／T3具名紙上審計（2026-10-19；權限不變）

#89 r2 head `0f56e951`／tree `3ec33536` 獲exact-head GO，CI #283成功後原樣合併
main `cae0f69e24e3ca0bcf4820deaa284efec5749819`，tree相同；
UTC12:48:54／台北20:48:54。EXP-0057在原ID補齊並獲增量GO，契約blob434e85fc保留。
完成三條件與tree核對後才開始兩份獨立具名研究：
[T2總量審計](foundations/t2_class_sum_audit_v0_1.md)、
[T3 sector能力](foundations/t3_sector_capability_audit_v0_1.md)。
本條只登記【探索／待exact-head】紙上推導，不將任一新結論升格。
T2實際class／分母與物質機制、T3一般intrinsic spinor／L-FIN／動力學仍OPEN。
EXP-0062逐字記Claude本輪增量申報，0063記作者來源／原文／推導範圍。
不構造K、作用量、動力／傳播算子或mass law；新model ID NONE。
C2暫停與既有限定結果／全部OPEN保留，ACT-X-0001仍以0c386716生效且僅紙上；
本條不重新activation、不改E0／formal／item7／8／6a-E／Freeze-1a，
亦不授權科學執行、seed、主機、量測／receipt或任何禁止資料回流。


## 22. PR #90原樣合併與T2／T3限定解析確認（2026-10-19；權限不變）

#90 exact head81f1a260／treebc579c93獲Claude GO，CI #285 run39257616818與
job118076754933在同一head success後原樣合併main
`a5f584a679911f13eb3e4a1909407856e203d39d`，tree相同，UTC15:42:54／台北23:42:54。
[T2總量審計](foundations/t2_class_sum_audit_v0_1.md)限定確認measure換算及條件式相消／改善式；
一般F的充分上界不升格為必要且充分定理。
[T3能力審計](foundations/t3_sector_capability_audit_v0_1.md)限定確認§6分格no-go與「需外加」判定，
不擴張為所有intrinsic spinor都不可能；物理詮釋與既有OPEN保留。
只改兩稿狀態／§1及追加複核紀錄，證明／矩陣與契約不改；
STATUS記T2契約§4.5提問方向已由研究§4.2釐清，不修改定案契約。
EXP-0064逐字保留本人申報，0065記作者只合併／紀錄scope；沒有新研究題、推導或構造。
ACT-X-0001仍以0c386716生效且僅紙上，C2暫停與原確認／OPEN保留；
本條不activation、不改E0或formal／item7／8／6a-E／Freeze-1a、UNKNOWN與禁止資料隔離，
不授權seed／主機／量測／receipt或其他科學執行。


## 23. T6問題契約登記（2026-10-20；權限不變）

操作者於台北11:00／UTC03:00選T6，採Claude建議，由GPT起草
[只定問題契約](foundations/t6_quantum_necessity_problem_contract_v0_1.md)。
Problem ID X-T6-QUANTUM-NECESSITY-P0.1，model ID NONE，限1+1 massless two-sector路徑。
只交六欄、型別／來源與全OPEN義務表、待證問題及文獻範圍，不構造K／state／pairing。
C9／C10的正式criterion、test space／projector／evaluator形式或實例本次皆不選、不改；
原文讀取不構成formal mapping或Freeze交付物。日後若要用結果選formal判準，
先停止回用／記曝光，再按§5及原正式協定另案處理，換seed不能補救。
從8fa27315接續保留0066／0067，0068方向建議申報保留待原句、0069本輪原句及0070作者scope只追加。
來源缺項解除、本契約exact-head GO及原樣合併前，不開始具名T6研究推導。
本條不activation、不改E0／formal／item7／8／6a-E／Freeze-1a或UNKNOWN／禁止資料隔離，
C2暫停及T2／T3限定確認與物理OPEN保留，亦不授權任何科學執行／seed／主機／量測／receipt。


## 24. T6 r1退回與r2依據隔離（2026-10-20；權限不變）

#92 r1 head aeca9033／tree530a7d9f暫不GO，原版與退回理由保留。
T6契約r2點名§5.2.1(v)／D.1第8項：探索結果即使合併／寫入STATUS，在另案handoff、
曝光對應與合資格審查完成前，不構成該條可用的既有STATUS或數學必要條件依據，
不能完成路徑A聲明；原文讀取不是路徑B mapping，不提升原文現有資格。
STATUS標「探索軌，不具 §5.2.1(v) 依據資格」，不改acceptance或其他formal檔案。
0068本人原句已在原保留ID逐字補齊，舊待補行保留；0071本人複核與0072作者scope只追加。
r2仍待新exact-head增量GO與原樣合併，不開始具名研究；QN／QO及model ID NONE不變。
本條不activation、不修改formal規格或其他獨立依據的資格；E0／全部禁止資料／UNKNOWN、
C2暫停與T2／T3限定確認／OPEN、item7／8／6a-E／Freeze-1a及執行限制不變。


## 25. T6契約原樣合併與具名研究待審（UTC2026-10-20／台北2026-10-21；權限不變）

#92 r2 exact head ada4b412／tree12634a4a取得增量GO、CI #290全步成功後，
原樣合併main `865d74a37960a76e1585ec5065ff21ff76395e2d`，tree與GO相同；
UTC17:14:49／台北次日01:14:49。契約blob ce332f5f保留，三項開始條件核對後才開始本輪推導。
新增[具名T6義務審計](foundations/t6_quantum_obligation_audit_v0_1.md)，只交條件式代數證明與QO資料來源表，
全部待exact-head獨立複核，model ID NONE。總CAR form若有負方向可排除正state，
但實際Green／adjoint／pairing到總form的對接未交付，不構成本專案quantum判決。
0073本人原句與0074作者scope只追加；原文閱讀／已知提示來源與停止點均已披露。
探索軌，不具 §5.2.1(v) 依據資格；不得以STATUS或必要條件名義完成D.1第8項A，
讀原文亦非B mapping，轉用仍須另案handoff／曝光／合資格審查。
本條不activation、不改E0或formal／item7／8／6a-E／Freeze-1a，不授權任何科學執行。
C2暫停、T2／T3限定確認、全部OPEN與UNKNOWN／禁止資料隔離不變。


## PR #93限定解析複核與合併封存（2026-10-21；只追加）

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

EXP-0075逐字收錄reviewer本人申報；EXP-0076記本輪作者接續範圍。


## KQ r3量詞／非平凡性／反修補與canonical整合（2026-10-22；只追加）

#94經CI #294與exact-head GO後原樣合併main7f782bb6，treee6eb52f6與核准一致；
Git committer UTC2026-10-21 20:07:11／台北2026-10-22 04:07:11。
#95 r2 aa43fb2c／8fa9ccff需修訂；r3修X-KQ-1P1-P0.1的全D1自然性／逐P量詞、
跨N規則、局部order predicate要求與四項探索非平凡性、form不得依正負譜修補及同源state規則。
D1含單點，不能以豁免退化輸入維持全域成功；局部結果先列order predicate，不另選工作域。
探索定義不作formal criterion，A／B及§5.2.1(v)隔離原樣。
接觸帳§36已逐字整合EXP-0077–0079及Claude本人原句0080，0081記作者r3範圍；
兩份補充檔既有內容保留原樣；權威登記以canonical本節為準。本r3尚待增量exact-head複核與原樣合併，
model ID NONE，沒有K／state／pairing選擇或推導、數值／符號診斷或科學執行。
定案T6契約／研究、acceptance／所有formal、程式／tests／CI不改；E0、item7／8、
6a-E／Freeze-1a、UNKNOWN與禁止資料隔離不變。


## KQ r4工作域與canonical補漏整合（2026-10-22；只追加）

#95 r3 5d060cb1／d71d6bc1仍未GO，CI #297 success；本r4依reviewer最小條件事前固定
D_KQ={P∈D1:至少兩個strict comparable pairs}，補全序鏈的非空／無界性證明。
§4.1只同步工作域量詞，四項探索最低要求及反補洞規則不改；全D1退化不可能性
記為已知作用域事實，不作研究成果。沒有K／state／pairing／ansatz／策略或科學執行。
本版本把#96已核對追加內容及漏掉的§36開頭授權原句整合進canonical接觸帳，
0077–0081保留，0082逐字收錄Claude本輪申報，0083記GPT r4範圍；補充檔／研究稿原樣。
#96只作核對紀錄，patch檔不合併。完整blob發布仍待操作者明確授權；本地整合不算
main登記或開始構造。待#95 r4的GO、必要CI、原樣main合併與tree核對後才可依契約進行。
formal／E0、§5.2.1(v)及A／B隔離、6a-E／Freeze-1a與UNKNOWN／禁止資料限制不變。


## PR #95 r4 GO收件與構造前本人申報（2026-10-22；只追加）

操作者轉交#95 r4 exact-head9517c4b3／tree16bb788a的GO，CI #298
run39713083804 success。接觸帳§38逐字追加Claude本人申報EXP-0084，
EXP-0085記GPT本輪核對／轉ready被自動核准審查拒絕與本地紀錄範圍。
受審r4已有0077–0083，main7f782bb6仍止於0076；本地追加不算main已登記。
#95保持draft，未合併，沒有merge tree可核對；待操作者明確解除原draft／不合併限制。
本commit只有三帳追加，保留完整byte-prefix，不改契約、STATUS／README、研究稿、
補充、formal、程式、測試或CI。未選K／state／pairing，未開始構造或證明策略，
無新科學執行；既有integrity與文字／Git核對僅作repo檢查。後續須先核對#95原樣合併tree，
再銜接本紀錄，不能倒填研究開始時間。探索軌／§5.2.1(v)、E0、A／B及既有資料隔離不變。


## PR #97 r2：其後授權／#95合併與構造前申報追溯（2026-10-23；只追加）

**其後事實：授權、原樣合併與紀錄位置。**

操作者明確授權原句（節錄）：

> **授權（操作者）**：我解除先前對 #95 設下的「保持 draft、不合併」限制，並授權以下動作：

授權日期依本對話當時的Asia/Taipei日期為2026-10-22；原訊息未提供時分秒，
故只記日期，不以工具執行或Git committer時間倒填授權時間。授權發生在下述合併之前。
授權範圍僅三個動作：①核對#95完整head、tree及該head的CI #298成功；
②轉ready，以expected head9517c4b3原樣squash至main；③核對merge tree並回報main SHA。
原授權亦明列head變動即停止，EXP-0084紀錄不在該次合併授權內、須另行推送與複核，
且0084完成canonical登記並經複核前不得開始構造。此處不擴張該授權。

GitHub紀錄確認CI #298（run39713083804）在完整head
`9517c4b35d8593335ce80c7b699a2f2573c77954`上completed／success。
#95依此expected head轉ready後原樣squash合併為main
`3387d73241876edd8ed79e26cf6149bbf118cd0d`，唯一parent
`7f782bb64ad30abd42032b3a82e476fd409607a6`；merge tree
`16bb788a45924e3b257a845a18eaeabc7179ac53`與核准r4 tree完全一致。
Git committer為GitHub，時間2026-10-22T12:31:30Z，
即2026-10-22 20:31:30 Asia/Taipei；這是合併時間，不是授權或研究開始時間。
契約X-KQ-1P1-P0.1及EXP-0077–0083由此進入main。

原紀錄6f62c417的寫作基線是合併前r4，保留該內容後重接到上述合併後main，
本地重接head07c5bb36；操作者另以「同意授權」同意將三帳既有公開原文＋
限定追加以完整Git blob推到新分支並建立draft PR，不合併、不開始構造。
API發布的#97 r1 head為`3a98ee3890eb609c20b4f2fc21f6a5cafec12516`，
tree `ce381af343c17f8fc033de28f10428c28d4a90b3`，唯一parent就是main3387d732；
其tree與原紀錄相同，main→r1 patch SHA-256為
`c7c34267695153e4c6280ca44936c7fbfc2b0a90b3bb5be60697b90356f65de2`。
因此上文「#95保持draft／未合併」「main7f782bb6仍止於0076」及
「不能聲稱構造開始條件已滿足」只記原紀錄寫作當時的狀態，不代表此後現況。
本r2追加這條時序鏈，不修改、覆蓋或倒填那些原句，也不改寫任何上游commit。

目前#95合併與tree核對已完成；#97 r1的CI #300（run39803777138）success，
但reviewer要求本r2補充後再作增量複核，故#97及0084尚未完成GO／原樣合併／tree核對。
在#97最終exact-head GO、必要CI、原樣合併並核對tree之前，
不宣稱構造開始條件全部完成，也不開始任何K／Green／state／pairing選擇、證明策略或構造推導。

接觸帳§39逐字追加EXP-0086（Claude #95合併後核對）與0087（Claude #97 r1複核），
EXP-0088記作者本輪來源／發布及只追加範圍。0084原句與三帳既有文字完整保留，
其他檔案不改；探索軌不具§5.2.1(v)依據資格，E0、A／B及全部既有資料隔離不變。


## #97合併後接續：首份KQ交付的先行紀錄（2026-10-23；只追加）

#97 exact-head451044ed經GO、CI #301及操作者同意授權，原樣squash main1ac30ceb，
tree3350d8bd與核准相同，parent3387d732；Git時間UTC02:27:57／台北10:27:57。
#94／#95／#97追溯及0077–0088 canonical整合已完成。
採用「只涉紀錄PR的reviewer申報隨下一份交付追加，不再形成遞迴開始門檻」的程序規則；
不放寬科學接觸、來源、契約、UNKNOWN或新增physical primitive的停止條件。
本分支第一commit在接觸帳§40逐字登記EXP-0089／0090，0091披露作者接續與少量內部
紙上預想；不宣稱盲預註冊。後續先版本化固定試作規則再寫完整證明，所有失敗保留。
三帳只追加，主契約與其固定工作域／四項非平凡性／反補洞條款及formal不改。
探索軌不具§5.2.1(v)依據資格；E0、A／B、6a-E／Freeze-1a及原資料隔離不變。


## X-KQ-OP-01首次紙上試作：失敗保留、待逐式複核（2026-10-23；只追加）

首次交付第一commit逐字收EXP-0089／0090，0091披露開始來源與內部預想；
其後獨立commit固定OP-01規則，再交完整研究稿；0092申報實際新讀文字／模型選擇與失敗。
工作域D_KQ、契約§4.1／4.2與停止條款不改。試作K=I+Z⊗I+Z²⊗J有同源retarded inverse，
(a)傳播、(c)無統一Hasse-hop cutoff成立，但(b)在三葉star失敗；固定ordinary-adjoint
CAR prescription有負方向，不能有正state，(d)前提不成立。主問題未完成，結果待複核。
G_swap限定障礙只及honest global二維fiber保留natural swap的明文類，不擴成所有K／spinor不可能。
規則§7只追加L0/L1分類更正，不改既有數學規則。失敗不補洞，不縮工作域，不另給新primitive。
三帳只追加、目前狀態同步；已定案契約、T3／T6、acceptance／formal、程式與科學資料皆不改。
無模型／symbolic／toy執行、RNG或producer；所有推理在紙上。探索軌不具§5.2.1(v)依據資格，
E0、A／B及全部既有資料隔離不變。本分支保持draft、不合併。


## PR #98 r2：公開版本證據與發布追溯補充（2026-10-24；只追加）

**本地checkpoint與公開commit的對照、可查核範圍。**

| 本地checkpoint（作者保留） | 所報tree | 公開可抓取commit | 公開tree |
| :--- | :--- | :--- | :--- |
| eeb5ea6d1e46cb227890a5aa1ff6dd43fe01c3db | 6a4858d0851d8065817b12a924034c0eae64acd4 | a01c4ea6103306335e4c48c5f36972276c09352b | 6a4858d0851d8065817b12a924034c0eae64acd4 |
| 1bd15a5ef57d1f60906cf9b0d619f9980f92770f | eb594400860abcf1399432a006126b6db7ae97cb | e30d9bd9eb970295786748463b5573b72cb3a7c1 | eb594400860abcf1399432a006126b6db7ae97cb |
| ac83c4e666a26dcc1df99523001c2a97c0eee4bd | 0f7e1e4e6c72d51fff34d5b5926904ba3430a3e8 | 8176f9848ba892119f757c2b2d6414c1d7871d46 | 0f7e1e4e6c72d51fff34d5b5926904ba3430a3e8 |

這是API發布後的內容對照，不是同一個commit物件。作者本地可見上述checkpoint；
reviewer向公開repo抓取eeb5ea6d與1bd15a5e失敗（not our ref），因此這兩個本地SHA
**不能作公開可查核的承重證據**。表中本地身分／對應是作者披露，不能代替取得那些物件的獨立查核。

公開可查的鏈是main1ac30ceb → a01c4ea6 → e30d9bd9 → 8176f984：
a01只追加紀錄，e30包含固定規格§1–6，8176才包含研究稿，且在規格末尾只追加§7。
公開Git證據只證明這個commit層面的先後順序與各版內容，不獨立證明作者私下何時思考、
看到或預期科學輸出，更不能證明「看任何輸出之前」的盲固定。原文的規格先固定說法
只按此公開版本化順序理解；超出它的本地時序／內部思考僅為作者申報。
EXP-0091已披露固定規格前的零對角／對稱性風險預想，本追加不提高其證據等級或盲性資格。
不以API commit時間倒填研究開始或內部規則選定時間；本地SHA、原句與數學全文均保留。

**EXP-0092發布補記的其後事實（不改原句）。**

操作者推送授權原句（節錄）：「同意授權」。授權日期為2026-10-23 Asia/Taipei；
原訊息未提供時分秒，不用API或Git時間補填。該答覆針對已核對patch
`e50617c29594b5dd0d631cbef37081effae522d5fb143e43a3c6345aa846086e`的七個檔案，
允許把既有公開原文＋限定增量以完整Git blob回傳dr17414/lightspeed-fundamental-theory，
包括規則檔已寫成的K／pairing／CAR prescription／G_swap與研究稿推導及失敗證明，
連同其餘五份紀錄／狀態檔，只建draft PR，不合併、不新增構造。
這裡範圍是授權上下文的轉述，不把助手所擬條文冒充操作者的逐字原句。

其後發布完成：分支 `docs/kq-op01-first-paper`，draft PR
https://github.com/dr17414/lightspeed-fundamental-theory/pull/98 。
三個公開commit及tree逐一如上表，parent鏈由main1ac30ceb起，沒有改寫上游歷史。
r1 head8176f984／tree0f7e1e4e；main→r1的完整patch SHA-256為
`e50617c29594b5dd0d631cbef37081effae522d5fb143e43a3c6345aa846086e`，
遠端重新fetch後的patch與當時核准本地版逐位元組一致。CI #303（run39979065472）
在該head上success；這是repo回歸，不是新科學執行。
上文「尚未建立遠端commit／分支／PR」只記首次阻擋當時，並非其後的r1發布現況。
#98仍未GO／合併；main仍1ac30ceb，本r2只是追加追溯紀錄，不新增構造或更改已核數學。

ACT blob `65496ad5ec59acaf57adaf18276b1fcc0fef4085`最初僅被建立、未掛接時，
該次create-blob動作沒有改動任何tree、commit或ref；不影響當時main。
其後依核准內容發布時，a01c4ea6與e30d9bd9的ACT路徑合法引用同一blob，
所以不能把「當時未掛接」擴成「此blob永遠未在tree出現」。r1最終8176f984的ACT blob
是 `c98d5904728816433f51226d03e71e565b35c6d9`；main1ac30ceb的ACT blob仍是
`ff7ca60320ddae34c0d2e524cdcd6a676d3b6b1d`。單獨blob建立與後續明確tree引用分帳，
沒有隱藏或未核准的tree變更；既有七檔範圍及patch hash不因此改變。

接觸帳§42逐字登記Claude本輪EXP-0093，0094為作者僅追加的追溯範圍。
本r2只追加規格／研究稿§8及三帳，所有r1原文作完整byte-prefix；數學與其餘檔案不改。
#98未GO／未合併，不開始新構造或conditional契約；探索軌不具§5.2.1(v)依據資格，
formal／E0、A／B及全部既有資料隔離不變。


## #98原樣合併與conditional問題起草（2026-10-25；只追加）

操作者「同意授權」後，#98 head ae8d0d3b經GO及CI #304 success，expected-head原樣squash
為main be55a80a8bbc80f1d5d371ada9c081f78789e094，tree6b9cf7d3與核准相同，parent1ac30ceb。
Git committer UTC2026-10-24 17:09:47／台北2026-10-25 01:09:47；不是授權或研究開始時間。
OP-01封存失敗及限定障礙，原始輸入主問題仍OPEN；停止該題新增試作，另立conditional契約。
接觸帳§43逐字登EXP-0095，0096記操作者／Claude方向、兩篇原文的有限實讀與起草範圍。
新題擬固定外加preferred時間序L與跨尺寸固定二維Hermitian參考資料，底層不縮D_KQ，
對所有合規L量化；不以primitive補正譜，不假裝兩側障礙已解除。只定問題、無新model／K／state。
conditional構造須待新契約GO、必要CI、原樣合併與tree核對；formal／E0及全部資料隔離不變。
本稿不具§5.2.1(v)依據資格，不提高OP-01或文獻承重資格；無新科學執行。


## PR #99 r2：限定時間序讀取與同源CAR條件（2026-10-26；只追加）

r1公開鏈main be55a80a → 1fa6ce70（紀錄）→ 40e14003（契約），treeb440dec3；
main→r1 patch SHA-256為fcbb4a03a1259ac091f49e0f2d26bcf5e81a1c2b00bba709128d6ee0ada1d84c。
CI #306（run40188991114）在r1 completed／success，#99仍draft且未合併，main仍be55a80a。
操作者轉交Claude「需修訂（r2）」；本輪只改conditional契約§4、§5.3、§6(b)，不動其他文件。
接觸帳§44逐字追加EXP-0097，0098登作者修約／來源及未開始構造的範圍。
選(ii)：明列L只能透過區間外類空事件的order型別／pre-between-post位置count固定線性和進入K，
跨P／N固定matrix family，禁止任意rank算術、非線性count處理與逐P調整；不選具體係數或K。
事件自然性不足及區間型別star觀察標為reviewer提示，承重使用前須另補完整假設／證明。
總form須有事前宣告A=F(G_R,G_A;Ξ)及同一K的依賴／代數識別證據，不能以獨立δ-CAR補洞。
不預判新限制足夠；D_Ξ及全部L量詞、§6(a)(c)(d)、primitive型別與停止條件不改。
三帳完整保留r1及main的byte-prefix；README／STATUS、原契約、OP-01及formal全不改。
新model ID NONE；r2尚待exact-head增量複核，保持draft、不合併、不開始conditional構造。
探索軌不具§5.2.1(v)依據資格；formal／E0、A／B及全部資料隔離不變。無新科學執行。


## PR #99 r3：整條下游鏈的時間序依賴限制（2026-10-26；只追加）

r2 head a33cb211b65bcc9a712e7479096233624edb5090／tree0b2fc8c6e7f57feb5ddbcd79fb6399b8866bb64c，
parent為r1 40e14003；r1→r2 patch SHA-256為
051c20bf83ddfccb6238c9c35162232b5ed93a68d6d4a448b260d702e953a85c，遠端與驗證版相同。
CI #307（run40217430617）在r2 success；#99仍draft且未合併，main仍be55a80a。
操作者轉交r2「需修訂（r3）」；接觸帳§45逐字追加EXP-0099，0100登作者修約範圍，下一ID0101。
只新增契約§4.5及§5.3兩行限制：選(i)的更窄子類，下游不直接讀L或重取時間序統計，
只經合規K／Green／同鏈物件承接影響。逐規則列合法上游與factorization，禁止解碼排名／count
後作奇偶、模數、查表、非線性門檻、特徵乘積或係數選擇；合法代數運算仍須逐式交型別／用途。
Ξ記號不能藏直接L入口；變更任何下游依賴類須在新構造前修約、重新exact-head複核。
既有§4.4、M_τσ值、§6與原域／量詞不改；不選K、F、pairing、state或證明策略，不預判存在性。
三帳在r2及main的byte-prefix保持不變；README／STATUS、原契約、OP-01及formal均不改。
保持draft、不合併；r3須GO、必要CI、原樣合併與tree核對後才可開始conditional構造。
新model ID NONE；探索軌不具§5.2.1(v)依據資格，formal／E0、A／B與全部隔離不變，無新科學執行。


## #99合併後與conditional首份交付的紀錄起點（2026-10-28；只追加）

#99經r3 GO、CI #308成功及操作者2026-10-27「同意授權」，expected-head7fbc53d3原樣squash
為main5e5e819ff76cedac84b1be9c20cac5eb1a047842，treee925b0e4be083478f0372b98994e9b837d45ab53，
唯一parent be55a80a；Git committer台北2026-10-27 13:37:57，不作授權或研究開始時間。
操作者轉交合併後核對及分段交付建議；契約§1的GO／CI／原樣合併／tree與登記條件已齊。
本分支第一commit只追加三帳，接觸帳§46逐字登記EXP-0101／0102，下一ID0103。
下一獨立規格commit須先固定全部規則、來源與預想，再有研究輸出；Git只證版本順序，不證盲性。
尚未推送；後續交付須操作者核准具體payload，保持draft，不以本紀錄授權合併。
探索軌不具§5.2.1(v)依據資格；formal／E0及全部既有隔離不變，無科學程式執行。


## CF-01 v0.1獨立規格（2026-10-28；只追加）

第一commit已先逐字登EXP-0101／0102；本第二commit新增CF-01獨立規格並追加作者EXP-0103。
基線main5e5e819f／treee925b0e4；conditional契約§1開始條件已滿足，僅進行E0範圍紙上X-C。
K^ord、七個實際允許M格、全部§4.5分解、CAR／state trial及counterfactual比較類均固定，
不縮D_Ξ、不另給primitive；ordinary-adjoint前提表明列已預想而待正式證明的判定。
作者已腦中預算sector分情形及η-adjoint／零對角風險，來源包括OP-01與reviewer提示；
不稱盲或fresh，Git只證文件版本順序。此commit沒有研究稿、沒有科學程式執行。
規格固定後失敗原樣保存，不在同版改K、pairing、F、state或domain補洞。
主契約、formal及其他歷史內容不改；尚未推送，探索軌不具§5.2.1(v)依據資格，全部隔離不變。


## CF-01紙上研究與固定橋接失敗（2026-10-28；只追加）

先有紀錄commit、獨立規格commit，後有本研究稿；規格完整不改，接觸帳§48追加EXP-0104。
所有P∈D_KQ、全部合規L下，inverse／自然性及契約§6(a)(b)(c)成立，sector span恰2。
固定η-adjoint因[K,H]=0退回ordinary；C Hermitian、同鏈恆等式與F非恆定成立，仍有零對角／負方向，
故(d)與任意正歸一state均失敗，Wick trial二階即停止，不稱已完成高階state。
G_η限定類障礙明列全部假設，不排除其他F／Hermitian diagonal前提之外的類，不擴為全面不可能。
CF-01停止，失敗原樣保留；conditional與原始輸入主問題均OPEN，沒有新增primitive或補洞。
本階段新增研究稿、三帳追加、README／STATUS只改目前狀態；主契約及其他歷史檔不改。
作者已有規格前腦中預想與reviewer提示，非盲研究；紙上代數不是科學程式執行。
本地交付供操作者核准具體payload後推draft，尚待獨立exact-head逐式複核，不自行推送／合併。
探索軌不具§5.2.1(v)依據資格；formal／E0、A／B及全部資料隔離不變。


本地既有回歸：CI指定Python3.12.13／依賴pin的uv隔離環境，556 passed、5 warnings；
integrity及diff --check通過，七檔／prefix／原句／規格保全／目前狀態段範圍核對通過。
這不取代exact-head獨立數學複核，沒有新增科學執行或scientific PASS。


## #100封存與有界文獻盤點起點（2026-10-28；只追加）

#100經GO及CI #310同head重跑成功（556 passed、5 warnings），操作者授權原樣squash，
main74b012db50ee1d7ac3e4288284ff3a28686a3cf2／tree81c0105a10186352bfe36d2a0f8e05589c01c9ee，
parent5e5e819f；Git committer台北2026-10-28 17:24:45，不作授權或盤點開始時間。
操作者選題紀錄2026-10-28 17:39台北：先做有界量子橋接文獻盤點，暫不開CF-02。
本分支第一commit僅追加三帳，接觸帳§49逐字登EXP-0105／0106／0107；下一ID0108。
盤點不是構造或新契約，不能直接選CF-02規則；引用實讀範圍與證據等級另行記帳。
兩主問題OPEN，不升格sector成physical spin；探索軌不具§5.2.1(v)資格，formal／E0及全部隔離不變。


## KQ量子橋接有界文獻盤點交付（2026-10-28；只追加）

基線main74b012db／tree81c0105a；#100已GO、CI成功及原樣合併，CF-01限定失敗正式保存。
前commit已逐字登EXP-0105–0107；本階段接觸帳§50追加EXP-0108與S1–S15完整選讀範圍、
未讀／取用失敗及搜尋片段披露。新增docs/foundations/kq_quantum_bridge_literature_inventory_2026_10_28.md，
逐項附版本／章節／式號及原文明確陳述／作者推論／未查到，附新穎性初對照與Ξ來源分類。
finite inverse／domain、transpose／formal dual、scalar CCR／fermion CAR、總form／covariance及
kinematic CAR／unitary分帳；不把Johnston tentative、Noldus ghosts或continuum FP當本題正state解答。
沒有選CF-02、改契約或新證明，無數值／符號／RNG／撒點／producer／raw／sealed科學執行。
本交付六檔：新盤點稿、三帳追加、README／STATUS只換目前狀態段；其他歷史文件與formal皆不改。
兩主問題OPEN；sector span不是physical spin。探索軌不具§5.2.1(v)資格，全部隔離不變。
本地準備不冒充已發布；後續任何公開傳輸依操作者限定payload授權，draft exact-head由reviewer抽查原文。


本地交付驗證完成（2026-10-28）：CI指定Python3.12.13與numpy2.3.5／scipy1.17.0／
threadpoolctl3.6.0／pytest9.1.1／mpmath1.4.1的uv隔離環境跑既有tests：556 passed、5 warnings，
119.34s。這是既有回歸（含其原有數值測試），不是新文獻模型／符號／數值驗算，未改程式或tests。
integrity、diff --check、六檔範圍、三帳相對main及第一commit的逐位元組prefix、0105–0107原句、
0105–0108唯一ID、README／STATUS只動目前段及新增稿相對連結檢查通過。
這些檢查不證原文引用／分類正確，也不取代reviewer自行讀原文抽查。


## #101封存與T1–CF-01公開階段總結的先行紀錄（2026-10-30；只追加）

#101在核准head9b01f658經GO、CI #312 success及操作者授權，原樣squash為main7c4b5d3a098d7d4952bdcbb111575ebf21fc1ace，
merge tree41ae5e19fecdbd2f4f29166812a3c2c0328a5f18，parent74b012db；Git committer台北2026-10-30 01:48:22，非授權時間。
操作者選題時間依轉交紀錄為台北01:49；起草前已選英文主文＋中文摘要。
第一commit僅三帳追加，接觸帳§51逐字登EXP-0109–0111，並記S2／S7的reviewer取用被截斷、未獨立核實，
以及S4版本號未獨立確認的閱讀上限；不新讀原文補洞。下一ID0112。
總結將只對回已合併稿與#101分類，不新研究、不升格、不改契約／研究稿；兩主問題、G0-B／G0-C及formal維持原狀。
探索軌不具§5.2.1(v)資格，全部隔離不變；本commit沒有主文，發布須操作者另核准具體payload，保持draft。


## T1–CF-01公開閱讀版階段總結（2026-10-30；只追加）

第一commit僅三帳追加，先逐字登EXP-0109–0111與S2／S7抽查未核實限制；本階段追加作者0112（§52），
新增docs/foundations/t1_cf01_public_stage_summary_2026_10_30.md，英文主文＋中文摘要已由操作者確認。
基線main7c4b5d3a／tree41ae5e19；來源表列13份既有稿章節、分析進main SHA與後續scope/review紀錄。
只重編T1–B6、C2三線、T2／T3／T6、OP-01／CF-01；C2全帶外加Minkowski／Poisson前提，
no-go保留限定類，novelty沿#101且未涵蓋者記未查，S2／S7引用不冒充reviewer獨立核實。
獨立未完成節及專家問題／AI協作方法均只沿既有稿；不產生新結論或新研究路線選擇。
本交付六檔：新Markdown、README目前研究重點只加一行、STATUS只換目前段、三帳只追加。
兩KQ主問題、G0-B／G0-C與formal不改；6a-E PREREGISTRATION-INCOMPLETE、Freeze-1a PENDING、
item7不可ADOPT／item8 OPEN；探索軌不具§5.2.1(v)資格，全部隔離不變。
沒有新推導／外部文獻閱讀／數值或符號科學計算／RNG／撒點／producer／raw／sealed。
只作文件與Git核對，總結待exact-head逐條複核；本地限定payload待操作者另授權推draft，不自行合併。


本地文件驗證完成（2026-10-30）：integrity與diff --check通過；第一commit僅三帳、新主文在其後，
六檔範圍、三帳相對main及第一commit的完整byte-prefix、0109–0111原句及0109–0112唯一ID、
README單行新增、STATUS只換目前段、13項來源文件逐位元不變、合併SHA ancestry與本地連結均核對。
本輪是Markdown整理，沒有更動程式／測試，未重跑既有pytest，亦未作新科學執行；
基線CI #312已成功的事實不冒稱為本總結的新head測試結果。文件檢查不取代scope／文獻的獨立複核。


## #102封存、逐字性／scope補記與P0.2起點（2026-11-02；只追加）

#102經GO、同head CI #314 success及操作者授權，原樣合併main950c4ea6d80a0525d3e61ff42046d9f5376b690b，
tree2ac1013de219d1a1a857d7772caffd27cad98c64，parent7c4b5d3a；Git committer台北2026-11-02 00:37:45。
操作者選題時間依轉交記錄為台北16:49，另立X-KQ-COND-TA-P0.2（a′初值結構與守恆型正性），本輪只定問題。
第一commit僅三帳追加；接觸帳§53逐字登EXP-0113–0115，說明0109多收的Markdown反斜線、
補記0c386716對T1／B2B5／B3B4／B4B6四稿的權限標頭，保留舊文字。下一ID0116。
reviewer的(a)→(a′)推理作已見提示披露，不作已證的fermion取商／正性定理；P0.1及CF-01原樣保留。
操作者已允許後續指定範圍直接執行，exact-head／契約開始與停止條件及對外聯絡限制不因此放寬。
兩KQ主問題與formal／E0、A／B、UNKNOWN隔離不變；探索軌不具§5.2.1(v)資格，無構造或科學執行。


## P0.2初值／守恆型正性問題契約（2026-11-02；只追加）

先行三帳commit已登EXP-0113–0115及兩項補記；本階段新增X-KQ-COND-TA-P0.2問題契約，作者0116見§54。
B結構／初值positive pairing是明列新增資料；I與可換trace C分帳，正性按構造不算成果，
守恆／microcausality／Green獨立識別可失敗，active K的(a)–(c)保留，(d)明示與初值規模相連的改題。
契約GO合併後仍須β／合法面／Φ的獨立B登記取得GO合併，再有K規格及研究；本輪不選β或K，不寫構造。
B不另讀L，P0.1時間序限制保留；S8的先給空間模式CAR與全事件δ-CAR禁令分開敘述。
六檔：新契約、三帳追加、README／STATUS目前段；P0.1／CF-01／總結與其他歷史／formal全部保全。
操作者後續指定scope可直接執行，draft發布仍不代替問題／資料GO；無新外部原文／科學執行。
探索軌不具§5.2.1(v)資格，兩舊主問題及formal／E0、A／B、UNKNOWN隔離與全部OPEN維持。


本地文件驗證（2026-11-02）：integrity、diff --check、六檔範圍、先行commit只有三帳、
三帳相對main及先行commit的完整byte-prefix、0113–0115原句／0113–0116唯一ID、
README／STATUS只換目前段、相對連結及P0.1／CF-01／舊總結等來源逐位元不變均通過。
本輪未改程式／tests，未重跑pytest、未作科學執行；基線CI #314的成功不冒稱本新head測試結果。
這些是文件與Git檢查，不是P0.2可行性或數學論證的獨立複核。


## #103原樣合併與β登記先行紀錄（2026-11-03；只追加）

#103經exact-head GO及CI #316同head成功，依持續授權原樣合併main
fe24bf3181c8561cd447d066d89032eb97e6574e，tree57530e315914bffc400e1451e290b8b269b135da，
唯一parent950c4ea6；Git committer台北2026-11-03 00:44:28，不作授權／選題時間。
第一commit僅三帳追加，EXP-0117、0118逐字見接觸帳§55；三項reviewer提示已見、不作盲推導。
P0.2問題門檻已滿足，下一道是β獨立資料登記；其GO／合併／tree核對前不固定K或下游規格。
舊契約／研究稿及formal不改；探索軌不具§5.2.1(v)資格，全部隔離不變。下一ID0119。


## B-01 v0.1：β獨立資料登記待審（2026-11-03；只追加）

第一commit僅三帳逐字追加EXP-0117／0118；第二commit交B資料，作者EXP-0119見接觸帳§56。
B₀=minimal、合法C為同基數全極大鏈橫截反鏈；全域集合條件、實際容量、Φ與無界witness、
自然性及不可比對覆蓋均給紙上證明／分類。三項reviewer提示與曾考慮的反鏈類別照實披露。
本輪只交B，不交K或任何K輸出，不選下游規則；資料GO／原樣合併／tree核對前不固定K。
六檔：新B登記、三帳只追加、README／STATUS只換目前段；舊契約／研究稿／formal保全。
無新原文／科學執行，未本地重跑pytest；探索軌不具§5.2.1(v)資格，全部隔離不變。
下一ID0120；本地準備文字不作永久未發布聲明，以公開PR核對其後發布事實。


## #104原樣合併與下一規格先行紀錄（2026-11-03；只追加）

#104經exact-head GO及CI #318相同head attempt2成功，原樣合併main
a8fb088463ee7717e48e6c6640ad6e3107176a3b，tree3473d31410db2a045fd6598e026ae838150e1924，
唯一parentfe24bf31；Git committer台北2026-11-03 12:28:38，不作授權／研究起始時間。
CI首次/proc競態與重跑由GPT直接核對；Claude沒有API權限，未獨立核實，見EXP-0121。
第一commit僅三帳逐字追加EXP-0120、0121（接觸帳§57）；下一ID0122。
β資料門檻已完成，第三道規格須先GO；新建議K禁讀L與現行限定入口須先對齊，未固定K或下游規則。
不更動契約／B-01／歷史研究稿或formal；探索軌不具§5.2.1(v)資格，全部隔離不變。


## IB-01規格提案：先GO再研究（2026-11-03；只追加）

第一commit逐字登EXP-0120、0121；第二commit交IB-01規格，作者0122詳見接觸帳§58。
其後操作者選擇「沿用契約 (Recommended)」，已對齊第一commit的L疑義：K只用原限定線性入口，
β／trace及下游不另讀L，不採全面order-only的新限制。母契約及B-01完全保留。
IB-01是固定初值/source分帳、有限和response、強制S=E†、獨立Green和式及charged Wick trial的校準規格，
未交任何案例K／Green／A輸出或完成判定；守恆／Ind直接microcausality／typed Green均可失敗。
固定目錄報c／n_cov／n_ind，c=1只列守恆比較無判別力，未覆蓋對直接檢查；不縮全域。
六檔：新規格、三帳只追加、README／STATUS只換目前段；程式／測試／formal及舊稿不改。
規格須exact-head GO、CI成功、原樣合併／tree核對後再研究；沒有科學執行，未本地跑pytest。
探索軌不具§5.2.1(v)資格，全部隔離與OPEN不變。下一ID0123；公開Git不證盲性。


## PR #106 r2：#105合併後與IB-01研究稿的權限紀錄指向（2026-11-05；只追加）

#74至#105沿用本activation帳追加權限／隔離紀錄；#106的先行三帳更正與研究稿兩段卻
誤登在`stage5c_protocol_amendment_log.md`末段。保留該已公開版本，並在該帳追加原因
與互指；本帳在此補記指向該兩段、開發帳的本地／公開commit對照及接觸帳§59–61。
先行公開commit `1f71e8b9` 的tree `d627e180`只含三帳追加；研究稿在後續公開commit
`e58b1c2c` 的tree `44c01a91`。兩者均於台北2026-11-05以GitHub介面重建；本地
`30adb53f` 的11/4時間僅為本地Git metadata，公開Git無法驗證，詳見開發帳更正。
本補記不是ACT-X-0001修訂、新的activation、AMEND或研究執行授權；既有E0與隔離不變。


## #106合併後的探索權限狀態（2026-11-05；只追加）

GO head `a38542f097da629c63ef531717a95c1e0ea23f9f` 經同head CI #323重跑成功後
原樣squash為main `b2532a67710526fbaa011ee5ab7da9218a703b72`，tree
`d023341965602f0e17c4c9635d08f9e0525030ec` 相同，committer台北19:32:09。
IB-01 v0.1探索試作FAIL封存。接觸帳§62的dual star提示僅待證方向紀錄；
不作新K規格、B-01／P0.2封存、formal claim、ACT修訂或新研究執行授權。
ACT-X-0001的ACTIVE-PAPER-ONLY、E0、來源隔離及所有停止條件原樣保留。


## #107合併後 dual star 紙上證明的開始界線（2026-11-06；只追加）

#107經同head CI #325成功後原樣合併main `12f420610e5f4805324f03f553dd2580fe4c80ee`，
tree `d2666d50636f14b219d5b53c3507969d691f1e9b`與GO head同tree，
Git committer台北09:39:33。先行三帳接觸申報見EXP-0134–0135，後續若提交
dual star障礙紙上稿須另列前提、來源與失敗作用域，且待獨立複核。
本記錄不修改E0／ACT-X-0001，不授權新K、IB-02、修約、科學程式或formal回用；
P0.2／B-01此時仍OPEN／已定案資料，不因提示直接判一般no-go。


## dual star 紙上稿的權限與隔離指向（2026-11-06；只追加）

先行三帳commit `534e879d`之後才撰寫限定障礙稿；接觸帳§64 EXP-0136及
開發帳同日末段詳列來源與作用域。稿件待exact-head獨立複核，P0.2仍OPEN；
本項不是ACT修訂、IB-02／新K／新β批准、正式候選資格或formal回用。
ACT-X-0001、E0及全部資料／來源隔離維持。


## PR #108 r2：先行三帳commit的公開身分指向（2026-11-06；只追加）

上段`534e879d`是作者本地物件，公開repo的對應先行commit是
`dc6439386507352474f8e5feb05bf9b75086074d`，共同tree
`63b23acfaa5ab64e72cdf9014954c8a0a1da4f69`；公開Git時間為台北
2026-11-06 14:20:12。後續本地證明commit`68c5e3f`對應公開`01169c35`，
共同tree `070f9939e2f50d5dac7b94613883541c3a5d4165`，公開時間台北14:22:07。
可查的公開先後是main`12f42061` → 只追加三帳`dc643938` → 證明`01169c35`；
完整本地／公開對照及Claude複核申報見接觸帳§65與開發帳末段。
這是來源身分更正，不是ACT修訂或新試作／修約授權；隔離不變。


## #108 GO合併後的P0.3問題起草界線（2026-11-06；只追加）

PR #108 exact head `faa2075d`通過同head CI #328，原樣合併main
`e2f8e8123bd46c7b6811c4a04f1a6ab726085863`，tree
`242e31d22a3686b9369ca551b44e4e14a1b92088`與GO head一致。
Claude三段申報依序見接觸帳§66 EXP-0139–0141；GPT的合併核對及已見提示
見EXP-0142。公開squash標題殘留`Draft:`，只記錄文字瑕疵、不改寫歷史。
dual star紙上稿只以P0.2＋B-01限定障礙獨立複核；
P0.3尚未GO，本次先行三帳不登記新資料、不做K，也不改ACT-X-0001／E0。
後續P0.3只可先作draft問題契約，取得契約GO前不得開始資料登記或K規格。
formal、全部來源與資料隔離維持。


## P0.3 草稿仍未觸發資料與K門檻（2026-11-06；只追加）

P0.3問題契約另在§66先行三帳commit之後的commit起草，見接觸帳§67 EXP-0143。
此稿僅限探索軌問題修約，尚待exact-head獨立複核／契約GO；不得據此登記新資料、
固定K規格或開始研究，亦不作formal、ACT-X-0001或E0授權變更。
dual star在P0.2＋B-01下的限定障礙保留，P0.3存在性未定；來源與資料隔離維持。


## #109 GO 後純資料草稿的權限界線（2026-11-08；只追加）

PR #109 exact head `cdb5d565`由Claude獨立複核GO，CI #330同head成功後
原樣合併main `59926a64`，tree `c13f9b9e`與GO head相同；
公開squash標題殘留Claude所取「（draft）」，僅是Git標題，不改寫歷史。
代推送、本地／公開SHA及切分點、遠端分支刪除的完整帳務見開發帳末段和
接觸帳§68 EXP-0144–0148。操作者已刪遠端`p03-contract`，PR紀錄保留。
P0.3契約GO只開啟第二道純資料登記草稿；本先行commit不登記資料，
其後仍須資料GO／合併及獨立K規格GO才可研究。不是ACT-X-0001修訂、
formal／E0開放或主機／RNG／producer／raw／sealed權限，全部隔離維持。


## Q-01 純資料草稿的隔離指向（2026-11-08；只追加）

在§68先行三帳後另有
[Q-01資料稿](foundations/kq_p03_correlated_innovation_data_registration_v0_1.md)，
作者接觸見EXP-0149。它仍是draft／待exact-head資料GO，
不是K／source／Green／CAR／state規格或研究授權，亦不修改ACT-X-0001、E0、
formal、raw／sealed／producer隔離及所有停止條件。


## PR #110 r2 限定增量的權限指向（2026-11-09；只追加）

Claude代推送的PR #110公開先行`8c1e0649`（tree `2eb3a900`）對應GPT本地
`1388182f`，公開資料head`07c4b3d7`（tree `89ed983c`）對應GPT本地
`29ec133b`，各對同tree；公開切分點由Claude決定，完整SHA及申報見
開發帳末段、接觸帳§70 EXP-0150–0151。該head的CI #332由Claude以API核實成功。
本輪僅在Q-01 §5補$K_{2,2}$事前審核列，三本帳只追加；
沒有K／CAR／state、研究或ACT-X-0001修訂授權，來源與formal隔離維持。


## #110 GO後第三門檻規格的權限界線（2026-11-09；只追加）

PR #110 exact head `1694bb07`／tree `b39c2058`經Claude複核GO、同head
CI #333成功後原樣squash main `9db3ba7d`，tree相同。遠端`q01-data`
已由操作者刪除，PR head引用保留；完整身分與申報見開發帳末段、接觸帳§71
EXP-0152–0154。Q-01 v0.1取得資料GO，本commit只追加三帳，不含K規格。
後續只可先起草獨立K／source／Green／CAR／state規格並待exact-head GO；
GO前不研究，不修改ACT-X-0001、E0或formal／raw／sealed來源隔離。

Claude的dual star span複核與邊界滿射補強逐字見接觸帳§71
EXP-0155–0156，GPT補正見EXP-0157；本地先行三帳尚未推送，
只追加後才另commit寫限定紙上稿。P0.3不保證一般`j_C`單射或滿射，
非滿射情況列未決，不能擅改契約或資料；探索與formal隔離維持。


## dual star span 限定紙上稿的權限指向（2026-11-09；只追加）

先行三帳§71之後另commit新增限定紙上稿，作者接觸見§72 EXP-0158。
Q-01版本與邊界滿射條件版本各有獨立作用域，非滿射資料未決；
目前待exact-head獨立複核，不修改P0.3／Q-01或ACT-X-0001，
不授權K規格、修約、正式候選、研究執行或formal回用。


## #111 證明複核後的階段整理指向（2026-11-09；只追加）

Claude 代推送及 exact-head GO 原句見接觸帳 §73 EXP-0159；GPT 的
CI #335 同 head success、expected-head 合併 main `80c55c1e`、
核對 tree `14c82a2a` 及 Markdown 跳脫說明見 EXP-0160。
Q-01 的限定障礙與一般資料的邊界滿射條件命題均經獨立複核，
非滿射資料未決。操作者已選 (c) 階段整理；先登記後起草，
不構成 K 規格、資料變更、§7(b) 修約、研究或 formal 回用授權。


## P0.3／Q-01 階段整理草稿指向（2026-11-09；只追加）

先行三帳 §73 後另 commit 起草
[階段整理](foundations/kq_p03_stage_checkpoint_2026_11_09.md)，
作者接觸見接觸帳 §74 EXP-0161；只沿用 #106／#108／#109／#110／#111
已登記作用域和複核狀態，不新增科學主張或門檻授權。
本稿待 exact-head 複核；ACT-X-0001、formal／E0 與來源隔離不變。


## §7(b) 物理理由短稿的權限指向（2026-11-10；只追加）

#112 同 head CI #337 成功後合併 main `305ca0be`，tree `5ee6f754`
與核准 head 相同；Claude 代推送與合併後原句、GPT 接觸見接觸帳 §75。
操作者選擇先起草只討論對稱輸入逐輸入 span ≥ 2 的正反理由，
按獨立於 Q-01／#111 失敗的既定判準給建議。本先行 commit 只追加
三帳，後一 commit 才交短稿；此授權不涵蓋契約變更、替代量詞、Q-01、
K 規格、研究或 ACT-X-0001／formal 回用。


## §7(b) 對稱輸入理由稿的交付界線（2026-11-10；只追加）

先行三帳 §75 後另 commit 交
[純討論稿](foundations/kq_span_two_on_symmetric_inputs_rationale_v0_1.md)，
作者接觸見 §76 EXP-0166。正反理由與事先判準的建議仍待
exact-head 獨立複核；沒有修約、替代量詞、Q-01／K 改動、
研究執行、ACT-X-0001 變更或 formal／E0 回用。


## PR #113 歷史補強的權限指向（2026-11-11；只追加）

Claude exact-head 複核指出短稿漏引 P0.1 §4.4 的 #99 事前
三葉 star 條件式 span 提示及 $L$ 的未證物理來源定位，並要求
正面處理補救失敗後放寬驗收的反方論點；Claude 兩段原句
按事件順序以更正追加見接觸帳 §77 EXP-0167–0168，GPT 補正
接觸見 EXP-0169。較早申報由操作者在 r2 草稿後補傳，未冒寫。
本輪只修訂純討論稿、三帳只追加；
不修約、不選替代量詞、不改 Q-01 或 K，不授權研究及 formal 回用。


## #113 合併後 §7(b) 修約審查的權限指向（2026-11-13；只追加）

PR #113 r2 在 exact head `cfd495c2`、同 head CI #340 成功後原樣合併為
main `93b75dc5`，tree `8d8e6b3a` 與 GO head 相同；遠端
`span-rationale` 已由操作者刪除。Claude 兩段本人原句按事件順序見
接觸帳 §78 EXP-0170–0171，GPT 的合併接觸及此次起草前提見 EXP-0172。
操作者於其後明確選擇啟動 §7(b) 的**純紙上正式修約審查**；本先行
commit 只追加三帳，後一 commit 才起草提案。這不是修約 GO，也不更動
P0.3／Q-01、K、ACT-X-0001 或 formal／E0 隔離；不得開始研究。


## §7(b) 修約審查提案的交付界線（2026-11-13；只追加）

先行三帳 §78 commit 後另 commit 交
[純紙上提案](foundations/kq_span_amendment_review_proposal_v0_1.md)，
作者接觸見 EXP-0173；只建議可供審查的候選判準，不能當成已採納
的 §7(b) 或 Q-01 資料 GO。README／STATUS 僅更新目前狀態；
K／source／Green／CAR／state 規格與研究關卡、formal／E0 隔離仍關閉。


## #114 合併及 P0.4 契約草稿的先行界線（2026-11-15；只追加）

PR #114 的紙上提案經 Claude exact-head GO、CI #342 同 head success，
GPT expected-head 原樣 squash main `4a543e67`，tree `d7666db7` 與 GO head
相同；此 GO **不是**修約採納。Claude 本人複核原句及 GPT 的合併接觸
依序見接觸帳 §80 EXP-0174–0175。操作者其後明示「採納 (b′)，起草 P0.4」，
只開啟**契約草稿**；本先行 commit 只追加三帳，後一 commit 才交
P0.4 文件。契約 exact-head GO／合併／tree 核對之前，不得重登 Q-01、
寫 K 規格或研究；P0.3 舊版、Q-01 舊版與 #111 限定 FAIL 不改，
ACT-X-0001、formal／E0、raw／sealed／producer 隔離維持。


## P0.4 契約草稿交付界線（2026-11-15；只追加）

在先行三帳 §80 commit 之後另 commit 新增
[P0.4 契約草稿](foundations/kq_conditional_internal_innovation_problem_contract_v0_4.md)，
作者接觸見 EXP-0176；它只精確替換 P0.3 援引的舊 §7(b) 並給
新版資料門檻增加事前無界軌道審核族。README／STATUS 僅替換
目前狀態段；P0.3／Q-01、K 或程式都沒有改。P0.4 未獲契約
GO 前仍不可啟動資料、第三道規格或研究，formal／E0 隔離不變。


## #115 合併後 Q-02 純資料先行界線（2026-11-15；只追加）

P0.4 經 Claude exact-head GO、CI #344 同 head 首次成功後，GPT
expected-head 原樣 squash main `655e9605`，tree `53e8de08`
與受審 head `c96500b3` 相同；唯一 parent `4a543e67`。
Claude 本人申報依時間順序見接觸帳 §82 EXP-0177–0178，
GPT 合併與已見選擇見 EXP-0179；兩項非阻擋建議已在開發帳
登記，不改已審契約。遠端兩分支據 Claude 後續核對已刪除。
本先行 commit 僅追加三帳，後一 commit 才交 Q-02 新版資料。
舊 Q-01 資料 GO 不繼承；Q-02 GO／合併前不寫 K 規格或研究，
formal／E0 及全部來源隔離不變。這不是 ACT、AMEND 或資料 GO。


## Q-02 草稿交付界線（2026-11-15；只追加）

先行三帳 §82 commit `c24b2e98` 後另 commit 新增
[Q-02 資料草稿](foundations/kq_p04_correlated_innovation_data_registration_v0_1.md)，
作者接觸見 EXP-0180。只重登資料及 P0.4 (4.3) 的 order-only
無界審核族，README／STATUS 僅改目前狀態；P0.4、Q-01 舊版、
程式與測試不改。這不是資料 GO、第三門檻啟動、ACT 或 AMEND；
formal／E0、raw／sealed／producer 隔離維持.


## #116 合併後第三道規格先行界線（2026-11-15；只追加）

PR #116 exact head `3e045cb2` 經 Claude GO 與同 head CI #346
成功後合併 main `aa9d2fd3`，tree `853fc46c` 與核准 head 相同。
Claude 兩段申報見接觸帳 §84 EXP-0181–0182；GPT 接觸見 EXP-0183。
遠端 `q02-data` 仍在，刪除嘗試因憑證不足失敗，**待刪除**。
本先行 commit 只追加三帳；後一 commit 才交第三道規格稿。
Q-02 資料 GO 不等於 K 規格 GO；規格 GO 前不代入案例或研究，
formal／E0、raw／sealed／producer 隔離及 ACT-X-0001 維持。


## IK-01 第三道規格草稿界線（2026-11-15；只追加）

先行三帳 commit `dd973cea` 後另交 IK-01 v0.1 純紙上規格；
作者接觸和選擇見 EXP-0184。只固定同源 $K$、source、Green、
CAR、state 與預先可失敗的檢查，不代入案例或交研究輸出。
P0.4／Q-02、formal／E0、raw／sealed／producer 隔離不變；
規格仍待獨立 GO。本記錄不是 ACT 或 AMEND。
遠端 `q02-data` 仍**待刪除**，不能誤記為已不存在。


## #117 合併後 IK-01 研究前界線（2026-11-16；只追加）

#117 exact head `9aa67745` 獨立規格 GO 且 CI #348 同 head 成功，
合併 main `6f8b4a17` 的 tree `97b5b67b` 等於 GO head；
Claude 原句及作者接觸見 EXP-0185–0186。先行 commit 只追加三帳，
後一 commit 才交紙上研究；Q-02／P0.4、formal／E0、
raw／sealed／producer 隔離不變。規格 GO 不等於研究結果 GO。
遠端 `q02-data` 已由操作者刪除，`ik01-spec` 仍待刪；
本追加不是 ACT 或 AMEND。


## IK-01 v0.1 研究稿界線（2026-11-16；只追加）

先行三帳 commit `dd9ef62f` 後才交 IK-01 固定目錄紙上研究；
作者接觸見 EXP-0187。研究稿列 FAIL 並待獨立複核，
不把規格 GO 冒充結果 GO，不修 P0.4／Q-02／IK-01 規則。
formal／E0、raw／sealed／producer 隔離不變；
本追加不是 ACT 或 AMEND。


## PR #118 一字元修訂界線（2026-11-16；只追加）

#118 公開 head `0d8264c8` 已由 Claude 複核：數學正確，
研究稿 (R.2) 的單一 TAB 須修回 LaTeX 反斜線。
Claude 代推送與複核原句、公開／本地先行 tree 對照見
EXP-0188–0189；遠端 `ik01-spec` 仍待刪除。
本增量只作該字元修正與三本帳追加，不是結果 GO、
ACT 或 AMEND；formal／E0、raw／sealed／producer 隔離維持。


## #118 合併後 K₂,₂ 限定證明先行界線（2026-11-17；只追加）

#118 r2 exact head `4f8b7033` 已獨立 GO，CI #351 同 head 成功；
合併 main `0fda7d36` 的 tree `9437cfe0` 與 GO head 相同。
唯一 parent `6f8b4a17`，committer 台北 2026-11-16 18:54:22。
`ik01-study`、`ik01-spec` 均已由操作者刪除；EXP-0188 的
`\_` 為 Markdown 顯示用跳脫字元，去掉後與 Claude 原句一致。
Claude r2 及合併後申報、作者先行接觸見 EXP-0190–0192。
本 commit 只追加三本帳；後續另交 Q-02 下不讀 L 的 K 在
K₂,₂ 上的限定紙上證明，不寫新 K 規格、不改 P0.4／Q-02、
不擴張到讀 L 的 K。formal／E0、raw／sealed／producer 隔離不變；
本記錄不是 ACT 或 AMEND，也不預告證明 GO。


## K₂,₂ 不讀 L 限定證明稿交付界線（2026-11-17；只追加）

先行三帳 commit `f056bbd` 後，另 commit 新增限定紙上證明稿，
README／STATUS 只替換目前狀態段。作者推導與接觸見 EXP-0193。
命題只及 P0.4＋Q-02 下不讀 L 的 K；讀 L 類未決，
不是 P0.4／Q-02 全面 no-go；待 exact-head 獨立複核。
不改契約、資料、IK-01 規格／研究稿或 formal／E0 隔離；
本追加不是 ACT 或 AMEND。


## #119 合併後下一版必要條件分析先行界線（2026-11-18；只追加）

#119 exact head `d8bb4f08` 經 Claude 獨立 GO，CI #353 第一次因既有
`/proc` 競態失敗、第二次同 head 重跑成功後，squash main
`7884ec87`，tree `3c1b975f` 等於 GO head，唯一 parent
`0fda7d36`，committer 台北 2026-11-18 08:29:57。
遠端 `k22-paper` 已由操作者刪除。Claude 兩段可得原句與作者
先行接觸見 EXP-0194–0196；前兩段 #119 代推送複核、重複送審
重查之逐字原句本輪未取得，列為待更正追加，不冒稱已收錄。
操作者選擇只作「下一版 K 必要條件」紙上盤點：K₂,₂、鏈、
diamond；不構造 IK-02、不改 P0.4／Q-02／IK-01，
不把 IK-01 的 Green 式誤當 P0.4 對所有 K 的唯一式。
此 commit 只追加三帳，稿件在後；formal／E0、raw／sealed、
producer 隔離不變。本記錄不是 ACT 或 AMEND。


## 下一版 K 必要條件盤點交付界線（2026-11-18；只追加）

先行三帳 commit `1dedacf` 後另 commit 新增純紙上盤點，
README／STATUS 只換目前狀態段；作者接觸與推導見 EXP-0197。
K₂,₂ 的原 P 正交、鏈各面 unitary、diamond 兩面守恆／
微因果是 P0.4＋Q-02 下必要式；沿用 IK.S1 時 diamond
另有條件式矛盾，不能冒稱 P0.4 對所有 Green 式 no-go。
不構造新 K、不改 P0.4／Q-02／IK-01，不作資料或規格 GO；
待 exact-head 獨立複核。formal／E0、raw／sealed、producer
隔離不變；本追加不是 ACT 或 AMEND。


## #120 合併後階段整理先行界線（2026-11-18；只追加）

#120 exact head `8591ee92` 經 Claude 獨立 GO，CI #355
首次同 head 成功後，squash main `ff446fd0` 的 tree
`50ebf04e` 與 GO head 相同、唯一 parent `7884ec87`，
committer 台北 2026-11-18 09:15:06。遠端
`next-k-conditions` 已刪，早期 `codex/…` 分支不動。
#119 兩段原句以更正追加補入；Claude #120 代推送／合併後核對／
遠端確認與措辭更正及 GPT 先行接觸見 EXP-0198–0203。
操作者指定只作 P0.4 本輪來源／作用域整理：diamond
`G_R(d,b)=G_R(d,c)=0` 只限 Q-02 的 diamond、兩面 inverse
存在且完整守恆；等價的 `K(d,b)=K(d,c)=0` 同樣逐 L 限定。
不作 P0.4 全域 no-go 或資料設計普遍失敗的斷言。
本 commit 只追加三帳，整理稿在後；不構造 IK-02、
Q-03 或新 Green 式，不改契約／資料／隔離，本記錄不是 ACT 或 AMEND。


## P0.4 階段整理稿交付界線（2026-11-18；只追加）

先行三帳 `041859b` 後另 commit 純來源／作用域整理稿，
README／STATUS 只替換目前狀態段；作者接觸 EXP-0204。
嚴格限定 Q-02 diamond 的 `G_R(d,b)=G_R(d,c)=0`、
等價 `K(d,b)=K(d,c)=0` 所需的雙面逆與完整守恆。
沿用 IK.S1 的 diamond 條件式矛盾另列；不稱 P0.4 全面
no-go，不選 Q-03、IK-02 或路線轉向。待 exact-head 複核；
formal／E0、raw／sealed、producer 隔離維持，本追加
不是 ACT 或 AMEND。


## #121 合併後路線比較框架先行界線（2026-11-19；只追加）

#121 squash main `4b952a5f5177a75c5ef21c5a559773dae4716585`，
tree `cbeb3d49fa5130dd0796c7be1c02504118ddd4bc` 與
已獨立複核 GO 的 head `41574ab2` 相同；唯一 parent `ff446fd0`，
committer 台北 2026-11-18 12:04:08。遠端 `p04-checkpoint`
已由操作者刪除。Claude 原句與 GPT 接觸見 EXP-0205–0207。
本 commit 只追加三帳；下個 commit 預先固定比較標準、內容仍留空，
再下一 commit 才以已合併結果與 11/3 暫存紀錄填表；不得改標準。
純紙上比較不是轉向或任何契約／資料／K GO，不作新文獻盤點，
formal／E0、A／B、UNKNOWN、raw／sealed／producer 隔離不變；
本追加不是 ACT 或 AMEND。


## 兩條路線比較框架填寫界線（2026-11-19；只追加）

先行三帳 `2d200a3`，比較標準與空欄 `51d6779`；
本次只依先定 §1 標準填已有結果及未盤點欄位，
README／STATUS 更新目前狀態，作者接觸 EXP-0208。
純紙上來源比較，非轉向、Q-03、IK-02 或新問題契約 GO；
不改 Q-02／P0.4／IK-01、formal／E0、A／B、UNKNOWN、
raw／sealed／producer 隔離，本追加不是 ACT 或 AMEND。


## 路線比較 r2 複核後補充界線（2026-11-20；只追加）

Claude 判前次比較 patch 需修訂且尚未推送；作者提供兩段公開
重建所需增量與本地 tree，另以第四 commit 補 §2 的 T1–CF-01、
T2、T3 等 KQ 前限定來源及三帳 EXP-0209–0210。§1 八條標準不改，
不倒填此複核後內容為事前證據。此為純紙上來源修正，待 exact-head
複核；不是轉向或新資料／K GO，formal／E0、A／B、UNKNOWN、
raw／sealed／producer 隔離維持；本追加不是 ACT 或 AMEND。


## 量子過程先行轉向決定的先行界線（2026-11-23；只追加）

#122 四步 rebase 合併 main `b96a87f8`，tree `4b06558d`；
三層 SHA／tree 對照和 Claude 原句見 EXP-0211–0214。
操作者此後決定把研究方向轉向量子過程先行，並明說
#122 §3 所核 11/3 兩項重新評估條件尚未充分達成；
本次不冒稱條件觸發。先行 commit 只追加三帳，後續
另 commit 記錄決定及 README／STATUS 目前狀態，待
exact-head 複核；文獻盤點須待此步合併後另立 PR。
P0.4、Q-02、IK-01 FAIL 及限定障礙照原作用域封存，
未決問題暫停。沒有新過程模型、契約、資料、K、檢驗
或文獻查讀；formal／E0、A／B、UNKNOWN、raw／sealed、
producer、seed 隔離與既有權限邊界不變。本追加不是
ACT 或 AMEND，並未開啟任何新研究執行授權。


## 量子過程先行決定短稿交付界線（2026-11-23；只追加）

本地先行三帳 `7abb799` 後另 commit 起草決定紀錄，
README／STATUS 只替換目前狀態段，作者申報 EXP-0215。
兩項 11/3 條件未充分達成，轉向只由操作者決定；
舊路線限定成果封存、未決暫停，新路線仍欠契約。
此稿待 exact-head 複核，合併前不開始有界文獻盤點；
契約 GO 前不構造模型／資料／K／檢驗。formal／E0、
A／B、UNKNOWN、raw／sealed／producer／seed 隔離不變；
本追加不是 ACT 或 AMEND。

## #123 合併後文獻盤點先行界線（2026-11-23；只追加）

Claude exact-head GO、CI #361 同 head 首次成功後，#123 以
rebase 合併；main `e39da6c3`／tree `87c7d880`，公開兩步
`5322a29f`／`e39da6c3` 的 tree 與 PR 分支兩步各自相同。
身份、Claude 原句、接觸、遠端分支仍待刪見 EXP-0216–0217。
此 commit 只追加三帳；後一 commit 先固定有界文獻來源與問題，
再另 commit 閱讀原文、填表，不能倒稱事前已驗證來源答案。
不構造量子過程、K、資料、契約或檢驗；formal／E0、A／B、
UNKNOWN、raw／sealed／producer／seed 隔離維持。
本追加不是 ACT 或 AMEND，不開啟研究執行授權。


## 量子過程有界盤點填表界線（2026-11-23；只追加）

先行三帳 `e58e826`、事前來源與空結果 `f7cb00e` 依序
先於 S1–S8 指定位置核讀；題名／摘要等先前曝光見 EXP-0217，
實讀、作者分類及未讀限制見 EXP-0218。盤點只定位
局部接線可無時間方向的已有形式及其代價，不選模型，
不由文獻直接給新路線契約、資料或規格 GO。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離不變，本追加不是 ACT 或 AMEND。

## #124 合併後量子過程方向契約先行界線（2026-11-23；只追加）

#124 三步 rebase 合併 main `2e253d2d`／tree `7e3187d3`；
公開 parent 鏈、三層 SHA 對照、Claude 原句及 GPT 接觸見
EXP-0219–0221。遠端 `kq-quantum-process-literature-inventory` 與
`kq-quantum-process-pivot-decision` 已由操作者刪除，作者未刪除。
操作者同意起草「無時間排序的 B 類輸入如何選局部方向」問題契約，
並先列出六項 exact-head 審查要點。此先行 commit 只追加三本帳；
後一 commit 才新增待複核契約稿並更新 README／STATUS 目前狀態。
契約 GO 前不登記資料、不指定選擇法則、不構造模型或執行試算；
舊因果序結果依原作用域封存，#122 標準和 #123 轉向理由不改。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed 隔離維持；
本追加不是 ACT 或 AMEND，不開啟科學執行授權。


## 局部方向問題契約草稿交付界線（2026-11-23；只追加）

先行三帳 commit `f9540f3` 後另 commit 起草待審契約，
README／STATUS 僅更新目前狀態，作者接觸 EXP-0222。
契約的圖型是待資料門檻補全的審核模板，不是模型輸出；
未指定選方向的 Boolean 公式、未求案例方向，未登記資料。
契約未經 exact-head 複核及 GO 前不啟動資料、規格或研究；
#122／#123 與舊限定成果作用域不動，formal／E0、A／B、
UNKNOWN、raw／sealed／producer／seed 隔離不變。
本追加不是 ACT 或 AMEND。


## PR #125 複核後契約 r2 修訂界線（2026-11-23；只追加）

Claude 對公開 exact head `7bdcaa8b` 判需修訂；CI #365 同 head
首次成功不構成契約 GO。PR 留言和原句見 EXP-0223–0224。
本次在同 tree 本地稿上只改問題契約 §1–4，三本帳追加
複核與作者接觸；不回寫先行三帳、不改 README／STATUS、
#122／#123、舊因果序結果或 S6／S7 來源。
資料 A／B 變體、逐算子來歷與零分母資料歸責只固定
未來門檻；全網絡複共軛列為本 repo 新條件，非原文定理。
契約仍 draft，待新 head exact-head 複核；契約 GO 前不作
資料登記、選擇公式、模型或試算。formal／E0、A／B、
UNKNOWN、raw／sealed／producer／seed 隔離不變。
本追加不是 ACT 或 AMEND，不開啟科學執行授權。

## PR #125 契約 r2 複核後 r3 修訂界線（2026-11-23；只追加）

Claude 對 PR #125 公開 r2 head `a16bc34d`／tree `c3b74c29`
判小修後才給契約 GO；CI #366 run `45170472362` 同 head
首次成功不替代契約 GO。Claude 原句及作者接觸見
EXP-0225–0226。本次只在同 tree 的本地 r2 上增修問題契約：
探索軌新增九筆保留輸入與承諾／揭示順序，規格 GO 後才揭示；
逐算子來歷明含 W2，X2 正式錯誤歸資料版本。
保留集須在未來資料門檻由獨立保管與審查者核定；
本次不生成保留資料、nonce、digest，不制定 $\chi$，
不讀或改 formal raw／sealed／producer。三本帳只追加；
README／STATUS、舊契約及已合併文獻不動。
PR 保持 draft，r3 待新公開 head exact-head 複核，
契約 GO 前不作資料登記、模型、選擇規格或科學試算。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離與既有權限邊界不變；本追加不是 ACT 或 AMEND。

## PR #125 契約 r3 複核後 r4 修訂界線（2026-11-23；只追加）

Claude 對 PR #125 公開 r3 head `d4f844ca`／tree `82196b7c`
判四處文字小修後可給契約 GO；CI #367 run `45178566746`
同 head 首次成功不替代契約 GO。Claude 原句與作者接觸
見 EXP-0227–0228。此 r4 只補問題契約 §3.1／§4 的
求值前資料效力判定、後發洩露主張不能抹除 FAIL、
密碼學 nonce 與科學 RNG／seed 隔離、保留資料與規格
角色分離，以及保留 A／B 同類的專屬 FAIL 標記。
三本帳只追加；README／STATUS 不動。未產生任何保留
資料、nonce、digest 或 $\chi$，不作具名網絡求值。
PR 保持 draft，待 r4 公開 head exact-head 複核；
契約 GO 前不登記資料、起草條件規格或開始研究。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離不變；本追加不是 ACT 或 AMEND。

## PR #125 合併後的資料門檻準備界線（2026-12-06；只追加）

Claude 對 r4 文字給契約 GO；PR #125 的公開 exact head
`de83abb93d102f8c7ee2d55a04f240b34033570b` 經同 head
CI #368 成功後 rebase 合併到 main `12d027ab30672c79f68cf4e7bdd919235dc3a7ee`；
main tree `04f184e72f4ea039cb6d1fc816f600f0919b350c` 與
核准的 r4 tree 相同。Claude 的 r4 原句由操作者轉交，見 EXP-0229。
本輪只可準備公開資料入口與待辦欄位；操作者保管未來的保留資料，
獨立資料審查者尚未指定，因此**資料 GO 尚不可取得**。
保留資料提出者亦未指定；本次不產生九筆保留資料、nonce、
digest 或方向條件 $\chi$，不求值具名網絡。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed 隔離不變；
這不是 ACT、AMEND、資料 GO、規格 GO 或科學執行授權。

## 資料門檻公開準備稿交付界線（2026-12-06；只追加）

先行三帳 commit `ab444779` 後才新增公開準備稿、更新
README／STATUS 目前狀態並追加本帳；作者接觸見 EXP-0231。
此稿只列契約已有的欄位、角色與停止點，待 Gemini 審閱。
沒有正式公開或保留實例、密碼學 nonce／digest、資料 GO、
$\chi$ 規格或具名求值。操作者保管將來資料，獨立資料
審查者及資料提出者未定，後兩門檻不開啟。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離維持；本追加不是 ACT 或 AMEND。

## #126 合併後的雙 AI 公開探索修約起草界線（2026-12-06；只追加）

PR #126 經 Gemini 文本複核 GO、CI #370（run `47619046956`）
同 head 成功後 rebase 合併 main `55f7be1e6e9b9b0b45cd2e7a743b647e74a957bb`，
tree `ab357e55a24a8507162a5115e363f70fb90474cc` 同送審版；
Gemini 原句、兩層 SHA 對照及待補傳輸紀錄見 EXP-0232–0233。
操作者決定由 GPT 與 Gemini 進行全公開、可複查的快速可行性探索；
操作者不擔任資料提出者或數學審查者。此決定須先另立修約，
明文替換 #125 的私密九筆保留集、獨立資料審查與三道門檻的
相關程序，不能把它們視為已自動解除。先行三帳只追加；
後一 commit 才交修約草稿。修約 GO／合併前，不登記新資料、
制定 $\chi$、構造模型或求值；舊契約和 #126 歷史不回寫。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離不變；本追加不是 ACT 或 formal AMEND。

## 雙 AI 公開探索修約草稿交付界線（2026-12-06；只追加）

先行三帳 commit `3faf652d` 後才新增
[公開探索修約草稿](foundations/kq_quantum_process_open_exploration_amendment_v0_1.md)、
更新 README／STATUS 目前狀態並追加本帳；作者接觸 EXP-0234。
草稿明列對 #125 §3.1、§3／§4 程序的替換範圍，保留
六類輸入、具名圖、(D.1) 和各項可失敗義務，改成公開
commit 順序與探索證據標記。仍待 Gemini 複核、沒有契約 GO；
本輪不登記數值資料、不寫 $\chi$ 或求值具名網絡。
在新修約合併前，#125 舊門檻仍生效。formal／E0 等
既有隔離不變；E0 的 `ACTIVE-PAPER-ONLY` 不因修約草稿
開放新模型程式試算；本追加不是 ACT 或 formal AMEND。

## #127 合併後的公開輸入固定界線（2026-12-06；只追加）

Gemini 對 #127 公開探索修約給文本 GO，GPT 核同一 head 的
CI #372、patch 與 tree 後，以 rebase 合併 main `ad685d86`，
tree `776f155d` 與送審 head 相同。三層 SHA 與 Gemini 原句
見 EXP-0235–0236。修約僅對新探索版本生效；#125、#126 的
歷史狀態不回寫。操作者授權此後同類 PR 在 Gemini 文本 GO、
exact head 與 CI 均核對且無阻擋時直接合併。遠端
`codex/qproc-open-exploration`、`codex/qproc-data-preparation`
於先行登記時仍存在，不宣稱已刪除。

下一 commit 只可交全公開的九筆正式輸入及 Z2／X2 負控制，
列算子、無向來歷、型別、正性、trace、Δ 與 A／B 非等價證據，
不寫 χ 或求方向結果。作者已在先行 commit 前想到 Bell 接線
與兩端口正算子參數族，見 EXP-0236，故不宣稱輸入盲選。
這是 E0 紙上工作；不開啟新科學程式、RNG、撒點或 formal
raw／sealed／producer／seed，尚未產生任何方向 PASS。

## 公開輸入 v0.1 草稿交付界線（2026-12-06；只追加）

先行三帳本地 commit `66050482` 之後，另 commit 交
[公開輸入草稿](foundations/kq_quantum_process_public_inputs_v0_1.md)
及 README／STATUS 目前狀態，作者紙上接觸見 EXP-0237。
九筆資料和兩個負控制全部公開，僅計資料入口與無方向
機率，沒有 χ 或 $S_{\mathcal D}$ 求值。後續 Gemini
核對若有錯須另版追加修正，不能改稱本版先已 PASS。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離不變；本追加不授權新的科學程式或正式評測。

## #128 合併後的候選固定先行界線（2026-12-07；只追加）

#128 經 Gemini 文本 GO、同 head CI #374 成功後以 rebase 合併；
main `c3c8c407a8cb156cc743751d70e66df76f16d378`，
tree `76b0b13fbf80286ca04df60825c0b631456b0d02`。
本地／PR／main 的兩步 SHA 對照及 Gemini 申報見 EXP-0238–0239。
遠端 `codex/qproc-data-preparation`、`codex/qproc-open-exploration`、
`codex/qproc-public-inputs` 此時仍存在，未宣稱刪除。
下一 commit 僅可固定單一紙上候選 $\chi$、全部門檻及逐方向
報告格式；正式具名方向結果須在候選固定後另 commit 公開。
作者先前已看到公開 $t$ 值，並在先行登記前心算預見某些
候選的可能多解；不能稱盲選。E0 `ACTIVE-PAPER-ONLY`、
formal／raw／sealed／producer／seed 隔離維持；本追加不是
ACT、AMEND、科學程式或正式測量授權。

## CHI-01 紙上候選固定交付界線（2026-12-07；只追加）

先行三帳本地 commit `48a7a28` 後，另 commit 交
[候選固定稿](foundations/kq_quantum_process_chi01_candidate_spec_v0_1.md)
與 README／STATUS 目前狀態。候選僅用無向事件機率相關
及候選方向的頂點入出度平方和，固定單一門檻與全目錄
枚舉格式；作者看過資料後的門檻與可能多解預覽已先記
EXP-0239。待 Gemini 文本複核；此步**沒有**正式具名
方向結果，後一獨立 commit 才可全部列出（含 FAIL）。
formal／E0、A／B、UNKNOWN、raw／sealed／producer／seed
隔離不變；本追加不授權新科學程式或量測。

## #129 合併後的全部結果先行界線（2026-12-08；只追加）

Gemini 對候選固定稿文本 GO，GPT 核 exact head、tree、
patch hash 與 CI #376 success 後 rebase 合併 #129；main
`03780d240f118093cffcf4ebc0c4542d1cc26b21`、tree
`314dba3a418ea168d7952bb6eb0cef443ac98d7c`。
本地／PR／main SHA 對照及 Gemini 原句見 EXP-0241–0242。
本先行 commit 只追加三帳；下一 commit 方交 CHI-01 v0.1
全部紙上結果，九筆有效資料與 Z2／X2 均列，含 FAIL；
固定的 (C.1)–(C.5) 及公開資料不更動。作者在先行
commit 前已依固定規則心算各圖 Q 類型，見 EXP-0242。
E0 保持 `ACTIVE-PAPER-ONLY`，本追加不授權科學程式。

## CHI-01 全部結果交付界線（2026-12-08；只追加）

先行三帳本地 commit `e18a436` 後，另 commit 交
[全部紙上結果](foundations/kq_quantum_process_chi01_full_results_v0_1.md)、
更新 README／STATUS 目前狀態並追加帳本；作者接觸 EXP-0243。
九筆正式輸入與 Z2／X2 完整列出，Y3-B、C3-A
均有三對定向，依固定 (D.1) 判 CHI-01 v0.1
`E-RULE-FAIL`。候選、門檻和資料不回寫；此結果待
Gemini 逐式複核，不是外部重現或整條路線 no-go。
E0 紙上界線、formal／raw／sealed／producer／seed
隔離維持；不授權新的科學程式或測量。

## #130 封存後下一版前提登記界線（2026-12-10；只追加）

Gemini 對 CHI-01 全部結果文本 GO，GPT 核同 head CI #378
成功後以兩步 rebase 合併 #130；公開 main `01288b09`，
tree `53696a0d`。Gemini 的原句與本地／PR／main 三層
SHA 見 EXP-0244–0245。本先行 commit 僅追加三帳，
下一 commit 只交下一版欲改前提及理由的紙上登記稿；
不固定新候選 χ，不改公開輸入，不求新方向結果。
CHI-01 v0.1 的 `E-RULE-FAIL` 保留原作用域。
E0 `ACTIVE-PAPER-ONLY` 及 formal／raw／sealed／
producer／seed 隔離均維持。

## #131 合併後的 CHI-02 候選固定先行界線（2026-12-11；只追加）

Gemini 對 #131 完整 patch 與兩份拆分增量均給本地文本 GO；
GPT 核同 head CI #380 第三次成功，rebase 合併 main
`50f5e90d`／tree `a09dbc84`。前兩次是既有 `/proc` 競態
失敗；三層 SHA、上傳攔截經過及 Gemini 原句見
EXP-0246–0249。本先行 commit 只追加三本帳，下一
commit 方可固定 CHI-02 紙上候選與全目錄報告格式，
不得先公開正式方向求值或 PASS。#128 資料及 CHI-01
v0.1 `E-RULE-FAIL` 保持原樣；作者已接觸 #130 全部
結果，並在先行前選擇逐邊加權思路，不能稱盲選。
E0 `ACTIVE-PAPER-ONLY` 及 formal／raw／sealed／
producer／seed 隔離維持；本追加不是 ACT 或 AMEND。

## CHI-02 v0.1 紙上候選固定交付界線（2026-12-11；只追加）

先行三帳 commit `ae84d453` 後另 commit 新增
[CHI-02 候選固定稿](foundations/kq_quantum_process_chi02_candidate_spec_v0_1.md)、
替換 README／STATUS 目前狀態段並追加本帳；作者
接觸見 EXP-0250。逐邊 `c_e` 作正權重參與待檢
定向的平方和，保留全平手；公式、門檻、全目錄
報告方法已固定，但**未**列正式具名方向結果。
待 Gemini 文本複核，沒有候選 PASS；後一獨立
commit 才可報全部結果（含 FAIL）。E0 紙上與
formal／raw／sealed／producer／seed 隔離不變。

## #132 r2 原句更正界線（2026-12-11；只追加）

Gemini r1 審查確認候選式與全目錄格式均成立，但
EXP-0248 誤標其拆分核對原句，故暫緩合併。更正
追加見 EXP-0251–0253：保留錯誤原帳，明文撤回
其「Gemini 原句」歸屬，逐字登記操作者轉交的
真正原句；同一 r2 只修 CHI-02 行內數學顯示。
候選公式與資料不動，仍待 Gemini 對新 exact head
給文本 GO 及同 head CI，未列正式方向結果。

## #132 合併後的 CHI-02 全部結果先行界線（2026-12-15；只追加）

Gemini r2 文本 GO 原句見 EXP-0254；GPT 核公開 exact head
`f0929e64`、tree `a843eb26`、CI #383 run `48623229919`
同 head success，三步 rebase 合併 main `f6159e62`；
各步本地／PR／main 對照及作者先行接觸見 EXP-0255。
本先行 commit 只追加三帳；下一獨立 commit 方公開
CHI-02 v0.1 的九筆正式輸入、Z2／X2 負控制、
全部定向、義務檢查與全版結論（含 FAIL）。
已在先行前心算預見若干極值，不能冒稱盲測或外部重現。
#128 資料、#132 (H.1)–(H.5) 及 CHI-01 FAIL 不回寫。
E0 `ACTIVE-PAPER-ONLY`、formal／raw／sealed／producer／seed
隔離維持；本追加不授權科學程式或量測。

## CHI-02 v0.1 全部紙上結果交付界線（2026-12-15；只追加）

先行三帳本地 commit `a0d1368` 後，另交
[全部結果](foundations/kq_quantum_process_chi02_full_results_v0_1.md)，
README／STATUS 僅更新目前狀態，接觸見 EXP-0256。
九筆正式輸入及 Z2／X2 的入口、全部定向和各項
判準已先逐列列出，再記有限 `E-FINITE-ALL-PASS`
與 `EXTERNAL-REPLICATION-PENDING`；待 Gemini
文本複核，不是獨立資料或物理理論 GO。
#128 資料、#132 固定式與 #130 FAIL 原樣保留。
E0 `ACTIVE-PAPER-ONLY`；不授權科學程式探索，
formal／raw／sealed／producer／seed 隔離維持。

## #133 合併後與 C5 目錄外測試先行界線（2026-12-16；只追加）

#133 兩步三層 SHA（本地／PR／rebase main）：先行三帳 `a0d13683`／`5dc04727`／`a6ba5aa0`（tree `8601537171d4dfa5bc1670752ada3d1ffb497d96`）；全部結果 `ef75d1a0`／`b96ed46bff5f19d0e772f32b8606a4d98a081596`／`25ee7a2a7f7801952de8741495771b2467db53ac`（tree `eb225fd3ceabc0db8ec32985a166eab2d1764386`）。PR CI #385 run `49361292918` 同 PR head success；Main CI run `49689682504` 同 main head success（Gemini EXP-0259 原句中「尚在執行中」為當時觀測，原句不改）。

Gemini 非阻擋備註：結果稿 §4 漏列 #127 §5 的「具體可使候選失敗的下一個輸入」及符號推導／程式一致性節點；EXP-0255 「#129 舊結果」誤記，應為 #129 候選／#130 舊結果；§2.3 未使用符號 `k`；本次補記 #133 三層 SHA 與遠端分支狀態。既有遠端分支（不表示已刪除）：`codex/qproc-chi01`、`codex/qproc-chi01-results`、`codex/qproc-chi02-candidate`、`codex/qproc-chi02-results`、`codex/qproc-data-preparation`、`codex/qproc-next-candidate-rationale`、`codex/qproc-open-exploration`、`codex/qproc-public-inputs`。本工作另建 `codex/qproc-chi02-c5-out-of-catalog`。

Gemini 本人申報逐字轉交見 EXP-0257、EXP-0259；GPT 的先行接觸見 EXP-0258。第一步僅追加三帳；第二步另行固定 C5-H／C5-M 完整輸入且不列正式方向結果；第三步再另行列兩變體各 32 列正式結果及判定。#132 候選與 #133 九筆有限 PASS 均不回寫。E0 `ACTIVE-PAPER-ONLY` 不變。

## C5 目錄外輸入固定交付（2026-12-17；只追加）

先行三帳 commit a78118948cae717b3d1c6a6060d729d90e86d6b4 後，本獨立 commit 固定 [C5-H／C5-M 無向完整輸入](foundations/kq_quantum_process_chi02_c5_fixed_inputs_v0_1.md)。只含圖、端口、算子、態、trace、Delta 與無向 outcome 統計，不含正式方向求值、極值或 FAIL；接觸見 EXP-0260。第三步才另行提交兩變體各 32 列正式結果。E0 ACTIVE-PAPER-ONLY。

## C5 目錄外全部紙上結果獨立交付（2026-12-17；只追加）

輸入固定 commit c8d550cc06b9c1d25b1e8ec32bba7e0151e357d0 後，另 commit 新增 [C5 全部紙上結果](foundations/kq_quantum_process_chi02_c5_full_results_v0_1.md)，每變體完整 32 列，依 #132 固定候選精確列 Q、平手與反轉對；C5-H 與 C5-M 各為 E-RULE-FAIL。原輸入文件與九筆歷史 PASS 不回寫；接觸見 EXP-0261。E0 ACTIVE-PAPER-ONLY。

## #134 合併後 CHI-02 目錄外反例歸檔（2026-12-17；只追加）

PR／rebase main 三步 SHA：先行三帳 `a78118948cae717b3d1c6a6060d729d90e86d6b4` → `cf755e35f17f67fd5ed7c135ba35f40553412703`（tree `d5c821991513d58d06a3c555d34e7ee261f94516`）；輸入固定 `c8d550cc06b9c1d25b1e8ec32bba7e0151e357d0` → `73d1b7b122fdf1793f6f9d799610404e085971fe`（tree `560f06d0082a1bf20ca494c42313ccf080e7df73`）；全部結果 `0b63b320a1a3bf38335f86e3dfecf7e1e2194e05` → `ed59ac4972e0591f99d083d0317d437ccc5ead89`（tree `4737d89dbebcae393341cc136e3c0e9429e31860`）。三步 tree 為操作者本地重放核對結果；本環境無 GitHub 網路存取，未獨立執行 git range-diff，故不宣稱已得三個 `=`。

PR CI run `49850077206` success；Main CI run `49967238680` completed/success（本輪 GitHub API 查詢）。操作者申報從 #133 main 基線重放三份 patch，三步 tree 均吻合，`git diff --cached --check` exit 0，`python3 verify_integrity.py` exit 0，訊息 `integrity check passed: no control bytes, valid UTF-8, all .py parse`；本環境未獨立執行其本機 Git 命令。

`1.patch` SHA-256 `708d7761c0982566c86f14630a465bae62b89ee22886ff45e37007d4de0712cf`；`2.patch` `21ecd794d0396822f947ead828ba566761a731ce79fae4444d6a5349fd804a0f`；`3.patch` `d571fc9aa325821597c8639e6ddb32985b9e8d91be31b9e7d5e3cf2a5b08ab1a`；`134.patch` `64ed6ae02e79b25030e42457c2a8852e3e37104c792ca3d248aab84e5099a613`。本輪在本地容器重新計算四份上傳檔 SHA-256，且四檔均無 TAB／CR。

Gemini 五項非阻擋備註：① 結果稿 §3 `five exact score groups` 應為六組；② 首行 Status 提前標 FAIL；③ 逐列 epsilon／b 以 §1 閉式取代；④ #134 未同步更新 README／STATUS（本收尾 PR 修正目前狀態）；⑤ EXP-0257／0259 六處 LaTeX 多餘跳脫反斜線。原句與歷史紀錄不覆寫。分支 `codex/qproc-chi02-c5-out-of-catalog` 本輪查詢仍存在，另建收尾分支 `codex/qproc-chi02-c5-postmerge-ledger`。

Gemini #134 複核原句見 EXP-0262；此收尾 PR 只補事實紀錄及 README／STATUS 現況，不修改 #132 固定候選、#133 九筆結果或 #134 C5 固定輸入／全部結果。E0 `ACTIVE-PAPER-ONLY` 不變。

## #135 r1 複核阻擋與 r2 現況更正（2026-12-17；只追加）

Gemini r1 複核原句見 EXP-0264。README 第 34 行及 STATUS 第 208 行仍留 #133 過期待複核字樣，故 r1 暫緩合併；r2 直接替換兩個目前狀態段，刪除放在授權條款及歷史版本段落後的重複補記。三本帳只在檔尾追加；#132／#133／#134 文件與結果不改。PR 側 tree 由操作者本地重放確認，main 側 tree 與 git range-diff 尚未由本環境獨立驗證，不能宣稱三步 `=`。E0 `ACTIVE-PAPER-ONLY` 不變。

## #135 r3 檔尾空行清理（2026-12-18；只追加）

Gemini r2 文本 GO 原句見 EXP-0266，指出 README 與 STATUS 的重複段移除後各殘留一個額外檔尾空行。r3 只移除該兩檔多餘末尾換行，並於三帳檔尾追加交付紀錄；不修改主進度文字、#132／#133／#134 文件、候選或結果。待新 exact head CI 與增量複核，E0 `ACTIVE-PAPER-ONLY` 不變。

## #135 合併後收束與下一輪紙上分析接觸（2026-12-21；只追加）

#135 r3 exact head 19dd406d4d0bd5dc7a22989287b8d26081fb4d26 經 Gemini 文本 GO（EXP-0268）、同 head CI #393 Success 與 GPT 完整性核對後解除 Draft 並 rebase 合併；main 45b018f82fc7713fb45f373eece24cd8f184a15b，tree e62e4336811ba1b578309f5191facfda4031ba25。Main CI #394 Success；三步全 SHA／tree、patch 雜湊、第一次競態失敗與重跑及分支現況詳 EXP-0269。#133 九筆有限目錄 E-FINITE-ALL-PASS，#134 C5-H／C5-M 各 5／3 個全局翻轉對，E-RULE-FAIL；共同 EXTERNAL-REPLICATION-PENDING，不得只列 PASS。

GPT 於前輪提出暫緩 CHI-03，區分候選公式、輸入資訊利用與契約結構障礙；操作者轉交 Gemini 前置群論推演（EXP-0270），包含同態相容條件、C5 可相容與 paw 標記邊反例構想。已接觸，非盲推。本先行步僅追加三帳；下一獨立 commit 登記前提與理由，再交紙上結構分析。E0 ACTIVE-PAPER-ONLY；不改 #125 義務、#132–#134 固定稿、不設新候選或門檻，不開新科學執行權限。

## #136 對稱性限定障礙收束與操作者下一方向（2026-12-21；只追加）

#136 三步：PR 5c7e70b1／c073a39f／46ce5049 → rebase main 13ef39e5／09e5d3b5／dfcc66aa，tree e1253c3b／8da31b03／b656b3b8 不變；先行前提與理由登記及紙上結構證明分步交付，實質數學與文本 GO 見 EXP-0273，技術與分支核對 EXP-0274。PR CI #395 與 main CI #396 Success。S.1 為單筆不變翻轉對存在充要條件；S.2 與合法非零相關 PAW-M（非空邊單純連通圖頂點優先最小 (4,4)）反證全體合法 #125 輸入普遍滿足同變與 (D.1)，不是全路線 no-go。#133 九筆有限 PASS 與 #134 C5 雙例 RULE-FAIL 原作用域不變，共同 EXTERNAL-REPLICATION-PENDING。

操作者於 #136 合併後選擇第二條方向（部分方向確定、多解或方向等價類）；EXP-0274 申報。先行三帳只追加，後一獨立 commit 才交新問題判準修約草案及現況更新；不得因操作者方向選擇自動改動現行 #125 (D.1) 或 #127 義務。既有固定文件、結果與 E0 ACTIVE-PAPER-ONLY 不變；新修約待實質複核與操作者決定，尚無 CHI-03、正式資料或求值。

## 部分相對定向提案交付界線（2026-12-21；只追加）

先行三帳本地 81e8720e 後另交 [修約草案](foundations/kq_quantum_process_partial_orientation_amendment_v0_1.md) 與 README／STATUS 主進度補記。提案為 P.1 非空、全局反轉封閉、同變容許集，P.2 相對方向摘要及未決／部分／唯一區分，保留完整集合、四對資料依賴與固定負控制；未生效，未提出 CHI-03／求值。EXP-0275；E0 ACTIVE-PAPER-ONLY。

## #137 部分相對定向修約 v0.1 正式生效（2026-12-22；只追加）

操作者先授權公開 Draft，未授權生效或合併；同 head CI 完成後，操作者另明確回覆：「我正式批准部分相對定向修約 v0.1 生效，並授權解除 PR #137 Draft，以 Rebase 合併及完成後續歸檔。」GPT 重核基線 dfcc66aa84c4096ff1a4a024a92236fd53673de5、head 與 CI 未變，解除 Draft，指定 exact head rebase 合併（2026-12-22 23:10:27 Asia/Taipei）。新修約依 §5 只治理以後部分相對定向另版探索；#125/#127 與 #132–#136 歷史檔、舊結果皆保留。

| 步驟 | 本地預審 SHA | 公開 PR SHA | rebase main SHA | 共通 tree |
| --- | --- | --- | --- | --- |
| 1 | 81e8720ee66e66fe035a4a090a5c7f6ccffc467b | f7d5a26ff086480be89ab5e21f2e7229151fde5f | ee97e0472fe36d000b6ffeb16ee6604604f2251d | d9ef2c84c7fca7e9b7a4affa60b5129722e0f779 |
| 2 | c984b54855a822da637dd5999b7c17863f9d7b76 | 75d97f2b05b8b0279d2c44561613d5c18f5f897f | 8d8878d5f2d7547c09ca44681b77581026109448 | 5677336b38f75affecab4cbc7a81cad33a35d311 |

PR CI #397 run 50846161826／job 156930856202，exact head 75d97f2b05b8b0279d2c44561613d5c18f5f897f，first attempt success；integrity PASS，556 passed, 5 warnings，79.70s。合併後 Main CI #398 run 51091885339／job 157763786775，exact head 8d8878d5f2d7547c09ca44681b77581026109448，completed/success；integrity PASS，556 passed, 5 warnings，94.02s（本輪 GitHub API 及 job logs 確認，完整 pytest 非本地執行）。 Gemini 本地預審 GO 及限制見 EXP-0276，公開同 tree／diff、四份檔雜湊、批准與分支見 EXP-0277。

P.1 非空、反轉封閉及同變的完整容許集；P.2 保留完整 A 並逐對報相對方向與分塊。合法未決不等於方向證據，有限規格履約不等於產生非平凡相對分塊；m=2 時 P-PARTIAL 自然為空。#133 九筆有限 E-FINITE-ALL-PASS 與 #134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）仍分域並列，#136 PAW-M 結構障礙保留；EXTERNAL-REPLICATION-PENDING。未構造 CHI-03、資料族、門檻或正式求值，未放寬其他不變性或入口；E0 ACTIVE-PAPER-ONLY。

## #138 生效歸檔收束與 P.2 下一輪前置接觸（2026-12-22；只追加）

PR #138 公開 exact head 682f3ef6cf67c2cbb7f7e838854f8915dd291d48 → rebase main 0ff3daf151d9ebf7020cff2b4a3fe02b7d87a121；共通 tree f023b4fa5a01d36d9f9e192c259514a82d3095d2。parent 8d8878d5f2d7547c09ca44681b77581026109448（#137 main）。2026-12-22 23:39:37 Asia/Taipei 合併。 Gemini 文本 GO 原句 EXP-0278，技術核對、兩次主線 CI 與分支記錄 EXP-0279。PR CI #399 Success；Main CI #400 首次既有程序競態失敗、同 head 重跑 Success；未改 commit。

GPT 前輪提出依生效修約先登記相對方向資訊形成，三層分開：完整翻轉類排除、非平凡 P.2 相對確定分塊、唯一全局翻轉類。操作者轉交 Gemini 文本 GO 與下一步研究建議（EXP-0278），新增待檢查問題：完整資料自同構群下何種邊對可能同屬鎖定分塊、何種必然未決；不推演判準。接觸已曝光，非盲推，亦不等同操作者批准新候選或新增科學執行權限。 本步只追加三帳，下一獨立 commit 才登記前提與理由；正式推演、輸入與候選均尚未啟動。E0 ACTIVE-PAPER-ONLY；#133 九筆有限 E-FINITE-ALL-PASS 與 #134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）維持原作用域，#136 PAW-M 限定障礙保留；EXTERNAL-REPLICATION-PENDING。修約 v0.1 已生效，不回寫 #125/#127、#132–#138 固定正文／結果，不製作 CHI-03、正式新資料、門檻或科學求值。

## #139 前提登記收束與 P.2 紙上分析先行界線（2026-12-25；只追加）

PR #139 於 2026-12-23 16:09:17 Asia/Taipei 以 Rebase 合併，main b59a367210a9e922a06d02176699a70a75e64b1e／tree f910e21c4a4fc7d500fab87fc2d7a4c9c564e017。PR CI #401（51255654778／158325317557）與 Main CI #402（51283282100／158415928843）皆首次 Success，integrity PASS、556 passed、5 warnings。兩步身分、四份檔雜湊、14 條遠端分支與局部重建驗證邊界詳開發日誌及 EXP-0283。

補記 #139 第二步交付 [相對方向資訊形成與 P.2 對稱上限前提登記 v0.1](foundations/kq_quantum_process_relative_orientation_information_rationale_v0_1.md)（本地 b6c5ce18、公開 85608f6d、main b59a3672，共通 tree 如上）；前提已固定，定向排除／非平凡相對分塊／唯一翻轉類分開，不新增驗收門檻。Gemini 預審原句 EXP-0281、本輪確認及分工原句 EXP-0282。操作者轉交的本輪確認不含預做判準或分塊推演；GPT 將先行三帳提交後才獨立紙上分析，既有 EXP-0270、0276、0278 接觸仍須揭露，非盲推。

本步只追加三帳，不動 README／STATUS、前提稿及任何固定研究正文。第二步限定已生效 #137 修約及 #139 前提登記之 P.2 單對、共同相容、分塊上限與診斷的紙上證明及既有見證；不推出 CHI-03、新資料族、門檻或新契約，不執行科學數值／符號程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻，不推送遠端。E0 ACTIVE-PAPER-ONLY；#133 九筆有限 PASS、#134 C5-H／C5-M 目錄外 RULE-FAIL（5／3 對）、#136 PAW-M 限定障礙仍各依原作用域，EXTERNAL-REPLICATION-PENDING。

## #140 P.2 對稱上限收束及下一版候選設計前提界線（2026-12-28；只追加）

[#139 相對方向資訊前提登記](foundations/kq_quantum_process_relative_orientation_information_rationale_v0_1.md) 已固定；[#140 P.2 對稱上限紙上分析 v0.1](foundations/kq_quantum_process_p2_symmetry_upper_bound_paper_v0_1.md) 經 EXP-0285 Gemini 實質數學與文本預審 GO、公開兩步 diff／完整 tree 一致、PR CI #403（Run 52147780754／Job 161251382304，首次 Success）與操作者另行合併授權後 rebase 合併。2026-12-28 11:02:16 Asia/Taipei，main c4f60cfc6143e430671925d5cf36e6c393eb0137／tree b97c08de9caca002ad685688c296850fc018e07d；Main CI #404（Run 52213829288／Job 161463691203，首次 Success）。兩次 integrity PASS，556 passed、5 warnings；三層 SHA、兩個共通 tree、四檔 SHA-256、十五條保留分支及限制詳開發日誌與 EXP-0287。

補 #140 Step 2 交付（EXP-0284）：U.1 帶符號群軌道閉包共同實現、U.2 單邊對可鎖定／必未決、U.3 精確分割及塊穩定子同態充要判準；PAW-M 有互不可比極大可行分割且無最大元，不能合併所有各自可鎖定關係。限定單筆群相容性，不是自然選擇法或跨資料同變候選。#133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 正式生效修約、#139 已固定前提與 #140 充要判準並列，皆不構成全路線 no-go 或物理箭頭；EXTERNAL-REPLICATION-PENDING。

操作者本輪「後續就照你的建議。」轉交 Gemini 合併確認及下一階段分工（EXP-0286），同意先收尾再起草相對方向資訊候選設計前提，不等於批准新候選或科學執行。第一個本地 commit 限三帳檔尾追加及 README／STATUS 目前進度同步；第二個獨立 commit 才交前提稿與接觸記錄。兩步先本地送審，公開推送另待操作者確認；不回寫 #125／#127／#132–#140 固定稿及歷史結果。E0 ACTIVE-PAPER-ONLY；不提出 CHI-03、公式、資料族、新門檻或求值；不執行科學數值／符號程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻。

## #141 候選設計前提收束及第一步公開輸入固定界線（2026-12-29；只追加）

[#141 相對方向資訊候選設計前提登記 v0.1](foundations/kq_quantum_process_relative_orientation_candidate_design_premise_v0_1.md) 經 Gemini EXP-0289 實質方法論與文本預審 GO、公開兩步同 diff／完整 tree 與 PR CI #405（Run 52466401437／Job 162307345462，first attempt Success），Gemini 確認 GO 沿用 exact head、操作者另行合併授權後 Rebase 合併。2026-12-29 15:17:37 Asia/Taipei，main f67fa14fd0c9551075b70695f43918b96bd13d52／tree e47e2bead20a79632396f478f4b3a96fd2fd00df，Main CI #406（Run 52471504832／Job 162324041482，first attempt Success）；兩次 integrity PASS、556 passed、5 warnings。三層完整 SHA／共通 tree、四檔 SHA-256、16 條保留分支與驗證邊界詳開發日誌、EXP-0291。

補記 #141 Step 2（EXP-0288）已固定：第一類待研究資訊僅原規一化完整無向 outcome 聯合分布與 incidence、端口配對、合法型別／維度，區分完整資料對稱與表示對稱；定向排除、非平凡相對分塊、P-UNIQUE 分層，尊重 U.1–U.3 與 PAW-M 非唯一極大分割，不設新門檻、不把數學定向等於物理時間。#133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 正式生效修約、#139 前提、#140 上限判準及 #141 設計前提並列；EXTERNAL-REPLICATION-PENDING。

操作者本輪「同步授權進入候選輪第一步「公開輸入固定」」，先收尾再另獨立 commit 固定完整 9＋3＋2 筆輸入、原值、聯合分布、A／B 非等價及表示對稱診斷；只授權 #127 §4、#137 §§4–5 與 #141 §5 的第一步紙上工作。Gemini 確認原句 EXP-0290，本輪不預做候選設計。不可夾帶新候選、評分函數、門檻、鎖定機制或正式方向求值；候選固定、結果及任何科學程式另待決定。先本地送審，公開推送另待操作者確認。E0 ACTIVE-PAPER-ONLY，不變更舊研究正文、契約或 formal 權限，不執行科學數值／符號程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻。

## #142 公開輸入固定收束及候選固定界線（2026-12-30；只追加）

操作者於 Gemini EXP-0293 本地預審 GO 後批准原樣建立 Draft #142，公開核兩步同 diff／tree、PR CI #407 成功後另行「我同意授權」解除 Draft 並指定 exact head Rebase 合併。2026-12-30 17:14:39 Asia/Taipei 合併，起始 parent f67fa14fd0c9551075b70695f43918b96bd13d52；兩步父鏈及共通完整 repo tree 由 GitHub Git commit API 核實。 [#142 公開輸入固定 v0.1](foundations/kq_quantum_process_relative_orientation_fixed_inputs_v0_1.md) 合併固定：12 筆合法（9＋3）與 2 筆負控制，完整 p_D、資料非等價、G_D／H_D 診斷；B2-A/B 階 2／4 的表示損失不自動排除相對方向，固定目錄不含獨立三頂點以上非平凡聯合關聯。此為資料入口與診斷，非方向結果。

PR CI #407 Run 52573232574／Job 162670531337，exact head 93d9ab01045090ff0bba4558f5aac5a81be0a6c0，attempt 1 Success、integrity PASS、556 passed, 5 warnings in 157.77s；Main CI #408 Run 52719103771／Job 163160086395，exact head 2afa6305997e6c6c2747851f0fc47a2737fadeeb，attempt 1 Success、integrity PASS（no control bytes, valid UTF-8, all .py parse）、556 passed, 5 warnings in 82.41s。兩次未重跑，原始結果來自先前 GitHub Actions，非本地完整 repo 檢查或科學執行；本輪再查 run 身分及結果。

保留 #133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 生效修約、#139 三層證據前提、#140 U.1–U.3 與極大分割不唯一、#141 候選設計前提及 #142 完整公開輸入固定各自作用域；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY。

操作者其後明示「我授權，且之後關於解除Draft、合併等問題你可以直接執行，不需要再次授權。」；本次允許進入候選輪第二步規格固定，且往後數學／文本複核 GO、已審正文與公開 diff／完整 tree 相符、exact head CI 成功且基線未變動時，不再逐次請求解除 Draft／Rebase 合併授權。此為程序執行權限，不是取消實質複核或完整性條件，亦非預先批准後續科學求值、修約、資料改動、分支刪除、formal 或新科學執行。先行收尾獨立 commit 後才定完整候選、參數、同變證明、完整求值與報告規則；候選結果仍待第三步及授權。 不作目錄正式方向求值，不執行科學數值／符號程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻。

## #143 CHI-03 v0.1 候選固定收束及第三步紙上求值界線（2026-12-31；只追加）

Gemini EXP-0296 本地逐式實質數學與文本複核 GO 由操作者轉交；依 EXP-0294 持續授權，四檔 SHA-256、TAB／CR 0／0、git diff --check PASS、公開兩步七個逐檔 diff 與完整 repo tree 核對一致，並確認 original main 2afa6305997e6c6c2747851f0fc47a2737fadeeb 未變，公開 exact head 47c05266386b4738ed6c1d9346719f0c203d33bf 的 CI 通過後解除 Draft，於 2026-12-30 20:34:57 Asia/Taipei 以 Rebase 合併 #143。合併後兩步七個逐檔 diff 與預審亦一致；main f7c79a207dd3f8d179818e31b0c3d89d531d6054／完整 tree e2a27634e586ab17430881db89304ac29ceaa3b4，第一步 parent 為原 main，第二步 parent 為第一步。

PR CI #409 Run 52750462065／Job 163265826125，head 47c05266386b4738ed6c1d9346719f0c203d33bf，attempt 1 Success，integrity PASS（no control bytes, valid UTF-8, all .py parse），pytest 556 passed, 5 warnings in 157.09s；Main CI #410 Run 52751069099／Job 163267882401，head f7c79a207dd3f8d179818e31b0c3d89d531d6054，attempt 1 Success，integrity PASS（同上），pytest 556 passed, 5 warnings in 78.54s。

#143 CHI-03 v0.1「雙側預測資訊餘量」規格已固定：第一類表示、0-1 最佳猜測誤差、弱側餘量正部、等權總和、精確全域最大值全留、P.1 與跨資料同變；不是方向求值 GO。並列 #133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 生效修約、#139 三層證據前提、#140 U.1–U.3 與極大分割不唯一、#141 候選設計前提及 #142 完整公開輸入固定，均依原作用域；EXTERNAL-REPLICATION-PENDING，E0 ACTIVE-PAPER-ONLY。

操作者在 #143 合併與 Main CI #410 成功後，就 GPT 明確建議的第三步 CHI-03 v0.1 全部紙上求值與完整報告回覆「你執行吧」（2026-12-31 Asia/Taipei）。授權僅及先行歸檔與依 #143 固定公式、#142 固定輸入的紙上精確分數與完整枚舉／報告；不含新候選、值、門檻、資料族、科學數值或符號程式、RNG、撒點、producer、formal/raw/sealed/seed 或外部文獻。先行歸檔 commit 不寫方向結果。候選及輸入已曝光，非盲推；本輪的紙上推演與實質報告在獨立後續 commit，完整保留 FAIL／未決；持續合併授權仍須實質複核 GO、同 diff／tree、同 head CI 與基線未變。
