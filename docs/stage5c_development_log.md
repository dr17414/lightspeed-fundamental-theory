# Stage 5C development log

狀態：**provisional append-only schema；尚未構成 Freeze-1a**

本帳記錄 candidate-independent exploratory／protocol-development 工作。它不要求
事前登記、不消耗 confirmatory budget，也不得保存或揭露 confirmatory holdout
結果。既有 entry 只可追加更正，不得覆寫或刪除。正式 schema 將與
`stage5c_protocol_amendment_log.md`、`stage5c_confirmatory_ledger.md` 一併在
Freeze-1a commit 固定；三本帳不得混用。

| entry id | UTC date | scope | question / action | inputs and RNG | result | candidate contact | holdout revelation | budget effect | artifacts |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DEV-0001 | 2026-08-26 | C8.1／C8.4 | 在任何候選存在前，搜尋 order-dimension-$\le2$ 內、可匹配低階統計且 continuum chiral target 已知不同的 control；比較 $\lvert\theta\rvert=0.3,0.4,0.5,0.6,0.8$，最後選 $p_{\pm0.4}=1\pm0.4q(u)q(v)$；自我審計後把 $H/\sqrt N$ 加入 height baseline，避免 normalized CDF 吞掉絕對高度差 | PCG64DXSM；exploratory streams `1`, `20260826`, `20260875`, `20260876`, `20260891`, `20260892`, `20260923`, `20260924`, `982451717`, `982451749`, `982451781`；主 benchmark 四段 seeds `510000000..540000511`；$\kappa$ audits `710000000..760000255`，詳見 control 文件 | 可行性確認：$N=96$、每側 512 validation pool 在最終 11 維 baseline 得 205 matched pairs，coverage 0.4004，max SMD 0.1503，max KS 0.1415。完整 dimension-$\le2$ domain 未觸發 bounded-search exhaustion；$\kappa=1$ 限縮結果另記 DEV-0002 | none；未定義、未執行、未觀察任何 $K$ | none；所有列出的 exploratory／benchmark／audit seeds 均已 burned 為 development-only，不得改稱或重用為 confirmatory holdout | none | `docs/STAGE5C_C8_4_HARD_CONTROLS.md`; `analysis/stage5c_hard_controls.py`; `tests/test_stage5c_hard_controls.py` |
| DEV-0002 | 2026-08-26 | C8.1／C8.4 domain audit | 在加入 $H/\sqrt N$ 後，重驗 $\kappa=1$ 限縮 domain，並以 $\lvert\theta\rvert=0.3$ 做一次較弱擾動的 candidate-independent sensitivity check | $\theta=0.4$ 使用 `730000000..760000255`；$\theta=0.3$ 使用 `830000000..860000255`；全部 PCG64DXSM | $\theta=0.4$ 的 $\kappa=1$ filter-then-match 只得 60/243 pairs、coverage 0.2469、max SMD 0.2146，未達門檻；$\theta=0.3$ 亦只得 52/237、coverage 0.2194，故不以縮小 effect 迴避。完整 dimension-$\le2$ domain 的 source-of-record 仍通過。$\kappa=1$ 路徑明記未解，不得報 PASS | none | none；上述 seeds 全部 burned | none | `docs/STAGE5C_C8_4_HARD_CONTROLS.md` §2.1 |
| DEV-0003 | 2026-08-27 | C8.1／C8.4 independent robustness review | 重驗 256-pool $\kappa=1$ 負結果是否其實由 pool size 造成；對完整 domain 做 512 與 768 raw-pool 跨 seed replication；以 Stage 5A `kappa()` 正式 predicate 重跑 512／768 filter-then-match；審查「covariate 只能增加」是否可加入 local target proxy 殺掉 Axis-B power | PCG64DXSM；source 四段擴至 `510000000..510000767`、`520000000..520000767`、`530000000..530000767`、`540000000..540000767`；額外 512 block 為 `810/820/830/840M` 各 512；768 replication blocks 為 `910–913M`、`920–923M`、`930–933M`、`940–943M` 各段 768；test/API-smoke ranges `670000000..670000007` 與 `680/681/682/683M` 各 64；本列所有 ranges 均為 development-only | 256 時未過濾亦失敗，故 DEV-0002 的 $\kappa$ 負面歸因撤回。完整 domain 的 512 blocks 僅 2/5 同時通過 pairs/coverage；768 的四個獨立 blocks全通過。768 source-of-record 得 361 pairs、coverage 0.4701、max SMD 0.1616、max KS 0.1080。$\kappa=1$ 在 512 得 194/492 pairs 且全 gate PASS；768 得 343/732、coverage 0.4686、max SMD 0.1686、max KS 0.1137。規格 v0.8 另加入 global-scalar/provenance/power-preservation qualification，吞掉 local continuum contrast 的新增 covariate 判 PROTOCOL-INVALID | none；未定義、未執行、未觀察任何 $K$ | none；上述全部 seeds 已 burned，不得作 confirmatory holdout；舊 512 單次正結果不再承重 | DEV-0002 的數據保留，但結論由「$\kappa=1$ 未解」更正為「256 對任何 domain 都不足」 | `docs/STAGE5C_ACCEPTANCE.md` v0.8；`docs/STAGE5C_C8_4_HARD_CONTROLS.md` §§2.1, 4–6；`analysis/stage5c_hard_controls.py` |
| DEV-0004 | 2026-08-27 | C8.4 out-of-sample feasibility 與 matched-cohort signal audit | 補做設計點固定後的 768-pool out-of-sample 驗證（因 `910–943M` 曾用於選擇 768，依 acceptance spec §5.3 不得回充可行性證據）；量測匹配前 signed SMD 以檢驗「global matching 不吃 local signal」是否成立；bootstrap 估 max-over-columns SMD 的維度效應 | PCG64DXSM；全新 out-of-sample blocks 為 `960/961/962/963M`、`970/971/972/973M`、`980/981/982/983M`，每段各 768；signed-SMD 與 bootstrap 診斷重用既有 `510/520/530/540M`、`910/911/912/913M`、`920/921/922/923M`、`960/961/962/963M` 的 768 pools，未新增抽樣；本列所有 ranges 均為 development-only | 三組 out-of-sample blocks 全部通過四道門檻：344/0.4479/0.1574/0.1076、335/0.4362/0.0905/0.0716、332/0.4323/0.1741/0.0843。匹配前 signed SMD 顯示 local density 差異大量洩漏進全域統計：`height_over_sqrt_n` 為 $+0.430/+0.463/+0.512/+0.366$（四組同號），`height_cdf_0.4/0.6` 與 `interval_abundance_2/4` 亦同號，`relation_density` 在零附近抖動。故「global matching 不會吃掉 local signal」的推論撤回；本文件確認範圍收窄為 matchability，residual discriminability 未確認。max-SMD 維度效應以 44 個 per-column 值 bootstrap：欄數 $11\to20$ 時 $E[\max]$ 由 0.105 升至 0.113、$P(\max>0.20)\approx0$，記為非阻塞診斷 | none；未定義、未執行、未觀察任何 $K$ | none；上述 12 段新 seeds 均已 burned，不得作 confirmatory holdout；`910–943M` 由 replication evidence 降級為選擇 768 的 exploratory evidence，同樣 burned | none；不消耗 candidate confirmatory budget | `docs/STAGE5C_C8_4_HARD_CONTROLS.md` §§4, 5.2–5.4, 8 |
| DEV-0005 | 2026-08-27 | C8.4 oracle attenuation 與 D.1-3 power audit | 以 like-for-like standardized effects 更正「matching 大量吃掉 local contrast」的推論；量化 Layer-1 estimator finite-$N$ 收縮；補查 arm N 等效性 claim 在保證樣本下界的 power | 重用已 burned 的 `960/961/962/963M`、`970/971/972/973M`、`980/981/982/983M` development pools；N cohort 診斷使用已 burned 的 development seeds；TOST power 另以不接觸任何登記 seed 的純分布計算／模擬；保留的 1.1B／1.2B ranges 未生成、未讀取 | 同 pair-count 的 random-vs-matched $d$ 為 $0.3859/0.4000$、$0.3598/0.3459$、$0.4269/0.4105$，平均只衰減約 $1.4\%$；先前 $0.552$ unpaired Cohen's $d$ vs $0.386$ paired $d$ 的比較因尺度不同而作廢。$\widehat L$ 的 expectation 約 $+0.057/-0.051$，相對 $L_\theta$ 向零收縮約 $38\%$。N 在 $\delta_N=0.15,n=576$ 時最保守 TOST power 約 $0.572$，故新增 $n_N\ge900$ gate（power 約 $0.910$；development 預期 $n\approx1041$ 時約 $0.958$），不放寬 equivalence margin | none；未定義、未執行、未觀察任何 $K$ | none；只用 burned development data 與純模擬，未觸及 1.1B／1.2B reserved witness ranges | none；不消耗 candidate confirmatory budget | `docs/STAGE5C_C8_4_HARD_CONTROLS.md` §4/§8；`docs/STAGE5C_D1_3_REFERENCE_PROBE.md` §§3, 4.6–4.7 |
| DEV-0006 | 2026-08-27 | D.1-3 residual-discriminability reference probe execution | 依 commit `49b5cf32` 凍結的 protocol 一次揭露 witness split，執行 Layer 1 與 P/N/Q 四個 claims；執行者另做兩項不改變判決、但未預登記的 baseline-leakage diagnostics | PCG64DXSM；P/Q 24 段為 `1_100_000_000 + 10^7 b + 10^6 j`、N 24 段為 `1_200_000_000 + 10^7 b + 10^6 j`，$b=0..5,j=0..3$，每段 768；randomization streams 依 frozen SHA256 rule；全部 48 段首次生成後 burned | 12 blocks 全過 gates；Layer1 $n=1014,d=+0.3801,p_{MC}=1/200001$；P 每側 $2304,d=+1.1311,p_{MC}=1/200001$；N $n=1140,d=+0.0015,p=3.074\times10^{-7}$ 且 TOST 等效；Q $n=1014,d=+0.8510,p_{MC}=1/200001$；四者皆過 Holm，adjudicator 判 **CONTROL-VIABLE**。兩項事後 diagnostics 未進 Holm、未改判；依 frozen §0 的 output-only rule 隔離其數值，不得作 evidence 或回流 construction | none；未定義、未執行、未觀察任何 $K$ | witness blocks $b=3,4,5$ 已揭露一次；全部 48 段永久 burned，不得作 future candidate holdout | none；candidate-independent development，不消耗 candidate confirmatory budget | `docs/STAGE5C_D1_3_PROBE_RESULTS.md`; `analysis/stage5c_reference_probe.py`; `tests/test_stage5c_reference_probe.py` |
| DEV-0007 | 2026-09-01 | C8 smearing／normalization／6a-S prereg | 在不生成任何新 control sample 的前提下，固定 C8 11 點共同使用的 probability-measure normalization、linear regulator、同 target finite-resolution random-measure metric、S1/S5/S6 門檻、finite-$N$ grid、seed manifest 與 failure semantics | 無 sampling；只作解析／結構設計。預留但尚未生成 PCG64DXSM seeds：plus `1_300_000_000 + 10^6 i + 10^4 j + k`、minus `1_400_000_000 + 10^6 i + 10^4 j + k`，$i=0..2,j=0..3,k=0..63$ | prereg 交付：$\varphi=1$、$\mathcal N=|\Sigma|$、$\epsilon=1/16$ Gaussian、80-mode Fourier signature、mean／energy margins 0.20、pair／ESS floor 32、coverage floor 0.005、$N=64,96,128$、4×64 blocks。未執行 6a-S，不報任何 selector PASS／FAIL | none；未定義、未執行、未觀察任何 $K$ | none；1536 個 reserved seeds 尚未生成或 burned，必須等 prereg commit 固定後才可一次執行 | none；不消耗 6a-E contrast 或 candidate confirmatory budget | `docs/STAGE5C_6A_S_PREREGISTRATION.md`; `analysis/stage5c_measure_prereg.py`; `tests/test_stage5c_measure_prereg.py` |
| DEV-0008 | 2026-09-01 | PR #12 pre-execution feasibility／null-bias audit | 在 1.3B／1.4B reserved streams 未生成前，獨立檢查 S1/S6 floor 可達性、energy-law estimator null bias、Fourier conjugation redundancy、$\epsilon$ sensitivity scope 與 Gaussian boundary mass statement；比較原 source-only depth band 與 order-dual pair-mass修法 | 外部 review 使用未完整列式的 2.6B development-only 區段，整段視為 burned、只作觸發審查的非 source-of-record evidence；本 repo 獨立核對使用 PCG64DXSM：plus `2_700_000_000 + 10^6 i + k`、minus `2_800_000_000 + 10^6 i + k`，$i=0..2,k=0..31$，共 192 seeds，全部 burned。兩 target 只各自做 floor feasibility，未形成或檢視 between-target contrast | 原 `source_depth_band(.8,1]` 在 $N=64/96/128$ 的兩個 target 各得 min pairs `2/4/8` 與 `2/3/6`，低於 32 比例 `1.000/.938/.625` 與 `1.000/.969/.531`，min coverage 約 `0.00136–0.00235`；Finding A 確認。改用 $d_-(x)+d_+(y)$ score-level pair-mass midquantile 後，五 bands 跨全部 audit cells 的 min pairs 於 $N=64/96/128$ 分別皆不低於 `106/216/397`，min coverage 皆不低於 `0.103/0.103/0.109`；不據此宣稱 reserved 6a-S PASS。解析確認 V-statistic 含 diagonal 產生 positive null bias，改 signed U-statistic；完整 80 shell 為 40 complex 自由度，改 nonredundant half-shell。S5 對 $\epsilon$ 的鑑別力不足，明文把 scale／boundary 驗收留給 E4；Gaussian mass preservation 限於 ambient $\mathbb R^4$ | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | none；1.3B／1.4B 仍完全未生成；2.6B external-review 區段與上述 2.7B／2.8B exact ranges 全部永久 burned | 修正發生於 prereg merge／reserved execution 前；不消耗 6a-E contrast 或 candidate confirmatory budget | `docs/STAGE5C_SELECTOR_FAMILY.md`; `docs/STAGE5C_6A_S_PREREGISTRATION.md`; `analysis/stage5c_selector_family.py`; `analysis/stage5c_measure_prereg.py`; `tests/test_stage5c_selector_family.py`; `tests/test_stage5c_measure_prereg.py` |
| DEV-0009 | 2026-09-02 | corrected PR #12 independent power／floor-risk audit | 在 correction head `a4c4887` 上獨立重驗全部 11 點的逐 causet floor、signed U-statistic null bias、$d_{\rm law}$ power scope 與最緊 floor cell；不更動任何 frozen constant、family member 或 capacity | 外部 review 使用與所有既有 development／reserved ranges 不相交的 PCG64DXSM 2.9B development-only 區段；因 exact seed manifest 未完整列入 repo，整個 2.9B 區段保守視為 permanently burned。11 點 × 3 個 $N$ × 2 targets × 64 causets 共 4224 次 floor evaluation；另對 `interval_exact(4)`, $N=64$ 每 target 各 384 causets。兩 targets 只逐臂檢查，未形成或解讀 between-target contrast | 全部 4224 evaluations 為 0 floor／coverage violations，overall min coverage $\ge0.0385$；五個 `endpoint_depth_mass_band` 在 $N=64$ 的已報 min pairs 為 101 以上，Finding A discharged。signed $\widehat E_U$ exact-null averages 約 $-3\times10^{-5}$ 至 $+9\times10^{-5}$，確認 V-bias 已移除；但 cross-$N$ stress comparison 的 $d_{\rm law}$ 多數僅約 `0.032–0.067`、最大已報 `0.165`，不足以接近 0.20，故該 gate 降級為 gross-breakage tripwire，通過不構成 law-stability 獨立證據。`interval_exact(4)`, $N=64$ 為已知 floor-binding cell：384 causets／target 的 minima `38/43`；development normal approximation 估正式 512 causets 至少一次低於 32 約 $3\%$，只作 pre-execution risk registration，觸發仍判 FAIL、不得改 floor 或排除 sample | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | none；1.3B／1.4B reserved streams 仍完全未生成；2.9B development segment 永久 burned | doc-only claim correction；不消耗 6a-E contrast 或 candidate confirmatory budget，不把 development audit 寫成 6a-S PASS | `docs/STAGE5C_6A_S_PREREGISTRATION.md`; `docs/STATUS.md` |
| DEV-0010 | 2026-09-02 | 6a-S $d_{\rm mean}$ tail-risk audit／runner freeze | 在 reserved execution 前登記 $d_{\rm mean}$ 最緊 null cell，並固定單臂 runner、write-ahead burned-seed ledger、contrast firewall 與 S1–S6 executable adjudicator | 外部 review 使用與 1.3B／1.4B、2.6–2.9B 及既有登記 ranges 不相交的 PCG64DXSM 3.0B development-only segment；exact manifest 未完整列入 repo，故整個 3.0B segment 保守視為 permanently burned。$N=64$ signature pool 每 target 768 causets；最緊 depth band 各做 5000 次同分布 64+64 block draws。runner freeze 本身只作 code／synthetic structural tests，不呼叫任何 preregistered seed | `endpoint_depth_mass_band(0.8,1.0)`, $N=64$ 的兩 target null $d_{\rm mean}$ mean `0.0628/0.0636`、p99 `0.122/0.123`、p99.9 `0.146/0.151`、5000 draws max `0.172/0.171`，0 次超過 0.20；登記為 binding cell 但不改 margin，正式超標仍 FAIL。新增 one-arm-only runner API；每 seed 在 generator 前先 append＋fsync burned claim；ledger 以 exclusive-create NDJSON 與 SHA256 chain 固定；per-causet／block-pair raw fields、signed $\widehat E_U$、arm／final verdict schema 完整；跨臂 combine 只接收 categorical verdicts；adjudicator 重算 S1–S6 並固定 `PROTOCOL-INVALID > FAIL > INCONCLUSIVE > PASS` precedence | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | none；1.3B／1.4B reserved streams 完全未生成；3.0B development segment 永久 burned | runner freeze precedes reserved execution；不消耗 6a-E contrast 或 candidate confirmatory budget | `docs/STAGE5C_6A_S_RUNNER_FREEZE.md`; `analysis/stage5c_6a_s_runner.py`; `tests/test_stage5c_6a_s_runner.py`; `docs/STAGE5C_6A_S_PREREGISTRATION.md`; `docs/STATUS.md` |
| DEV-0011 | 2026-09-02 | 6a-S reserved plus-arm execution incident／post-execution protocol audit | 依 frozen main `3bdc062a` 一次執行 plus arm；在 categorical `PROTOCOL-INVALID` 後，只讀該單臂 ledger 重算被 precedence 遮住的 S1／S5／S6，定位 identity-check defect 並決定 amendment blocker | PCG64DXSM；plus manifest `1_300_000_000 + 10^6 i + 10^4 j + k`，$i=0..2,j=0..3,k=0..63$，共 768 seeds，全部先 durable claim 再生成；raw NDJSON SHA-256 `32338ee83000c198747c1bd9cd5c9e98a5d054abde25e804be83533fe7de81e1`。minus 1.4B manifest 未 claim、未生成、未讀取；未形成 between-target contrast | 凍結 adjudicator 對 uniform-weight Kish ESS 的理論整數恆等式使用共用 $10^{-12}$ 絕對容差；roundoff 最大 $1.8645\times10^{-11}$，故 `all_relations` 與五個 depth bands 正式為 `PROTOCOL-INVALID`，其餘五點單臂 PASS。post-execution raw-field audit 對六個 invalid selectors 得 S1／S5／S6 failure counts 全為 0：min pairs `99`、min coverage `0.1009`、max $d_{\rm mean}=0.07763$、max $d_{\rm law}=0.04117$；mass／TV 最大誤差 $6.67\times10^{-16}$，無 non-finite 或 S2／S3／S4 false row。這不改判既有 verdict，只證明沒有被 precedence 隱藏的 scientific floor／margin failure；6a-S 未完成 | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | plus 1.3B 全部永久 burned 並依使用者明確授權公開完整 ledger；minus 1.4B 保持未揭露。不得重跑 plus、從原 ledger 靜默重判或把單臂 audit 回流成候選輸入 | 原 6a-S protocol-invalid；不消耗 6a-E contrast／candidate confirmatory budget。任何 replacement plus 或 minus 執行前，必須先 commit／review／merge protocol amendment，固定尺度穩健 ESS check 與 fresh-seed lifecycle | `docs/STAGE5C_6A_S_EXECUTION_INCIDENT.md`; `results/README.md`; `results/stage5c_6a_s_plus_protocol_invalid.ndjson.gz.part00`–`part17`; `docs/STATUS.md` |
| DEV-0012 | 2026-09-04 | 6a-S runner v2 full-arm development dress rehearsal | 依已 review／merge 且 main CI 通過的 commit `9504abf3989a57a75ebb1359c872a36ba4190549`，以正式 `run-arm` code path 一次執行 3.1B plus-target rehearsal；只封存 custody、record counts 與 categorical verdict，不公開或解讀 per-causet／block-pair 數值 | PCG64DXSM；manifest `3_100_000_000 + 10^6 i + 10^4 j + k`，$i=0..2,j=0..3,k=0..63$，共 768 seeds，均先 durable claim 再生成並永久 burned。實際 runtime：`sys.version=3.12.13 (main, Aug  7 2026, 02:25:39) [Clang 22.1.3 ]`、NumPy `2.3.5`、SciPy `1.17.0`。raw external NDJSON 6,842,118 bytes、SHA-256 `cf5f3584f3a8e193f0ef49a812c8acd41c1250c982581acb256ae7cbe03e352c`；protocol digest `1343eb8eeaa6c7fe22c0d0f12a01f5d080c3e76dc5014aabafb69b5e66629707`；start-registry hash `cfea86cf3d1aa827fad9daee8648bc07eb57a49cc48626b493f8a713fe90f2f2` | hash chain 與 schema 重驗通過；10,196 records：header 1、seed claims 768、generated 768、causet-selector 8,448、block-pair 198、arm-data-complete 1、arm-selector-verdict 11、arm-complete 1。categorical adjudication 為 11/11 `6a-S PASS`（`all_relations`、`links`、`interval_exact(1..4)`、五個 `endpoint_depth_mass_band`）；0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。此結果只證 runner v2 dress rehearsal mechanically clean，不是 between-target 或 selector-viability 結論 | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | 3.1B plus-development manifest 全部永久 burned；raw ledger 留在 checkout 外，未獲明確授權前不公開。不得重跑、不得與任何 minus ledger 配對，不得作 replacement control／comparison／calibration／power input | development custody milestone；不消耗 6a-E contrast 或 candidate confirmatory budget。DEV-0012 attestation／registry commit 經 CI 與獨立 review／merge 前，1.5B replacement plus 仍鎖定；1.4B minus 亦未 claim／未生成 | `docs/stage5c_6a_s_dress_rehearsal_attestation.json`; `docs/stage5c_6a_s_burn_registry.json`; external ledger SHA-256；`docs/STATUS.md` |
| DEV-0013 | 2026-09-04 | 6a-S replacement-reserved plus execution | 在 DEV-0012／attestation／registry 經 review、CI、merge 後，依 main `1e867e7a86640afd963f362482acf69ef3605823` 與同一 formal runtime 一次執行 1.5B replacement plus；其 categorical verdict 只依自身 ledger 與 frozen adjudicator，不引用 3.1B pattern 作解釋、校正或重判 | PCG64DXSM；manifest `1_500_000_000 + 10^6 i + 10^4 j + k`，$i=0..2,j=0..3,k=0..63$，共 768 seeds，均先 durable claim 再生成並永久 burned。prerequisite 為外部 DEV-0012 ledger SHA-256 `cf5f3584f3a8e193f0ef49a812c8acd41c1250c982581acb256ae7cbe03e352c`。實際 runtime：`sys.version=3.12.13 (main, Aug  7 2026, 02:25:39) [Clang 22.1.3 ]`、NumPy `2.3.5`、SciPy `1.17.0`。raw external NDJSON 6,843,989 bytes、SHA-256 `1e515ca81c3e32fb11ff7e3a90d810a1e5264ce5217fc722775f3765165696cc`；protocol digest `1343eb8eeaa6c7fe22c0d0f12a01f5d080c3e76dc5014aabafb69b5e66629707`；start-registry hash `cb18709d0024f4e4d58de870b8537491885b848a948c84dc87d079a2e3feabda` | hash chain 與 schema 重驗通過；10,196 records：header 1、seed claims 768、generated 768、causet-selector 8,448、block-pair 198、arm-data-complete 1、arm-selector-verdict 11、arm-complete 1。此 arm 自身 categorical adjudication 為 11/11 `6a-S PASS`（`all_relations`、`links`、`interval_exact(1..4)`、五個 `endpoint_depth_mass_band`）；0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。這是單臂正式 verdict，不形成 combined verdict 或 selector viability 結論 | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | 1.5B replacement-plus manifest 全部永久 burned；raw ledger 留在 checkout 外，未獲明確授權前不公開。不得重跑、不得引用 DEV-0012 解釋本 arm、不得在 1.4B 前形成 between-target contrast | replacement-plus custody milestone；不消耗 6a-E contrast 或 candidate confirmatory budget。DEV-0013 attestation／registry commit 經 CI 與獨立 review／merge 前，1.4B minus 仍鎖定 | `docs/stage5c_6a_s_replacement_plus_attestation.json`; `docs/stage5c_6a_s_burn_registry.json`; external ledger SHA-256；`docs/STATUS.md` |
| DEV-0014 | 2026-09-04 | 6a-S replacement-reserved minus execution | 在 DEV-0013／plus attestation／registry 經 review、CI、merge 後，依 main `ce8bd8b0fd2930ddc746604588e807c79825e8be` 與相同 formal runtime 一次執行 1.4B replacement minus；本 milestone 只封存 minus 單臂 custody 與 categorical verdict，未呼叫 combiner、未形成或讀取 between-target numerical contrast | PCG64DXSM；manifest `1_400_000_000 + 10^6 i + 10^4 j + k`，$i=0..2,j=0..3,k=0..63$，共 768 seeds，均先 durable claim 再生成並永久 burned。prerequisite 為外部 DEV-0013 plus ledger SHA-256 `1e515ca81c3e32fb11ff7e3a90d810a1e5264ce5217fc722775f3765165696cc`。實際 runtime：`sys.version=3.12.13 (main, Aug  7 2026, 02:25:39) [Clang 22.1.3 ]`、NumPy `2.3.5`、SciPy `1.17.0`。raw external NDJSON 6,851,483 bytes、SHA-256 `61139d83b2ad361073150c293b87883e12cdc6a148e49de72cb3eb9e9944d853`；protocol digest `1343eb8eeaa6c7fe22c0d0f12a01f5d080c3e76dc5014aabafb69b5e66629707`；start-registry hash `f80267225ac11b491c273ee13914489c0fa3ba1cb134dec35cc1aa353d71fc77` | hash chain 與 schema 重驗通過；10,196 records：header 1、seed claims 768、generated 768、causet-selector 8,448、block-pair 198、arm-data-complete 1、arm-selector-verdict 11、arm-complete 1。minus arm 自身 categorical adjudication 為 11/11 `6a-S PASS`（`all_relations`、`links`、`interval_exact(1..4)`、五個 `endpoint_depth_mass_band`）；0 `PROTOCOL-INVALID`、0 `INCONCLUSIVE`。兩臂皆通過臂內 6a-S 不預示任何 contrast 方向或大小 | none；未設計、import、執行或觀察任何 $K$；未計算 primary endpoint | 1.4B replacement-minus manifest 全部永久 burned；raw ledger 留在 checkout 外，未獲明確授權前不公開。不得重跑；不得評論 plus／minus ledger size 差異；DEV-0014 複核前不得執行 combined adjudication | replacement-minus custody milestone；不消耗 6a-E contrast 或 candidate confirmatory budget。DEV-0014／final registry commit 經 CI 與獨立 review／merge 前，不執行 combiner或任何 endpoint 計算 | `docs/stage5c_6a_s_burn_registry.json`; external ledger SHA-256；`docs/STATUS.md` |
| DEV-0015 | 2026-09-05 | 6a-S replacement categorical combine | 在 DEV-0014／final registry 經 review、CI、merge 後，於 clean main `4342b6af2917373ff549cc9084e6cb7966c431ea` 手動重算並核對兩份 registered input hashes，再一次執行 frozen categorical-only combiner；不修改 runner、不開啟 6a-E、不形成 numerical contrast | inputs：1.5B plus SHA-256 `1e515ca81c3e32fb11ff7e3a90d810a1e5264ce5217fc722775f3765165696cc`、1.4B minus SHA-256 `61139d83b2ad361073150c293b87883e12cdc6a148e49de72cb3eb9e9944d853`。combiner 重新驗證兩臂 hash chain／schema／categorical adjudication、plus→minus positional order、共同 protocol digest `1343eb8eeaa6c7fe22c0d0f12a01f5d080c3e76dc5014aabafb69b5e66629707` 與逐字相同 runtime。external combined NDJSON 4,718 bytes、SHA-256 `3bc4c643aca21fd7f8cf7695fe0af0720ddd0c760b78830bf1cfb0101cf02b20` | combined ledger 共 12 records：header 1、selector-verdict 11；11/11 final verdict 均為 `6a-S PASS`。header 固定 `target=categorical-verdicts-only`、`between_target_numeric_data=ABSENT_BY_SCHEMA`，rows 只含 selector／parameters、plus／minus categorical verdict 與 final categorical verdict。此結果完成 6a-S batch prefilter，只表示 11 selectors 可進 6a-E，不是 `SELECTOR-VIABLE`、target separation 或 primary-endpoint 證據 | none；未設計、import、執行或觀察任何 $K$；未計算 $\mathfrak I_G$ 或 primary endpoint | 沒有生成或重用 seed；三份 raw ledgers 均留在 checkout 外，未獲明確授權前不公開。未直接檢視 per-causet／block-pair 數值，未形成 between-target numerical contrast | 6a-S prefilter milestone；不消耗 6a-E contrast 或 candidate confirmatory budget。下一步必須先凍結含 $\mathfrak I_G$ 完整路徑、near-zero gate 與 selector 進場規則的 6a-E preregistration，並經獨立 review／merge，之前不得打開 arm numerical fields | `analysis/stage5c_6a_s_runner.py`; external input／combined ledger SHA-256；`docs/STAGE5C_6A_S_PREREGISTRATION.md`; `docs/STATUS.md` |
| DEV-0016 | 2026-09-06 | 6a-E item-2 joint-law calibration | 在任何正式 6a-E manifest、arm ledger 或 endpoint 存在前，以 known 4D Gaussian joint law 分開驗 matched-cohort cluster covariance consistency 與 finite-sample null coverage／type-I calibration；另用刪除 cross-arm blocks 的錯誤 schema 作 falsifier，並以 planted feature pools觸發 matching attrition／failure paths | PCG64DXSM development-only streams；每格 identity 由 `development-only-item2-null-calibration-not-6a-e`、$m$、$\rho$、32 independent clusters、2048 replications 的 SHA-256 唯一導出。$m\in\{192,384\}$、$\rho\in\{-3/4,0,3/4\}$；不是 item-9 manifest，沒有 claim 或保留正式 seed。matching suite 是 deterministic arrays、無 RNG、無 endpoint | 六個正確-schema cells 的 covariance maximum standardized discrepancy $\le2.505$，0.95 coverage 為 0.9404–0.9517，全部落在事前 99.9% binomial acceptance interval；錯誤 independent-marginals schema 於 $(192,-3/4)$ coverage 0.8418、type-I 0.1582，明確被拒。256/256 clean、191/256 cohort failure、192/600 coverage failure、zero-match 與 zero-scale 均得預期 typed verdict | none；未設計、import、執行或觀察任何 $K$ | none；未讀任何 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；development simulation stream 不得回充 selection／confirmation／power | none；純 candidate-independent protocol calibration，不配置 scientific alpha、effect floor、equivalence margin 或 confirmatory budget | `docs/STAGE5C_6A_E_JOINT_MATCHED_LAW.md`; `analysis/stage5c_joint_matched_law.py`; `tests/test_stage5c_joint_matched_law.py` |
| DEV-0017 | 2026-09-07 | DEV-0016 falsifier capability-boundary correction | 依 PR #26 initial-head 獨立複核，區分「刪除 nonzero cross-arm blocks」與「covariance target 正確但 reference df 錯置」兩類 falsifier；保留 DEV-0016 原列，追加其能力邊界，不把低檢定力的未拒絕寫成認證 | 獨立 reviewer 重寫 exact-Gaussian Hotelling simulation，只借用 planted covariance 定義，使用未列入 repo、不得回充正式 6a-E 的 development-only 200,000 replications；本修訂本身不新增 repo RNG stream、不生成 seed | correct paired schema 在 $\rho=-3/4,0,3/4$ 的 coverage 為 0.9494–0.9500，符合 exact 0.95；`independent-marginals` 在 $\rho=-3/4$ 為 0.8378、$\rho=3/4$ 為 0.99997，重現 cross-block falsifier。$\rho=0$ 為 0.9591：因 cross blocks 真為零，covariance target 正確，錯誤只在 reference df；DEV-0016 的 2048-rep／99.9% band 無力穩定檢出這個約 0.009 shift。故 $\rho=0$ 未拒絕不構成 falsifier-success 證據；items 4／5 須另交付有事前 power 或解析 oracle 的 df-only falsifier | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；review simulation 不得作 selection／confirmation／power input | none；doc-only capability correction，不改 scientific alpha、effect floor、equivalence margin 或 confirmatory budget | `docs/STAGE5C_6A_E_JOINT_MATCHED_LAW.md`; `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`; `docs/STATUS.md` |
| DEV-0018 | 2026-09-07 | 6a-E item-7 E4 fixed-scale well-posedness feasibility | 在任何正式 6a-E manifest、arm ledger 或 candidate endpoint 存在前，固定 $\epsilon=1/16$ Gaussian-mixture topology、contact／box／causal leakage、pairing existence、continuum enclosure與兩個 independent numerical paths；另注入 resource exhaustion 與 estimated-error undercoverage capability check | deterministic three-atom interior mixture、two-atom near-boundary／near-contact mixture及 malformed synthetic inputs；無 RNG、無 seed、無 candidate data。$\theta=(-0.4,0,0.4)$；enclosure pair-axis levels $(16,32,64)$、transverse cells $n/4$、64-ULP outward margin；GL order 32；Genz–Malik `rtol=2^{-14}`、`atol=2^{-30}`、cap 4096 | 完整 $\theta$ suite 中 GL32 與 Genz–Malik 均落在 analytic positive-cell enclosure 並通過 item-3 closed-ball／strict-nonzero certification；near-boundary／near-contact case leakage 非零但不 renormalize 且 pairing clean。SciPy algorithm error 明確只作 diagnostic；validated $\eta_Q$ 由 enclosure farthest-corner distance 產生。注入 non-converged adaptive status 得 `INCONCLUSIVE/ADAPTIVE_RESOURCE_CAP`；boundary/contact centres、非 probability weights、超 cap atoms與未登記 $\theta$ 均在 pairing 前拒絕 | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；deterministic planted matrices不得作 selection／confirmation／power input | none；純 candidate-independent protocol feasibility，不配置 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0019 | 2026-09-08 | DEV-0018 review-finding correction | 依 PR #28 automated review，補齊 adaptive diagnostic 的 non-finite fail-closed 分支，並消除 sub-ULP strict geometry 被 CDF limiting-value 捨入誤判的路徑；保留 DEV-0018 原列，不把獨立 reviewer 對舊 head 的 GO 延伸到修訂 head | deterministic positive subnormal geometry 與 monkeypatched backend outputs；無 RNG、無 seed、無 candidate data，不變更任何 frozen E4 數值常數 | finite matrix 搭配 non-finite algorithm-error diagnostic 現固定為 `INCONCLUSIVE/NONFINITE_BACKEND`；strict topology 由 pairing 前的 exact binary64 coordinate inequalities 驗證，CDF retained/leakage 只作有限 probability diagnostic，故正 sub-ULP 座標／gap 即使顯示 limiting retained masses $1/16$／$1/4$ 仍不被誤拒。兩條精準 regression 鎖定此行為 | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；修訂 head 仍須重新 review／CI | none；review correction，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0020 | 2026-09-08 | DEV-0019 analytic leakage-bound correction | 在 revised head exact-merge 前依 refreshed automated review 重驗 finite-box Gaussian mass；確認 opposite-boundary tail 使「strict interior 推出 box leakage $<15/16$」本身為假，而不只是 binary64 CDF 判定問題；保留 DEV-0018／0019 原列並再次撤回對舊 head 的合併資格 | deterministic smallest-positive-binary64 geometry；400-digit `mpmath` analytic oracle；無 RNG、無 seed、無 candidate data，不變更任何 frozen E4 數值常數 | 一維 open-boundary retained-mass infimum 為 $b_*=\Phi(16)-1/2=1/2-\Phi(-16)$，故四維 box leakage 的正確 strict bound 是 $1-b_*^4$，略大於 $15/16$。high-precision regression 確認 sub-ULP plant 的 exact box leakage 嚴格大於 $15/16$ 且嚴格小於 $1-b_*^4$；causal leakage $<3/4$ 不受 opposite-box tail 影響。binary64 diagnostics 仍不得重新裁決已驗證 topology | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；再次修訂 head 仍須重新 review／CI | none；analytic-contract correction，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0021 | 2026-09-08 | DEV-0020 constraint-preserving hardening | 重驗把正確 universal boundary-limit 界寫回契約是否會意外放寬原 $15/16$ gate；決定保留原 gate，將 strict topology validity 與 leakage admissibility 分開，並以 cancellation-safe arithmetic 實際裁決 mixture mass | deterministic interior／smallest-positive-binary64 mixtures；`erf` near-boundary gain、`erfc` opposite-tail、`log1p`／`expm1` 與 `math.fsum`；400-digit oracle 不變；無 RNG、無 seed、無 candidate data | 新 `box_leakage_bound_validated` 在 rounded retained mass 等於 $1/16$ 時仍能保留約 $10^{-58}$ 尺度的負 excess，故 sub-ULP plant 為 topology-valid 但 `STRUCTURAL_LEAKAGE_INVALID`。一般 interior、near-boundary／near-contact plants 仍 clean，原 $<15/16$ gate 未放寬；universal $1-b_*^4$ 只保留為解析背景，不作替代 acceptance threshold | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；再次修訂 head 仍須重新 review／CI | none；constraint-preserving review hardening，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0022 | 2026-09-09 | DEV-0021 weight-normalization correction | 依 PR #28 head `996ceb24` automated review，檢查 cancellation-safe mixture excess 是否與 validator 的 $10^{-12}$ probability-sum tolerance 一致；確認只加權 per-atom excess 會漏掉 normalization offset | deterministic single boundary-near atom；unit weight 與 `1-5e-13` underweight inputs；無 RNG、無 seed、無 candidate data，不改既有 tolerance 或 gate | 完整 retained-mass excess 改為 $\sum_iw_i(B_i-1/16)+(\sum_iw_i-1)/16$，兩部分進同一 `math.fsum`。regression 確認 atom 在 unit weight 時通過，但 accepted underweight mixture 的 rounded retained mass 不大於 $1/16$ 且固定 `STRUCTURAL_LEAKAGE_INVALID`；舊缺項會在此案例誤過 | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；再次修訂 head 仍須重新 review／CI | none；fail-closed completeness correction，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0023 | 2026-09-09 | DEV-0022 causal normalization correction | 依 PR #28 head `f622404f` exact-head automated review，檢查 causal leakage gate 是否也完整納入 validator 容許的 probability-sum tolerance；確認 strict per-atom causal gaps 不足以在 $\sum_iw_i<1$ 時推出 mixture retained mass $>1/4$ | deterministic single atom with one-ULP positive causal gaps；unit weight 與 `1-5e-13` underweight inputs；無 RNG、無 seed、無 candidate data，不改既有 tolerance 或 gate | 新增 cancellation-safe causal excess：以 `erf(gap/(2*epsilon))`、`log1p`／`expm1` 保存 one-ULP gain，並將 $(\sum_iw_i-1)/4$ 與 weighted per-atom excess 放入同一 `math.fsum`。regression 確認 box gate 仍通過，但 accepted underweight mixture causal retained mass 不大於 $1/4$ 時固定 `STRUCTURAL_LEAKAGE_INVALID` | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；再次修訂 head 仍須重新 review／CI | none；fail-closed completeness correction，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0024 | 2026-09-09 | DEV-0023 exact weight-sum correction | 依 PR #28 head `8b4e5009` exact-head automated review，檢查 `math.fsum` 最終捨入是否仍可消掉小於半 ULP 的真實 normalization deficit；確認 `[0.5,nextafter(0.5,0)]` 的精確 binary64 總和為 $1-2^{-54}$，但 `fsum` 回傳 1 | deterministic duplicated atom with one-ULP causal gaps；兩個 weights 的普通總和捨入為 1；100-digit `mpmath` oracle；無 RNG、無 seed、無 candidate data，不改既有 tolerance 或 gate | probability-sum validation 與 box／causal mixture-excess 判號改用輸入 binary64 的 exact dyadic rationals；normalization offset 不再先捨入成 binary64。regression 確認 box gate 通過，但高精度 causal retained mass 低於 $1/4$，故固定 `STRUCTURAL_LEAKAGE_INVALID` | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；再次修訂 head 仍須重新 review／CI | none；fail-closed arithmetic correction，不配置或消耗 scientific alpha、effect floor、equivalence margin、df-only falsifier 或 confirmatory budget | `docs/STAGE5C_6A_E_WELLPOSEDNESS.md`; `analysis/stage5c_e4_wellposedness.py`; `tests/test_stage5c_e4_wellposedness.py`; `docs/STATUS.md` |
| DEV-0025 | 2026-09-12 | 6a-E items 4／5 statistical-region forms | 在任何正式 6a-E seed、arm ledger 或 candidate endpoint 存在前，固定 E1／E2 二維 simultaneous region、E2 same-target null-pair identities、E3 ordered component rules、item-3 numerical-error propagation與 df-only falsifier；避免以 observed covariance 選 projection 或以 matched-pair count冒充 inferential df | 無 RNG、無 seed、無 candidate data。region 使用 endpoint sharp widths $(3,1)$、Bonferroni–Student rectangle、independent-cohort df $B-1$、$B\ge32$、item-2 calibrated matched-count domain $[192,384]$、local $\alpha\le0.01$；E2 A/B spec 不接受 seed且不呼叫 generator；df-only oracle 固定 $B=32,m=192$ 的 exact Gaussian Student law | E1 complete region 須嚴格離開 closed $1/20$ normalized effect box；兩個 E2 null regions須各自嚴格進入 open $1/20$ box。E3 chiral／diffusion floors固定為解析最小 effect $1/5$ 的一半；wrong-support 以保留 cross-arm covariance 的 paired contrast region嚴格清除完整域 gap $0.0513032\ldots$ 的一半，明確取代 item-6 早期 marginal-region 不相交寫法。item-3 per-endpoint error只沿 matched indices以 triangle inequality向外加入。df-only falsifier保持 covariance target 不變、只把 df $31\to6143$，解析 per-component coverage $0.995\to0.991453\ldots$，故無 Monte Carlo power ambiguity | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint；本 delivery 待獨立 review／CI／merge | none；只固定 region forms與既有 $\alpha$ 上限；item 8 仍須配置完整 claim-family spending、successor reserve及 detection／equivalence power-derived cohort floors | `docs/STAGE5C_6A_E_STATISTICAL_REGIONS.md`; `analysis/stage5c_statistical_regions.py`; `tests/test_stage5c_statistical_regions.py`; `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`; `docs/STATUS.md` |
| DEV-0026 | 2026-09-13 | DEV-0025 interval/provenance hardening | 依 PR #30 initial head `2f97f84e` exact-head automated review，檢查 strict region boundaries 的 directed rounding、item-3 error provenance及多步 numerical-radius rounding；確認三者均可在原 API 造成 false PASS 或無法證明輸入身分 | reviewer raw $3\\times0.05$ boundary、192 identical pairs 的 binary64 errors `2.1286740303373657`／`0.8897833198641344`，以及 failed／錯 certification ID／錯 pool／錯 arm／錯 endpoint typed injections；無 RNG、seed或 candidate data | statistical／total widths向上捨入，region lower／upper與 normalization分別向外捨入；`CertifiedEndpointPool` 綁定 CLEAN item-3 result、frozen ID、pool、arm與 matched endpoint row；pair addition、總和與除以 $M$ 以 exact rationals完成後向上捨入，並由綁定 IDs／arms／$B$／$M$ 的 `ValidatedNumericalHalfWidth` 進入 builder，拒絕裸 vector或跨 comparison 移用。原 head GO 被 supersede，修訂 head須重新 review／CI | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint | none；不改 $B\\ge32$、$\\alpha\\le0.01$、effect／equivalence floors、df-only oracle或 item-8 multiplicity／power義務 | `docs/STAGE5C_6A_E_STATISTICAL_REGIONS.md`; `analysis/stage5c_statistical_regions.py`; `tests/test_stage5c_statistical_regions.py`; `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`; `docs/STATUS.md` |
| DEV-0027 | 2026-09-13 | DEV-0026 producer-bound provenance／E3 normalization correction | 依 PR #30 head `42cc356f` exact-head automated review，檢查 typed wrappers 是否仍可由 caller 手造或 relabel，以及 E3 direction-zero equivalence 是否完整沿用 directed normalized bounds；確認公開 numerical-width constructor、事後 pool labels與 raw binary64 margin 均可造成 false PASS | direct CLEAN `CertificationResult`／direct zero `ValidatedNumericalHalfWidth` injections、另一 pool／arm／row provenance，及 reviewer binary64 upper `0.15 < 3*0.05` 但 directed normalization 恰為 `0.05` 的 strict-boundary case；無 RNG、seed或 candidate data | `certify_pairing` 現把 `EndpointCertificationProvenance` 與 result 同時 producer-seal；pool adapter 不收 caller labels，只從 sealed rows 推導 identities。numerical width 無公開建構路徑，只由 matched aggregation 的 private token 產生。E3 equivalence 直接比較 outward normalized bounds，恰觸 `0.05` 固定 `FAIL`。`42cc356f` 的 GO 被 supersede，修訂 head須重新 review／CI | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint | none；不改 $B\\ge32$、$\\alpha\\le0.01$、effect／equivalence floors、df-only oracle、closure matrix或 item-8 multiplicity／power義務 | `docs/STAGE5C_6A_E_CERTIFICATION.md`; `docs/STAGE5C_6A_E_STATISTICAL_REGIONS.md`; `analysis/stage5c_numerical_certification.py`; `analysis/stage5c_statistical_regions.py`; `tests/test_stage5c_statistical_regions.py`; `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`; `docs/STAGE5C_D1_3_OBSERVABLE_CONTRACT.md`; `docs/STATUS.md` |
| DEV-0028 | 2026-09-16 | DEV-0027 source-row custody／ensemble-binding correction | 依 PR #30 head `e10c6d37` exact-head automated review，檢查 producer seal 是否只是認證 caller 自報 labels，以及同 arms／$B$／$M$／law ID 的不同 matched ensembles 能否互換 authenticated numerical width；兩者均可造成較小 error radius 被套到錯誤 source | arbitrary `provenance=` keyword與直接 `EndpointCertificationSourceRow` construction；兩個 counts／arms／law ID 完全相同但 pool／calibration identities 不同的 deterministic ensembles；無 RNG、seed或 candidate data | `certify_pairing` 移除任意 provenance keyword；完整 implementation pool 先由 private-token producer綁成 payload＋identity同體的 source rows，row index只由 enumeration產生。numerical width與 region input另各自綁定 canonical source-ensemble SHA-256，納入 matching identities／indices、matched endpoints與 ensemble statistics，fingerprint 不同即拒絕。`e10c6d37` 的 GO 被 supersede，修訂 head須重新 review／CI；item 9仍須把 pool identity與正式 custody manifest鎖定 | none；未設計、import、執行或觀察任何 $K$ | none；未讀 arm ledger、未生成或 claim 正式 6a-E seed、未形成 arm endpoint | none；不改 item-3 error calculus、$B\\ge32$、$\\alpha\\le0.01$、effect／equivalence floors、df-only oracle、closure matrix或 item-8 multiplicity／power義務 | `docs/STAGE5C_6A_E_CERTIFICATION.md`; `docs/STAGE5C_6A_E_STATISTICAL_REGIONS.md`; `analysis/stage5c_numerical_certification.py`; `analysis/stage5c_statistical_regions.py`; `tests/test_stage5c_statistical_regions.py`; `docs/STAGE5C_6A_E_PREREGISTRATION_DRAFT.md`; `docs/STAGE5C_D1_3_OBSERVABLE_CONTRACT.md`; `docs/STATUS.md` |

