# CHI-02 v0.1: C5 out-of-catalog complete paper results

Status: **E-RULE-FAIL on both valid C5 variants; EXTERNAL-REPLICATION-PENDING**. 2026-12-17 Asia/Taipei.

This is the third distinct commit, after the prior fixed input document (C5-H/C5-M). The candidate remains the #132 fixed (H.1)–(H.5). The GPT/Gemini precontact was already disclosed in EXP-0258–0259, so this is not blind or externally replicated. These failures do **not** rewrite the #133 nine-case historical E-FINITE-ALL-PASS.

## 1. Input gates and exact evaluation convention

Both variants have the fixed five-cycle, five two-dimensional Bell edges, positive effects with vertex trace 4 and Delta=1>0. H has 32 equiprobable outcomes, c_e=0, c=0, all weights 1. M has four outcome configurations with probabilities (5,3,3,5)/16, c_e=(1/4,0,0,0,0), c=1/4, weights (5/4,1,1,1,1). Both are VALID, and because c<1/2 the fixed (H.5) selects **all** Q-maximizers, without tie-breaking.

In each table, bit 1 denotes the orientation v_i to v_(i+1) on e_i, and bit 0 its reverse; x_i=+1 for bit 1 and -1 for bit 0. The complete incidence epsilon is +x_i at v_i and -x_i at v_(i+1), with no hidden input arrows. Every row's exact five-component weighted vertex difference is determined without omission by

b(v_i)=x_i w_i - x_(i-1) w_(i-1), indices modulo 5.

Thus b=(x1*w1-x5*w5, x2*w2-x1*w1, x3*w3-x2*w2, x4*w4-x3*w3, x5*w5-x4*w4). The fixed score is Q=sum_i b(v_i)^2=2 sum_i w_i^2 - 2 sum_i x_i*x_(i-1)*w_i*w_(i-1). This gives the epsilon and b of each printed bit row exactly, without floating-point tolerances. All global reversals are explicitly identified in the fourth column.

## 2. C5-H: all 32 orientations

For w_i=1, Q=4 times the number of cyclic sign transitions. The latter is 0, 2 or 4; hence Q in {0,8,16}. The following is the complete paper table, with no omitted ties.

| Orientation bits x1...x5 | Q (exact) | chi02 | Global reversal |
|:--|--:|--:|:--|
| 00000 | 0 | 0 | 11111 |
| 11111 | 0 | 0 | 00000 |
| 10000 | 8 | 0 | 01111 |
| 01000 | 8 | 0 | 10111 |
| 00100 | 8 | 0 | 11011 |
| 00010 | 8 | 0 | 11101 |
| 00001 | 8 | 0 | 11110 |
| 01111 | 8 | 0 | 10000 |
| 10111 | 8 | 0 | 01000 |
| 11011 | 8 | 0 | 00100 |
| 11101 | 8 | 0 | 00010 |
| 11110 | 8 | 0 | 00001 |
| 11000 | 8 | 0 | 00111 |
| 01100 | 8 | 0 | 10011 |
| 00110 | 8 | 0 | 11001 |
| 00011 | 8 | 0 | 11100 |
| 10001 | 8 | 0 | 01110 |
| 00111 | 8 | 0 | 11000 |
| 10011 | 8 | 0 | 01100 |
| 11001 | 8 | 0 | 00110 |
| 11100 | 8 | 0 | 00011 |
| 01110 | 8 | 0 | 10001 |
| 00101 | 16 | 1 | 11010 |
| 11010 | 16 | 1 | 00101 |
| 01010 | 16 | 1 | 10101 |
| 10101 | 16 | 1 | 01010 |
| 01101 | 16 | 1 | 10010 |
| 10010 | 16 | 1 | 01101 |
| 10100 | 16 | 1 | 01011 |
| 01011 | 16 | 1 | 10100 |
| 10110 | 16 | 1 | 01001 |
| 01001 | 16 | 1 | 10110 |

There are 2 rows with Q=0, 20 with Q=8 and 10 with Q=16. The exact maximum is Qmax=16, attained by five reversal pairs: {00101,11010}, {01010,10101}, {01101,10010}, {10100,01011}, {10110,01001}. Hence S_D has 10 orientations = 5 reversal pairs, violating (D.1).

