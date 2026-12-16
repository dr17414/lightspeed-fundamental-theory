# CHI-02 v0.1 — C5-H / C5-M out-of-catalog fixed inputs

Status: INPUT-FROZEN; NO FORMAL ORIENTATION RESULTS IN THIS COMMIT.
Date: 2026-12-17 Asia/Taipei. The two inputs are post-exposure examples
under #127 sections 4–5. GPT and Gemini already discussed anticipated
outcomes (EXP-0258/0259); no blind-test claim is made. The candidate is
the previously fixed #132 CHI-02 v0.1 (H.1)–(H.5), unchanged.

## Shared undirected construction

Let V={v1,v2,v3,v4,v5}, and e_i={v_i,v_{i+1}} with cyclic indices
(v6=v1). This is the undirected simple connected closed five-cycle,
without open ports, loops, parallel edges or isolated vertices.
Every incidence (v,e) has Hilbert space C^2 and dimension 2.
At every vertex, H_v is the tensor product of its two incidence
spaces, hence H_v is C^4. Edge labels and the cyclic printed order
are coordinate conventions, not arrows or input/output labels.

For each undirected edge e, fix the pure Bell connection state
omega_e=|Phi+><Phi+|, |Phi+>=(|00>+|11>)/sqrt(2).
It is positive semidefinite, trace 1, Schmidt rank 2, and invariant
under exchange of the two endpoints (with corresponding tensor swap).
Let Z=|0><0|-|1><1|; Z_(v,e) acts on that incidence factor
and as identity on the other incidence factor at v.
These are directly specified undirected local effects and connections,
not oriented Choi maps, causal channels or time-ordered constructions.
Local unitary changes of coordinates simultaneously transform
all effects and connections. Graph/port isomorphisms transport
all data, including the marked edge where present.

## C5-H — homogeneous control

At each vertex v, the outcome set is O_v={+,-}, with
M_(v,+)=M_(v,-)=(1/2) I_4.
Each effect is positive definite and has trace 2; the sum
bar M_v=I_4 has trace 4, equal to the product of port dimensions.
All 5 edge states are the Bell states above.
The complete outcome set is {+,-}^5 (32 configurations);
each has probability 1/32, so all edge joint marginals factorize.
The undirected data scores are c_e=0 for all five edges,
c=0, w_e=1 under the already fixed #132 definition (H.3).
The normalization Delta=1>0, by tensor contraction of identity
vertex sums against the five trace-one edge states.
No orientation score or orientation selection is reported here.

## C5-M — single marked undirected edge

Mark e1={v1,v2} as an undirected *operational* feature, not an arrow.
Fix t=1/2. At v1 and v2, O_v={+,-} and for s=+1 or -1,
M_(v1,s)=(1/2)(I_4+s*t*Z_(v1,e1)),
M_(v2,s)=(1/2)(I_4+s*t*Z_(v2,e1)).
At v3,v4,v5, O_v={0}, M_(v,0)=I_4.
The two effects at each marked endpoint have eigenvalues
3/4 and 1/4, each twice, hence are positive definite with trace 2.
Every vertex has bar M_v=I_4, trace 4. The unmarked single-outcome
effects are positive definite and trace 4.
Every connection remains the same Bell state; Delta=1>0.

There are exactly four complete outcome configurations, specified
by (s,r) at v1,v2, with other vertices fixed at outcome 0.
The undirected Bell contraction gives p(s,r)=(1+s*r*t^2)/4,
so (p++,p+-,p-+,p--)=(5,3,3,5)/16; each marked
endpoint has marginal 1/2. Thus c_e1=t^2=1/4;
c_e2=c_e3=c_e4=c_e5=0 because an endpoint of each such
edge has only one outcome. The #132 (H.3) input weights are
(w1,w2,w3,w4,w5)=(5/4,1,1,1,1) and c=1/4.
These are *undirected input statistics*, not orientation results.

## Input checks and boundary

Both inputs have matched incidence dimensions, fully specified
positive effects, correct vertex trace normalization, pure
positive trace-one Bell states, and strictly positive Delta=1.
The operators and state are fixed without a primitive arrow,
preferred preparation/measurement order, or causal cone.
Any isomorphism must carry the marked edge and its operators.
This input-only commit intentionally contains no evaluation of
(H.4) or (H.5), no orientation rows, extrema, selected orientation
set, or formal FAIL/PASS verdict. A subsequent distinct commit
must report all 32 orientations for each variant and only then
state the result, without changing this input document.
The existing nine-case finite PASS and CHI-01 FAIL retain their
original scope. E0 ACTIVE-PAPER-ONLY; no new scientific
numerical/symbolic programs, RNG, sampling, producer, or
formal/raw/sealed/seed access.