## 另軌 X 紙上開發的 current 權限對照

[ACT-X-0001／E0](STAGE5C_EXPLORATION_ACTIVATION.md) 經核准合併 main 後，才允許
另軌紙上 X-I／X-C。上方 DEV 列的 candidate-independent scope／數字是原時點歷史，
不改寫為探索候選結果。日後 X 新 entry 須另列 X problem／model version、active SHA、
來源與 EXP 依賴、定義域／條件前提、採用／失敗／撤回及對 criterion 的影響；
不冒稱 candidate-independent，不能因不佔統計預算就執行 RNG／producer／正式 runner。
本次尚無 X model／新 DEV 科學 entry；權限決定在 activation register、接觸在 EXP-0021。

## 紙上 X 問題登記（不冒稱模型或科學結果）

| Problem ID | 操作者選擇／權限 | 產物與來源 | 模型／執行／判決 |
| :--- | :--- | :--- | :--- |
| X-SIGNAL-RESPONSE-P0.1 | 本輪選擇訊號回應；ACT-X-0001 生效 SHA `0c386716701589c9a6b0b799636a808aacb9ade5` | [只定問題契約](foundations/signal_response_problem_contract_v0_1.md)，依公開 B4／B6 的必要條件、Q／Z／R／L；EXP-0022。有限宣告紀錄窗口、準備／接收／回應／回讀的識別與實現義務 | model ID NONE；未定 operator／law／state／材料／參數，未有推導結果或 scientific PASS；無新 RNG／seed／producer／主機／量測。契約待 exact-head 複核，失敗或後續改版仍另追加 |

