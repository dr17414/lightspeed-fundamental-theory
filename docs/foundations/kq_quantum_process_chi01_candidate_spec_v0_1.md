# X-KQ-QPROC-CHI-01 v0.1：無向事件相關與接線定向的紙上候選

狀態：**候選固定稿，待 Gemini 文本複核；尚未作正式方向求值**。
2026-12-07 Asia/Taipei。依 [局部方向問題契約](kq_quantum_process_local_direction_problem_contract_v0_1.md)
§§1–4、[公開探索修約](kq_quantum_process_open_exploration_amendment_v0_1.md)
§§2–5，以及已固定的[九筆公開輸入](kq_quantum_process_public_inputs_v0_1.md)。
這是公開三步中的**第二步**：第一步已在 #128 main 固定；
本稿只固定一個條件、全部常數和第三步的報告方法。
它不是局部時間的物理推導，也未把原始方向加入資料。

## 1. 定義域與事件機率

令 $\mathcal D=(V,(B_v),E,(d_p),(O_v,M_{v,i}),(\omega_e),\mathcal N)$
為契約 §1 的有限、閉合、連通、無向且型別合法的完整輸入。
先檢查每個操作與接線態的型別、正性和 trace，並計算

$$\Delta=\operatorname{Tr}\!\left[
\left(\bigotimes_{v\in V}\bar M_v\right)
\left(\bigotimes_{e\in E}\omega_e\right)\right].\tag{C.1}$$

若型別不合法或 $\Delta\leq0$，記入口 INVALID／INCOMPLETE，
**不**呼叫 $\chi$，不把資料錯誤算成方向 FAIL。正式域中
$\Delta>0$，對每組完整 outcome $\mathbf i=(i_v)_{v\in V}$
按 S6 (26) 定義無向聯合分布

$$p_{\mathcal D}(\mathbf i)=\frac{1}{\Delta}
\operatorname{Tr}\!\left[
\left(\bigotimes_v M_{v,i_v}\right)
\left(\bigotimes_e\omega_e\right)\right].\tag{C.2}$$

對每條**無向**邊 $e=\{v,w\}$，令 $p_{vw}(i,j)$ 是對
其餘所有頂點 outcome 求和所得的雙頂點邊際；$p_v,p_w$
是單頂點邊際。平行邊仍逐邊列入，兩端同一組邊際
不因此被當成有向接線。定義

$$c_e(\mathcal D)=\sum_{i\in O_v,j\in O_w}
\left|p_{vw}(i,j)-p_v(i)p_w(j)\right|,
\qquad c(\mathcal D)=\max_{e\in E}c_e(\mathcal D).\tag{C.3}$$

$E$ 非空，故最大值存在。$c$ 是非負的**事件統計分數**，
不把相關等同訊號或時間方向；求和不選箭尾、參照頂點或
outcome 名稱。所有矩陣條目、概率、比較與平手都按
所登記的精確數值作精確算術；本批公開輸入可用有理數
結果作判定。此規格沒有浮點容差、隱藏 seed 或自由參數；
若未來登記的數值描述不足以判定式 (C.1)–(C.3) 或
門檻比較，該輸入記 `E-INPUT-INCOMPLETE`，不能猜測 PASS。

## 2. 完整定向、單一公式及固定門檻

$\Omega(\mathcal D)$ 是每條邊各選一端作箭尾、另一端作
箭頭的全部 $2^{|E|}$ 種完整定向，平行邊各自定向。
對任一 $o\in\Omega(\mathcal D)$，只把它當作**待檢的
候選輸出**，定義圖上整數

$$Q(o)=\sum_{v\in V}
\bigl(\deg_o^+(v)-\deg_o^-(v)\bigr)^2,
\quad Q_{\max}=\max_{o'\in\Omega}Q(o'),
\quad Q_{\min}=\min_{o'\in\Omega}Q(o').\tag{C.4}$$

這裡 $\deg_o^+$、$\deg_o^-$ 僅是**測試某個 $o$ 時**
計算的出入線數，並非 $\mathcal D$ 的外給進／出標記。
候選 **CHI-01** 對所有有效輸入、所有 $o$ 用以下
同一個 Boolean 條件，無圖名分案或平手補丁：

$$\boxed{\chi(\mathcal D,o)=
\begin{cases}
1,&c(\mathcal D)<\tfrac12\ \text{且}\ Q(o)=Q_{\max},\\
1,&c(\mathcal D)\geq\tfrac12\ \text{且}\ Q(o)=Q_{\min},\\
0,&\text{其餘情形}.
\end{cases}}\tag{C.5}$$

