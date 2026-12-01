# Edmonds–Majorana $\hbar$-Perfection, Symplectic $\mathrm{Sym}^2$ Conservation Laws, Clifford-Square Self-Duality, and Exact Forbidden-Subgraph Anatomy for Pauli Frustration Graphs

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0` · Code & Lean 4 formalization `MIT`  
**Verification:** AST-pure zero-float exact Python (`5/5` certificates, `7/7` pytest) + Standalone zero-Mathlib Lean 4.36.0 (`22/22` theorems, `0 sorry`, `0 warnings`, `0 Classical.choice`, `0 Lean.ofReduceBool`, CI Run `#46707121935`)

## Overview

Advancing the Pauli frustration-graph theory of Xu–Schwonnek–Winter (*PRX Quantum* **5**, 020318, 2024) and Xu–Wang–Ye–Koßmann–Schwonnek–Winter (`arXiv:2511.13531`, Nov. 2025), this repository proves and formally/exactly verifies four structural theorems on **$\hbar$-perfect graphs** ($\mathrm{BETA}(G) = \mathrm{STAB}(G)$):

1. **Edmonds–Majorana $\hbar$-Perfection Theorem (Theorem 2.1):** Every line graph $L(H)$ (simple or loopless multigraph) is $\hbar$-perfect via a 6-line proof mapping Majorana bilinear covariances $M_{uv} = \operatorname{Tr}(\rho\,i\gamma_u\gamma_v)$ ($\|M\|_{\mathrm{op}} \le 1$) into Edmonds' matching polytope $\mathcal{M}(H)$. Embeds $G_{15} = L(K_6)$ into all $L(K_n)$, gives an infinite non-$h$-perfect $\hbar$-perfect family $L(K_{2k+1})$ ($k \ge 2$, blossom gap $+1/2$), and separates Jordan–Wigner line-graph free fermions (100% $\hbar$-perfect) from general claw-free graphs (broken at $\overline{C_7}$ and $M_{9b}$).
2. **Symplectic $\mathrm{Sym}^2$ Conservation Law & Infinite Menon Hadamard Family $\mathcal{G}_q$ (Theorem 3.1):** Constructs $N = 4^{q-1} = 4t^2$ ($t = 2^{q-2}$, $q \ge 3$) Pauli strings obeying $\sum_{P \in \mathcal{F}_q} \langle \psi | P | \psi \rangle^2 + t \langle \psi | J_q | \psi \rangle^2 \equiv t$ ($J_q = YYI^{\otimes(q-2)}$) and proves via exact $\mathbb{F}_2^{2(q-1)}$ character sums that $\mathcal{G}_q = \mathrm{srg}(4t^2, 2t^2+t, t^2+t, t^2+t)$ has exact $\alpha = \beta = t$, $\vartheta = \frac{2t^2}{t+1}$, and $\vartheta/\beta = \frac{2t}{t+1} \to 2$. At $q=3$, $\mathcal{G}_3 = \overline{\mathrm{Clebsch}}$ is neither a line graph nor $h$-perfect and avoids $\overline{C_7}, \overline{C_9}, M_{9b}$, and all $\alpha \ge 3$ graphs; across all $q \ge 3$, lexicographic powers peak at $\mathcal{G}_4^{[r]}$ with $\vartheta/\beta = N^{\log_{64}(8/5)} \approx N^{0.11301}$.
3. **Clifford-Square Self-Duality & 3-Local Cubic Majorana Odd Antiholes (Theorem 4.2):** Proves exact self-duality $A_r \leftrightarrow B_{3r \bmod 7}$ ($\mathcal{S}(\overline{C_7}) \cong \overline{C_7}$) preserving $\prod A_r = \prod B_{3r \bmod 7} = +I$, fixing the exact characteristic polynomial $(\lambda^2 - 2\lambda - 7)(\lambda^3 + \lambda^2 - 9\lambda - 1)^2$ of $H(\overline{C_7})$ and $\beta(\overline{C_7}) \ge \frac{9+4\sqrt{2}}{7} > 2$; realizes all $\overline{C_{2k+1}}$ via $A_j = i\gamma_j\gamma_{j+1}\gamma_{j+2}$ with $\mathcal{S}(\overline{C_m}) \cong C_m^2$, proves $\lambda_{\max}(H_B(m))/m \le \frac{1}{2}\sec(\pi/m) \to \frac{1}{2}$, and certifies minimal $\hbar$-imperfection for $m \in \{7, 9, 11, 13, 15\}$ via exact Gaussian-integer states.
4. **Exact $\mathbb{Q}(\sqrt{2})$ Anatomy & Zero-Numerics Minimality of $M_8^*$ (`GCrdrk`), plus Claw-Free $M_{9b}$ (`HQz^fv]`) (Theorem 5.1):** Proves unweighted $\alpha = \beta = \vartheta = \overline{\chi} = 3$ and unconditional zero-numerics minimality of $M_8^*$ (all 8 proper induced subgraphs verified $\hbar$-perfect via exact Motzkin–Burger vertex enumeration + explicit 6-vertex line graphs $L(H_1), L(H_2)$), proves $\beta(M_8^*, w^*) \ge \frac{10+8\sqrt{2}}{7} > 3$ on $w^* = (1,1,1,1,1,1,2,2)$ via exact quartic determinant $\det(H^2 - (28+20\sqrt{2})I_8) = 0$, constructs the 10-vertex unweighted false-twin violation $M_{10}^*$, and certifies $\beta(M_{9b}) \ge \frac{5087724}{2509056} = 2.027744\ldots > 2$ for the claw-free $(\overline{C_7}, \overline{C_9})$-free 9-vertex graph $M_{9b}$.

## Quick Reproduction

```bash
# 1. Exact AST-pure zero-float Python verification (< 1s)
python python/verify_hbar_clifford.py
pytest -q python/test_hbar_clifford.py

# 2. Standalone Lean 4.36.0 formalization (zero Mathlib, 22 theorems)
cd lean && lean -DwarningAsError=true HbarPerfectCore.lean

# 3. Compile LaTeX manuscript
cd paper && pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
```

**Canonical Verification Hash:**  
`master_sha256 = a8d6749b02f4cb896a2f8078727b21b57b96a826d75fc0a87f8939dffcfc3579`
