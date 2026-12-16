# Technical Report: FORM-20821 (Problem 11.2 — Commutative $\tau$-Prüfer Rings)

## 1. Status & Scope

- **Status:** `SOLVED_PART` (complete affirmative resolution of the named commutative finite-type conjecture in Problem 11.2 of Pandey & Pandey 2026; the first sub-question of Problem 11.2 on general noncommutative Goldie, Lambek, and Dickson torsion theories is also analyzed below, while the formalized theorem resolves the exact commutative finite-type equivalence in full generality).
- **Target Paper:** R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, Scholars Journal of Physics, Mathematics and Statistics **13**(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002`.
- **Literature Check (through December 2026):** Web and literature searches confirmed that no prior proof or disproof of the commutative finite-type $\tau$-Prüfer characterization in Problem 11.2 has been published.

## 2. Exact Problem Statement (Problem 11.2, p. 343)

Let $R$ be a commutative ring with $1$, and let $\tau = (\mathcal{T}, \mathcal{F})$ be a hereditary torsion theory of finite type on $R\text{-Mod}$ (determined by its Gabriel filter $\mathfrak{F}$, which has a basis of finitely generated ideals) such that $\tau(R) = 0$. Call $R$ **$\tau$-Prüfer** if every $\tau$-torsion-free $R$-module is flat.

**Conjecture (Problem 11.2, second part):**
Is $R$ $\tau$-Prüfer if and only if the ring of quotients $`R_\tau`$ is von Neumann regular and every finitely generated ideal $I$ of $R$ with $`R_\tau I = R_\tau`$ is projective?

## 3. Proof Overview

### 3.1 Key Lemma: Finitely Generated Flat Ideals with Zero Annihilator Are Projective

Let $`I = (a_1, \dots, a_n)`$ be a finitely generated flat ideal of a commutative ring $R$ with $`\mathrm{Ann}_R(I) = 0`$.
1. Fix any maximal ideal $\mathfrak{m}$ of $R$. By determinant-free Nakayama elimination (`nakayama_elim_aux`), $I = \mathfrak{m} I$ would force $(1 - y) I = 0$ for some $y \in \mathfrak{m}$, contradicting $`\mathrm{Ann}_R(I) = 0`$ and $1 \notin \mathfrak{m}$. Hence some generator $`a_k \notin \mathfrak{m} I`$.
2. For each $i \in \{1, \dots, n\}$, apply the equational criterion for flatness of $I$ to the 2-term relation $`a_i \cdot a_k + (-a_k) \cdot a_i = 0`$ in $I$. This yields $`u_j \in I`$ and $`c_{1j}, c_{2j} \in R`$ such that $`a_k = \sum_j c_{1j} u_j`$ and $`c_{1j} a_i = c_{2j} a_k`$. Since $`a_k \notin \mathfrak{m} I`$, some $`s_i = c_{1, j_0} \notin \mathfrak{m}`$ satisfies $`s_i a_i = r_i a_k`$.
3. Taking $`s = \prod_{i=1}^n s_i \in R \setminus \mathfrak{m}`$ (as $\mathfrak{m}$ is prime) yields $`b_1, \dots, b_n \in R`$ with $`s a_i = b_i a_k`$ for all $i$.
4. Whenever $`x a_k = 0`$, we have $`(s x) a_i = x b_i a_k = 0`$ for all $i$, so $`s x \in \mathrm{Ann}_R(I) = 0`$. Hence $`\psi_{\mathfrak{m}}(\sum_i c_i a_i) := s \sum_i c_i b_i`$ is a well-defined $R$-linear map $I \to R$ satisfying $`\psi_{\mathfrak{m}}(z) a_k = s^2 z`$ for all $z \in I$.
5. The ideal $J$ of elements $t \in R$ for which $`t z = \sum_j \phi_j(z) x_j`$ (for a finite family $`x_j \in I, \phi_j \in \mathrm{Hom}_R(I, R)`$) contains $`s_{\mathfrak{m}}^2 \notin \mathfrak{m}`$ for every maximal ideal $\mathfrak{m}$. By Krull's theorem (`Ideal.exists_maximal_ideal_ge`), $1 \in J$, giving a finite dual basis for $I$. Hence $I$ is projective.

### 3.2 Forward Direction ($\Rightarrow$): `tau_prufer_imp`

Assume $R$ is $\tau$-Prüfer.
1. Every ideal $I \le R$ is a submodule of the $\tau$-torsion-free ring $R$, hence $\tau$-torsion-free and therefore flat.
2. For any $I \in \mathfrak{F}$, finite type gives a finitely generated $`I_0 \subseteq I`$ in $\mathfrak{F}$. Since $`I_0 \in \mathfrak{F}`$ and $\tau(R) = 0$, we have $`\mathrm{Ann}_R(I_0) = 0`$, so $`I_0`$ has a finite dual basis $`(x_j, \phi_j)`$. Representing each $`\phi_j \in \mathrm{Hom}_R(I_0, R)`$ by $`q_j \in R_\tau = \varinjlim_{K \in \mathfrak{F}} \mathrm{Hom}_R(K, R)`$, we get $`(1 - \sum_j q_j \iota(x_j)) \cdot I_0 = 0`$ in $`R_\tau`$. Since $`R_\tau`$ is $\tau$-torsion-free, $`\sum_j q_j \iota(x_j) = 1`$, so $`R_\tau I = R_\tau`$.
3. For any $`a \in R_\tau`$, the quotient $`R_\tau / a R_\tau`$ is $\tau$-torsion-free as an $R$-module (since $`R_\tau I = R_\tau`$ for all $I \in \mathfrak{F}$), hence flat over $R$. Choosing $I \in \mathfrak{F}$ with $a \iota(I) \subseteq \iota(R)$ and writing $`1 = \sum_j q_j \iota(b_j)`$ with $`b_j \in I`$ and $`r_j \in R`$ satisfying $`a \iota(b_j) = \iota(r_j)`$, we obtain $`\sum_j r_j \cdot \overline{q_j} = \overline{a} = 0`$ in $`R_\tau / a R_\tau`$. Equational flatness lifts to $`q_j = \sum_k \iota(c_{jk}) u_k + a v_j`$ with $`\sum_j r_j c_{jk} = 0`$, and multiplying by $`\iota(r_j)`$ and summing yields $`a = a \cdot (\sum_j \iota(b_j) v_j) \cdot a`$. Thus $`R_\tau`$ is von Neumann regular.
4. For any finitely generated ideal $I$ with $`R_\tau I = R_\tau`$, injectivity of $`\iota : R \hookrightarrow R_\tau`$ forces $`\mathrm{Ann}_R(I) = 0`$, and since $I$ is flat, the key lemma implies $I$ is projective.

### 3.3 Backward Direction ($\Leftarrow$): `tau_prufer_of`

Assume $`R_\tau`$ is von Neumann regular and every finitely generated ideal $I$ with $`R_\tau I = R_\tau`$ is projective.
1. In a commutative von Neumann regular ring, every finitely generated ideal is generated by an idempotent (`vnr_fg_idempotent`). For any $K \in \mathfrak{F}$, pick finitely generated $`K_0 \subseteq K`$ in $\mathfrak{F}$; then $`R_\tau K_0 = f R_\tau`$ for an idempotent $f$, so $`K_0 (1 - f) = 0`$, hence $f = 1$ and $`R_\tau K = R_\tau`$.
2. Let $M$ be any $\tau$-torsion-free $R$-module and suppose $`\sum_{i=1}^n r_i m_i = 0`$ in $M$. Let $`J = (r_1, \dots, r_n)`$ and choose an idempotent $`e \in R_\tau`$ generating $`R_\tau J`$. Pick finitely generated $`K = (k_1, \dots, k_p) \in \mathfrak{F}`$ with $`(1 - e) \iota(k_j) = \iota(b_j)`$ for $`b_j \in R`$, and set $`L = (b_1, \dots, b_p)`$ and $I = J + L$.
3. Then $I$ is finitely generated, $`R_\tau I = e R_\tau + (1 - e) R_\tau = R_\tau`$ (which also forces $I \in \mathfrak{F}$ via `mem_of_extIdealEqTop`), and $J \cdot L = 0$ (hence $J \cap L = 0$). By hypothesis $I$ is projective, so its direct summand $J$ is projective (`isProjective_of_retract`).
4. Splitting the surjection $R^n \twoheadrightarrow J$ yields $`d_{ij} \in R`$ with $`\sum_j d_{ij} r_j = r_i`$, $`r_k d_{ij} = r_i d_{kj}`$, and $`L \cdot d_{ij} = 0`$. Setting $`w_i := \sum_j d_{ji} m_j \in M`$, we get $`J w_i = 0`$ and $`L w_i = 0`$, so $`I w_i = 0`$. Since $I \in \mathfrak{F}$ and $M$ is $\tau$-torsion-free, $`w_i = 0`$. Setting $`c_{ij} := \delta_{ij} - d_{ji}`$ gives $`m_i = \sum_j c_{ij} m_j`$ and $`\sum_i r_i c_{ij} = 0`$, proving $M$ is flat.

## 4. Formalization & Verification Metrics

- **File:** `TauPrufer.lean` (~2,730 lines, standalone pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Main theorem:** `TauPrufer.tau_prufer_iff`.
- **Axioms verified by `#print axioms TauPrufer.tau_prufer_iff`:**
  `[propext, Classical.choice, Quot.sound]` (standard Lean 4 axioms only).
- **Independent Python verification:** `verify_all.py` (stdlib-only) passes static audit, finite-ring checks ($\mathbb{Z}/6\mathbb{Z}$, $\mathbb{Z}/4\mathbb{Z}$, $\mathbb{Z}/12\mathbb{Z}$, $`\mathbb{F}_2[x]/(x^2)`$, $`\mathbb{F}_2^3`$), and Lean 4 compilation.

## 5. Notes on the Remaining Sub-Question of Problem 11.2

The first sentence of Problem 11.2 asks to characterize $\tau$-Prüfer rings (over general, possibly noncommutative rings) for the Goldie, Lambek, and Dickson torsion theories. Our mathematical analysis yields:
- **Goldie torsion theory ($`\tau_G`$):** $R$ is $`\tau_G`$-Prüfer iff $`\bar{R} = R/Z_2(R)`$ is flat as a left $R$-module, $\mathrm{w.gl.dim}(\bar{R}) \le 1$, and $`Q_{\max}^l(\bar{R})`$ is flat as a left $\bar{R}$-module.
- **Lambek torsion theory ($`\tau_L`$):** $R$ is $`\tau_L`$-Prüfer iff $\mathrm{w.gl.dim}(R) \le 1$, $R$ is right coherent, and $`E(_R R)`$ is flat.
- **Dickson torsion theory ($`\tau_D`$):** Every left semiartinian ring is vacuously $`\tau_D`$-Prüfer; in general $R$ is $`\tau_D`$-Prüfer iff $`\bar{R} = R/\tau_D(R)`$ is flat over $R$ and every left $\bar{R}$-module with zero socle is flat over $\bar{R}$ (for a commutative domain not a field, this requires being a $1$-dimensional Prüfer domain whose proper quotients are semiartinian).

These noncommutative characterizations are left unformalized here; the Lean 4 formalization completely settles the commutative finite-type conjecture of Problem 11.2.