### X-SIGNAL-RESPONSE-P0.1 r2：模型前修訂（2026-10-12）

r1 保留在 PR #79 舊 head `373607d4d9f3314845f44b1356affa9ac6aaaa97`，未獲 GO。
Claude 發現「A 回讀依賴 A 準備」可以只靠 A 的本地記憶滿足，故不承擔回訊判別。
r2 要求 A→B 的 B 完整接收分布依賴合法 A 準備干預；固定 A 準備／記憶後，B→A
的 A 回讀依賴 B 回應，且事前合法無回應對照中該依賴消失。共同初態／事後挑選、
外部標籤直入 A、只靠 A 記憶均不充數；窗口型別與 B 自動／可選回應必須申報。
來源／閱讀申報見 EXP-0023–0024。這是未構造模型、未有輸出前的問題契約修訂；
model ID NONE，不是正式 gate／core／margin 變更、科學結果、attempt 或模型搜尋。

### X-SIGNAL-RESPONSE-P0.1 r3：請求串接（2026-10-13）

r2 保留在 PR #79 舊 head `7722b0fe5c226b1a35b8023edbc812d6965eda0e`，未獲 GO。
Claude 本輪指出兩段可由不相干的單向通道滿足（其提出的獨立信標例），不保證 B
回應 A。GPT 未實作或運算此例；在 model ID NONE 時追加回訊欄位來源分隔與串接：
固定 B 設定／自動規則，正常時 A 回訊欄位分布隨 A 合法準備不同，同一合法無回應
對照中相同。A 的準備記憶另記，不要求兩欄統計獨立；完整 law 仍須說明實際路徑。
兩段、對照與其他 r2 限制保留，無串接不構成回訊；來源 EXP-0025–0026。
沒有模型、law／材料／state／參數、診斷／RNG／seed／量測或正式 criterion 改動。

## 首份具名紙上 X-C 模型（2026-10-13；契約定案後）

PR #79 r3 原 head GO 後合併 `ac2226ee08a8babf71e326a7aabcd71388e24515`，tree
`312e3142add7460ddeab129bc8c090bf4b8f1f7e` 相同。此時問題契約已定案，才提出以下
紙上構造；舊 model ID NONE 列是各次模型前時點，原文保留。來源 EXP-0027–0028。

| X model ID | 問題／法則與來源 | 紙上結果／採用與限制 | 執行／formal 狀態 |
| :--- | :--- | :--- | :--- |
| X-SIGNAL-DELAY-RELAY-v0.1 | [X-C 延遲回訊研究](foundations/conditional_delay_relay_signal_study_v0_1.md)，依定案 P0.1 r3目標設計：外加同步tick、字母表⊥／0／1、雙向有向移位鏈、正延遲、B局部 XOR、靜默η=0、A回訊只讀返回末端。全部參數於law中事前聲明，無量測挑選 | 待複核歸納給出 B接收在m、回應發出在m+d、A返回在T=m+d+n；H≥T時兩段／同一對照／串接滿足，短窗口不延長。採作條件式有限符號law存在／自洽例，理想無串音等輸入未由物質實現，不稱物理裝置或L0湧現 | 新紙上模型已構造，未實作／執行／RNG／seed／producer／量測；沒有formal K、attempt、scientific PASS，條件結果待獨立複核 |
| X-SIGNAL-BEACON-CONTROL-v0.1 | 同研究的限定變體，只將B輸出改成外加clock在固定m時發b、不讀接收內容；源自Claude r2信標反例，此時才作具名law與解析 | H≥T時兩段與無回應對照成立，但固定b不依A準備，故無串接，不構成回訊；負結果保留，不能只列成功模型或改r3容納它。不推成所有自動回應器no-go | 只紙上定義／推導，無新計算／數據／formal verdict |


## PR #80 解析複核與下一問題登記（2026-10-13）

Claude 對 `f1017f88…`／`429da9a1…` 給 GO；CI #261 綠後原樣合併
`0f88bf2e46e0864bdffba865e81eeefce0cc428f`，tree相同。舊表的待複核是提交時點。
兩項解析現僅在 C1–C6／H≥T 限定已確認，物理模型／詮釋仍探索；短窗口、
未發送／靜默及信標否定均保留，沒有重跑模型或改 law／公式／r3。
reviewer 的確定性窮舉與作者接觸另見 EXP-0029–0030，不列新的 DEV 科學結果。

| Problem ID | 操作者選擇／權限 | 產物與來源 | 模型／執行／判決 |
| :--- | :--- | :--- | :--- |
| X-CAUSAL-TRANSPORT-C2-P0.1 | 本輪選 C2 因果傳輸；ACT-X-0001 僅紙上，生效 SHA `0c386716701589c9a6b0b799636a808aacb9ade5` | [只定問題契約](foundations/causal_transport_c2_problem_contract_v0_1.md)，由回訊研究外加 C2、公開 B2／B5、B3／B4、B4／B6 與 BHS 原文作用域啟發；先問所有有限無標記偏序上確定性非空有向同構等變統一有界出支持的存在性，物理傳輸橋接另列 | 本問題新 model ID NONE；沒有選擇法、K／law、具名反例、參數值、數值結果或新執行。契約待獨立複核；無 scientific PASS、seed／producer／主機／量測授權。若窄類否定，不擴張為所有訊號 no-go |

補明既有研究 C4 的可選 b／靜默 η 與無回應替換，README 改為現行 ACTIVE；
只是回應模式與狀態校正，不在此登記新的模型變體或放寬回訊判準。


## C2 P0.1 退回、小結論與 P0.2 登記（2026-10-13）

PR #81 r1 `02645cae…`／`6d4436e7…` 未 GO。Claude 在複核、任何新模型構造之前
提出 p 加 k+1 個互不可比未來的星形反例；自同構使非空支持必為全部，超過 k。
原四項聯立限定否定已由作者紙上覆核，舊題／量詞保留，不擴張成物理no-go。
上段原題待複核列是歷史，不能據它再開始那份存在性研究。沒有改模型或新運算。

| Problem ID | 操作者決策／來源 | 研究義務 | 模型／執行／判決 |
| :--- | :--- | :--- | :--- |
| X-CAUSAL-TRANSPORT-C2-P0.2 | 本輪明選方向1；Claude提出方向與星形反例，作者讀Johnston2008v2全文及1701.07212v5限定§2.1–2.2；EXP-0031–0032 | [只定問題契約](foundations/causal_transport_c2_problem_contract_v0_2.md)：固定3+1維m=0、外加Minkowski／Poisson校準、文獻link-path係數、完整測試類及平均／方差量詞；平均文獻基線不當新發現，單次漲落不能以平均代答 | 新model ID NONE；未構造新kernel／law、求解、撒點、RNG、數值診斷／seed／producer／主機／量測。原r3不變；契約待exact-head，沒有scientific PASS |

下一份只在契約定案後作紙上參照類／誤差與漲落研究。若權重或尺度要改，先保留
指定類的失敗／未決，另立問題，不在結果後擬合或放寬；正式資格與OPEN不變。


## P0.2定案後的具名文獻實例與M／V研究（2026-10-13）

#81 r2 head b0f53948／tree3e415ff4原核准內容經CI #264後合併
`c5bc9c6533f34c3121f793e68e3710cc9f67f6e5`，tree相同。契約定案後才作本項
紙上實例化與推導；舊待審／model ID NONE列保留為提交時點。

| 具名研究／參照 ID | 問題與選擇 | 本次解析／限制 | 執行與狀態 |
| :--- | :--- | :--- | :--- |
| X-C2-LINK-MV-v0.1；X-C2-JOHNSTON-LINK-v0.1 | [P0.2 M／V研究](foundations/c2_johnston_link_mv_study_v0_1.md)，固定m=0之文獻aχlink核，外加Minkowski／Poisson／D／x／L／φ，零擬合；來源EXP-0033–0034 | M是文獻覆核，給null座標、來源點與平均誤差界；V為主要義務，用共享Π的精確covariance、不同方向重疊上界與全部近方向／vertex／tails分割，提出Var→0及粗上界、機率量詞。不是field-first、sampled detectors、器件回訊、Dirac或L0湧現 | 已有具名紙上參照實例，不是formal候選。全部新解析待exact-head，未執行／撒點／RNG／數值／symbolic診斷／producer／seed／主機／量測；沒有新DEV科學結果、attempt或scientific PASS |

M／V提出的證明若有缺口，保留此版本與未決／否定，不依結果改核、φ或criterion。
相關DHS2010source-detector漲落文獻只作作用域對照，不搬用其讀值／近似／參數。
原P0.1／P0.2契約、#80兩模型／r3、formal／burn／凍結來源均不改。


## PR #82 限定M／V確認與P0.3問題登記（2026-10-14）

Claude對1e067c63／3b53b07a逐式手算GO；CI #266綠後原核准tree合併
`f43762f2917a3b2ce86782d1b4de033b2075da3f`，tree相同。舊待審列保留為歷史。
M／V及機率收斂僅在固定來源、augmented-endpoint Lebesgue泛函限定已確認；
不是原生點探測器或物理實現。原核、P0.2及證明§2–7不改，沒有重跑或新科學結果。

| Problem ID | 選題／來源 | 構造前規格 | 模型／執行／狀態 |
| :--- | :--- | :--- | :--- |
| X-CAUSAL-TRANSPORT-C2-P0.3 | 操作者轉交Claude建議，承接#82的讀值作用域限制；EXP-0035–0036 | [只定問題契約](foundations/causal_transport_c2_problem_contract_v0_3.md)：外加3+1維m=0固定來源／D／L／φ；同一Π兼接收及阻擋，以aρ／ρ原生點求和，固定完整測試類、M_D／V_D與機率量詞；需另證端點、自相關及相關矩 | 待契約exact-head，未開始推導或新模型law；新model ID NONE，既有實例保留。無撒點／RNG／新數值／符號診斷、producer／seed／主機／量測、DEV科學結果、正式attempt或scientific PASS |

若後續研究發現失敗／缺口，保留本題與否定／未決，不結果後改讀值或收斂目標。
既有regression／integrity只作repo驗證；原formal／禁止資料／UNKNOWN／r3／凍結來源不改。


## P0.3定案後的原生點讀值M_D／V_D（2026-10-14）

#83核准head7271b215／treeaa53f2b1經CI #268綠後原樣合併
`8a8524cdfdd34934d629547449c92d0668a34cc6`，tree相同。
P0.3此時定案，前列待審／model ID NONE為提交時點；契約全文不改。

| 具名研究／讀值／核ID | 來源與固定規格 | 本次解析／限制 | 執行與狀態 |
| :--- | :--- | :--- | :--- |
| X-C2-NATIVE-MV-v0.1；X-C2-NATIVE-READOUT-v0.1；X-C2-JOHNSTON-LINK-v0.1 | [原生點M_D／V_D研究](foundations/c2_native_detector_mv_study_v0_1.md)，P0.3固定同一Π兼接收／阻擋、aρ／ρ與完整φ類；Claude良設性草算列為來源EXP-0037，作者推導EXP-0038 | 單點Mecke期望精確接回已證M；有序不同點Mecke插回端點，得Var S=Var F+D−J，區分自相關與有符號阻擋。兩項絕對界≤K₁/√κ，傳遞舊V／固定輸入機率量詞；有限域Mecke附短證。校準延伸，不稱新物理機制、器件或L0／c | 具名紙上讀值實例，沒有新kernel／law或正式K；全部新解析待exact-head，未作撒點／新RNG／數值／符號診斷、producer／seed／主機／量測；沒有新的DEV科學執行、attempt或scientific PASS |

原P0.1／P0.2／P0.3、已核准M／V、r3／兩舊模型與formal／凍結來源保留。
研究若有缺口，保留head與否定／未決，不結果後改讀值、窗口或criterion。
既有regression／integrity及檔案比對只作repo驗證，不代替新解析的獨立複核。


## PR #84 限定解析確認（2026-10-14）

Claude對head577ea0e3／tree1ddfc5fd逐式手算GO，另對照#82的e_M、e_V與常數。
CI #270綠後原樣合併main `8839df0eb8bff88dd6e040b8c81ee60117932445`，tree相同；
556 passed／5既有warnings、integrity通過。前列待審是提交時點，原文保留。

`X-C2-NATIVE-MV-v0.1` 現限定已確認定案原生點校準求和的M_D／V_D與機率收斂；
模型／讀值物理詮釋仍探索，非器件／回訊或L0／c湧現，沒有scientific PASS。
§2–7、附錄A、所有公式、原P0.2／P0.3、基線M／V／r3與formal／凍結來源全不改。
只有本人申報EXP-0039與作者文件scope EXP-0040，沒有新的DEV科學結果、attempt、
新推導／選題、模型／權重、數值／symbolic／RNG／撒點或producer／seed／主機／量測。
既有regression／integrity與檔案比對只作repo驗證；全部未證物理／formal義務保留。


## r3回訊與C2串接的問題登記（2026-10-16）

承接main f1a33070及申報鏈4cd99590→34bfd9a0。操作者明選方向1，
時間先後與本地版本批准者依接觸帳§21只追加，不改寫原「未選定」歷史句。

| Problem ID | 待審規格 | 新結果／限制 |
| :--- | :--- | :--- |
| X-C2-R3-BRIDGE-P0.1 | [問題契約](foundations/c2_r3_response_bridge_problem_contract_v0_1.md)：共同Π、原生B接收／再發射、線性幅度回應與同一零輸出替換；準備／接收／回應／回訊欄位分開，雙段泛函／連續參照、M與絕對V及r3串接量詞事前固定 | 只有定義／外加介面，沒有矩／收斂或實現證明；不直接沿用單段P0.3方差。新完整裝置model ID NONE，舊ID保留。EXP-0045本人全文待補，EXP-0046作者scope；draft不得稱可合併 |

沒有新的DEV科學結果、正式attempt、seed／主機／量測／receipt或producer執行。
既有regression／integrity只作repo驗證；原P0.2／P0.3／r3、全部證明、formal與凍結檔不改。


## PR #86申報原句補齊（2026-10-16）

EXP-0045已按操作者台北15:19:00／UTC07:19:00轉交的Claude原句，逐字追加於接觸帳§22。
上列「待補」是收件前的歷史，未改寫；EXP-0047只記作者收件／同步scope。
本次只更新申報與現行狀態，不更動X-C2-R3-BRIDGE-P0.1的§2–6規格／公式／判準，
也不新增推導／模型／DEV科學結果。PR #86仍需新exact-head獨立複核，沒有合併GO。


## PR #86 r1退回與r2問題修訂（2026-10-16）

Claude對r1 head9dd6710e／tree4660f45e未GO：線性介面的四項law比較按構造成立，
不得當成回訊證據。操作者明選方案b，契約r2另登記固定單次判定a>gC/2、
等號判0、兩準備最壞誤判趨零與固定輸入量詞；配對可識別性、穩定性／failure仍OPEN。
報時間條款直接對應r3 §3，本題不報時間／延遲，不以同點介面消除未知延遲。
舊head、原M／V及所有舊帳保留；EXP-0048逐字本人申報、0049作者修訂scope只追加。
只有問題修訂，沒有矩／收斂／P／D推導、新DEV科學結果或模型實現；r2待exact-head。


## PR #86定案與共享配置M／V／P／D紙上稿（2026-10-18）

#86 r2核准b4e3deb1／435fc3e8，CI #276後原樣merge 7bc202b5，tree相同；契約blob79c34b88不動。

| Study／Readout ID | 規格與紙上進展 | 未解與執行狀態 |
| :--- | :--- | :--- |
| X-C2-R3-SHARED-MVPD-v0.1／X-C2-R3-RELAY-READOUT-v0.1 | [具名研究](foundations/c2_r3_shared_mvpd_study_v0_1.md)：補連續目標平滑性／良定性；一致單段bias給M；高階矩與共享Π的加權L²比較給保守V界，再分別給P及固定單次D | 新解析全部待exact-head；四項構造law不作成果，物質／配對識別／穩定性OPEN，不報時間／延遲／距離。EXP-0050逐字本人申報，0051作者來源及合併前策略推理的時間偏差待審 |

沒有新核／回應／權重／窗口、DEV科學執行或正式attempt。原文件／凍結來源保留，
既有regression／integrity只作repo驗證；無數值／符號程式、RNG／撒點、producer／seed／主機／量測。


本交付首輪本地regression為1 failed／555 passed／5warnings（113.44秒）；
既有test_worker_kernel_parent_death_guard在確認/proc狀態檔存在後讀取時遇到ProcessLookupError。
檢視既有測試第216–218行：exists與read分開，程序可在兩者之間消失。
單項原樣重跑1 passed（0.09秒）；未修改程式／測試。全庫重跑另記，首輪失敗不隱去。

全庫原樣重跑結果：556 passed／5既有warnings（109.01秒）；integrity與diff格式檢查通過。
首輪失敗及單項重跑結果均保留，沒有改動程式／測試來取得通過。


## PR #87原樣合併、限定升格與來源釐清（2026-10-19）

Claude對exact head924c90c1／treee7d4c476給GO；CI #278成功，
556 passed／5既有warnings與integrity通過，原樣squash為main
`6cd3eb4386582eb80e528b631673b6b8aebca647`，tree相同。
Git committer UTC06:00:56／台北14:00:56；GO轉交時間為台北14:00:20／UTC06:00:20。

限定確認X-C2-R3-SHARED-MVPD-v0.1的定案共享配置雙段讀值（外加線性介面）
M、絕對V、P與單次判定D；只改研究審核狀態並追加§9，§2–8全部證明不變。
保守非最優O(κ⁻¹ᐟ⁸⁰)、四項law比較的構造性、原量詞及所有物理／formal OPEN保留。
物理詮釋仍探索；r3 §4.3配對可識別性、§4.4穩定性與器件實現仍OPEN。

EXP-0054逐字保存本人申報，0055記作者來源與文件同步；公開推送是操作者批准，
Claude預讀只是建議。2247edb4／7adb918b僅本地、未公開，
外部不能由Git直接驗證其與公開tree的差異；reviewer比對的是上傳檔與公開版本。
EXP-0051流程時間偏差及首輪/proc競態／重跑紀錄保留；Claude正式裁定時間偏差不阻擋，
理由是r2判準及merge blob固定，不把文件建立時間當作最早推理時間。

本次只同步狀態與追加三本帳；不改契約／舊研究／凍結來源、程式／JSON／tests／CI。
沒有新推導、研究選題、DEV科學執行、attempt、RNG／撒點、producer、
raw／sealed、seed／主機／量測／receipt或scientific PASS。


## PR #88定案與T2＋T3問題契約（2026-10-19）

#88 head bde2ca03／tree06bae466獲Claude GO，CI #280成功後原樣合併main
`b80ef2fd566ffabb43b5a77581087ef37938ebc7`，tree相同；
Git committer UTC06:47:32／台北14:47:32。這次不重寫已確認研究或凍結契約。

操作者在台北14:44／UTC06:44（只知分鐘）選定路線圖T2＋T3，採Claude建議，
C2線暫停新增研究；來源／先後與EXP-0056–0059見接觸帳§27。
[問題契約v0.1](foundations/t2_t3_problem_contract_v0_1.md)有兩個獨立ID／六欄：
T3只固定四列能力矩陣、局部性／等變／維度及表示型別；
T2只固定history／measure／weight型別與類總振幅比，純phase速率留作待證問題。
本問題新model ID NONE；沒有K、作用量、算子、場方程、反例構造或新證明。

作者讀五份外部原文的指定段落作來源定位，沒有把其公式採為候選或重做抑制計算；
能力矩陣各格OPEN，沒有從文獻摘要冒稱費米子選幾何或所有fiber no-go。
上一則方向建議申報缺原句，保留0057 PENDING-VERBATIM，0058是另一份實際收到的申報；
不讓記憶檢索的摘要代替本人原句，不以本輪契約為研究已開始。
無新數值／符號診斷、RNG／撒點、producer／raw／sealed、seed／主機／量測／receipt。
既有regression／integrity與Git／文字比對只驗證repo；全部formal及物理OPEN保留。

本交付首輪全庫回歸為1 failed／555 passed／5既有warnings（116.78秒）。
失敗在既有test_worker_kernel_parent_death_guard的/proc exists→read間，
程序被回收時觸發ProcessLookupError，位置仍為tests第218行。
保留首輪失敗與trace，不改程式／測試；既有單項及全庫原樣重跑結果後補，
不把這個repo驗證失敗改寫成研究結果或跳過失敗項。

既有parent-death單項原樣重跑：1 passed（0.09秒）。首次全庫失敗不隱去。

全庫原樣重跑：556 passed／5既有warnings（115.36秒），integrity與diff格式檢查通過。
沒有改動程式／測試、未跳過失敗項；首輪1 failed紀錄與單項重跑結果並存。


## PR #89 r2定案與T2／T3具名紙上審計（2026-10-19）

#89 r2 head0f56e951／tree3ec33536獲GO，補取CI #283 run39222282955與
job117960164574的exact-head成功證據後原樣合併main
`cae0f69e24e3ca0bcf4820deaa284efec5749819`，tree相同，UTC12:48:54／台北20:48:54。
第一次merge自動審查因缺CI證據未批准，補證據後才通過，未繞過。
EXP-0057補齊且獲增量GO；核對三個開始條件完成後才作本輪新策略／推導。

新增兩份獨立紙上稿，狀態均探索待exact-head：

