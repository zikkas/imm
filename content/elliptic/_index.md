+++
date = '2026-11-11T08:49:49+01:00'
draft = false
title = 'Elliptic Curves'
weight = 110
semesters = ["Semester 3"]
tags = ["Incomplete Content", "Semester 3"]
+++

Elliptic curves sit at the intersection of algebraic geometry, complex analysis and number theory. The course starts from affine and projective varieties, builds the Weierstrass equations and the chord-and-tangent group law, passes through alternative models of cubics, and then studies the arithmetic of the group of rational points: torsion, reduction modulo primes, the Mordell-Weil theorem and descent. On the complex side, the same objects are described as complex tori $\mathbb{C}/\Lambda$ via elliptic integrals, elliptic functions and the Weierstrass $\wp$-function.

The course is taught by **Prof. Peter Stevenhagen** and **Prof. Salah Eddine Rihane**. The standard reference for the arithmetic theory of elliptic curves is Silverman's book below; the complex-analytic part follows Stevenhagen's lecture notes, and the descent chapter follows Cassels.

## Course Syllabus

### Part I: Algebraic Geometry Foundations

- **Affine varieties:** zero loci, vanishing ideals, coordinate rings, function fields and dimension via transcendence degree.
- **Smoothness:** partial derivatives, singular points, the differential criterion for smoothness, and local rings at a point.
- **Projective space $\mathbb{P}^n$:** homogeneous polynomials and ideals, affine charts, homogenization, projective closure, points at infinity and the Galois action.
- **Rational maps and morphisms** between varieties.
- **Curves and morphisms:** discrete valuation rings, local rings of smooth curves, finiteness of zeros and poles, morphisms between curves and their degree, ramification, the degree-ramification formula, and the equivalence of the categories of smooth curves and function fields.
- **Divisors on curves:** $\operatorname{Div}(C)$, the degree map, $\operatorname{Div}^0(C)$, principal divisors and the Picard groups $\operatorname{Pic}(C)$ and $\operatorname{Pic}^0(C)$; Galois action on divisors and the exact sequence of $G$-modules.

### Part II: Weierstrass Equations

- **Projective model:** $Y^2Z + a_1XYZ + a_3YZ^2 = X^3 + a_2X^2Z + a_4XZ^2 + a_6Z^3$ and the unique point at infinity $\mathcal{O} = [0:1:0]$, which is smooth.
- **Short form:** completing the square and the cube when $\operatorname{char}(K) \neq 2,3$, giving $Y^2 = X^3 + AX + B$.
- **Invariants and smoothness:** the discriminant $\Delta = -16(4A^3 + 27B^2)$, the $j$-invariant $j = 1728 \cdot 4A^3 / (4A^3 + 27B^2)$, and the criterion $\Delta \neq 0$ for smoothness.
- **Singular cubics:** the unique singular point is a node or a cusp; the smooth locus $E_{\mathrm{ns}}$ is an abelian group under chord-and-tangent addition, isomorphic to $(\overline{K}, +)$ in the cuspidal case and to $(\overline{K}^{\times}, \cdot)$ or a norm kernel in the nodal case.

### Part III: The Group Law

- **Lines in $\mathbb{P}^2$:** the unique line through two points, tangent lines via partial derivatives, and intersection multiplicities.
- **Chord-and-tangent composition:** $L \cap E = \{P, Q, f(P,Q)\}$, reflection across the $x$-axis, and the abelian group $(E,+)$ with identity $\mathcal{O}$.
- **Explicit formulas:** addition and negation in short and long Weierstrass form; for field extensions $K \subseteq L \subseteq L'$ inside $\overline{K}$, the set $E(L)$ is a subgroup of $E(L')$.

### Part IV: Alternative Models

