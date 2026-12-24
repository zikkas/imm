+++
date = '2026-11-11T08:49:49+01:00'
draft = false
title = 'Elliptic Curves'
weight = 110
semesters = ["Semester 3"]
tags = ["Incomplete Content", "Semester 3"]
+++

Elliptic curves sit at the intersection of algebraic geometry, complex analysis and number theory. The course starts from affine and projective Weierstrass equations, builds the chord-and-tangent group law, and then studies the arithmetic of the group of rational points: torsion, reduction modulo primes, the Mordell-Weil theorem and descent. On the complex side, the same objects are described as complex tori $\mathbb{C}/\Lambda$ via elliptic integrals, elliptic functions and the Weierstrass $\wp$-function.

## Course Syllabus

### Part I: Algebraic Geometry Foundations

- **Affine and projective varieties:** zero loci, vanishing ideals, coordinate rings, function fields and local rings at a point.
- **Projective space $\mathbb{P}^n$:** homogeneous polynomials, affine charts, homogenization and points at infinity.
- **Smoothness:** partial derivatives, singular points and the local structure of plane curves.
- **Divisors on curves:** $\operatorname{Div}(C)$, the degree map, $\operatorname{Div}^0(C)$, principal divisors and the Picard groups $\operatorname{Pic}(C)$ and $\operatorname{Pic}^0(C)$; Galois action on divisors.

### Part II: Weierstrass Equations

- **Projective model:** $Y^2Z + a_1XYZ + a_3YZ^2 = X^3 + a_2X^2Z + a_4XZ^2 + a_6Z^3$ and the unique point at infinity $\mathcal{O} = [0:1:0]$.
- **Short form:** completing the square and the cube when $\operatorname{char}(K) \neq 2,3$, giving $Y^2 = X^3 + AX + B$.
- **Invariants and smoothness:** the discriminant $\Delta = -16(4A^3 + 27B^2)$, the $j$-invariant, and the criterion $\Delta \neq 0$ for smoothness.
- **Singular cubics:** nodes and cusps, the smooth locus $E_{\mathrm{ns}}$, and its group structure (additive or multiplicative).

### Part III: The Group Law

- **Lines in $\mathbb{P}^2$:** the unique line through two points, tangent lines via partial derivatives, and intersection multiplicities.
- **Chord-and-tangent composition:** $L \cap E = \{P, Q, f(P,Q)\}$, reflection across the $x$-axis, and the abelian group $(E,+)$ with identity $\mathcal{O}$.
- **Explicit formulas:** addition and negation in short and long Weierstrass form; $E(L) \subseteq E(L')$ for field extensions $K \subseteq L \subseteq L'$.
- **Multiplication-by-$m$:** the endomorphism $[m]$, division polynomials $\psi_m$, $\phi_m$ and $\omega_m$, explicit formulas for $[m]P$, and $\deg [m] = m^2$.

### Part IV: Torsion, Reduction and Rational Points

- **Torsion:** $E[m] = \ker([m])$, the $2$-torsion points coming from the roots of $x^3 + Ax + B$, and the structure of $E[m]$ in characteristic $0$ and in characteristic $p$.
- **Integral models over $\mathbb{Q}$:** scaling to integral short Weierstrass equations and minimizing the discriminant.
- **Reduction modulo $p$:** good and bad reduction, split/non-split multiplicative and additive reduction, and the reduction map $E(\mathbb{Q})_{\mathrm{tors}} \to \widetilde{E}(\mathbb{F}_p)$.
- **Bounding torsion:** injectivity of reduction at primes of good reduction, Hasse's bound, and comparing several primes via greatest common divisors.
- **Mordell-Weil and descent:** $E(K) \cong E(K)_{\mathrm{tors}} \oplus \mathbb{Z}^r$, weak Mordell-Weil finiteness of $E(\mathbb{Q})/2E(\mathbb{Q})$, height functions and $2$-descent. Finding the rank $r$ in general remains difficult.

### Part V: The Complex Viewpoint

- **Elliptic integrals:** differentials $R(t,\sqrt{f(t)})\,dt$ of degree $3$ or $4$, path lifting and the natural domain of the integral.
- **Complex tori and elliptic functions:** lattices $\Lambda \subset \mathbb{C}$, the torus $T = \mathbb{C}/\Lambda$, fundamental domains, divisors on $T$ and the elliptic function field $M(T)$.
- **Weierstrass theory:** the $\wp$-function, the equation $y^2 = 4x^3 - g_2(\Lambda)x - g_3(\Lambda)$, and the uniformization theorem.
- **Moduli and isogenies:** the $j$-invariant, the action of $\mathrm{SL}_2(\mathbb{Z})$ (equivalently $\mathrm{PSL}_2(\mathbb{Z})$) on the upper half-plane, and isogenies $\alpha\Lambda_1 \subseteq \Lambda_2$.

---

## Recommended Textbooks

### Primary Texts

- **Joseph H. Silverman.** _The Arithmetic of Elliptic Curves_. 2nd edition. Graduate Texts in Mathematics, vol. 106. Springer, New York, 2009. ISBN 978-0-387-09493-9 (hardcover), 978-0-387-09494-6 (eBook). DOI: [10.1007/978-0-387-09494-6](https://doi.org/10.1007/978-0-387-09494-6). [Publisher page](https://link.springer.com/book/10.1007/978-0-387-09494-6).
- **J. W. S. Cassels.** _Lectures on Elliptic Curves_. London Mathematical Society Student Texts, vol. 24. Cambridge University Press, 1991. ISBN 978-0-521-42530-8 (paperback), 978-1-139-17253-0 (digital). DOI: [10.1017/CBO9781139172530](https://doi.org/10.1017/CBO9781139172530). [Publisher page](https://www.cambridge.org/core/books/lmsst-24-lectures-on-elliptic-curves/718E07A075A3EC28DE3B048129B3B4E0).

### Lecture Notes

- **Peter Stevenhagen.** _Complex Elliptic Curves_. Lecture notes, Universiteit Leiden; course version dated 22 September 2026. These cover elliptic integrals, elliptic functions, complex tori, uniformization and isogenies, and are the main reference for Part V. [Author's Leiden page](https://pub.math.leidenuniv.nl/~stevenhagenp/); an older publicly posted version is available [here](https://www.rnta.eu/HCMC2024/Cimpa2023.pdf). The current course copy is not hosted in this repository.

{{% notice tip "Contribute Resources" %}}
**Missing a book or any other resource?**
If a professor mentions a specific paper, book, or any other resource please click the **Edit** button to add it here.
{{% /notice %}}
