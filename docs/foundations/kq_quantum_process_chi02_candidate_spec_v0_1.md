# X-KQ-QPROC-CHI-02 v0.1：逐邊無向相關加權的紙上候選

狀態：**候選固定草稿；待 Gemini 文本複核；尚未正式求值**。
2026-12-11 Asia/Taipei。承接 [#131 前提與理由登記](kq_quantum_process_next_candidate_premise_note_2026_12_10.md)，
沿用 [#128 九筆公開輸入](kq_quantum_process_public_inputs_v0_1.md)及 Z2／X2，
不修改 [#125 問題契約](kq_quantum_process_local_direction_problem_contract_v0_1.md)
與 [#127 公開探索修約](kq_quantum_process_open_exploration_amendment_v0_1.md)。
CHI-01 v0.1 的 [全部 FAIL](kq_quantum_process_chi01_full_results_v0_1.md)
原樣封存。本稿是**候選固定步**：只指定單一公式、全部
常數、精確算法與下一步報告格式；不給任何具名輸入的
正式方向集合或 PASS。作者讀過舊 FAIL 和公開資料後才
設計此式；先行接觸見 EXP-0249，不稱盲選或獨立物理導出。

## 1. 輸入及逐邊資料分數

對契約 §1 的有限、閉合、連通、無向且型別正確的完整
$\mathcal D$，先依同節檢查每條線兩端維度、正算子、
trace 條件及接線態，然後計算

$$\Delta(\mathcal D)=\operatorname{Tr}
\left[\left(\bigotimes_{v\in V}\bar M_v\right)
\left(\bigotimes_{e\in E}\omega_e\right)\right].\tag{H.1}$$

若輸入不合法、$\Delta=0$ 或精確數值無從決定，按
#125／#127 分別記入口 INVALID／INCOMPLETE，**不呼叫**
$\chi_{02}$，不把資料問題算成規則 FAIL。對有效
$\Delta>0$ 的輸入，依 S6 (26) 定義完整的**無向**
outcome 分布

$$p_{\mathcal D}(\mathbf i)=\frac{
\operatorname{Tr}\left[
\left(\bigotimes_{v\in V}M_{v,i_v}\right)
\left(\bigotimes_{e\in E}\omega_e\right)\right]}{\Delta}.
\tag{H.2}$$

對每一條無向接線 $e=\{v,w\}$，將其餘頂點的
outcome 求和得 $p_{vw}(i,j)$、$p_v(i)$、$p_w(j)$，
並以**原樣固定的 CHI-01 (C.3)** 計算

$$c_e=\sum_{i\in O_v,\ j\in O_w}
\left|p_{vw}(i,j)-p_v(i)p_w(j)\right|,
\quad c=\max_{e\in E}c_e,\quad w_e=1+c_e.
\tag{H.3}$$

平行邊各自列一筆 $c_e$；即使兩筆邊際恰好相同也不
給它們隱藏的先後或編號優先權。$w_e\geq1$ 是本 repo
新增、事後探索的**數值權重**，不是方向、接線的訊號
能力或從 S6／S7 得出的物理定律。資料的無向標記邊
及其相關強度是 #128 已公開的外給操作資料，並非本候選
推導出的 primitive。$E\ne\varnothing$，故最大值有定義。

## 2. 對所有圖同式的有限選擇條件

對 $\Omega(\mathcal D)$ 中每條邊均已定向的**待檢**
$o$，在每個頂點只為求值定義符號
$\epsilon_o(v,e)=+1$（$v$ 是 $e$ 的箭尾）或
$-1$（$v$ 是箭頭）。它不屬於輸入資料。
定義逐邊加權的不平衡平方和及其全域極值：

$$b_{\mathcal D,o}(v)=
\sum_{e\ni v}\epsilon_o(v,e)w_e,\qquad
Q_{\mathcal D}(o)=\sum_{v\in V}b_{\mathcal D,o}(v)^2,
\qquad Q_{\max}(\mathcal D)=\max_{o'\in\Omega(\mathcal D)}Q_{\mathcal D}(o'),
\quad Q_{\min}(\mathcal D)=\min_{o'\in\Omega(\mathcal D)}Q_{\mathcal D}(o').
\tag{H.4}$$

有限連通圖有 $2^{|E|}$ 個完整定向，故極值及
**全部平手集合**均可精確枚舉。候選 CHI-02 v0.1
對所有有效資料與所有 $o$ 使用**同一個**
Boolean 式：

$$\boxed{\chi_{02}(\mathcal D,o)=
\begin{cases}
1,&c<\tfrac12\ \text{且}\ Q_{\mathcal D}(o)=Q_{\max}(\mathcal D),\\
1,&c\geq\tfrac12\ \text{且}\ Q_{\mathcal D}(o)=Q_{\min}(\mathcal D),\\
0,&\text{其餘。}
\end{cases}}\tag{H.5}$$

等於 $1/2$ 時進第二支；常數 $1$（權重底值）和
$1/2$（分支門檻）及 (H.1)–(H.5) 的 $|\,\cdot\,|$
均已固定。後者沿用 CHI-01 公開門檻，前者是看過
CHI-01 多解 FAIL 後選的最簡正權重。兩者沒有
獨立物理理由，不能藉此主張目錄外穩健性。
本稿不增設小圖例外、按圖名或標號挑代表、
容差、隱藏參數、破平手條款或重訓規則。
若算子條目／機率／(H.3)–(H.5) 的精確比較
不可由已登記描述判定，記 `E-INPUT-INCOMPLETE`，
不得猜測或用浮點近似宣稱 PASS。

## 3. 無預設方向與同變性；尚未證成唯一性

式 (H.2) 對圖／端口同構、接線端點交換、
outcome 重新命名只作資料的同步搬運；
式 (H.3) 在這些搬運下令 `c_{fe}(f\mathcal D)=
c_e(\mathcal D)`。局部 unitary 基底更換
保持 trace，整組局部操作正比例重標定在
#125 §1 的 trace 固定代表元下保持商式；
全網絡同步複共軛使 (H.2) 的實非負 trace
變成自身。故在全部有效輸入上，這些操作
保持無向分布、逐邊權重（隨邊搬運）及
$c$；(H.4) 的頂點平方和只作重排。因此
$\chi_{02}(f\mathcal D,fo)=\chi_{02}(\mathcal D,o)$，
並且局部 unitary、整組正比例和全網絡
複共軛下亦保持判值。這是公式層論證；
正式結果步仍須逐項列出其檢查範圍。

若 $\bar o$ 同時反轉所有邊，
$b_{\mathcal D,\bar o}(v)=-b_{\mathcal D,o}(v)$，
故 $Q_{\mathcal D}(\bar o)=Q_{\mathcal D}(o)$ 且
$\chi_{02}(\mathcal D,\bar o)=\chi_{02}(\mathcal D,o)$。
這只證**全局翻轉閉合**，不證 #125 (D.1)
要求 $S_{\mathcal D}=\{o_*,\bar o_*\}$ 恰一對。
算子構造不得以有向 Choi、type-1／type-2、
先後、光錐、metric、原始進／出標記或
「先準備後量測」偷渡；#128 既定無向來歷
原樣使用。$\epsilon_o$ 是待選定向的運算
自變數，不能回填至資料。

## 4. 下一個獨立 commit 的完整結果格式與 FAIL

結果步只可沿用 #128 資料及 (H.1)–(H.5)，
先依 W2、P3-A、P3-B、Y3-A、Y3-B、C3-A、
C3-B、B2-A、B2-B、Z2、X2 順序列入口。
逐筆報圖／端口型別、每個算子與態的正性
及 trace、$\Delta$、無向來歷、
`VALID`／`INVALID-0`／`INVALID-TYPE`／
`INCOMPLETE`；Z2、X2 只檢入口，
**不呼叫候選**。正式行入口有誤則按資料
`E-INPUT-INVALID`／`E-INPUT-INCOMPLETE`
處置，不把它轉成候選 FAIL。

對每筆有效正式資料先列出完整
$p_{\mathcal D}(\mathbf i)$、每條邊的
$c_e,w_e$、$c$ 與確切分支。按資料所列
邊作暫時位序，逐一列**全部** $2^{|E|}$
個完整 $o$（不省略平手），每行報
各頂點 $\epsilon_o(v,e)$、$b_{\mathcal D,o}(v)$、
$Q_{\mathcal D}(o)$、翻轉對、$Q_{\max/\min}$
與 $\chi_{02}(\mathcal D,o)$。再列完整
$S_{\mathcal D}$、全局翻轉對數、
(D.1) 唯一性、各圖自同構下的方向類及
同變性／全局翻轉檢查。P3／Y3／C3／B2
各 A／B 對的輸出方向類須按相同底圖的
同構群比較，**全部四對**都要相異；
不能用圖自同構把多個翻轉對「合併」成一對。
W2 只作平凡基準。

先給 11 項與每項義務的**全部結果，包括
FAIL、平手、入口 INVALID 及未完成**，
之後才寫全版結論。任一有效正式輸入無解、
多於一個翻轉對、同變失敗、四對任一未分離、
或需被禁止的時間資訊，即整版 `E-RULE-FAIL`；
不得事後修改 $1$、$1/2$、資料、公式或
平手判準。所有紙上值須給可逐式重算的
精確推導；既有 regression／integrity 不算
方向的獨立核對。公開有限 PASS 至多記
`E-FINITE-ALL-PASS`，仍並列
`EXTERNAL-REPLICATION-PENDING`，不推出
訊號因果、3+1 幾何或時間箭頭。E0 維持
`ACTIVE-PAPER-ONLY`；本稿不寫或執行
新模型程式、RNG、撒點、producer，也不讀
formal raw／sealed／seed。