- X-T2-CLASS-SUM-AUDIT-v0.1：共同measure與orbit換算、純phase比值的必要且充分條件、分母上下界方向、leading熵邊界及同重力baseline改善；不選具體class／F／作用量。
- X-T3-SECTOR-CAPABILITY-AUDIT-v0.1：orbit／代表與two-order作用域、S₃障礙、fiber型別、中心／Clifford維數與尺度分帳；不構造K或物質law。

新原文讀取BHS、KR原文的作者上傳轉錄、Noldus指定片段，限制詳兩稿與EXP-0063。
0062逐字保留本輪Claude增量申報；三本帳只追加，定案契約及其他凍結來源不動。
README／STATUS同步當前待審狀態，不提前升格任何新結果，C2與formal限制不變。
驗證結果將在本節後追加；不使用測試作科學量測或新研究診斷。

本輪repo驗證：既有全庫 `pytest tests/ -q` 首輪即 **556 passed、5 warnings，247.40秒**；
未發生上一輪的/proc競態，也未修改程式／測試。`verify_integrity.py`、`git diff --check`、
三帳byte-prefix、EXP-0062逐字、固定契約／凍結協定blob及七份Markdown範圍檢查皆通過。
兩份新研究稿的本地連結存在；其他定案契約與既有證明diff為零。
這些是repo回歸／保全結果，不是新科學執行或解析證明已獨立確認。


## PR #90原樣合併與T2／T3限定升格（2026-10-19）

#90 exact head81f1a260／treebc579c93獲GO；直接核對CI #285 run39257616818的head／success、
job118076754933與全部steps success後，轉ready並原樣squash為main
`a5f584a679911f13eb3e4a1909407856e203d39d`，tree相同；UTC15:42:54／台北23:42:54。
本輪只做七份Markdown的狀態／來源同步：兩稿首段／§1審核句與證據格、檔尾限定複核紀錄，
README／STATUS與三本帳；T2 §2–6、T3 §2–7的推導／矩陣全文不改。
T2確認measure換算與條件式相消／改善，一般F充分界不變成任意F的iff；
T3各格判定限定於各自路徑，不能合併成全面spinor no-go，物理詮釋仍探索。
STATUS明記契約§4.5原問的必要／充分方向已由研究§4.2釐清，契約原blob434e85fc保留。
EXP-0064逐字追加，0065作者只合併／紀錄scope，原作者原文責任不改。
未另選題、未重讀原文、未新增推導／構造／科學執行，C2與formal／隔離限制保留。
本增量交新的exact-head複核，不把#90 GO當作本PR已批准；驗證結果於下方追加。

本輪repo驗證：全庫既有回歸首輪 **556 passed、5 warnings，116.72秒**；integrity通過。
Git diff格式、三帳byte-prefix、EXP-0064逐字、契約／凍結協定blob、兩稿原證明／矩陣
逐位元保全、七份Markdown範圍及研究稿本地連結檢查皆通過。沒有改程式／測試／JSON／CI，
也沒有重跑任何新科學或數值／符號診斷。


## T6問題契約：量子一致性必要條件（2026-10-20；不推導）

操作者台北11:00／UTC03:00選T6，採Claude首選建議；從紀錄分支8fa27315接續，
parent main a288dc64／treeac9600e8，保留0066／0067。
只新增一份問題契約、六欄／輸入帳／QO1–9全OPEN及QN1–4待證問題，不預填答案，model ID NONE。
限1+1 massless two-sector比較；不提出K、state、pairing或具體物理test space構造，
不選／改正式C9／C10 criterion、projector或evaluator，不變更任何formal來源。
新讀Araki、Johnston、Sorkin、Afshordi–Aslanbeigi–Sorkin、Potting、Noldus的指定原文段落，
僅定位CAR／CCR／adjoint／dimension作用域，閱讀程度詳契約§6與EXP-0070，沒有新證明。
0068上一則本人申報未取回，保留待補；0069題目說明本人原句及0070作者scope只追加，
缺項解除／契約GO／原樣合併前不開始研究。C2、T2／T3及全部formal／隔離限制不變。
README／STATUS同步本契約待審；三帳只追加，舊契約／證明／程式／JSON／tests／CI不改。
驗證結果於下方追加，既有回歸僅作repo驗證，不作T6新科學證據。

本輪repo驗證：全庫既有回歸首輪 **556 passed、5 warnings，107.02秒**；integrity及diff格式通過。
三帳相對8fa27315的byte-prefix、EXP-0069逐字、0066／0067保留、acceptance／C9／prereg、
T2／T3契約與兩稿及凍結協定逐位元不變、六份Markdown範圍與新契約連結皆通過。
未改程式／JSON／tests／CI，也沒有用回歸測試來推導T6答案或形成科學判決。


## PR #92 r1未GO與r2依據管道修訂（2026-10-20；不推導）

r1 head aeca9033／tree530a7d9f保留；Claude要求點名§5.2.1(v)／D.1第8項管道及補0068。
同一r2 commit：契約§2.1明訂T6合併／寫入STATUS不自動取得依據資格，handoff／曝光／
合資格審查前不能完成A聲明；原文閱讀不是B mapping，不提升文獻資格；STATUS／README同步。
契約§1記r1身分／退回與其後0068收件，原保留0068與0071本人原句逐字追加，0072作者scope；
三帳只追加，不刪§32舊待補行。QN／QO與原文定位原樣，reviewer非約束草算只記曝光，不轉用。
未新讀文獻／檢索、未新增證明／構造／科學執行；acceptance／formal、舊契約／兩稿、
程式／JSON／tests／CI不改。r2仍待增量GO與原樣合併，不開始T6研究。
驗證結果於下方追加。

本輪repo驗證：全庫既有回歸首輪 **556 passed、5 warnings，120.92秒**；integrity與diff格式通過。
三帳相對r1的byte-prefix、0068／0071原句逐字、T6 §3–7（含QN／QO）全文、formal／
acceptance／prereg、T2／T3及凍結來源逐位元保全、六份Markdown範圍皆通過。
沒有改程式／測試以取得通過，也沒有把回歸當作T6必要條件證明或科學判決。


## T6契約原樣合併與具名義務審計（UTC2026-10-20／台北2026-10-21）

#92 r2 exact head ada4b412／tree12634a4a在Claude增量GO與CI #290 run39444635314、
job118703171118全步success後原樣合併main865d74a3，tree一致；UTC17:14:49／台北次日01:14:49。
契約blob ce332f5f與三項開始條件核對後才開始本輪策略／推導，無本輪提前推導偏差。
新稿X-T6-QUANTUM-OBLIGATION-AUDIT-v0.1完成條件式正CAR form／互補、null quotient與Riesz、
charged／self-dual分型、positive-part轉用障礙、已給dynamics相容與逐對form極限證明，並分列QO來源。
這是已知代數校準，沒有選具體K／state／物理pairing／test space，不給S5C量子判決。
實際Green到總form、state／pairing／time與continuum來源仍OPEN，全部新稿待exact-head複核。
0073本人原句逐字追加；0074披露已知reviewer提示、Araki／Noldus／Sorkin重讀範圍與未讀界線。
三帳只追加，README／STATUS僅同步現況；契約、acceptance／formal、前份研究、程式／JSON／tests／CI皆不改。
探索軌，不具 §5.2.1(v) 依據資格；A聲明與B mapping管道隔離原樣，不以STATUS更新繞過。
沒有新數值／符號診斷、RNG、撒點、producer、raw／sealed、seed、主機、量測／receipt或科學執行。
驗證結果於下方追加。

本輪repo驗證：全庫既有回歸首輪 **556 passed、5 warnings，120.58秒**；integrity與diff格式通過。
六份Markdown範圍、三帳對main865d74a3的byte-prefix、EXP-0073原句逐字、定案契約ce332f5f與
所有formal／前份來源逐位元保全、新稿本地連結及章節／式號檢查通過。
章節檢查腳本初次用substring誤計三級標題，改用行首二級標題匹配後通過；文件未因該檢查改寫。
沒有首輪測試失敗、沒有改程式／tests／CI；回歸結果不作T6量子一致性證據。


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


## #105原樣合併與方向討論漏登更正（2026-11-03；只追加）

#105經exact-head GO與GPT直接核對同head CI #320 completed／success後，依操作者限定授權
將draft轉ready，鎖定head2967719b7a9b3a5e7136fbfacc3da12065972377原樣squash。
main5d7f6e34a3fec401c39c04becff9728a5665929d，tree5a340db02b22ccaaf2b6abfbc434d2445b7dc428
與GO head一致，唯一parent a8fb088463ee7717e48e6c6640ad6e3107176a3b；
Git committer台北2026-11-03 20:32:48，不倒填為授權／研究時間。
Claude沒有API權限核實CI，依其原句限定為操作者轉述；四段本人申報按事件順序逐字見接觸帳§59
EXP-0123–0126。前份IB-01先行帳本漏登方向討論，且EXP-0122未列該接觸；現為事後只追加更正，
不是聲稱規格前已在Git登記。GPT接觸／判斷與暫存問題見EXP-0127；該方向紀錄不作K依據。
本commit僅追加三本帳，不修改IB-01規格、母契約、B-01、README／STATUS、程式或formal；
不交研究輸出。規格GO／合併／tree門檻已完成，後續研究須沿固定IB-01規則如實報FAIL與undefined，
不更動失敗版。探索軌不具§5.2.1(v)資格，formal／E0及全部隔離不變。下一ID0128。


## IB-01 v0.1規格後紙上研究（2026-11-05；只追加）

第一commit只追加三帳EXP-0123–0127；第二commit才交IB-01固定規格的紙上研究，
作者限定接觸、事前預想與本輪證明範圍見接觸帳§60 EXP-0128。
研究稿先列六例N／q／k／d_B／c／n_cov／n_ind、內部比較、全部型別／守恆／微因果／Green的
PASS、FAIL、空洞或undefined，再列finite-sum逆、canonical初值與其它面、跨尺寸族及局部比較。
C₃有守恆與Green FAIL、C₄合法面奇異、diamond原P不可比對直接微因果FAIL；
本版IB-01對全D_KQ的正面完成FAIL，只限固定規格，不擴成母問題或因果序路線no-go。
Claude六項提醒按作用域列入，既有規格與係數不修；本稿尚待exact-head獨立逐式複核。
README／STATUS只換目前狀態段，三帳只追加；無程式／tests／formal修改、無新科學執行。
本地既有tests以Python3.12.14及其它CI pin依賴跑得556 passed、5 warnings；
integrity及diff --check通過。Python版本不同於CI pin3.12.13，不冒稱同一runtime或本題驗證。
探索軌不具§5.2.1(v)資格，原始輸入、P0.1、P0.2均OPEN，全部隔離不變。下一ID0129。


## PR #106 r2：複核後更正與公開重建身分（2026-11-05；只追加）

Claude於exact head `e58b1c2c` 獨立複核，指出diamond的(a,b)對漏計(≻,∥)post的√3η、
C₄已有{1}與{3}兩個已定義面間的守恆FAIL，以及第三帳路徑／時間敘述問題。
研究稿改正D、E_B、F_d、W_B及t=2 trace，C₄表格與鏈族改判守恆FAIL，
保留{4}面undefined；固定IB-01全域FAIL的限定結論不變，見接觸帳§61 EXP-0129–0130。

先前帳中的「2026-11-03」是#105事件日期；「本地三帳commit於11/4」只對作者本地Git
物件成立，不能倒稱公開Git於11/4已有該登記。兩層身分對照如下（均為台北時間）：

| 層次 | 本地SHA／本地Git author、committer | 公開SHA／公開Git author、committer | 相同tree |
| :--- | :--- | :--- | :--- |
| 先行三帳 | `30adb53f1b976d8eff2cc51767c5e31cfa146200`；2026-11-04 00:02:28／00:02:28（公開Git無法獨立驗證本地物件） | `1f71e8b9f1cd19fcaf126c6511c3b8c5a5068f74`；2026-11-05 14:47:45／14:47:45 | `d627e180ea31a2e85f8965cfa6cea9738468d9f3` |
| 研究稿 | `ce168a92d551150dad699090b149fbc944f96ba8`；2026-11-05 01:14:59／01:17:39（同上） | `e58b1c2cae2928e80569f6ec6139b3df394e409e`；2026-11-05 14:49:13／14:49:13 | `44c01a91bb6c20b89926d4b37ab35df59a891f19` |

公開parent鏈為main `5d7f6e34` → `1f71e8b9` → `e58b1c2c`；兩層tree相同，
但公開commits是11/5以GitHub介面重建，不能把本地日期作公開時間證據。
原先將第三本帳誤選為protocol-amendment log，未核對先前交付持續使用activation帳；
保留已公開原文，現以兩帳只追加交叉指向與原因，不把本次更正冒充AMEND／ACT新批准。
本r2不改固定IB-01規格／契約／B-01／程式／tests或formal，亦不重算新候選。


## #106原樣合併、IB-01 FAIL封存與 dual star 待證提示（2026-11-05；只追加）

Claude在head `a38542f0` 複核r2為GO，申報原句見接觸帳§62 EXP-0131。
GPT直接查CI #323 run `42009322713`：同head首次因既有程序死亡競態失敗，
重跑該失敗job的最新attempt completed／success，才依操作者限定授權解除draft並
以expected head squash merge。main `b2532a67710526fbaa011ee5ab7da9218a703b72`，
tree `d023341965602f0e17c4c9635d08f9e0525030ec` 等於GO head，唯一parent
`5d7f6e34a3fec401c39c04becff9728a5665929d`，Git committer台北2026-11-05 19:32:09。
Claude的CI敘述僅操作者轉述，不能記為Claude直接核實。IB-01 v0.1固定版全域FAIL封存，
不改係數／規則／判準；P0.2的一般問題仍OPEN，沒有正在進行的下一試作。

Claude合併後在腦中提出dual star容量／微因果／非零傳播的可能限定障礙，
含固定有限維fiber與P0.1 §4.4仿射L計數；本人申報逐字見EXP-0132。
此處只登記**待正式紙上證明及獨立複核**的方向提示，不作B-01或P0.2封存依據，
不把IB-01單一試作FAIL擴成一般no-go。優先查證此障礙，再決定是否另立IB-02；
本交付沒有新模型、規格、研究稿、科學執行或任何formal回用。下一ID0134。


## #107原樣合併與 dual star 紙上證明先行登記（2026-11-06；只追加）

#107的GO head `c65a6b860c094f24a5fcfed556f1638553af38a3` 維持不變；
GPT直接核實CI #325 run `42029571231` 同head completed／success，轉ready並鎖定
expected head原樣squash main `12f420610e5f4805324f03f553dd2580fe4c80ee`。
tree `d2666d50636f14b219d5b53c3507969d691f1e9b`與核准head相同、唯一parent
`b2532a67710526fbaa011ee5ab7da9218a703b72`、committer台北2026-11-06 09:39:33；
tree核對通過後才開始下一份紙上證明。Claude重查原句逐字見接觸帳§63 EXP-0134；
作者接觸及已見腦中提示見EXP-0135。IB-01 v0.1仍FAIL封存，P0.2一般問題仍OPEN。

本commit先只追加三帳，為下一份限域dual star紙上證明登記接觸和決定；
不交新的K規格／替代β／IB-02或一般P0.2 no-go。任何新證明另在後續commit，
證明若有漏洞照實保留，不以方向提示替代exact-head獨立複核。下一ID0136。


## dual star 紙上限定障礙稿（2026-11-06；只追加）

先行三帳commit `534e879d207c15a0bd75e3f5a93bc2a94ad870e4`僅是證明前接觸登記；
後續獨立commit才新增[紙上稿](foundations/kq_dual_star_initial_data_obstruction_study_v0_1.md)，
並將README／STATUS目前狀態改為「稿件待exact-head獨立逐式複核」。
推導依Claude已披露提示，GPT接觸／思考詳見接觸帳§63–64 EXP-0135–0136。
證明分別核對P_r∈D_KQ、B-01初值面、§4型別、§4.4仿射依賴、正Gram微因果
及同源G_R所有非對角block；結論只在列明前提下排除整域正面完成，
目前不是已複核的P0.2／B-01封存裁定。IB-01 v0.1固定版FAIL原狀封存，
原P0.1／P0.2、B-01、其他契約、程式／測試及formal不改；下一ID0137。


## PR #108 r2：本地／公開commit對照的只追加更正（2026-11-06）

Claude複核認為dual star證明本身逐式成立，指出三帳所引`534e879d`只有本地物件，
公開repo無法查核。原文不改；本帳、activation帳與接觸帳§65只追加更正：
本地先行`534e879d207c15a0bd75e3f5a93bc2a94ad870e4`（本地台北09:41:49）
對應公開`dc6439386507352474f8e5feb05bf9b75086074d`（公開台北14:20:12），
共同tree `63b23acfaa5ab64e72cdf9014954c8a0a1da4f69`；本地證明稿
`68c5e3f251af203ca25e70ebaaea74e45defb624`（本地台北09:46:55）
對應公開`01169c357551d4d5baa15daa2e1cbadb0394c9b6`（公開台北14:22:07），
共同tree `070f9939e2f50d5dac7b94613883541c3a5d4165`。
公開parent鏈`12f42061` → `dc643938` → `01169c35`確證先登記後寫稿；
本地commit時間不能由公開Git驗證。Claude申報原句逐字見EXP-0137；本輪只修帳，
證明稿原樣，P0.2仍待本次更正exact-head複核，未修約或構造新β／K。下一ID0139。


## #108 GO合併與P0.3契約起草的先行三帳（2026-11-06；只追加）

Claude在#108 r2 exact head `faa2075d`複核為GO，證明稿未改、帳務更正通過；
三段本人申報依時間先後逐字見接觸帳§66 EXP-0139–0141。GPT直接核對
同head CI #328 run `42192873267`成功，原樣squash main
`e2f8e8123bd46c7b6811c4a04f1a6ab726085863`；tree
`242e31d22a3686b9369ca551b44e4e14a1b92088`等於核准head，
唯一parent `12f420610e5f4805324f03f553dd2580fe4c80ee`，
committer台北2026-11-06 18:25:05，Git diff為空。
公開squash標題殘留`Draft:`前綴（完整標題見EXP-0142），只屬commit文字瑕疵；
不改寫公開歷史，內容已原樣合併。
dual star紙上稿限定於P0.2＋B-01並已獨立複核；保留原始問題與P0.1為OPEN，
不把此限定障礙說成整條因果序先行路線的no-go。

操作者選擇P0.3方向：先證任何現行P0.2 §3合法β在dual star均被迫
`B₀={a}`；再起草「內部事件帶入自由度」的新問題型別，明列其量子輸入
與K／source／Green／CAR的義務及代價，保留原P微因果、逐輸入非零傳播及
全部D_KQ。本文只登記接觸／合併與起草決定；後續契約在獨立commit，
沒有資料登記、K規格、替代構造、科學執行或formal回用。下一ID0143。


## P0.3 內部自由度問題契約草稿（2026-11-06；只追加）

在#108合併／tree核對及§66先行三帳commit之後，新增
[P0.3問題草稿](foundations/kq_conditional_internal_innovation_problem_contract_v0_3.md)。
§1紙上引理把P0.2 §3的任何合法β在dual star上被迫B₀={a}明列為**待複核新推論**；
不修改#108稿或B-01。§2–6僅為修約後的型別／來源與可失敗義務，選定內部事件量子
自由度的方向，但未登記其資料值或規則、未固定K／state，也未進行任何研究試算。
保留完整D_KQ、原P微因果與逐輸入非零同源Green傳播，並維持三道依序GO的門檻。
README／STATUS只更新目前狀態；契約未GO，P0.2限定障礙保留、原始問題仍OPEN。
作者接觸見EXP-0143，下一ID0144；程式、測試、formal及既有契約不改。


## #109 GO 合併與 P0.3 純資料門檻的先行三帳（2026-11-08；只追加）

PR #109由Claude依操作者授權代套用、推送並建立draft；先行公開commit
`916f0dbd99e1160037f57affce4e97a275a8fb23`與GPT本地
`4b86d59e44f859158ef588bc0a34583016dd5b9b`同tree `3da824c1`，
切分點由Claude依§66／§67段落決定。公開head
`cdb5d565bdbb673ae3a2f8b136d3b1f9f167b886`對應GPT本地
`f3d9d91a87e80e8b587b0a36e3a541a2faee7566`，共同tree
`c13f9b9ef4c00499b70c98568e02b56f322c53a2`；公開與本地commit SHA不同。
Claude獨立核對內容GO，CI #330同head success；原樣squash main
`59926a64b89f0750729b588ceae33a9c64aa55c9`，tree與GO head同，
唯一parent `e2f8e812`，committer台北2026-11-08 13:25:38。
Claude所取PR標題含「（draft）」並殘留在squash標題，不改寫歷史；內容按GO契約處理。
遠端`p03-contract`由操作者刪除，main和PR #109 head引用不受影響；
Claude兩次失敗的刪除嘗試及確認原句見接觸帳§68 EXP-0146–0147，
其#109代推送／複核、合併後核對見EXP-0144–0145；GPT接觸與事前意圖見EXP-0148。

本commit只登記已發生事項，先於獨立的純資料規則草稿；資料仍待exact-head GO、
CI與合併／tree核對。未固定K／source／Green／CAR／state、未做研究輸出；
原P0.2＋B-01障礙和IB-01 FAIL保留，探索軌及formal隔離不變。下一ID0149。


## P0.3 Q-01 純資料登記草稿（2026-11-08；只追加）

在先行三帳 commit 後，另新增
[Q-01純資料稿](foundations/kq_p03_correlated_innovation_data_registration_v0_1.md)：
最小元初值集、order-cut加唯一因果配對、同根不可比事件通道、
明示圖關聯正配對與全部合法面matching/source接合。
作者接觸、已見提示與紙上預算見接觸帳§69 EXP-0149。
README／STATUS只更新目前狀態段；P0.3母契約、P0.2、B-01、
IB-01、證明稿、程式／測試／formal均未修改。
本稿只提出資料，待exact-head獨立GO、CI、原樣合併與tree核對；
K規格與研究仍未開始。探索軌及全部來源隔離維持，下一ID0150。


## PR #110 r2 的公開／本地對照與限定修訂（2026-11-09；只追加）

Claude經操作者授權將原patch逐位元組套用並推送draft PR #110，
第一個公開commit `8c1e064900ed096d925e60f6c3405c706b89163a`
（tree `2eb3a900c2bf3c9c7324632b72a79e3c14572a6e`）只追加三本帳§68，
對應GPT本地`1388182faa8aad116b083b34d62cdce096d8e061`（同tree）；
第二個公開head `07c4b3d7692290dbd735877c8410f8129cd20470`
（tree `89ed983ce0348ab206a2866899aeac68b5f268f4`）對應GPT本地
`29ec133b58000c6ba2be4335bfb0d7161380454e`（同tree）。
公開切分點由Claude依帳本§68／§69決定；兩組commit SHA不同，
公開parent鏈是main `59926a64` → `8c1e0649` → `07c4b3d7`。
Claude複核CI #332同head success，指出§5固定目錄漏列多根共享的$K_{2,2}$。
本輪僅補該列及三本帳只追加；Claude申報與修訂要求原句見接觸帳§70
EXP-0150–0151。Q-01仍draft，資料GO前不交K規格或研究，隔離維持。


## #110 GO合併與第三門檻前先行三帳（2026-11-09；只追加）

Claude在r2 exact head `1694bb071d5e10498921a2876d7f3a4e0afee9a2`／tree
`b39c2058cec0b72d9f6c3b26ec39a9e483eddf95`複核GO；其r2代套用原句
見接觸帳§71 EXP-0152。GPT直接核對CI #333同head首次completed／success，
原樣squash main `9db3ba7d7de71a61bdfb90dd2ed31bbc863271bf`，同tree，
唯一parent `59926a64b89f0750729b588ceae33a9c64aa55c9`，committer
台北2026-11-09 20:18:00；PR #110 merged，head引用仍指向`1694bb07`。
遠端`q01-data`已由操作者刪除。Claude合併後核對原句見EXP-0153，
GPT接觸及事前選擇見EXP-0154。