恰等於 $1/2$ 時走第二支。所有可能的極值平手都**保留**，
不以標號、端口列印次序、圖名或作者偏好破平手。
$1/2$ 是看過 #128 公開 $t=1/2,3/4$ 後選的探索門檻，
並無獨立物理定律導出它；作者此前心算預見一些多解
風險，接觸史見 EXP-0239。即使這個有限目錄全過，
也不構成盲測、穩健性或時間湧現證據。

## 3. 同變性及可失敗義務

圖／端口同構把邊、頂點和 outcome 一同搬運，保持
(C.2) 的分布、(C.3) 的無序極值和 (C.4) 的平方和；
故 $\chi(f\mathcal D,fo)=\chi(\mathcal D,o)$。
局部 unitary 表示變更把所有效果算子及接線態
一致共軛，trace 不變。全部網絡同步複共軛使
Hermitian 正算子乘積之 trace 複共軛；其值是 (C.2)
的實數非負分子，故分布不變。整組局部操作的正比例
重標定先回到契約 §1 的 trace 固定代表元；即使在
規一化之前分子和 $\Delta$ 也同乘 $\prod_v\lambda_v$，
所以分布不變。端點交換、平行線交換、outcome 重命名
同樣只搬運求和項。這些都是對**所有有效輸入**的
公式層論證；正式結果步仍須按所列檢查逐項申報。

令 $\bar o$ 同時反轉全部接線，則每點的入出差換號、
$Q(\bar o)=Q(o)$；$c$ 不讀 $o$，故
$\chi(\mathcal D,\bar o)=\chi(\mathcal D,o)$。
**這只證翻轉閉合，不證唯一一對。**按契約 (D.1)，
有效輸入的 $S_{\mathcal D}=\{o:\chi(\mathcal D,o)=1\}$
若空、多於一個全局翻轉對，或任一同變性、四對 A／B
資料依賴未過，候選整版 `E-RULE-FAIL`。本稿不先宣告
任何具名圖的 $S_{\mathcal D}$、極值或方向 PASS／FAIL。
只靠 $Q$ 的圖式特徵仍可能使 A／B 同類，或出現多解；
這些都是本候選須承擔的實際失敗方式。

## 4. 下一 commit 必須使用的全目錄報告格式

下一個**獨立公開 commit** 方可求正式結果，不改 (C.1)–(C.5)
或九筆資料。先按 W2、P3-A、P3-B、Y3-A、Y3-B、
C3-A、C3-B、B2-A、B2-B、Z2、X2 的順序列出入口；
每行寫型別、正性、trace、$\Delta$、無向來歷及
`VALID`／`INVALID-0`／`INVALID-TYPE`／`INCOMPLETE`。
兩負控制只檢入口，不呼叫 $\chi$。若正式行無效，
先按資料問題記 `E-INPUT-INVALID`／`E-INPUT-INCOMPLETE`。

對每一有效正式行，依已登記的邊集合枚舉**全部**
$2^{|E|}$ 個逐線定向。邊與頂點可暫用資料稿中的標號
列表達，但最後須核標號／同構同變。列出每行的全部
$p_{\mathcal D}(\mathbf i)$、各邊 $c_e$ 與 $c$，再對
**每個** $o$ 列出各點入出差、$Q(o)$、所屬翻轉對、
$Q_{\max},Q_{\min}$ 所在分支及 $\chi(\mathcal D,o)$。
列出完整 $S_{\mathcal D}$、其全局翻轉對個數、
逐 $o$ 的反轉閉合，以及在圖自同構下的方向等價類。
不得只列勝出的定向、只挑有利的邊或把多解合成一對。

再逐項列 W2 基準、P3／Y3／C3／B2 各 A／B 的
方向類是否在同圖同構群下相異，及圖同構、端口和
平行邊置換、局部 unitary、整組正比例重標定、
全網絡複共軛的判定與證據。若式 (C.5) 有多個
翻轉對，仍報 A／B 的所有輸出類及相應失敗，
不事後選一個代表充作 PASS。每個檢查按 (D.1)
與契約／修約既定標記分項判定；**先報全部結果
（含 FAIL／未完成），再寫全版結論**。紙上逐式
交出精確值與推導；若另案准許固定命題的程式核對，
先固定命題、案例、算法和資源邊界，後附原始輸出，
不能用核對輸出修此候選。

即使有限全過，仍列外部待重算、目錄外圖與維度、
資料擾動、算子來歷、局部定向與訊號因果、3+1 幾何、
紀錄／熱力學時間箭頭等未決節點。E0 仍為
`ACTIVE-PAPER-ONLY`，不授權新的科學模型程式。
