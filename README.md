# Edmonds–Majorana $\hbar$-Perfection, Symplectic $\mathrm{Sym}^2$ Conservation Laws, Clifford-Square Self-Duality, and Exact Forbidden-Subgraph Anatomy for Pauli Frustration Graphs

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0` · Code & Lean 4 formalization `MIT`  
**Verification:** AST-pure zero-float exact Python (`5/5` certificates, `7/7` pytest) + Standalone zero-Mathlib Lean 4.36.0 (`21/21` theorems, `0 sorry`, `0 warnings`, `0 Classical.choice`, `0 Lean.ofReduceBool`, CI Run `#46696086652`)

## Overview

Directly advancing the Pauli frustration-graph theory of Xu–Schwonnek–Winter (*PRX Quantum* **5**, 020318, 2024) and Xu–Wang–Ye–Koßmann–Schwonnek–Winter (`arXiv:2511.13531`, Nov. 2025), this repository proves and formally/exactly verifies four structural theorems on **$\hbar$-perfect graphs** ($\mathrm{BETA}(G) = \mathrm{STAB}(G)$):

1. **Edmonds–Majorana $\hbar$-Perfection Theorem (Theorem 2.1):** Every line graph $L(H)$ (simple or loopless multigraph) is $\hbar$-perfect via a 6-line proof mapping Majorana bilinear covariances $M_{uv} = \operatorname{Tr}(\rho\,i\gamma_u\gamma_v)$ ($\|M\|_{\mathrm{op}} \le 1$) into Edmonds' matching polytope $\mathcal{M}(H)$. Infinitely generalizes $G_{15} = L(K_6)$, gives the first infinite non-$h$-perfect $\hbar$-perfect family $L(K_{2k+1})$ ($k \ge 2$, blossom gap $+1/2$), and establishes a sharp dichotomy between Jordan–Wigner free fermions (line graphs, 100% $\hbar$-perfect) and disguised free fermions (broken at $\overline{C_7}$).
2. **Symplectic $\mathrm{Sym}^2$ Conservation Law & Infinite Menon Hadamard Family $\mathcal{G}_q$ (Theorem 3.1):** Constructs $N = 4^{q-1} = 4t^2$ ($t = 2^{q-2}$, $q \ge 3$) Pauli strings obeying $\sum_{P \in \mathcal{F}_q} \langle \psi | P | \psi \rangle^2 + t \langle \psi | J_q | \psi \rangle^2 \equiv t$ ($J_q = YYI^{\otimes(q-2)}$) and proves via exact $\mathbb{F}_2^{2(q-1)}$ character sums that $\mathcal{G}_q = \mathrm{srg}(4t^2, 2t^2+t, t^2+t, t^2+t)$ has exact $\alpha = \beta = t$, $\vartheta = \frac{2t^2}{t+1}$, and $\vartheta/\beta = \frac{2t}{t+1} \to 2$. At $q=3$, $\mathcal{G}_3 = \overline{\mathrm{Clebsch}}$ is neither a line graph nor $h$-perfect and yields lexicographic powers with $\vartheta/\beta = N^{\log_{16}(4/3)} \approx N^{0.10376}$.
3. **Clifford-Square Self-Duality & 3-Local Cubic Majorana Odd Antiholes (Theorem 4.2):** Proves $\mathcal{S}(\overline{C_7}) \cong \overline{C_7}$ with preserved $\mathbb{Z}_2$ invariant $+I$, fixing the exact characteristic polynomial $(\lambda^2 - 2\lambda - 7)(\lambda^3 + \lambda^2 - 9\lambda - 1)^2$ of $H(\overline{C_7})$ and $\beta(\overline{C_7}) \ge \frac{9+4\sqrt{2}}{7} > 2$; realizes all $\overline{C_{2k+1}}$ via $A_j = i\gamma_j\gamma_{j+1}\gamma_{j+2}$ with $\mathcal{S}(\overline{C_m}) \cong C_m^2$ (Fendley's 2019 chain), proves $\lambda_{\max}(C_m^2)/m \le \frac{1}{2}\sec(\pi/m) \to \frac{1}{2}$, and certifies minimal $\hbar$-imperfection for $m \in \{7, 9, 11, 13, 15\}$ via exact Gaussian-integer states.
4. **Exact $\mathbb{Q}(\sqrt{2})$ Anatomy of $M_8^*$ (`GCrdrk`) & Claw-Free $M_{9b}$ (`HQz^fv]`) (Theorem 5.1):** Proves unweighted $\alpha = \beta = \vartheta = \overline{\chi} = 3$ for $M_8^*$ via a 3-clique cover, proves exact weighted violation $\beta(M_8^*, w^*) \ge \frac{10+8\sqrt{2}}{7} > 3$ on $w^* = (1,1,1,1,1,1,2,2)$ via exact quartic determinant $\det(H^2 - (28+20\sqrt{2})I_8) = 0$, constructs the 10-vertex unweighted false-twin violation $M_{10}^*$, and certifies $\beta(M_{9b}) > 2.02774 > 2$ for the claw-free $(\overline{C_7}, \overline{C_9})$-free 9-vertex obstruction $M_{9b}$.

## Repository Structure

```text
paper/
  main.tex                 # Publication-grade LaTeX manuscript
  references.bib           # Verified BibTeX bibliography
lean/
  HbarPerfectCore.lean     # 21 standalone Lean 4.36.0 theorems (0 sorry, 0 Classical.choice)
python/
  verify_hbar_clifford.py  # AST-pure zero-float exact Python certifier (Certs 1-5)
  test_hbar_clifford.py    # 7-test pytest adversarial verification suite
  generate_figures.py      # 300 DPI publication figure generator
figures/
  fig1_hbar_hierarchy_and_separations.png
  fig2_forbidden_subgraphs_and_m8star.png
data/
  verification_summary.json
  odd_antihole_witnesses.json
  lean_axioms_audit.txt    # Complete CI #print axioms audit log (Run #46696086652)
```

## Quick Reproduction

```bash
# 1. Exact AST-pure zero-float Python verification (< 1s)
python python/verify_hbar_clifford.py
pytest -q python/test_hbar_clifford.py

# 2. Standalone Lean 4.36.0 formalization (zero Mathlib)
cd lean && lean -DwarningAsError=true HbarPerfectCore.lean

# 3. Compile LaTeX manuscript
cd paper && pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
```

**Canonical Verification Hash:**  
`master_sha256 = b5c20c21eec833df9b1c125d3493b8b83d207fd58653b554bcda956a13940d09`