Q-01 v0.1取得資料GO，僅開啟第三道K／source／Green／CAR／state規格草稿；
本先行commit只追加三帳，不改P0.3、Q-01、IB-01或任何科學檔案，
未做案例代入。規格另在後一commit，取得exact-head GO前不做研究；
原P0.2＋B-01限定障礙與IB-01 FAIL維持，formal／E0與來源隔離不變。

Claude兩段追加申報見接觸帳§71 EXP-0155–0156；作者核對P0.3未要求
一般`j_C`單射／邊界滿射，補正見EXP-0157。先行三帳本地commit尚未公開，
本次只追加於其後並在紙上稿前amend；後一commit才交限定證明，
不能把未決非滿射情況寫成契約層一般no-go。


## P0.3 dual star span 限定證明草稿（2026-11-09；只追加）

在先行三帳commit後新增
[限定紙上稿](foundations/kq_p03_dual_star_span_obstruction_paper_v0_1.md)：
Q-01既定相關下，微因果迫使dual star所有根葉響應相同，
與逐輸入§7(b)衝突；一般自然資料只在邊界投影滿射的額外條件下
證相同結論，非滿射類明列未決。作者接觸見EXP-0158。
稿件待exact-head獨立複核，不當作全P0.3 no-go。
README／STATUS只替換目前狀態；契約、Q-01、程式與測試不改，
沒有K規格、修約或案例研究。formal／E0及來源隔離維持。


## #111 GO、合併後的階段整理先行登記（2026-11-09；只追加）

Claude 代為套用 GPT 的 patch、推送 draft PR #111，公開先行 `7f6df23f`
與 GPT 本地 `6577f571` 同 tree，公開 head `a2c205ec` 與本地
`7e5b36ee` 同 tree；Claude exact-head 逐式複核兩個命題 GO。
同 head CI #335 completed／success 後，GPT 依 expected head 原樣 squash，
main `80c55c1e`，tree `14c82a2a` 與核准 head 相同，唯一 parent
`9db3ba7d`，committer 台北 2026-11-09 21:32:57。
完整 Claude 原句、GPT 讀取與合併核對、Markdown `\*` 跳脫說明見
接觸帳 §73 EXP-0159–0160。現有 Q-01 版受到限定障礙；一般資料的
結論只在邊界滿射前提下成立，非滿射類未決。依操作者已選 (c)，
本先行 commit 只追加三本帳，後一 commit 才起草階段整理；
不動 P0.3、Q-01、證明稿、程式、測試或 formal／E0。


## P0.3／Q-01 階段整理草稿（2026-11-09；只追加）

先行三帳 §73 commit 後，新增
[階段整理稿](foundations/kq_p03_stage_checkpoint_2026_11_09.md)：
把 IB-01、P0.2＋B-01 初值障礙、P0.3 修約、Q-01 資料 GO 和
#111 兩個有不同作用域的命題列成來源表，分開非滿射未決及後續修約的
成本。README／STATUS 只更新現行狀態；本稿不封存整個 P0.3 為 FAIL，
不給 K 規格 GO、任何新資料或修約。作者接觸見 EXP-0161；
完整稿與三帳追加待 exact-head 複核，formal／E0 隔離維持。


## #112 已合併與 §7(b) 理由稿先行登記（2026-11-10；只追加）

#112 由 Claude 代套用並推送，公開先行 `43da6d95`／tree `3f61c4c3`
與 GPT 本地 `03feab78` 同 tree；公開 head `d426297c`／tree
`5ee6f754` 與本地 `e22d50bb` 同 tree。CI #337 在核准 head 成功後
GPT 原樣合併 main `305ca0be`、同 tree、唯一 parent `80c55c1e`、
committer 台北 2026-11-10 13:11:30；遠端 `stage-checkpoint` 已不存在。
Claude 兩段原句及 Markdown `\*` 說明見接觸帳 §75 EXP-0163–0165。
操作者只授權 §7(b) 的正反物理理由純討論，先登記後寫稿，不修約、
不選替代量詞、不改 Q-01 或 K，不開啟研究門檻，formal／E0 隔離維持。


## §7(b) 對稱輸入理由短稿（2026-11-10；只追加）

先行三帳 §75 commit 後新增
[純討論稿](foundations/kq_span_two_on_symmetric_inputs_rationale_v0_1.md)，
對照 P0.1 §4.1(b) 原排除目的、P0.2 §7(b) 的逐輸入要求及
T3 §6「需外加」作用域，正反理由並列；事前判準與作者結論分開。
README／STATUS 只更新目前狀態，不改 P0.1／P0.2／P0.3、Q-01、K、
程式、測試或任何已複核證明。作者接觸見 §76 EXP-0166；
稿件待 exact-head 獨立複核，不是修約 GO，formal／E0 隔離維持。


## PR #113 複核要求與歷史補強（2026-11-11；只追加）

Claude 將原 patch 代為套用、推送 draft PR #113；公開先行
`621a1cc9`／tree `ac0bd506` 等於 GPT 本地 `00eef498` 的 tree，
公開 head `18e67b80`／tree `54a2473f` 等於本地 `ccaa40e1`。
Claude exact-head 複核要求短稿補 P0.1 §4.4 中 #99 的 reviewer
提示、當時的 $L$ 來源定位及「補救失敗後才改驗收」反方論點；
其本人原句見接觸帳 §77 EXP-0168。GPT 同 head 核對 CI #339
completed／success。較早的 Claude「選定 §7(b) 理由短稿」申報
在 r2 草稿後由操作者補傳原句，已以更正追加列為 EXP-0167；
GPT 當時未取得原句的過程及後補時間差見 EXP-0169。
本輪僅改短稿與追加三本帳，不修改契約、Q-01、K 或 README／STATUS；
PR 保持 draft，formal／E0 及來源隔離維持。


## #113 GO 合併及 §7(b) 修約提案前接觸（2026-11-13；只追加）

Claude 經授權代套用 r2 增量，公開 head `cfd495c298856821784081b61888086d0e490e2d`
的 tree `8d8e6b3abac044bd970520ff8e1e85f7dcb376b7` 等於 GPT 本地
`705d19e42ed26d4d56684725d855e5965c553273` 的 tree；兩者 SHA 不同，
本地 SHA 不能代替公開時序證據。公開 r2 parent 為 `18e67b80`。
Claude 複核 GO 並經 API 核對同 head CI #340 success；GPT 隨後以
expected head squash 合併 main `93b75dc598e3ca83a66205fd18599fac317c7b1e`，
tree 同上、唯一 parent `305ca0be1a9619e06164cf192db3fedc6ea3b6d5`、
committer 台北 2026-11-12 14:30:04。操作者以 git／API 獨立核對並已
刪除遠端 `span-rationale`；PR head 引用仍是 `cfd495c2`。
Claude 的 r2 與合併後兩段逐字申報見接觸帳 §78 EXP-0170–0171。

操作者事後明確選擇啟動 §7(b) 正式修約審查，只交純紙上提案：
保留排除「純量核 ⊗ 單一矩陣法則化約」的目的，提出仍可失敗的
判準，回應 #99 歷史反方並對 dual star、向下 star、鏈、diamond、
$K_{2,2}$ 作事前判定；修約即使 GO 也須重走 Q-01 新版資料門檻。
本先行 commit 只追加三帳；後一 commit 才交提案。沒有契約修改、
Q-01／K 規格或研究授權；formal／E0 及來源隔離維持。


## §7(b) 純紙上修約審查提案（2026-11-13；只追加）

先行三帳 commit `2591b1ee56ea02264654b2fefec06f792a120777`
（tree `bdf103866fe2663057d0bdd4064b799379064849`）只記
§78 EXP-0170–0172 等已見接觸，parent 是公開 main `93b75dc5`。
此後另 commit 新增
[審查提案](foundations/kq_span_amendment_review_proposal_v0_1.md)，
只提出按原 order active pair 軌道檢驗的候選 (b′)、
可失敗的無界審核族及五類事前輸入適用性，並正面保留 #99 的反方。
這是作者在已見 #111 失敗後的公開修約建議，不是盲推導、
現行契約修訂或研究結果。作者接觸見 EXP-0173；README／STATUS
只換目前狀態段，P0.1／P0.2／P0.3、Q-01、程式與測試不改。


## #114 合併與 P0.4 草稿前先行三帳（2026-11-15；只追加）

Claude 經操作者授權代套用／推送 #114，公開先行
`f9ac2b30a069b2106a40ec0357b40e27739cb859`（tree `bdf103866fe2663057d0bdd4064b799379064849`）
對應 GPT 本地 `2591b1ee56ea02264654b2fefec06f792a120777`（同 tree）；
公開 head `aa36032c354986a2c49f307f8e70bef1d8f36e42`（tree
`d7666db71d8531325670369bf20c23fe22503272`）對應 GPT 本地
`3c035f3a3983cc2a828aeb6b4fd7846a3f767de6`（同 tree）。
公開 parent 鏈 main `93b75dc5` → `f9ac2b30`（只追加三帳）→
`aa36032c`（提案與狀態）；本地 SHA 不能代替公開時序證據。
Claude exact-head 複核 GO，CI #342 同 head completed／success，
GPT 以 expected head squash main `4a543e6768b5d488718762194ea34c46708fd29c`，
tree `d7666db71d8531325670369bf20c23fe22503272`、唯一 parent
`93b75dc598e3ca83a66205fd18599fac317c7b1e`，committer 台北
2026-11-15 16:14:04；PR #114 已合併，head 引用保持 `aa36032c`。
Claude 複核本人申報逐字見 EXP-0174；其三點非阻擋建議和
單軌道 $K^{ord}$ 引理亦作為起草前已見資訊列在同處。
截至本次先行記錄的唯讀查詢，遠端 `span-amendment` 仍在；
作者未刪除、未以其他通道登入。

操作者原句「採納 (b′)，起草 P0.4」開啟新版契約草稿，
不是 P0.4 契約 GO。第一 commit 只追加三帳，後一 commit 才寫
契約與 README／STATUS 狀態段；P0.1／P0.2／P0.3、Q-01、程式、
測試、formal 均不改，不作 K／CAR／state 輸出。GPT 接觸見 EXP-0175。


## P0.4 契約草稿交付（2026-11-15；只追加）

先行三帳 commit `a398fe2a1bd36bf4b4253a3033a4dc1891d1d651`
（tree `89dafe0b98b733c10f8796bad422db2e6a6e062b`，parent
`4a543e6768b5d488718762194ea34c46708fd29c`）只追加已見
#114 複核與新授權的 §80 EXP-0174–0175。其後獨立 commit 新增
[P0.4 契約草稿](foundations/kq_conditional_internal_innovation_problem_contract_v0_4.md)，
重述版本差異、單軌道 $K^{ord}$ 引理、(b′) 兩項 span、
新版資料的無界 active 多軌道先行義務、五類比較目錄與三道門檻；
不預選任何資料或 K 輸出。作者接觸見 EXP-0176，README／STATUS
只替換目前狀態；P0.3、Q-01、程式、測試、formal 均未修改。


## #115 合併與 Q-02 資料重登前的先行界線（2026-11-15；只追加）

PR #115 公開先行 commit `53ecc51c`（tree `89dafe0b`）與 GPT 本地
`a398fe2a` 同 tree；公開 head `c96500b31ff0ee9bbf97a4db1c83fa7dd7b52057`
（tree `53e8de0831b1894983c48d9f43a781cd163f5aa2`）與 GPT 本地
`77779147` 同 tree。本地 SHA 不作公開時序證據。Claude 代推送並
exact-head 複核 GO，CI #344 同 head 首次成功；GPT expected-head 合併
main `655e9605e1b6fa51babf59f187cbd715cce146fd`，tree 同上、
唯一 parent `4a543e67`、committer 台北 2026-11-15 21:09:58。
遠端 `p04-contract`、`span-amendment` 後由 Claude 核對已不存在。
Claude 本人兩段原句與 GPT 接觸見接觸帳 §82 EXP-0177–0179。
兩項非阻擋建議是替換範圍應明列 P0.3 §2、§5 兩處援引，及
同區間型別的不同軌道可能要求 $K^{ord}$ 讀更廣的序結構；
本輪不改已審契約，也不先設 K。

P0.4 取得契約 GO，只開啟純資料新版第二門檻。此先行 commit
只追加三帳；其後才交 Q-02，沿用 Q-01 law 必須整體重登並另證
(4.3)，不繼承舊資料 GO。Q-02 資料 GO／合併／tree 核對前
不得寫 K 規格或研究；P0.3／Q-01 舊版與 #111 作用域保留，
ACT-X-0001、formal／E0、raw／sealed／producer 隔離維持。


## Q-02 純資料新版交付界線（2026-11-15；只追加）

先行三帳 commit `c24b2e98a8b4cc8c75466a9516a1e507a279b0ad`
（tree `1fb6e18ec1b196cf54e4f7dfa3ec3c56000c88b7`，parent
`655e9605e1b6fa51babf59f187cbd715cce146fd`）只登記 #115 合併、
Claude 兩段原句、已見建議及作者選擇；後續獨立 commit 才交
[Q-02 純資料草稿](foundations/kq_p04_correlated_innovation_data_registration_v0_1.md)。
它重新固定 Q-01 law 而不繼承其 P0.3 資料 GO，另以鏈族
證 P0.4 (4.3)，將 dual star／$K_{2,2}$ 原 P 微因果保留為可失敗檢查。
README／STATUS 只替換目前狀態段；P0.4 契約、P0.3／Q-01
舊版、K、程式、測試、formal 均不改。作者接觸見 EXP-0180；
資料草稿未 GO，不寫第三道規格或研究.


## #116 合併與第三道規格先行界線（2026-11-15；只追加）

PR #116 公開先行 `a0b1f3fd`（tree `1fb6e18e`）等於 GPT 本地
`c24b2e98` 的 tree；公開 head `3e045cb2a5480c8b8574884057121178879f1491`
（tree `853fc46c448d84249274db875aff22ecfeb30baa`）等於 GPT 本地
`a416f8c6` 的 tree。本地 SHA 不作公開時序證據。Claude 獨立
exact-head GO、CI #346 同 head 首次成功，GPT expected-head squash
main `aa9d2fd3d20d0df588a74961ca45ea21811fd67e`，tree 同上、
唯一 parent `655e9605`、committer 台北 2026-11-15 22:24:21。
Claude 兩段本人原句見接觸帳 §84 EXP-0181–0182；GPT 的分支狀態
錯報與更正見 EXP-0183。遠端 `q02-data` 查得仍指向 `3e045cb2`；
`git push --delete` 因缺寫入憑證失敗，**待操作者刪除**。
Q-02 v0.1 已有 P0.4 資料 GO；只開第三道規格草稿。此先行
commit 只追加三帳，後續另交 K／source／Green／CAR／state
規格。P0.4／Q-02、舊 Q-01、#111 範圍及 formal／E0 隔離
維持；規格 GO 前沒有案例研究或科學執行。


## IK-01 第三道規格草稿交付界線（2026-11-15；只追加）

先行三帳 commit `dd973cea` 後另 commit 新增
[IK-01 v0.1 規格](foundations/kq_p04_internal_innovation_attempt_spec_v0_1.md)，
README／STATUS 僅更新目前狀態；作者選擇和既有失敗的接觸
見 EXP-0184。P0.4、Q-02、舊 Q-01、#111、程式與測試不改。
此稿固定 $K$／source／Green／CAR／state 的同源規則、可失敗義務
及輸出順序，不是研究結果、規格 GO、ACT 或 AMEND。
遠端 `q02-data` **待刪除**，不宣稱已刪。


## #117 合併後 IK-01 研究前界線（2026-11-16；只追加）

Claude 對 #117 exact head `9aa67745` 的 IK-01 紙上規格獨立 GO；
CI #348 在同 head 成功。本地先行 `dd973cea` 與公開先行
`ce8baeb7` 同 tree `deff5808`。按核准 head squash 合併 main
`6f8b4a17b5067ef62b43e15617ec623a489b84f3`，tree
`97b5b67b4471b8c587f42e3052e84ed0a2141121` 與受審 head 相同，
唯一 parent `aa9d2fd3`，committer 台北 2026-11-16 00:06:26。
Claude 原句與 GPT 接觸見 EXP-0185–0186。遠端 `q02-data`
已由操作者刪除；`ik01-spec` 待刪。此先行 commit 只追加三帳；
後一 commit 才交 IK-01 研究稿。Q-02／P0.4 凍結，規格 GO
僅開紙上研究，不授予研究輸出本身 GO；先列全目錄含 FAIL。


## IK-01 v0.1 紙上研究草稿交付界線（2026-11-16；只追加）

先行三帳 commit `dd9ef62f` 後另 commit 新增
[IK-01 紙上研究稿](foundations/kq_p04_ik01_paper_study_v0_1.md)，
README／STATUS 只更新目前狀態；接觸見 EXP-0187。固定目錄
全部先列（含 FAIL），再給 IK-01 v0.1 限定 FAIL 結論。
P0.4、Q-02、IK-01 規格、舊負面結果、程式與測試均不改。
仍待 exact-head 獨立複核；不是研究 GO、ACT 或 AMEND。


## PR #118 一字元修訂增量（2026-11-16；只追加）

PR #118 公開 head `0d8264c8` 與 GPT 本地研究 head `8982af01`
同 tree `de6557c8`。公開先行 `76703b35` 與本地先行
`dd9ef62f` 同 tree `385bf01d`；本地 SHA 不作公開時序證據。
#118 經 Claude 代套用推送並獨立手算複核，數學部分均正確；
唯一修訂是研究稿 (R.2) 一個 TAB 還原為 LaTeX `\tfrac52`。
Claude 的申報原句與 GPT 接觸見 EXP-0188–0189。遠端
`ik01-spec` 仍在，待操作者刪除。P0.4、Q-02、IK-01 規格、
其餘研究內容、程式與測試均不改；#118 保持 draft 待新 head
exact-head 複核，不合併，不進行後續研究或新試作。


## #118 合併後 K₂,₂ 限定障礙證明先行登記（2026-11-17；只追加）

PR #118 r2 exact head `4f8b703354c530726c5a4120e2fddf4ef5e0e59f`
經 Claude 獨立 GO、CI #351 同 head success，squash main
`0fda7d366161ea541d43b58e2836ef092606bce8`，tree
`9437cfe02c5b6722d0c58134f3acc2611d47e9f6` 與 GO head 相同，
唯一 parent `6f8b4a17`，committer 台北 2026-11-16 18:54:22。
兩遠端分支 `ik01-study`、`ik01-spec` 已由操作者刪除。
EXP-0188 中 `A\_{d}` 的 `\_` 僅為 Markdown 顯示跳脫，去掉後
與 Claude 原句逐字一致，不回寫歷史。Claude r2 與合併後原句
及作者接觸見 EXP-0190–0192。此先行 commit 只追加三帳，
後續另 commit 起草 K₂,₂ 在 Q-02＋不讀 L 子類下的限定證明；
讀 L 類未決，不寫新 K、不改契約／資料／規格、不做研究試算。
formal／E0 與 raw／sealed／producer 隔離不變。


## K₂,₂ 不讀 L 子類紙上證明稿（2026-11-17；只追加）

先行三帳 `f056bbd` 後新增
[限定證明稿](foundations/kq_p04_k22_order_only_obstruction_paper_v0_1.md)，
README／STATUS 只替換目前狀態；接觸 EXP-0193。稿中逐條給出
$K_{2,2}\in D_{KQ}$、Q-02 唯一合法 B 面且 U 為空、
自然且不讀 L 的四個共同 order blocks、可逆 diagonal 下的
同源 Green 與 CAR，推得 $A_B(c_1,c_2)=2HH^\dagger$；
$H=0$ 則 §7(a) FAIL，$H\ne0$ 則原 P 微因果 FAIL。
奇異 diagonal 更早使 augmented 型別 FAIL。讀 L 類只列必要的
響應行正交式，未決；不構造新 K、不修改 Q-02／P0.4，
不給研究 GO。稿待 Claude exact-head 複核。


## #119 合併及下一版 K 必要條件紙上盤點先行登記（2026-11-18；只追加）

#119 head `d8bb4f083e63b907e4bd59fbdb447027c322986c` 於 CI #353
第一次 `/proc` 競態失敗、第二次同 head 成功後，依限定授權
原樣 squash main `7884ec87b4f295a118729bbe20a3d7810212683d`，
tree `3c1b975fc3bfa7e080e5b41d7e046f76f6779f59` 同 GO head，
唯一 parent `0fda7d36`，committer 台北 2026-11-18 08:29:57。
Claude 代為套用推送 #119，遠端 `k22-paper` 已由操作者刪除；
可得原句、GPT 接觸與未得兩段原句的更正追加待辦見
EXP-0194–0196。操作者選擇只列 P0.4＋Q-02 下下一版 K 的
必要條件，不寫 K 規格、不動契約／資料，IK-01 舊 FAIL 保留。
本先行 commit 只追加三帳，下一 commit 才交紙上分析；
所有 formal／E0 與 raw／sealed／producer 隔離不變。


## 下一版 K 必要條件紙上分析稿（2026-11-18；只追加）

先行三帳 `1dedacf` 後新增
[必要條件盤點](foundations/kq_p04_next_k_necessary_conditions_paper_v0_1.md)，
README／STATUS 只更新目前狀態，接觸見 EXP-0197。
稿列 Q-02 下 K₂,₂ 每 L 的根響應行正交且非零傳播；
鏈每個合法切面的根響應 unitary；diamond 若兩面完整守恆，
中間事件到頂點的 source 響應須零，另與 canonical
微因果並列。只有額外保留 IK-01 的 (IK.S1) 時，
diamond 的 canonical strict Green 方程與前述必要式矛盾。
此為待複核的紙上推導，不證任何 K 可行，也不宣稱
P0.4 對其他 typed Green 式或資料有全面障礙。
兩段未得的 Claude #119 申報仍待更正追加；不回寫先行帳。


## #120 合併後階段整理先行登記（2026-11-18；只追加）

PR #120 由 Claude 代為套用推送，公開先行 `19a48bdc` 的
tree `f731f450` 等於 GPT 本地 `1dedacff`；公開
head `8591ee92` 的 tree `50ebf04e` 等於本地
`e92ea19b`，本地 SHA 不是公開先後順序證據。
CI #355 首次即同 head success，依授權 squash main
`ff446fd067bfb16cfdb536cfbdb2787a8f0db8e2`，
tree `50ebf04eb89629e4e72a8ade43138d231e07e792`，
唯一 parent `7884ec87`，committer 台北 2026-11-18 09:15:06。
遠端 `next-k-conditions` 後經操作者確認已刪除；早期
`codex/…` 分支未動。Claude 原句按事件時間見 EXP-0198–0202，
其中 EXP-0198–0199 是 #119 兩段當時缺漏的更正追加。
本 commit 只追加三帳，後續另 commit 起草 #112 式來源表；
嚴守 #120 的 diamond 作用域，不做新 K、Green、Q-03 或 IK-02。
formal／E0、raw／sealed、producer 隔離不變。


## P0.4 本輪階段整理稿（2026-11-18；只追加）

先行三帳 `041859b` 後另 commit 新增
[階段整理](foundations/kq_p04_stage_checkpoint_2026_11_18.md)，
README／STATUS 只替換目前狀態段，作者接觸見 EXP-0204。
來源表將 IK-01 固定 FAIL、#119 不讀 L 子類障礙、
#120 K₂,₂ 正交／鏈 unitary／diamond 零 cover block 必要式、
沿用 IK.S1 才成立的矛盾逐項列出，並在每項對面列
「不能推出的結論」。diamond 的 `K(d,b)=K(d,c)=0`
只是在 Q-02 diamond、兩面逆存在且完整守恆時的逐 L
代數等價，不冒稱其他 P 的 innovation 都不能傳播。
列四項未決與 Q-03、IK-02、路線比較的代價，不選方向。
不修改契約／資料／規格或歷史 FAIL；稿待獨立複核。


## #121 合併後路線比較框架先行登記（2026-11-19；只追加）

