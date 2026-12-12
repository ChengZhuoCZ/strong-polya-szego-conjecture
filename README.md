# The strong Pólya–Szegő conjecture for polygons

[Read the paper (PDF, 35 pages)](./proof.pdf) · [LaTeX source](./proof.tex) · [中文摘要](#中文摘要)

Among simple polygons of fixed area with at most $N$ strictly convex vertices, which polygon minimizes the Dirichlet energy of a function with unit $L^q$ norm and zero boundary values?

This preprint presents a candidate proof that the **regular $N$-gon** is the unique minimizer up to congruence for every $1\leq q\leq 2$. It extends the [earlier manuscript on the two endpoints](https://github.com/ChengZhuoCZ/strong-polya-szego-conjecture/blob/2d3e1c522556dc0b2ce440597e9e4b242d34d1ea/proof.pdf). The manuscript has not been peer reviewed.

## What makes the conjecture strong?

Only vertices with interior angle less than $\pi$ count toward the bound. The polygon may have arbitrarily many reflex vertices, where the interior angle exceeds $\pi$.

For example, cut a small rectangle from one corner of a larger rectangle. The resulting L-shaped hexagon has five strictly convex vertices and one reflex vertex. It therefore qualifies for comparison with a **regular pentagon** of the same area.

## Statement

For a simple planar polygon $P$, define

$$
\Lambda_q(P)=\inf_{0\ne u\in H^1_0(P)}
\frac{\int_P |\nabla u|^2\,dx}{\left(\int_P |u|^q\,dx\right)^{2/q}},
\qquad J_q(P)=|P|^{2/q}\Lambda_q(P).
$$

Let $N\geq 3$ be an integer and let $R_N$ be a regular $N$-gon. If $P$ has at most $N$ strictly convex vertices, the [main theorem](./proof.tex#L74-L96) asserts

$$
J_q(P)\geq J_q(R_N) \qquad (1\leq q\leq 2).
$$

For each fixed $q$, equality holds exactly when $P$ is similar to $R_N$. At fixed area this means congruence.

- At $q=1$, $\Lambda_1(P)=1/T(P)$, where $T(P)$ is torsional rigidity. The regular polygon maximizes $T$ at fixed area.
- At $q=2$, $\Lambda_2(P)=\lambda_1(P)$, the first Dirichlet eigenvalue. The regular polygon minimizes $\lambda_1$ at fixed area.

## Reading the proof

[Section 1.3](./proof.tex#L214-L247) outlines how the local comparison **(L)**, the geometric partition **(G)** and the [partition inequality **(S)**](./proof.tex#L152-L174) give the global bound.

1. [Section 1.2](./proof.tex#L177-L211) uses the strict convexity of the isosceles triangle profile from [Hedong Wang, Theorem A](https://arxiv.org/pdf/2611.22305v2#page=3). For $N\geq 5$, the problem is [Question 20.1](https://arxiv.org/pdf/2611.22305v2#page=114) in that paper.
2. [Section 2](./proof.tex#L250-L473) proves radial monotonicity for mixed boundary conditions on a wedge. [Sections 3–5](./proof.tex#L476-L1222) use a positive measure representation, rearrangement and a one-sided energy estimate to compare each cell with an isosceles triangle.
3. [Section 6](./proof.tex#L1225-L1420) constructs a partition by geodesics. The opening of each cell has a lower bound determined by its share of the area.
4. [Section 7](./proof.tex#L1423-L1531) rules out equality at reflex vertices and recovers the regular polygon from congruent isosceles triangles.

## 中文摘要

这份英文预印本给出了强 Pólya–Szegő 猜想在整个 $1\leq q\leq 2$ 区间上的候选证明，尚未经同行评审。

给定整数 $N\geq 3$，考虑面积相同、严格凸顶点至多为 $N$ 个的简单平面多边形。手稿的主张是，对每个固定的 $q$，正 $N$ 边形都使上述 $\Lambda_q$ 最小，且取等当且仅当该多边形与正 $N$ 边形全等。两个端点分别对应扭转刚度最大和第一 Dirichlet 特征值最小。

这里只计内角小于 $\pi$ 的顶点，反角顶点的数量不限。例如，从矩形一角切去一个小矩形，所得的 L 形六边形有五个严格凸顶点，因此可与等面积的正五边形比较。

## Build the PDF

With TeX Live, pdfLaTeX and `latexmk` installed, run this command from the repository root.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build proof.tex
```

The output is `build/proof.pdf`, leaving the published PDF untouched. Minimal TeX Live installations may also need the `needspace`, `mathpazo`, `fpl` and `palatino` packages.