- **Quartic models:** $y^2 = f(x)$ with $\deg f = 4$ and $\Delta_f \neq 0$; explicit birational transformations to Weierstrass cubics according to the available rational data (a simple root, a square leading coefficient, or any rational point with $y_0 \neq 0$), and the corollary that a quartic with a $K$-rational point is isomorphic to a Weierstrass cubic.
- **Hessian curves:** $H_d : X^3 + Y^3 + Z^3 = 3dXYZ$ over fields of characteristic $\neq 3$, smooth exactly when $d^3 \neq 1$, with three rational flexes; Fermat's cubic $x^3 + y^3 + 1 = 0$ becomes $Y^2 = X^3 - 432$.
- **Twisted Edwards curves:** $E_{(a,b)} : ax^2 + y^2 = 1 + bx^2y^2$, smooth exactly when $a \neq b$, related to Weierstrass models by explicit birational transformations.

### Part V: Torsion, Reduction and Rational Points

- **Multiplication-by-$m$:** the endomorphism $[m]$, $E[m] = \ker([m])$, the $2$-torsion points coming from the roots of $x^3 + Ax + B$, division polynomials $\psi_m$, $\phi_m$ and $\omega_m$, explicit rational formulas for $[m]P$, $\deg [m] = m^2$, and the structure of $E[m]$ in characteristic $0$ and in characteristic $p$.
- **Integral models over $\mathbb{Q}$:** scaling to integral short Weierstrass equations and minimizing the discriminant.
- **Reduction modulo $p$:** good and bad reduction, split/non-split multiplicative and additive reduction, and the reduction map $E(\mathbb{Q})_{\mathrm{tors}} \to \widetilde{E}(\mathbb{F}_p)$, injective on torsion.
- **Bounding torsion:** $\lvert E(\mathbb{Q})_{\mathrm{tors}} \rvert$ divides $\lvert \widetilde{E}(\mathbb{F}_p) \rvert$ for primes of good reduction, the bound $\lvert \widetilde{E}(\mathbb{F}_p) \rvert \le p + 1 + 2\sqrt{p}$, and comparing several primes via greatest common divisors.
- **Torsion over $\mathbb{Q}$ and number fields:** Nagell--Lutz, Mazur's theorem (rational torsion has order at most $12$), Merel's universal bound for number fields, and the classification of torsion over quadratic fields (Kamienny; Kenku--Momose) and cubic fields (Jeon--Kim--Schweizer; Najman; Derickx--Etropolski--van Hoeij--Morrow--Zureick-Brown).
- **Mordell-Weil and descent:** $E(K) \cong E(K)_{\mathrm{tors}} \oplus \mathbb{Z}^r$, the weak finite basis theorem (finiteness of $E(\mathbb{Q})/2E(\mathbb{Q})$), height functions and $2$-descent, including Fermat's descent for $X^4 + Y^4 = Z^2$ and descent via a rational $2$-isogeny. Finding the rank $r$ in general remains difficult.

### Part VI: The Complex Viewpoint

- **Elliptic integrals:** differentials $R(t,\sqrt{f(t)})\,dt$ with $\deg f \in \{3,4\}$, branch cuts, path-dependence of the integral and periods, and the natural domain of the integral as an affine curve; the circle and the lemniscate as toy models; Möbius invariance and the Legendre, Weierstrass and Jacobi normal forms.
- **Complex tori and elliptic functions:** lattices $\Lambda \subset \mathbb{C}$, the torus $T = \mathbb{C}/\Lambda$, fundamental domains, divisors on $T$ and Abel--Jacobi, and the elliptic function field $M(T)$.
- **Weierstrass theory:** Eisenstein series, the $\wp$-function and its differential equation $(\wp')^2 = 4\wp^3 - g_2\wp - g_3$, the curve $y^2 = 4x^3 - g_2(\Lambda)x - g_3(\Lambda)$, the $\sigma$-function, and the Weierstrass parametrization with the chord--tangent law.
- **Uniformization and moduli:** the uniformization theorem (every complex elliptic curve arises from a complex torus), the $j$-invariant as a complete invariant of homothety classes, its bijectivity $j : \mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H} \to \mathbb{C}$, and the action of $\mathrm{SL}_2(\mathbb{Z})$ (equivalently $\mathrm{PSL}_2(\mathbb{Z})$) on the upper half-plane with its standard fundamental domain.
- **Isogenies:** the analytic classification $\psi(z) = \alpha z \bmod \Lambda_2$ with $\alpha\Lambda_1 \subseteq \Lambda_2$, dual isogenies and degrees, the algebraic form of an isogeny, and degrees via function field extensions.