#121 經 Claude exact-head GO 與同 head CI #357 成功後，squash main
`4b952a5f5177a75c5ef21c5a559773dae4716585`，tree
`cbeb3d49fa5130dd0796c7be1c02504118ddd4bc` 與 GO head
`41574ab2` 相同；唯一 parent `ff446fd0`、committer 台北
2026-11-18 12:04:08。遠端 `p04-checkpoint` 已由操作者刪除。
Claude 的 #121 合併後核對、選定比較原句與 GPT 本人先行接觸見
接觸帳 EXP-0205–0207。本 commit 只追加三本帳；下個 commit
先固定同一組比較標準並保留空欄，後一 commit 才填來源和成本。
純紙上框架，量子過程未盤點處不推測；不作轉向 GO，不改契約、
資料、規格或 formal／E0、raw／sealed／producer 隔離。


## 兩條路線比較框架填寫（2026-11-19；只追加）

先行三帳 commit `2d200a3`，接著 `51d6779` 只固定
[比較標準與空欄](foundations/kq_two_routes_comparison_framework_2026_11_19.md)；
本 commit 在不改 §1 標準下填兩路來源、重開條件與選項代價。
README／STATUS 只更新目前狀態；作者接觸 EXP-0208。
因果序限定障礙不擴為本體 no-go，量子過程只列 11/3 暫存方向
及空白／未盤點；此稿待 exact-head 複核，不是轉向 GO。
不改既有契約／資料／K／formal 或 raw／sealed 隔離。


## 路線比較 r2 複核後補充（2026-11-20；只追加）

Claude 先核對完整 patch `a2ff93be…`，未推送；指出公開紀錄缺
獨立「標準與空欄」版本，以及 §2 漏了 KQ 前幾何／時計／物質審計。
作者交出原本 `2d200a3..51d6779` 與 `51d6779..8951691`
兩段 patch 和各 commit 的 tree；r2 另作第四 commit，只補 §2 與三本帳。
T1–CF-01、T1／B3–B4、C2、T2、T3 各依原作用域附不能推出的結論。
§1 標準不動；這是複核後補充，不冒稱第一次填表前已有這些列。
Claude 原句及 GPT 本人接觸見 EXP-0209–0210。框架仍待複核，
不作轉向、資料、契約或 K GO，formal 與來源隔離不變。


## #122 合併後轉向決定先行登記（2026-11-23；只追加）

#122 經 Claude exact-head GO、CI #359 同 head 首次成功，以
rebase 將四個 commit 依序合併 main `b96a87f8`／tree `4b06558d`。
GPT 本地、PR 分支、main 三層 SHA 和逐步 tree 對照、
Claude 的代推／合併核對／方向決定原句與 GPT 本人接觸
均見 EXP-0211–0214；遠端分支由操作者刪除。
此 commit 只追加三本帳；後一 commit 才起草
[轉向決定紀錄](foundations/kq_quantum_process_pivot_decision_2026_11_23.md)
及更新 README／STATUS 目前狀態。#122 §3 的兩項
11/3 重新評估條件是「部分」與「未滿足／未盤點」，
此次轉向是操作者的方向決定，不聲稱條件觸發或
量子過程先行已證可行。舊結果限定封存、未決暫停；
文獻盤點待本步複核及合併後另立 PR。沒有新構造、
資料、K、契約、檢驗、文獻閱讀或來源隔離變更。


## 量子過程先行決定短稿交付（2026-11-23；只追加）

本地先行三帳 `7abb799` 後另 commit 新增
[轉向決定紀錄](foundations/kq_quantum_process_pivot_decision_2026_11_23.md)，
README／STATUS 只替換目前狀態段，GPT 申報見 EXP-0215。
本稿記錄操作者選擇，未把 #122 §3 的「部分」和
「未滿足／未盤點」改判為觸發。舊限定結果依原作用域
封存、未決暫停；新路線先作有界文獻盤點，但須待
本稿獨立複核與合併後另立 PR。未寫契約、資料、
模型、K 或新檢驗。文件與既有測試結果見 EXP-0215；
沒有科學執行、來源隔離變更或外部文獻閱讀。


## #123 合併後量子過程文獻盤點先行登記（2026-11-23；只追加）

Claude 對 PR #123 head `9b4a8ef4` 作 exact-head GO；CI #361
（run `45055183346`）同 head 第一次成功。GPT 將 draft 改 ready，
以 expected head `9b4a8ef4bf30f0ac9a4547c1d6ed8ea483ec42c1`
執行 rebase 合併；main `e39da6c395b769493ee5c3deb00401aeeff7d7de`
的 tree `87c7d880b74ecc960033064b7939e14b04213357` 與 GO 相同。
公開 main 兩步為 `b96a87f8` → `5322a29f`（tree `2d50425e`）→
`e39da6c3`（tree `87c7d880`），parent 鏈連續。
遠端 `kq-quantum-process-pivot-decision` 合併後仍在；本地刪除
嘗試因缺 GitHub 推送憑證於認證前停止，未刪分支，待操作者處理。
Claude 原句、GPT 接觸與 metadata／搜尋片段曝露見 EXP-0216–0217。
本 commit 只追加三本帳；下一 commit 固定文獻盤點的題目、
來源與不能推出的結論，後續才按固定表閱讀與填寫。
文獻盤點仍是探索軌，不是契約、資料、規格或構造 GO；
formal／E0、A／B、UNKNOWN、raw／sealed／producer 隔離不變。


## 量子過程八來源有界盤點填表（2026-11-23；只追加）

先行三帳本地 `e58e826` 後，獨立 commit `f7cb00e` 僅新增
[盤點稿](foundations/kq_quantum_process_literature_inventory_2026_11_23.md)
§1–3 的問題／八來源／不能推出界線，§4 結果保持空白。
後一 commit 方依固定清單核讀 S1–S8 的指定位置、填 §4–6；
選題前已有摘要及少量正文片段曝光，前後讀取與分類見
EXP-0217–0218，不能宣稱盲讀。S6／S7 支持局部接線
無時間方向的 B 類形式，但不能推得局部方向、3+1、
熱力學箭頭或新路線 PASS。README／STATUS 只更新現狀。
盤點待 exact-head 複核，不改任何契約／資料／規格或舊 FAIL。


## #124 合併後量子過程方向契約先行登記（2026-11-23；只追加）

#124 經 Claude exact-head GO、CI #363 同 head 首次成功後，以
rebase 三步合併 main `2e253d2d`／tree `7e3187d3`；
原 PR head `767d7f93`，三步的 PR／main tree 及 SHA 對照見
EXP-0219–0221。兩條遠端分支已由操作者刪除。
操作者接著同意起草新路線的局部方向問題契約，提出六項
輸入、無偷渡時間、唯一性、具名 FAIL、兩個邊界情況和作用域的
審查要求。本 commit 只追加三本帳；後一 commit 才起草待審
契約稿和更新 README／STATUS 目前狀態。契約 GO 前不作
資料登記、模型構造、選方向的具體規則或試算。
文獻 B 類不等於方向已導出；#122 比較標準、#123 轉向
決定及舊路線限定成果不回寫。隔離不變。


## 局部方向問題契約草稿交付（2026-11-23；只追加）

本地先行三帳 `f9540f3` 後，另 commit 新增
[待審問題契約](foundations/kq_quantum_process_local_direction_problem_contract_v0_1.md)
及更新 README／STATUS 目前狀態，接觸申報 EXP-0222。
契約把 S6／S7 已知 B 類的外給資料逐項列名，新增
逐線定向到全局翻轉、資料／規格門檻、W2／P3／Y3／C3／B2
與零分母／維度不符的負控制。沒有選擇公式或案例輸出；
契約 GO 前不得做資料、模型、規格或科學試算，既有來源
隔離不變。此稿與三本帳不能證明科學 PASS 或盲性。


## PR #125 契約草稿複核後 r2（2026-11-23；只追加）

PR #125 公開 head `7bdcaa8b`／tree `254de16a` 保持 draft；
Claude exact-head 複核要求契約修訂，CI #365 同 head 成功不
替代契約 GO。申報原句、GPT 接觸及修訂範圍見 EXP-0223–0224。
在原本兩步已公開的稿後僅疊一個 r2：契約補四圖 A／B
資料變體、算子／接線態構造來歷、零分母的資料版本歸責，
並釐清 S6 規則／式號、D.1 量詞、S7 整組比例與新增的
全網絡同步複共軛條件。本稿不選 $\chi$、不登記 A／B
資料，仍待 Claude 對新 head 複核；README／STATUS 不動。
#122 比較標準、#123 決定及因果序路線封存不變。

## PR #125 r2 複核後 r3 契約修訂（2026-11-23；只追加）

Claude 對公開 head `a16bc34d`／tree `c3b74c29` 作
exact-head 複核；CI #366（run `45170472362`）同 head
首次成功，但契約 GO 尚未取得。原句見 EXP-0225。
操作者交由 GPT 在 Claude 所列兩案中決定；作者選擇
保留集，因公開資料先於規格固定，僅在公開九筆左右的
目錄通過容許依樣本調整 $\chi$ 門檻，不能據此主張可推廣。
本次 r3 只修[問題契約](foundations/kq_quantum_process_local_direction_problem_contract_v0_1.md)
與三本帳：固定未來探索軌資料門檻需另外承諾九筆保留
輸入、由隔離的保管／資料審查者核驗、規格 GO 後揭示，
同一 $\chi$ 不得調整；W2 明列逐算子構造來歷，X2 正式
型別錯誤歸資料版本。具體資料、nonce、digest 及 $\chi$
均未產生。這是本 repo 新增的探索軌程序，不借 formal 的
raw／sealed／producer。README／STATUS 不動，契約仍 draft；
本地與公開 SHA／tree 須待 Claude 套用後核對，未宣稱契約 GO。

## PR #125 r3 複核後 r4 契約修訂（2026-11-23；只追加）

公開 r3 head `d4f844ca`／tree `82196b7c` 經 Claude
exact-head 複核；CI #367（run `45178566746`）同 head
首次成功，契約 GO 尚未取得。原句見 EXP-0227。
作者先前在操作者轉交 Claude 兩案後選擇保留集；
「我選保留集」是 GPT 本人陳述，EXP-0226 及本帳
「操作者交由 GPT 決定，作者選擇」記法符合發生順序，
不改寫已公布的帳本。
本次僅增修[問題契約](foundations/kq_quantum_process_local_direction_problem_contract_v0_1.md)
§3.1、§4 和追加三帳：先核資料效力再套 $\chi$，
後發洩露／遺失主張不得抹掉 FAIL；nonce 是承諾用
密碼學隨機數而非科學 RNG／seed，產生者將來須入帳；
保留資料提出者與 $\chi$ 起草者分離，知道保留內容者
不得在規格複核中給門檻／係數意見；保留 A／B 同類
另標「保留 A／B 未分離」FAIL。沒有產生保留資料、
nonce、digest 或 $\chi$，不改 README／STATUS，
沒有契約 GO、資料 GO、規格 GO 或科學求值。

## #125 合併與下一門檻的公開準備（2026-12-06；只追加）

PR #125 在 Claude r4 文字複核 GO、CI #368 同 head 成功後，
以 rebase 合併；公開 head `de83abb9`，main `12d027ab`，
tree 均為 `04f184e7`，五個 commit 的 parent 鏈由
`2e253d2d` 接續。契約取得 GO；原文標題／歷史狀態行的
「待複核」僅是起草時狀態，以本次 main 核對及帳本為準。
操作者決定自行保管未來九筆保留資料；目前未指定獨立
資料審查者，也未指定資料提出者。GPT 與 Gemini 只可處理
公開準備與複核，不接觸保留內容、nonce 或 digest；Gemini
若維持保留集盲性，日後才可實質審查 $\chi$ 門檻及係數。
本次先追加三帳並補登 Claude r4 申報原句，再交公開準備稿
給 Gemini 審閱；不產生正式資料，不宣稱資料 GO，不立規格。
三道門檻的後兩道仍關閉；formal 與科學來源隔離不變。

## 資料門檻公開準備稿（2026-12-06；只追加）

在先行三帳 commit `ab444779` 之後新增
[公開準備稿](foundations/kq_quantum_process_data_gate_preparation_2026_12_06.md)
並只更新 README／STATUS 目前狀態；作者接觸 EXP-0231。
本稿列出固定公開圖類、保留集九筆的程序欄位、保管／
審查分離及沒有獨立審查者時的停止點，交 Gemini 複核。
沒有登記具體算子或保留實例、nonce、digest；契約 GO
不能代替資料 GO。資料提出者與獨立審查者仍待具名，
$\chi$ 與實際求值仍未啟動。三帳繼續只追加。

## #126 合併與公開探索修約指示（2026-12-06；只追加）

#126 公開 PR `0678d6be` → `0ce6b08e` 於 Gemini 文本 GO 和
CI #370 同 head 成功後 rebase 合併，main `bf1eec77` →
`55f7be1e`，兩步 tree `15ffad48` → `ab357e55` 不變。
本地先行 `ab444779` 與公開 `0678d6be`、main `bf1eec77`
同 tree；本地第二步 `9829d9d9`、公開 `0ce6b08e`、
main `55f7be1e` 同 tree。Gemini 原句及傳輸補記見接觸帳。
操作者將目標改為兩個付費 AI 的全公開快速可行性探索；
不親任資料提出或數學審查。作者先提獨立修約草稿供 Gemini
審查，待契約 GO 後才按新版程序作公開輸入、候選與求值。
#125 的保留集與獨立審查要求在新版 GO 前仍有效；
不能以此決定倒改已合併的歷史 GO 或 FAIL。

## 雙 AI 公開探索修約草稿（2026-12-06；只追加）

在先行三帳 commit `3faf652d` 後另交
[修約提案](foundations/kq_quantum_process_open_exploration_amendment_v0_1.md)
並更新 README／STATUS 目前狀態；接觸申報 EXP-0234。
本稿不回寫 #125 或 #126；明確以新版本替代私密保留集、
獨立審查和資料／規格 GO，保留無預設時間、固定公開圖、
無向資料來歷、(D.1)、同變與 FAIL。公開輸入、候選、
全部結果分成可查 commit，但 Git 只能證明公開寫入次序，
此前曝光須申報；有限通過不等於物理或外部驗證。
Gemini 尚未複核，修約不生效，未構造資料或 $\chi$。
E0 的紙上權限維持；新科學程式執行仍需另案具名授權。

## #127 合併及新版公開輸入先行登記（2026-12-06；只追加）

Gemini 對 #127 修約文本 GO，GPT 對 PR head `4b42edb9`
核 patch SHA-256 `8ab17fdd…68d63c`、CI #372 run
`47622567197` 成功，再以 rebase 合併。公開 base `55f7be1e`；
先行三帳的本地／PR／main SHA 為 `3faf652d`／`90aabd71`／
`75eedce6`，tree `d905a141`；修約步的本地／PR／main 為
`627c95d1`／`4b42edb9`／`ad685d86`，tree `776f155d`。
兩步 main 的 parent 鏈連續，range-diff 內容相同，committer
時間均為台北 2026-12-06 15:36:19。Gemini 原句及接觸見
EXP-0235–0236。遠端 `codex/qproc-open-exploration` 與
`codex/qproc-data-preparation` 在本先行登記時均仍存在。

新修約允許固定公開輸入、再固定 χ、再公開所有結果；本輪
先行三帳後才新增第一步輸入文件。作者在先行 commit 前
已閱讀 #125、#126、修約及既有盤點，想到 Bell 接線與
二 outcome 正算子的簡單參數族，且在腦中推得 Δ 與兩端
相關機率的形式；故此步不稱盲選，也不假稱 Gemini 已
複核任何算子。只做紙上資料構造及文件驗證，未選 χ、
未求任何方向類；E0 保持 `ACTIVE-PAPER-ONLY`。

## 公開輸入 v0.1 的紙上指定（2026-12-06；只追加）

先行三帳本地 commit `66050482` 後交
[九筆公開輸入](foundations/kq_quantum_process_public_inputs_v0_1.md)：
W2 一筆及 P3／Y3／C3／B2 各 A、B；每邊相同純 Bell
接線態，圖內一條無向標記邊兩端使用相同二 outcome
正算子，A／B 分別取 $t=1/2$ 與 $3/4$。紙上列全
$O_v,M_{v,i},\omega_e$、trace、正性、$\Delta=1$
與無方向 outcome 相關之不等價證據，並原樣列 Z2／X2
負控制。選定 $t$ 和標記邊是外加資料，不是方向湧現；
公開後可能讓日後 χ 配合目錄，有限 PASS 不可外推。
本稿仍待 Gemini 複核；作者接觸 EXP-0237。
沒有固定 χ、算任何具名方向類或執行科學程式。

## #128 合併、候選 χ 的先行接觸（2026-12-07；只追加）

Gemini 的 #128 文本 GO 及逐字申報見 EXP-0238。GPT 核對
main `c3c8c407a8cb156cc743751d70e66df76f16d378`，tree
`76b0b13fbf80286ca04df60825c0b631456b0d02`，同 PR
head tree；#128 兩步本地／PR／main SHA：
`66050482`／`9f46b625`／`b61b6536`（tree `b060fdd7`），
`467d940c`／`59027d5d`／`c3c8c407`（tree `76b0b13f`）。
兩步 main 的 committer 時間均為台北 2026-12-06 16:13:08。
PR 的 CI #374 run `47625225201` 已在同 head 成功；
三條相關遠端分支仍存在，見 EXP-0239。

此先行 commit 只追加三帳，先揭露作者於公開資料後想到的
候選相關強度、度數不平衡及可能多解的心算接觸。
之後另 commit 才寫候選定義，不列具名方向結果、不跑
新科學程式；完整結果必須再以獨立 commit 公開。

## CHI-01 候選固定草稿（2026-12-07；只追加）

先行三帳 `48a7a28` 後新建
[CHI-01 v0.1](foundations/kq_quantum_process_chi01_candidate_spec_v0_1.md)，
只用無向 outcome 聯合機率的邊端相關分數 $c$，與
逐線完整候選定向的度數不平衡平方和 $Q$，以固定
$1/2$ 門檻選 $Q$ 的最大或最小平手全體。圖名不入公式；
圖同構、局部 unitary、整組正比例及全網絡複共軛的
同變性與全局翻轉閉合在稿中紙上推導，**唯一性未證**。
列出全部 $2^{|E|}$ 定向、$S_{\mathcal D}$、同變與 A／B
檢驗的下一步報告格式；本稿未給正式具名方向輸出。
README／STATUS 僅更新目前狀態；作者接觸見 EXP-0240。
此候選待 Gemini 文本複核，任何 FAIL 不得刪改本版。

## #129 合併與 CHI-01 全部結果先行登記（2026-12-08；只追加）

Gemini 的候選文本 GO 和逐字申報見 EXP-0241。#129
公開 head `4bef4b5d` 的 tree `314dba3a`、patch SHA-256
`8b220a4d…f644c3`、CI #376 run `47849468144` 成功；
rebase main `f2d6d82e` → `03780d24`，tree 依序
`04df3b97` → `314dba3a`，`git range-diff` 兩步為 `=`。
先行本地 `48a7a28`／PR `f497a294`／main `f2d6d82e`，
候選本地 `1e666c5`／PR `4bef4b5d`／main `03780d24`；
三層各步同 tree，committer 均台北 2026-12-08 14:32:22。
四條早期相關遠端分支於先行核對時仍存在，未刪。

此先行 commit 只追加三帳並申報作者紙上心算的結果
預覽；正式第三步會依 CHI-01 §4 列出每個有效輸入的
全部方向及兩負控制入口，先全部結果後全版結論。
候選公式、門檻、資料與判準不可因失敗更改。

## CHI-01 v0.1 全部結果稿（2026-12-08；只追加）

在先行三帳本地 commit `e18a436` 後另交
[全部結果](foundations/kq_quantum_process_chi01_full_results_v0_1.md)，
九筆正式行的全 outcome 分布、逐邊 $c_e$、全部
逐線 bit 定向的入出差、$Q$、翻轉對與 $\chi$ 均按
#129 的固定 §4 列出；Z2、X2 只做入口負控制。
先報所有結果及逐項檢驗，後判 CHI-01 v0.1
`E-RULE-FAIL`：Y3-B、C3-A 各三對而非一對。
不因失敗加 tie-break、改 $1/2$ 或換公開資料；
這不是新路線 no-go，外部重現仍待辦。README／STATUS
只更新目前狀態，作者紙上接觸 EXP-0243；待 Gemini 複核。

## #130 合併與下一版前提登記（2026-12-10；只追加）

Gemini 對 CHI-01 v0.1 全部紙上結果文本 GO，原句
見 EXP-0244。PR #130 公開 head `02d518a7` 的 tree
`53696a0d`，main 仍為 `03780d24` 時 CI #378 run
`48005150282` 同 head 成功。兩步 rebase 後 main
`01288b09`／tree `53696a0d`，`git range-diff` 兩步
內容均標 `=`，見 EXP-0245 的三層 SHA。舊候選
`E-RULE-FAIL` 原樣封存，不把有限失敗外推成路線 no-go。

下一版選擇保留 #128 已公開輸入，擬只修改 χ 的候選
類別：讓無向的逐邊資料分數可參與候選定向的比較，
不再只用總分選 $Q_{\max}/Q_{\min}$ 分支。此方向
是在讀過 Y3-B、C3-A 多解結果後提出，不能稱獨立
物理導出或盲選。先另交欲改前提與理由；後續若要
求值，須另版固定候選並在其後列全部結果。

## #131 合併與 CHI-02 候選先行接觸（2026-12-11；只追加）

#131 前提與理由稿經 Gemini 本地 patch 文本 GO，兩份
拆分 patch 又經逐行核對，GPT 以已公開接觸帳的只追加
版本上傳建立 PR。CI #380（run `48488670469`）
前兩次同 head 在既有 `/proc` 競態測試失敗，第三次
同 head 成功；rebase 合併 main `50f5e90d`，tree
`a09dbc84`。先行帳本及前提稿的本地／PR／main
對照、公開 blob 上傳經過與 Gemini 兩段原句見
EXP-0246–0249。遠端相關分支於此先行登記時均仍存在。

本先行 commit 只追加三帳。作者讀 #125、#127、#128、
#129、#130 和 #131，知道公開 $t$、多解結果與已封存的
FAIL；在先行前想到以每條邊 $c_e$ 作正權重，代入
候選定向的頂點不平衡平方和，並保留單一總分門檻。
這是失敗後探索，並無獨立物理理由或盲測意義；尚未
逐圖枚舉或形成正式方向結果。下一 commit 才寫完整
候選式和報告格式；資料與舊候選不修改，科學程式不啟動。

## CHI-02 v0.1 紙上候選固定稿（2026-12-11；只追加）

先行三帳 commit `ae84d453` 後交
[CHI-02 v0.1](foundations/kq_quantum_process_chi02_candidate_spec_v0_1.md)：
沿用 #128 資料及 CHI-01 的無向 `c_e`，取
`w_e=1+c_e`，對候選定向加權頂點入出差
取平方和；保留單一 `1/2` 分支門檻及所有
平手。寫明精確算法、同變／翻轉閉合的紙上
論證、全 11 筆入口與全部 `2^{|E|}` 定向的
後續報告格式。作者先前接觸及事後選擇見
EXP-0249–0250。此稿待 Gemini 文本複核，
**沒有**正式方向求值或結論；下一 commit
才可列全部輸出（含 FAIL），不改固定候選。

## #132 r1 複核與 r2 更正（2026-12-11；只追加）

Gemini 審查 CHI-02 公式、同變及報告格式無實質
阻擋，但查出 EXP-0248 被誤標為其本人原句，
其中多歸給 Gemini 未曾申報的 git index 核對。
本次不刪改歷史段落，於 EXP-0252 明確撤回
歸屬並逐字補登真正原句，EXP-0251 記 Gemini
此輪複核，EXP-0253 記作者更正接觸。候選稿
只把行內數學反引號改成 `$...$`；公式、
常數、公開輸入及結果格式不動。新 head 的
Gemini 複核和 CI 前不合併，不報正式方向結果。