## 3. C5-M: all 32 orientations

The marked undirected edge has weight w1=5/4 and the others have weight 1. The exact constant term is 2 sum w_i^2=89/8. The cyclic sign-product constraint is +1. In the four-transition case, the unique non-transition adjacency lies among three unit-weight products or among two products of 5/4; the respective exact scores are 145/8 and 137/8. The remaining two- and zero-transition cases follow from the same fixed formula. All five exact score groups are enumerated below.

| Orientation bits x1...x5 | Q (exact) | chi02 | Global reversal |
|:--|--:|--:|:--|
| 00000 | 1/8 | 0 | 11111 |
| 11111 | 1/8 | 0 | 00000 |
| 10000 | 81/8 | 0 | 01111 |
| 01111 | 81/8 | 0 | 10000 |
| 01000 | 73/8 | 0 | 10111 |
| 10111 | 73/8 | 0 | 01000 |
| 00001 | 73/8 | 0 | 11110 |
| 11110 | 73/8 | 0 | 00001 |
| 11000 | 73/8 | 0 | 00111 |
| 00111 | 73/8 | 0 | 11000 |
| 01100 | 73/8 | 0 | 10011 |
| 10011 | 73/8 | 0 | 01100 |
| 00011 | 73/8 | 0 | 11100 |
| 11100 | 73/8 | 0 | 00011 |
| 10001 | 73/8 | 0 | 01110 |
| 01110 | 73/8 | 0 | 10001 |
| 00100 | 65/8 | 0 | 11011 |
| 11011 | 65/8 | 0 | 00100 |
| 00010 | 65/8 | 0 | 11101 |
| 11101 | 65/8 | 0 | 00010 |
| 00110 | 65/8 | 0 | 11001 |
| 11001 | 65/8 | 0 | 00110 |
| 00101 | 137/8 | 0 | 11010 |
| 11010 | 137/8 | 0 | 00101 |
| 01010 | 137/8 | 0 | 10101 |
| 10101 | 137/8 | 0 | 01010 |
| 01101 | 145/8 | 1 | 10010 |
| 10010 | 145/8 | 1 | 01101 |
| 10100 | 145/8 | 1 | 01011 |
| 01011 | 145/8 | 1 | 10100 |
| 10110 | 145/8 | 1 | 01001 |
| 01001 | 145/8 | 1 | 10110 |

There are 2 rows at 1/8, 6 at 65/8, 12 at 73/8, 2 at 81/8, 4 at 137/8 and 6 at 145/8, totaling 32. The exact maximum Qmax=145/8, strictly greater than the next 137/8. S_D consists of three reversal pairs: {01101,10010}, {10100,01011}, {10110,01001}. This is an exact tie, not numerical rounding, and violates (D.1).

## 4. Obligations, scope and verdict

For each variant the global reversal column confirms closure; b changes sign under reversal and Q is invariant. The fixed undirected p and edge weights transport under graph/port isomorphism, local unitary changes, simultaneous complex conjugation and trace-normalized proportional changes, so the formula remains equivariant. The H input retains its homogeneous C5 symmetries; M transports the marked edge with its data, without treating the edge label as an arrow. Neither input supplies a primitive time, preparation direction, metric or signal causality. Both fail specifically the **unique global reversal pair** obligation (D.1); no additional input-invalid or incomplete verdict is claimed. The two variants are out-of-catalog and are not the nine formal #128 rows, so no four-pair A/B comparison is applicable to this new test.

**Conclusion, after all rows:** C5-H = E-RULE-FAIL; C5-M = E-RULE-FAIL; CHI-02 v0.1 fails these two valid out-of-catalog C5 inputs. The #133 nine-case E-FINITE-ALL-PASS remains a historical finite-domain result, not a universal theorem. EXTERNAL-REPLICATION-PENDING applies. Open checks under #127 section 5 remain: independent review of undirected operator provenance, symbolic derivation versus future permitted implementation, other graphs and dimensions, perturbation stability, causal signalling, 3+1 geometry, thermodynamic time direction and further explicit counterexamples. This paper-only report neither establishes a general no-go theorem nor claims external independent reproduction. E0 ACTIVE-PAPER-ONLY: no scientific numerical/symbolic program, RNG, producer, sampling or formal/raw/sealed/seed access.