---

## Recommended Textbooks

### Primary Texts

- **Joseph H. Silverman.** _The Arithmetic of Elliptic Curves_. 2nd edition. Graduate Texts in Mathematics, vol. 106. Springer, New York, 2009. ISBN 978-0-387-09493-9 (hardcover), 978-0-387-09494-6 (eBook). DOI: [10.1007/978-0-387-09494-6](https://doi.org/10.1007/978-0-387-09494-6). [Publisher page](https://link.springer.com/book/10.1007/978-0-387-09494-6).
- **J. W. S. Cassels.** _Lectures on Elliptic Curves_. London Mathematical Society Student Texts, vol. 24. Cambridge University Press, 1991. ISBN 978-0-521-42530-8 (paperback), 978-1-139-17253-0 (digital). DOI: [10.1017/CBO9781139172530](https://doi.org/10.1017/CBO9781139172530). [Publisher page](https://www.cambridge.org/core/books/lmsst-24-lectures-on-elliptic-curves/718E07A075A3EC28DE3B048129B3B4E0).

### Lecture Notes

- **Peter Stevenhagen.** _Complex Elliptic Curves_. Lecture notes, Universiteit Leiden; course version dated 22 September 2026. These cover elliptic integrals, elliptic functions, complex tori, uniformization and isogenies, and are the main reference for Part VI. [Author's Leiden page](https://pub.math.leidenuniv.nl/~stevenhagenp/); an older publicly posted version is available [here](https://www.rnta.eu/HCMC2024/Cimpa2023.pdf). The current course copy is not hosted in this repository.

### Research Papers

Cited in the notes' chapter on torsion over number fields:

- **Loïc Merel.** _Bornes pour la torsion des courbes elliptiques sur les corps de nombres_. Inventiones Mathematicae 124 (1996), no. 1--3: 437--449. DOI: [10.1007/s002220050059](https://doi.org/10.1007/s002220050059).
- **Sheldon Kamienny.** _Torsion points on elliptic curves and q-coefficients of modular forms_. Inventiones Mathematicae 109 (1992), no. 1: 221--229. DOI: [10.1007/bf01232025](https://doi.org/10.1007/bf01232025).
- **M. A. Kenku and F. Momose.** _Torsion points on elliptic curves defined over quadratic fields_. Nagoya Mathematical Journal 109 (1988): 125--149. DOI: [10.1017/s0027763000002816](https://doi.org/10.1017/s0027763000002816).
- **Daeyeol Jeon, Chang Heon Kim and Andreas Schweizer.** _On the torsion of elliptic curves over cubic number fields_. Acta Arithmetica 113 (2004): 291--301. DOI: [10.4064/aa113-3-6](https://doi.org/10.4064/aa113-3-6).
- **Filip Najman.** _Torsion of rational elliptic curves over cubic fields and sporadic points on X₁(n)_. Mathematical Research Letters 23 (2016), no. 1: 245--272. DOI: [10.4310/MRL.2016.v23.n1.a12](https://doi.org/10.4310/MRL.2016.v23.n1.a12).
- **Maarten Derickx, Anastassia Etropolski, Mark van Hoeij, Jackson S. Morrow and David Zureick-Brown.** _Sporadic cubic torsion_. Algebra & Number Theory 15 (2021), no. 7: 1837--1864. DOI: [10.2140/ant.2021.15.1837](https://doi.org/10.2140/ant.2021.15.1837).

{{% notice tip "Contribute Resources" %}}
**Missing a book or any other resource?**
If a professor mentions a specific paper, book, or any other resource please click the **Edit** button to add it here.
{{% /notice %}}