## #132 合併及 CHI-02 全部結果先行登記（2026-12-15；只追加）

Gemini r2 文本 GO 與原句見 EXP-0254。PR #132 公開 head
`f0929e64`、tree `a843eb26`、CI #383 run `48623229919`
同 head 首次 success；r2 增量 patch SHA-256
`f54fd6cd8744615c625e3c17b19f3d3a7a8a75977c331f9e83e8dca11544a7f9`。
rebase main `d5fc830d` → `ee07110c` → `f6159e62`，各步 tree
`e40fa9bc` → `ea8c0793` → `a843eb26`，parent 連續、
range-diff 各步為 `=`。三步本地／PR／main SHA 與
Gemini §3 排版備註均見 EXP-0255。

本先行 commit 僅追加三本帳。作者在本 commit 前
已依公開 #128 資料及 #132 固定式用紙上推算預見
若干結果，包含 Y3-B、C3-A 各剩一對；此接觸
見 EXP-0255，不是盲選或 PASS。後一獨立 commit
須先報完整 11 筆及逐項 FAIL，再寫全版結論。
不修改資料、候選、門檻、同變義務或 E0 權限。

## CHI-02 v0.1 全部結果稿（2026-12-15；只追加）

先行三帳本地 commit `a0d1368` 之後，新增
[全部紙上結果](foundations/kq_quantum_process_chi02_full_results_v0_1.md)；
九筆正式資料的精確 outcome 分布、逐邊權重、26 個
完整定向（每個 A／B 行分別取同一圖表的欄位）及
Z2／X2 入口依 #132 §4 的固定次序公開。先列全部
結果與逐項義務，最後標有限 `E-FINITE-ALL-PASS`
並列 `EXTERNAL-REPLICATION-PENDING`，不聲稱
目錄外成功。README／STATUS 只換目前狀態，
作者接觸與紙上推算見 EXP-0255–0256。
本稿待 Gemini 文本複核，E0 保持 `ACTIVE-PAPER-ONLY`；
候選公式與 #128 資料、#130 FAIL 均不回寫。

## #133 複核及 C5 三步提交界線（2026-12-16；只追加）

#133 兩步三層 SHA（本地／PR／rebase main）：先行三帳 `a0d13683`／`5dc04727`／`a6ba5aa0`（tree `8601537171d4dfa5bc1670752ada3d1ffb497d96`）；全部結果 `ef75d1a0`／`b96ed46bff5f19d0e772f32b8606a4d98a081596`／`25ee7a2a7f7801952de8741495771b2467db53ac`（tree `eb225fd3ceabc0db8ec32985a166eab2d1764386`）。PR CI #385 run `49361292918` 同 PR head success；Main CI run `49689682504` 同 main head success（Gemini EXP-0259 原句中「尚在執行中」為當時觀測，原句不改）。

Gemini 非阻擋備註：結果稿 §4 漏列 #127 §5 的「具體可使候選失敗的下一個輸入」及符號推導／程式一致性節點；EXP-0255 「#129 舊結果」誤記，應為 #129 候選／#130 舊結果；§2.3 未使用符號 `k`；本次補記 #133 三層 SHA 與遠端分支狀態。既有遠端分支（不表示已刪除）：`codex/qproc-chi01`、`codex/qproc-chi01-results`、`codex/qproc-chi02-candidate`、`codex/qproc-chi02-results`、`codex/qproc-data-preparation`、`codex/qproc-next-candidate-rationale`、`codex/qproc-open-exploration`、`codex/qproc-public-inputs`。本工作另建 `codex/qproc-chi02-c5-out-of-catalog`。

EXP-0257、EXP-0259 為操作者轉交 Gemini 本人逐字原句，EXP-0258 記 GPT 事前接觸。C5-H 全同質對照及 C5-M 單標記邊主測試先行紙上預推導，故不稱盲測；依 #127 §4／§5，三帳、輸入固定、正式結果須分屬三個獨立 commit。輸入固定 tree 不得包含正式方向求值或 FAIL。E0 `ACTIVE-PAPER-ONLY` 與原有隔離不變。

## C5 輸入固定獨立步（2026-12-17；只追加）

在先行三帳 tree d5c821991513d58d06a3c555d34e7ee261f94516 後，獨立固定 [C5-H／C5-M](foundations/kq_quantum_process_chi02_c5_fixed_inputs_v0_1.md) 的全部無向資料及入口合法性。方向求值、極值與判定不屬本步；後一獨立 commit 方可公開結果。EXP-0260 記本次交付及先前失敗嘗試；不修改 #132 固定候選或 #133 有限目錄結果。

## C5 結果與判定獨立步（2026-12-17；只追加）

接續獨立輸入固定 tree 560f06d0082a1bf20ca494c42313ccf080e7df73，新增 [C5-H／C5-M 完整結果](foundations/kq_quantum_process_chi02_c5_full_results_v0_1.md)，各 32 個方向，先列完整 Q 與 chi、反轉對，再判各自 E-RULE-FAIL。輸入固定稿不修改，#132 公式不修改，#133 九筆 E-FINITE-ALL-PASS 仍保留原作用域。EXP-0261 登記此步。

## #134 三步 rebase 合併與 C5 收尾（2026-12-17；只追加）

PR／rebase main 三步 SHA：先行三帳 `a78118948cae717b3d1c6a6060d729d90e86d6b4` → `cf755e35f17f67fd5ed7c135ba35f40553412703`（tree `d5c821991513d58d06a3c555d34e7ee261f94516`）；輸入固定 `c8d550cc06b9c1d25b1e8ec32bba7e0151e357d0` → `73d1b7b122fdf1793f6f9d799610404e085971fe`（tree `560f06d0082a1bf20ca494c42313ccf080e7df73`）；全部結果 `0b63b320a1a3bf38335f86e3dfecf7e1e2194e05` → `ed59ac4972e0591f99d083d0317d437ccc5ead89`（tree `4737d89dbebcae393341cc136e3c0e9429e31860`）。三步 tree 為操作者本地重放核對結果；本環境無 GitHub 網路存取，未獨立執行 git range-diff，故不宣稱已得三個 `=`。

PR CI run `49850077206` success；Main CI run `49967238680` completed/success（本輪 GitHub API 查詢）。操作者申報從 #133 main 基線重放三份 patch，三步 tree 均吻合，`git diff --cached --check` exit 0，`python3 verify_integrity.py` exit 0，訊息 `integrity check passed: no control bytes, valid UTF-8, all .py parse`；本環境未獨立執行其本機 Git 命令。

`1.patch` SHA-256 `708d7761c0982566c86f14630a465bae62b89ee22886ff45e37007d4de0712cf`；`2.patch` `21ecd794d0396822f947ead828ba566761a731ce79fae4444d6a5349fd804a0f`；`3.patch` `d571fc9aa325821597c8639e6ddb32985b9e8d91be31b9e7d5e3cf2a5b08ab1a`；`134.patch` `64ed6ae02e79b25030e42457c2a8852e3e37104c792ca3d248aab84e5099a613`。本輪在本地容器重新計算四份上傳檔 SHA-256，且四檔均無 TAB／CR。

Gemini 五項非阻擋備註：① 結果稿 §3 `five exact score groups` 應為六組；② 首行 Status 提前標 FAIL；③ 逐列 epsilon／b 以 §1 閉式取代；④ #134 未同步更新 README／STATUS（本收尾 PR 修正目前狀態）；⑤ EXP-0257／0259 六處 LaTeX 多餘跳脫反斜線。原句與歷史紀錄不覆寫。分支 `codex/qproc-chi02-c5-out-of-catalog` 本輪查詢仍存在，另建收尾分支 `codex/qproc-chi02-c5-postmerge-ledger`。

#134 Gemini 文本與數學 GO 原句見 EXP-0262。C5-H、C5-M 目錄外 `E-RULE-FAIL` 與 #133 九筆有限 `E-FINITE-ALL-PASS` 並存且作用域不同；不改固定候選或既有資料。E0 `ACTIVE-PAPER-ONLY` 不變。

## #135 r2 狀態段更正（2026-12-17；只追加）

Gemini r1 複核見 EXP-0264；r1 的 README／STATUS 只改標題並在檔尾補記，仍有過期的待 Gemini 複核文字。r2 僅修正這兩處主進度敘述、移除不合位置的重複補記，另於三帳檔尾追加。Gemini 原句不回寫，舊候選、輸入與結果不修改。main 側 tree／git range-diff 未獨立核對。E0 `ACTIVE-PAPER-ONLY` 不變。

## #135 r2 複核與 r3 最小修正（2026-12-18；只追加）

Gemini EXP-0266 對 r2 head `80cfd342` 文本 GO，惟提醒 README／STATUS 各有檔尾多餘空行。r3 將兩檔末尾雙換行縮為單換行，三帳只追加接觸紀錄；此更動不涉及物理、數學、固定候選或歷史結果。新 head 仍需 CI 與 Gemini 增量複核。

## #135 三步 rebase 與收束；下一版結構分析前置登記（2026-12-21；只追加）

| 步驟 | PR commit | main commit | 共通 tree |
| --- | --- | --- | --- |
| r1 | 4e90cb9dabf3e888217ed8dad5f591306c7ae05f | ffdf3aa75364af2bc204ce1d755124a097bf0d3f | 5c09b4d9b3a172ea2bc65fad8d19066b326a847d |
| r2 | 80cfd3427afa1cfef936041514932a1553cfa659 | 169184bd9eeb31027702acb3019998fda3d0a6ce | 71da7da77c1c65a2ab1ab65a3e288791d9455530 |
| r3 | 19dd406d4d0bd5dc7a22989287b8d26081fb4d26 | 45b018f82fc7713fb45f373eece24cd8f184a15b | e62e4336811ba1b578309f5191facfda4031ba25 |

GPT 以 #133 已知相同 tree 的本地 commit ef75d1a04423c0e83f4d573a552a1c29e8ad6652 依序重放 #134/#135；#134 基線 tree 4737d89dbebcae393341cc136e3c0e9429e31860，#135 三步 tree 與 GitHub PR/main 相符；不是取得遠端 commit objects 後的 git range-diff，不宣稱三步等號。完整及增量各自重放至 r3 tree 相同；TAB／CR 均 0，git diff --check 基線到 r3 及 r2 到 r3 均 exit 0，python3 verify_integrity.py PASS。雜湊、兩輪 CI 及分支見 EXP-0269；完整 pytest 來自 GitHub Actions，非本地執行。2026-12-19 11:35:43 Asia/Taipei 合併；main CI #394 已成功。Gemini r3 原句 EXP-0268。

保留 #133 九筆 E-FINITE-ALL-PASS 與 #134 兩個 C5 目錄外 E-RULE-FAIL（各 5、3 對）兩作用域，加 EXTERNAL-REPLICATION-PENDING。依 #127 §4，GPT 已提出先作同變與 (D.1) 結構障礙分析，Gemini 前置推演已由操作者轉交（EXP-0270）；不稱盲推。三帳先行，後續分開登記理由及分析；先辨相容性，再決定是否設計 CHI-03 或另案修約。既有 10 條 codex/qproc-* 遠端分支未刪。E0 ACTIVE-PAPER-ONLY。

## #136 三步證明收束及下一探索方向（2026-12-21；只追加）

| 步驟 | 本地重放 SHA | PR SHA | main SHA | 共通 tree |
| --- | --- | --- | --- | --- |
| 1 | a9d8b6bc5b0d290ddfff2d656934b5fc1dc28f52 | 5c7e70b14e712c53b93806fbd4b2357cd2328985 | 13ef39e578563efad53708e9b80dc2e27a95d03e | e1253c3b1a93909a3b5fe43c6391276bd43ae07d |
| 2 | 17e85b12c64d39f766602f80f07cf715fa8b040a | c073a39fa9c79ac102e35090cf7583e82a2c3981 | 09e5d3b5fb05bcf4bf88cbba0fd9f0f15bd41967 | 8da31b0373cda099512cebd3c20c133fdca1e4be |
| 3 | 1ab4b620e183ffb7185dd990b4674e2ad7fb010b | 46ce5049e0581312777ffe569d969563e829cd29 | dfcc66aa84c4096ff1a4a024a92236fd53673de5 | b656b3b85eb82f211adfd18409eaf1a911c89018 |

前提稿與紙上證明各別公開，Gemini 實質數學與文本 GO，CI #395 first attempt 成功後於 2026-12-21 14:47:41 Asia/Taipei rebase 合併；main CI #396 Success。EXP-0273 原句、EXP-0274 雜湊、三步驗證及分支記錄。Step 2/3 僅追加接觸帳，於此補記啟動界線與開發日誌，不回寫舊稿；Step 1 標題漏 118. 與證明稿 s tZ 排版微瑕依複核為非阻擋，不修改歷史。S.1、S.2 與 PAW-M 的合法性／最小性為限定紙上結果；C5-H／M 仍是 CHI-02 公式多解失敗而非不存在不變對。九筆有限 PASS 與 C5 FAIL 並列，EXTERNAL-REPLICATION-PENDING。

操作者選擇方向 2（放寬唯一性，研究部分相對方向與多解）；先另立修約，不能把 #136 視為 (D.1) 已修約。後續僅草案，不製作 CHI-03、輸入數據、候選公式或正式求值；E0 ACTIVE-PAPER-ONLY。

## 部分相對定向修約草案交付（2026-12-21；只追加）

依操作者方向 2 與先行三帳，另交 [部分相對定向草案](foundations/kq_quantum_process_partial_orientation_amendment_v0_1.md)。以容許集合及相對關係報告取代普遍唯一目標之提案，明確不將全方向集合視為證據，四對 A/B 仍需集合分離，保留原資料及 Z2/X2；C5 與 PAW-M 為已曝光壓力案例，不在此求值。尚待複核/決定，舊契約義務與 E0 不變；EXP-0275。

## #137 部分相對定向修約生效及合併收尾（2026-12-22；只追加）

| 步驟 | 本地預審 SHA | 公開 PR SHA | rebase main SHA | 共通 tree |
| --- | --- | --- | --- | --- |
| 1 | 81e8720ee66e66fe035a4a090a5c7f6ccffc467b | f7d5a26ff086480be89ab5e21f2e7229151fde5f | ee97e0472fe36d000b6ffeb16ee6604604f2251d | d9ef2c84c7fca7e9b7a4affa60b5129722e0f779 |
| 2 | c984b54855a822da637dd5999b7c17863f9d7b76 | 75d97f2b05b8b0279d2c44561613d5c18f5f897f | 8d8878d5f2d7547c09ca44681b77581026109448 | 5677336b38f75affecab4cbc7a81cad33a35d311 |

操作者先授權公開 Draft，未授權生效或合併；同 head CI 完成後，操作者另明確回覆：「我正式批准部分相對定向修約 v0.1 生效，並授權解除 PR #137 Draft，以 Rebase 合併及完成後續歸檔。」GPT 重核基線 dfcc66aa84c4096ff1a4a024a92236fd53673de5、head 與 CI 未變，解除 Draft，指定 exact head rebase 合併（2026-12-22 23:10:27 Asia/Taipei）。新修約依 §5 只治理以後部分相對定向另版探索；#125/#127 與 #132–#136 歷史檔、舊結果皆保留。

PR CI #397 run 50846161826／job 156930856202，exact head 75d97f2b05b8b0279d2c44561613d5c18f5f897f，first attempt success；integrity PASS，556 passed, 5 warnings，79.70s。合併後 Main CI #398 run 51091885339／job 157763786775，exact head 8d8878d5f2d7547c09ca44681b77581026109448，completed/success；integrity PASS，556 passed, 5 warnings，94.02s（本輪 GitHub API 及 job logs 確認，完整 pytest 非本地執行）。

四份預審檔 SHA-256：partial_orientation_01_ledgers.patch 03cd7ea689bd913162bead16d5d13fc9256be9924e5402efb3a349cc10456aca；partial_orientation_02_amendment.patch 40c29c4f4717cff495bb274631392b467c0cd981488b779612b6d6bb75246f48；partial_orientation_review.patch e782d537040a2ecc26dda92612eca744dab09090dae250eeb325eb34c91cbaf0；kq_quantum_process_partial_orientation_amendment_v0_1.md d476d6326ea613c2d46a859a98575509ebcedc8e15a91638866496c21e3621aa。 前輪 GPT 於本地重放核四檔 TAB／CR 均 0、分步與完整 diff 及獨立草案一致，git diff --check exit 0、verify_integrity.py PASS；逐檔公開 diff 3＋6 一致，逐步 tree 與 parent 已核，不宣稱遠端 git range-diff。合併後查詢既有 11 條及新增 codex/qproc-partial-orientation-amendment 共 12 條 codex/qproc-* 遠端分支仍存在；未刪除：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-partial-orientation-amendment、codex/qproc-public-inputs、codex/qproc-symmetry-obstruction。

P.1 非空、反轉封閉及同變的完整容許集；P.2 保留完整 A 並逐對報相對方向與分塊。合法未決不等於方向證據，有限規格履約不等於產生非平凡相對分塊；m=2 時 P-PARTIAL 自然為空。#133 九筆有限 E-FINITE-ALL-PASS 與 #134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）仍分域並列，#136 PAW-M 結構障礙保留；EXTERNAL-REPLICATION-PENDING。未構造 CHI-03、資料族、門檻或正式求值，未放寬其他不變性或入口；E0 ACTIVE-PAPER-ONLY。 Gemini 原句 EXP-0276 及 GPT EXP-0277；本次收尾只追加三帳、同步 README／STATUS 及修約狀態行，不改 §1–5 已複核條文。

## #138 生效歸檔收束及相對方向資訊前置登記（2026-12-22；只追加）

PR #138 公開 exact head 682f3ef6cf67c2cbb7f7e838854f8915dd291d48 → rebase main 0ff3daf151d9ebf7020cff2b4a3fe02b7d87a121；共通 tree f023b4fa5a01d36d9f9e192c259514a82d3095d2。parent 8d8878d5f2d7547c09ca44681b77581026109448（#137 main）。2026-12-22 23:39:37 Asia/Taipei 合併。

PR CI #399 run 51093171671／job 157768271206，first attempt success，integrity PASS，556 passed, 5 warnings，107.49s。Main CI #400 run 51098577613：同 head 首次 job 157787299240，integrity PASS，tests/test_stage5c_e4_v02_resource_harness.py::test_worker_kernel_parent_death_guard 在 /proc 檔 exists 與讀取之間程序消失，ProcessLookupError [Errno 3] No such process，1 failed, 555 passed, 5 warnings，108.28s；未修改 commit 或測試，重跑失敗 job，同 run attempt 2 job 157789719832，completed/success，integrity PASS，556 passed, 5 warnings，156.93s；不省略首次失敗。完整 pytest 來自 GitHub Actions，GPT 本輪核 API 及兩次 job logs。

複核檔 partial_orientation_postmerge_review.patch SHA-256 243da9d4e34265cbd3c512c8205d03c0346bb0100fddf8b4f9c1585d50e076fc；郵件標頭 4fab8e7d0b9ccfa60f3fe41f8a2a2c64c2184753（六個相關 Markdown 檔本地重建，From: GPT <gpt@example.invalid>，非完整 repo commit）；本輪再次驗 SHA-256、UTF-8、TAB／CR 0 與本地 diff --check exit 0，前輪公開六檔 diff 及 blob 一致、240 leaf entries 中只有六檔變更。非遠端 git range-diff，不稱本地完整 integrity 或 pytest；完整 repo 由同 head CI 驗證。 分支 codex/qproc-partial-orientation-postmerge-ledger 保留；本輪合併後確認既有 13 條 codex/qproc-* 遠端分支未刪（EXP-0279）。

GPT 前輪提出依生效修約先登記相對方向資訊形成，三層分開：完整翻轉類排除、非平凡 P.2 相對確定分塊、唯一全局翻轉類。操作者轉交 Gemini 文本 GO 與下一步研究建議（EXP-0278），新增待檢查問題：完整資料自同構群下何種邊對可能同屬鎖定分塊、何種必然未決；不推演判準。接觸已曝光，非盲推，亦不等同操作者批准新候選或新增科學執行權限。 下一輪先另立前提理由稿而非直接構造新公式。E0 ACTIVE-PAPER-ONLY；#133 九筆有限 E-FINITE-ALL-PASS 與 #134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）維持原作用域，#136 PAW-M 限定障礙保留；EXTERNAL-REPLICATION-PENDING。修約 v0.1 已生效，不回寫 #125/#127、#132–#138 固定正文／結果，不製作 CHI-03、正式新資料、門檻或科學求值。

## #139 相對方向資訊形成前提登記收束與獨立紙上分析分工（2026-12-25；只追加）

操作者先授權推送兩步本地預審 commit 並建立 Draft、不直接合併；公開同 head CI 與 tree／diff 核對後另答「我同意授權」，GPT 指定 exact head 解除 Draft、Rebase 合併。#139 於 2026-12-23 16:09:17 Asia/Taipei 合併，基線 parent 0ff3daf151d9ebf7020cff2b4a3fe02b7d87a121。兩步三層 SHA 與共通完整 repo tree：

| 步驟 | 本地預審 SHA | 公開 PR SHA | rebase main SHA | 共通 tree |
| --- | --- | --- | --- | --- |
| 1 | 54b58a30b5d4bb56dfaa299199bd548c0f093e9c | b2f863300172d0fb45c48f251603541c5d2f26e4 | 7e4f536be33dfd0669fd8d156aa26561bbaf151a | d56ee04f5f3aec507db82b5c1fed37a9866729ae |
| 2 | b6c5ce1838ffbc34e2fa135bf17cd20a95fbf0d9 | 85608f6d27652fc8b655aff7e5cebb0b8f9a8561 | b59a367210a9e922a06d02176699a70a75e64b1e | f910e21c4a4fc7d500fab87fc2d7a4c9c564e017 |

四份預審檔 SHA-256：relative_orientation_01_ledgers.patch 9f267ffa1367f763e1893bf4243ddcc8059d64424c4982599d378b3473c5601d；relative_orientation_02_rationale.patch a962a83039229dc1157b547733699bf39998d64d04b68f0288dbdc9f4873e9b0；relative_orientation_review.patch 2a6acf261071bbafafac0a45222cc9dc643ac197ebde438f85f229298e5efb41；kq_quantum_process_relative_orientation_information_rationale_v0_1.md 135e6d3e7dd34651f25e31740e027f3132ecaad3e57d34211c932959c5f9d1b1。

前輪 GPT 從 Library 回收四檔，核 TAB／CR 皆 0、完整及分步 diff 與獨立稿一致、git diff --check exit 0。六檔局部基線分別重放完整與分步 patch；重放 SHA db2619901e2f9a73f5f7dda0aad99d45a369c90e、0512640340e3685179f456f5b5e70eb41778e38c，非原本地 SHA。以公開完整 tree 元資料與新 blob 重算預期 tree，與公開兩步及 rebase main 逐步共通；逐一核 5 個分步 diff、parent 及所有 leaf entries（240→240→241；首步 3 檔、後步 2 檔）。非完整 repo 本地 checkout、非遠端 git range-diff；未在本地跑完整 repo integrity／pytest。

PR CI #401 Run 51255654778／Job 158325317557，exact head 85608f6d27652fc8b655aff7e5cebb0b8f9a8561，first attempt Success，integrity PASS、556 passed, 5 warnings in 104.51s。Main CI #402 Run 51283282100／Job 158415928843，exact head b59a367210a9e922a06d02176699a70a75e64b1e，first attempt Success，integrity PASS（no control bytes, valid UTF-8, all .py parse）、556 passed, 5 warnings in 158.56s；完整 repo 結果來自前輪 GPT 核 GitHub Actions API／logs。兩次皆未重跑。

合併後 14 條 codex/qproc-* 遠端分支均保留，2026-12-25 再查分支搜尋仍列：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-partial-orientation-amendment、codex/qproc-partial-orientation-postmerge-ledger、codex/qproc-public-inputs、codex/qproc-relative-orientation-information-rationale（新增第 14 條）、codex/qproc-symmetry-obstruction；未刪除。

補記 #139 Step 2 [前提登記稿 v0.1](foundations/kq_quantum_process_relative_orientation_information_rationale_v0_1.md) 已合併固定（EXP-0280），維持三層證據、不改契約、不設候選與門檻。Gemini 本地預審 EXP-0281、本輪確認與獨立複核分工 EXP-0282；非阻擋備註：第二步只追加接觸帳，本步補啟動界線與開發交付，README／STATUS 本步不動。本輪前置接觸不含新判準，先提交三帳才獨立推導；此前 EXP-0270、0276、0278 已曝光觀察不抹去，不稱盲推。E0 ACTIVE-PAPER-ONLY；不改舊文、舊結果、#137 修約及 #139 固定前提；不作 CHI-03、新資料族、門檻或科學數值／符號執行，不讀 formal/raw/sealed/seed 或外部文獻，不 push／合併。

## #140 P.2 對稱上限收束及候選設計前提分工（2026-12-28；只追加）

操作者先答「我授權你執行。」授權原樣公開兩步並建立 Draft（非合併），其後 PR CI #403 Success、公開 diff／完整 tree 核對及 Gemini GO 後另答「我同意授權」，GPT 重核 exact head、main 基線及 CI，解除 Draft 並指定 exact head Rebase 合併（2026-12-28 11:02:16 Asia/Taipei）。#140 parent b59a367210a9e922a06d02176699a70a75e64b1e。三層 SHA／完整 repo 共通 tree 如下：

| 步驟 | 本地預審 SHA | 公開 PR SHA | Rebase main SHA | 共通完整 repo tree |
| --- | --- | --- | --- | --- |
| 1 | 520528a7c9c1f4cb75b711940952bb054759ce9b | e7a1e7d5b38ea28c947cde33f4a0bc59cbbc60f2 | 6d12ba5b54ea9b9d6b87e262838945aabf604123 | 17918193206085e5a66c396c7eb88e20c12b0142 |
| 2 | c22d327759030bef856138006c65d6acc9100037 | 291acbfa1d65d80892105b2c0cb9f71c80138c43 | c4f60cfc6143e430671925d5cf36e6c393eb0137 | b97c08de9caca002ad685688c296850fc018e07d |

四份預審檔 SHA-256：p2_symmetry_01_ledgers.patch 3aa8ed44fc0fb50266fe0a50183f03bbf975e712e8555369ba48d085616194ea；p2_symmetry_02_paper.patch 0efa1a805bb1f3eba06f25f2254400c380cd932b8b4b92c157e80bf3d338fa45；p2_symmetry_review.patch c24d641f07c69ec47918745087b69d30bd72f53d262a7467ba5eb2ab9f956b94；kq_quantum_process_p2_symmetry_upper_bound_paper_v0_1.md 414c7b5d4373bd99bdce2ba9cfa512fb86ada3fb240fcfb8d26b585f890f0fe4。

前輪 GPT 從 Library 重新取得四檔驗 SHA-256、UTF-8、TAB／CR 0、完整與分步 diff 一致、獨立稿逐位元組相同及 git diff --check exit 0，六檔局部 Git 重放 SHA 9f2de4a77398e55107220ef386bb11fbd67c7289、46cc4781fa8b7ab27b4e783a2ef3e49f8acb8d40，局部 trees 13d3c38698987560033ac0c31e5768b2a0da7eb1、72665882f25a0c171a9f05b2ba41d54def402d9e 同預審局部 tree；基礎完整 tree 由公開 Git 元資料重算，兩步完整 tree 預期值、公開值及 rebase 值一致。公開逐檔 diff 3＋2、parent 鏈及全部 leaf entries（241→241→242）一致；非完整本地 checkout，未執行遠端 git range-diff。

PR CI #403 Run 52147780754／Job 161251382304，exact head 291acbfa1d65d80892105b2c0cb9f71c80138c43，first attempt Success，integrity PASS、556 passed, 5 warnings in 92.12s。Main CI #404 Run 52213829288／Job 161463691203，exact head c4f60cfc6143e430671925d5cf36e6c393eb0137，first attempt Success，integrity PASS（no control bytes, valid UTF-8, all .py parse）、556 passed, 5 warnings in 117.29s。兩次皆未重跑，為 GitHub Actions 完整 repo 測試；前輪核 API／job logs，本輪重核 runs／jobs 成功及 exact head，非本地完整 integrity／pytest。

合併後及本輪再查的 15 條 codex/qproc-* 遠端分支完整名稱（無刪除）：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-p2-symmetry-upper-bound（第 15 條新增）、codex/qproc-partial-orientation-amendment、codex/qproc-partial-orientation-postmerge-ledger、codex/qproc-public-inputs、codex/qproc-relative-orientation-information-rationale、codex/qproc-symmetry-obstruction。

Gemini 預審原句 EXP-0285；合併確認與下一輪分工原句 EXP-0286。三項非阻擋備註：① #140 分析稿 §1 第 9 行「必要求得」宜為「所要求的」，原文及數學不改；② EXP-0283 提及 EXP-0281 兩處底線跳脫，第一處是 Gemini 原句引用 EXP-0278 時已有，只有第二處為本次轉貼新增；保留原申報與跳脫，不回寫；③ 本步補 #140 Step 2（EXP-0284）之啟動界線／開發日誌與 README／STATUS 進度。#140 [P.2 對稱上限稿](foundations/kq_quantum_process_p2_symmetry_upper_bound_paper_v0_1.md) 已固定 U.1–U.3、PAW-M 兩極大可行分塊無最大元，非候選。#133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 正式生效修約及 #139 固定前提均獨立並列；EXTERNAL-REPLICATION-PENDING，E0 ACTIVE-PAPER-ONLY。

操作者本輪「後續就照你的建議。」同意先收尾再作候選設計前提登記；Gemini 明示本輪不預做候選、評分函數、門檻或鎖定機制，提出四項審查邊界。先收尾 commit：三帳只追加，README／STATUS 僅更新目前狀態；第二步另立前提稿及接觸條目。不是盲推，既有曝光不抹去；尚未授權新候選或科學程式，不執行數值／符號科學程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻，不 push／合併。

## #141 候選設計前提收束及候選輪第一步分工（2026-12-29；只追加）

操作者先後兩次「我同意授權」，第一階段原樣建立 Draft、第二階段 PR CI #405 Success、Gemini EXP-0289 GO 沿用公開 exact head 與 diff／tree 結果核對後解除 Draft、Rebase 合併。#141 於 2026-12-29 15:17:37 Asia/Taipei 合併，parent c4f60cfc6143e430671925d5cf36e6c393eb0137。兩步三層 SHA／共通完整 repo tree：

| 步驟 | 本地預審 SHA | 公開 PR SHA | Rebase main SHA | 共通完整 repo tree |
| --- | --- | --- | --- | --- |
| 1 | 727b36a6621d2c81a34d4f220efc82ca10876c6e | 8d2e1bb31169b965053a953e6b5e577dacd67be1 | 473b76b67f910131710c17f317596d25a40b1615 | 27314679cce430f6b78796e96850ea0ec0d04e06 |
| 2 | 7180a6f6dc6b8fb4e83978dc143f973acbcbf18b | 99c3d4da37e31e733cd3cbd2d5dbd9cb5a97a68d | f67fa14fd0c9551075b70695f43918b96bd13d52 | e47e2bead20a79632396f478f4b3a96fd2fd00df |

四份預審檔 SHA-256：p2_candidate_01_postmerge_archive.patch c181f6348cda454ef986b6f40aa9839cd0c7bbb2b979e3e050324fc192f7cc66；p2_candidate_02_design_premise.patch e8620db098cc5ae21d4811a7d07ef8f1e5477d9f627eae570b09660b1664bc04；p2_candidate_review.patch 619f16c6c8ccdf7c2845bf859408b87daa498b83c9167c00d8c7c6c8ec0931ca；kq_quantum_process_relative_orientation_candidate_design_premise_v0_1.md f124a21fa61bf271d05230f47403daf0443927899180f9cfacb5f617623b0fdf。

前輪 11 個相關 Markdown 局部重建基線 36092591a80f014f937b124b337cb05980fc1322／局部 tree d081281ad44a39a96fde02aa2d5f7affc199e3d3；兩步局部 tree e95f35c5a01d60f1c338449ea5e5e94e95d249b4、4308c9f448bd2f61a1a1eb5ecc15b7775d19e9ba。四檔 TAB／CR 為 0、git diff --check exit 0、分步／完整重放同兩個局部 tree、獨立稿逐位元組相同。原件推送前及本輪重驗 SHA-256 一致。GitHub 完整 tree 元資料重算預期 tree，公開兩步 5＋2 逐檔 diff、全部 leaf entries（242→242→243）及 Rebase 後父鏈／共通 tree 核對一致；非遠端 git range-diff 或完整本地 checkout，未於本地執行完整 repo integrity／pytest。

PR CI #405 Run 52466401437／Job 162307345462，exact head 99c3d4da37e31e733cd3cbd2d5dbd9cb5a97a68d，首次 Success（integrity PASS、556 passed, 5 warnings in 119.68s）；Main CI #406 Run 52471504832／Job 162324041482，exact head f67fa14fd0c9551075b70695f43918b96bd13d52，首次 Success（integrity PASS、556 passed, 5 warnings in 83.49s）。兩次未重跑；完整 repo 結果來自前輪 GitHub Actions API／logs，本輪重新核 run 結果與 exact head。

合併後與本輪再查 16 條 codex/qproc-* 遠端分支全數保留：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-p2-symmetry-upper-bound、codex/qproc-partial-orientation-amendment、codex/qproc-partial-orientation-postmerge-ledger、codex/qproc-public-inputs、codex/qproc-relative-orientation-candidate-design-premise（新增第 16 條）、codex/qproc-relative-orientation-information-rationale、codex/qproc-symmetry-obstruction。

Gemini EXP-0289 原句、EXP-0290 合併確認原句以操作者轉交身分收錄；公開同 head GO 沿用，未獨立核技術。保留轉貼跳脫與末尾符號，原稿不回寫。#141 Step 2（EXP-0288）已固定 [候選設計前提](foundations/kq_quantum_process_relative_orientation_candidate_design_premise_v0_1.md)；本步補 README／STATUS、啟動界線及開發日誌同步。#133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 生效修約、#139 三層前提、#140 U.1–U.3 與 PAW-M 極大分割非唯一、#141 候選設計前提各依原作用域；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY。

操作者另行明示「同步授權進入候選輪第一步「公開輸入固定」」。第一 commit 收尾三帳及狀態檔，第二獨立 commit 才固定原九筆＋三個已曝光壓力例＋兩負控制完整輸入與原規一化聯合分布、入口及表示對稱診斷，非盲推。保持待 Gemini 核對，公開提交另待批准，不夾帶候選公式、評分、門檻、鎖定機制、方向求值或新資料族。候選固定／全部結果未授權；不執行科學數值／符號程式、RNG、撒點、producer，不讀 formal/raw/sealed/seed 或外部文獻，不 push／合併。

## #142 公開輸入固定收束及候選輪第二步分工（2026-12-30；只追加）

操作者於 Gemini EXP-0293 本地預審 GO 後批准原樣建立 Draft #142，公開核兩步同 diff／tree、PR CI #407 成功後另行「我同意授權」解除 Draft 並指定 exact head Rebase 合併。2026-12-30 17:14:39 Asia/Taipei 合併，起始 parent f67fa14fd0c9551075b70695f43918b96bd13d52；兩步父鏈及共通完整 repo tree 由 GitHub Git commit API 核實。

| 步驟 | 本地預審 SHA | 公開 PR SHA | Rebase main SHA | 共通完整 repo tree |
| --- | --- | --- | --- | --- |
| 1 | eacaca819f5cefa36d273e614ac9ba47644f2ced | 1e0a2586b14c6519654f70bb4ef5884413f036e7 | a29e26e7e53e72b4fc82279306da2dfee20bc9df | 36d0e8a0c1ba52ced8136311ab80ba6bd7c16c64 |
| 2 | 3d34ccf910f8d56d30ad4057825273c5319f3ec5 | 93d9ab01045090ff0bba4558f5aac5a81be0a6c0 | 2afa6305997e6c6c2747851f0fc47a2737fadeeb | d14eebcc1e2f127de17aa22ac9dd72e4168fd9b2 |

四份預審檔 SHA-256：relative_orientation_inputs_01_postmerge_archive.patch 4fb034538d58cadea0cce10f0a9e15938bdfd13f2d13d95ca195dec5463aea14；relative_orientation_inputs_02_fixed_inputs.patch d6b2289a2fdd6299b3ad4aecdae784d255ff1674b0b4767daeac88d88aebfc60；relative_orientation_inputs_review.patch 9bb0bee434dcd85a1f1326d3bd99197a7e2369fd8a3c6ecbf02b12fe61ebdeaa；kq_quantum_process_relative_orientation_fixed_inputs_v0_1.md 8ffb085d6c0bc847239335d77d8c32cf8de9c0d3f6e2cfe1f6cd88e70a2e488b。

前輪本地 17 個相關 Markdown 局部重建基線 149c87c6c8e4b8bc1effeaa91dfca336de09aa92／局部 tree 47d3c5546e8691bb83ea125e73729d2549f9cb85，兩步局部 tree c1fda22c5bd5d159c5271dcaee0455db61fa3f77、dba5763da63534adadeafc54b2ea85d9487f5339。公開前重新取回四份 Library 原件重驗完整 SHA-256，基於 12 檔 #141 局部基線重放（step1 ef03e3614b3202e21bb830e93fc86d15fc3ccde1／局部 tree 99884b8eb112d550e77fc1c5cd9ffaf0f55d969a；step2 38cf23868840235b0d261a8096f9c8690d2f707f／局部 tree c53836b740653f7a3ed058dd7c88509173134f3c），TAB／CR 均 0，git diff --check 0 警告，分步／完整 diff hunk 與獨立稿一致；完整 tree 元資料重算及 GitHub Git object API 核兩步實際完整 tree（244 leaves 終點）、7 個逐步檔案 diff 一致。未執行遠端 git range-diff 或完整本地 checkout；四檔本輪雜湊援引前輪重驗，不冒稱本輪重新取回雜湊。

PR CI #407 Run 52573232574／Job 162670531337，exact head 93d9ab01045090ff0bba4558f5aac5a81be0a6c0，attempt 1 Success、integrity PASS、556 passed, 5 warnings in 157.77s；Main CI #408 Run 52719103771／Job 163160086395，exact head 2afa6305997e6c6c2747851f0fc47a2737fadeeb，attempt 1 Success、integrity PASS（no control bytes, valid UTF-8, all .py parse）、556 passed, 5 warnings in 82.41s。兩次未重跑，原始結果來自先前 GitHub Actions，非本地完整 repo 檢查或科學執行；本輪再查 run 身分及結果。

17 條 codex/qproc-* 遠端分支於合併後及本輪再查全數保留：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-p2-symmetry-upper-bound、codex/qproc-partial-orientation-amendment、codex/qproc-partial-orientation-postmerge-ledger、codex/qproc-public-inputs、codex/qproc-relative-orientation-candidate-design-premise、codex/qproc-relative-orientation-fixed-inputs（新增第 17 條）、codex/qproc-relative-orientation-information-rationale、codex/qproc-symmetry-obstruction。

EXP-0293 三項非阻擋備註：§2.2 舉例句仍有簡寫語韻但表格已完整展開，不改已審正文；本步補齊 Step 2 之 README／STATUS、啟動界線／開發日誌同步；EXP-0289／EXP-0290 轉貼符號原樣保留不回寫。EXP-0293 本身以操作者轉交原句收錄，保留原有 LaTeX 跳脫與 \< 表記，不宣稱 Gemini 獨立驗雜湊、tree、CI；未收到 Gemini 合併確認新申報，不代作 Gemini 聲明。

[#142 公開輸入固定 v0.1](foundations/kq_quantum_process_relative_orientation_fixed_inputs_v0_1.md) 合併固定：12 筆合法（9＋3）與 2 筆負控制，完整 p_D、資料非等價、G_D／H_D 診斷；B2-A/B 階 2／4 的表示損失不自動排除相對方向，固定目錄不含獨立三頂點以上非平凡聯合關聯。此為資料入口與診斷，非方向結果。 保留 #133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 生效修約、#139 三層證據前提、#140 U.1–U.3 與極大分割不唯一、#141 候選設計前提及 #142 完整公開輸入固定各自作用域；EXTERNAL-REPLICATION-PENDING、E0 ACTIVE-PAPER-ONLY。

操作者其後明示「我授權，且之後關於解除Draft、合併等問題你可以直接執行，不需要再次授權。」；本次允許進入候選輪第二步規格固定，且往後數學／文本複核 GO、已審正文與公開 diff／完整 tree 相符、exact head CI 成功且基線未變動時，不再逐次請求解除 Draft／Rebase 合併授權。此為程序執行權限，不是取消實質複核或完整性條件，亦非預先批准後續科學求值、修約、資料改動、分支刪除、formal 或新科學執行。先行收尾獨立 commit 後才定完整候選、參數、同變證明、完整求值與報告規則；候選結果仍待第三步及授權。 本步只追加三帳及同步 README／STATUS，第二步獨立交審；未 push 或合併本輪稿。

## #143 CHI-03 v0.1 候選固定收束及第三步紙上求值界線（2026-12-31；只追加）

Gemini EXP-0296 本地逐式實質數學與文本複核 GO 由操作者轉交；依 EXP-0294 持續授權，四檔 SHA-256、TAB／CR 0／0、git diff --check PASS、公開兩步七個逐檔 diff 與完整 repo tree 核對一致，並確認 original main 2afa6305997e6c6c2747851f0fc47a2737fadeeb 未變，公開 exact head 47c05266386b4738ed6c1d9346719f0c203d33bf 的 CI 通過後解除 Draft，於 2026-12-30 20:34:57 Asia/Taipei 以 Rebase 合併 #143。合併後兩步七個逐檔 diff 與預審亦一致；main f7c79a207dd3f8d179818e31b0c3d89d531d6054／完整 tree e2a27634e586ab17430881db89304ac29ceaa3b4，第一步 parent 為原 main，第二步 parent 為第一步。

| 步驟 | 本地預審 SHA | 公開 PR SHA | Rebase main SHA | 共通完整 repo tree |
| --- | --- | --- | --- | --- |
| 1 | d0f4de29eda28fb9b304acfc27591b1bc7be9ab6 | ec7389b3931ad10a546332bcb30ddf1194095cce | 65bddcea17f8e9cde30c46177bbf82005051085c | ade460180c3d67371cf1b2ce0313150596b69ab4 |
| 2 | cbdf7ec5c95ca0fd639bed83a81e72a6b7380281 | 47c05266386b4738ed6c1d9346719f0c203d33bf | f7c79a207dd3f8d179818e31b0c3d89d531d6054 | e2a27634e586ab17430881db89304ac29ceaa3b4 |

四份預審檔 SHA-256（#143 公開前重驗相符）：chi03_01_postmerge_archive.patch 830ff4aa4e528d0361365c821aea75e9479a62c108a980c1035ecb8397e5075f；chi03_02_candidate_spec.patch 1056236264c01854cc7d22c16e567b77444d4670732f7a53d04eeb2baa57ef19；chi03_review.patch 34d0cb3fd453acbb690fa026898ee66b50d7ab4dcb4739e368b1beafd176988c；kq_quantum_process_chi03_candidate_spec_v0_1.md 9acbce17ed531bcd30dd309673f19e9d64b39848233451026dc71fdb6da8c23a。

#143 前輪本地 13 個 Markdown 局部重建基線 3f533f86515d1d4edb1f0e512d20d344b69c7aa0／局部 tree c53836b740653f7a3ed058dd7c88509173134f3c；兩步局部 tree 7f391f86998f3e77d17bd2f5da9cb98863e72263、d03ecfbc5ac85491794f4fe06d3994a09650fcfa；分步及完整 patch 正文一致、各自 git am 重放及獨立稿一致、三帳前綴、無 TAB／CR、git diff --check 通過。公開以 GitHub Git data 用原完整 tree 重建兩步，逐檔 diff 比對及 Git commit 元資料父鏈／tree 核對，不是遠端 git range-diff 或完整本地 checkout；完整 integrity／pytest 來自 GitHub Actions。今日工作區只存較早之 #141 局部重建，從 #143 main 取回七個相關檔案，另核既存六個研究稿，13 個 Markdown blob 全與完整 repo tree 元資料一致，另立局部基線 c196c7b9eea3dcadd732ba9c9be0b895259a28a7／局部 tree d03ecfbc5ac85491794f4fe06d3994a09650fcfa。今重查 main 與 #143 合併紀錄及兩 CI run exact SHA／attempt，未聲稱本機重跑完整 repo 或獨立科學重現。

PR CI #409 Run 52750462065／Job 163265826125，head 47c05266386b4738ed6c1d9346719f0c203d33bf，attempt 1 Success，integrity PASS（no control bytes, valid UTF-8, all .py parse），pytest 556 passed, 5 warnings in 157.09s；Main CI #410 Run 52751069099／Job 163267882401，head f7c79a207dd3f8d179818e31b0c3d89d531d6054，attempt 1 Success，integrity PASS（同上），pytest 556 passed, 5 warnings in 78.54s。

18 條 codex/qproc-* 遠端分支於 #143 合併後及本輪再查全數保留：codex/qproc-chi01-results、codex/qproc-chi01、codex/qproc-chi02-c5-out-of-catalog、codex/qproc-chi02-c5-postmerge-ledger、codex/qproc-chi02-candidate、codex/qproc-chi02-results、codex/qproc-chi03-candidate、codex/qproc-data-preparation、codex/qproc-next-candidate-rationale、codex/qproc-open-exploration、codex/qproc-p2-symmetry-upper-bound、codex/qproc-partial-orientation-amendment、codex/qproc-partial-orientation-postmerge-ledger、codex/qproc-public-inputs、codex/qproc-relative-orientation-candidate-design-premise、codex/qproc-relative-orientation-fixed-inputs、codex/qproc-relative-orientation-information-rationale、codex/qproc-symmetry-obstruction。

EXP-0296 兩項非阻擋備註：本步補齊 #143 Step 2 的 README／STATUS、啟動界線／開發日誌同步；EXP-0293 轉貼符號原樣不回寫，§4.2 p'(π(y))=p(y) 為頂點搬運與讀數雙射複合簡記，緊鄰下式已明寫，原稿不改。EXP-0296 以操作者轉交原句收錄，保留來文 LaTeX 跳脫符號與末尾轉貼記號，不替 Gemini 作未收到的合併確認。

#143 CHI-03 v0.1「雙側預測資訊餘量」規格已固定：第一類表示、0-1 最佳猜測誤差、弱側餘量正部、等權總和、精確全域最大值全留、P.1 與跨資料同變；不是方向求值 GO。並列 #133 九筆有限 E-FINITE-ALL-PASS、#134 C5-H／C5-M 目錄外 E-RULE-FAIL（5／3 對）、#136 PAW-M 普遍唯一性限定障礙、#137 生效修約、#139 三層證據前提、#140 U.1–U.3 與極大分割不唯一、#141 候選設計前提及 #142 完整公開輸入固定，均依原作用域；EXTERNAL-REPLICATION-PENDING，E0 ACTIVE-PAPER-ONLY。

操作者在 #143 合併與 Main CI #410 成功後，就 GPT 明確建議的第三步 CHI-03 v0.1 全部紙上求值與完整報告回覆「你執行吧」（2026-12-31 Asia/Taipei）。授權僅及先行歸檔與依 #143 固定公式、#142 固定輸入的紙上精確分數與完整枚舉／報告；不含新候選、值、門檻、資料族、科學數值或符號程式、RNG、撒點、producer、formal/raw/sealed/seed 或外部文獻。先行歸檔 commit 不寫方向結果。候選及輸入已曝光，非盲推；本輪的紙上推演與實質報告在獨立後續 commit，完整保留 FAIL／未決；持續合併授權仍須實質複核 GO、同 diff／tree、同 head CI 與基線未變。
