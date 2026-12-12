# The strong Pólya–Szegő conjecture for polygons

[Read the paper (PDF, 34 pages)](./proof.pdf) · [LaTeX source](./proof.tex) · [中文摘要](#中文摘要)

Among simple planar polygons of a given area with at most $N$ strictly convex vertices, which shape maximizes torsional rigidity? Which minimizes the first Dirichlet eigenvalue?

This preprint proposes a joint proof that the **regular $N$-gon** is the unique answer to both questions, up to congruence. The manuscript has not been peer reviewed.

## What makes the conjecture strong?

Only vertices with interior angle less than $\pi$ count toward the bound. The polygon may have arbitrarily many reflex vertices, where the interior angle exceeds $\pi$.

For example, cut a small rectangle from one corner of a larger rectangle. The resulting L-shaped hexagon has five strictly convex vertices and one reflex vertex. It therefore qualifies for comparison with a **regular pentagon** of the same area.

## Statement at fixed area

Let $N \geq 3$ be an integer. Let $P$ be a simple planar polygon with at most $N$ strictly convex vertices, and let $R_N$ be a regular $N$-gon of the same area. The [main theorem](./proof.tex#L73-L104) asserts

$$
T(P) \leq T(R_N), \qquad \lambda_1(P) \geq \lambda_1(R_N).
$$

Equality in **either** inequality holds if and only if $P$ and $R_N$ are congruent.

- For $q=1$, the paper defines torsional rigidity by $T(P)=\int_P u_P\,dx$, where $-\Delta u_P=1$ in $P$ and $u_P=0$ on the boundary.
- For $q=2$, $\lambda_1(P)$ is the first eigenvalue of the Dirichlet Laplacian on $P$.

## Reading the proof

Start with [§1.3](./proof.tex#L198-L232). It shows how two estimates, **(L)** and **(G)**, turn a bound in terms of angles into a bound in terms of area. The [partition inequality (S)](./proof.tex#L140-L157) then gives the result for the whole polygon.

- **Local comparison (L), [§§2–5](./proof.tex#L1080-L1095).** The argument uses isosceles triangles to bound each cell’s variational quotient in terms of its opening. The opening is $\pi$ minus the sum of the positive turns along the interior of the cell’s Neumann boundary chain.
- **Geodesic partition (G), [§6](./proof.tex#L1189-L1203).** The construction cuts the polygon into cells so that each opening has a lower bound determined by the cell’s share of the total area.
- **Equality, [§7](./proof.tex#L1387-L1498).** The argument first excludes reflex vertices, then recovers the regular polygon from $N$ congruent isosceles triangles.

## 中文摘要

这份英文预印本尝试统一证明强 Pólya–Szegő 猜想的 $q=1$ 和 $q=2$ 两种情形，尚未经同行评审。

给定整数 $N\geq 3$，考虑面积相同、严格凸顶点至多为 $N$ 个的简单平面多边形。根据手稿中的主定理，正 $N$ 边形的扭转刚度最大，第一 Dirichlet 特征值最小。任一不等式取等，当且仅当该多边形与等面积的正 $N$ 边形全等。

这里仅计入内角小于 $\pi$ 的顶点，反角顶点的数量不限。例如，从矩形一角切去一个小矩形，所得的 L 形六边形有五个严格凸顶点，因此可与等面积的正五边形比较。

## Build the PDF

With TeX Live, pdfLaTeX and `latexmk` installed, run this command from the repository root.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build proof.tex
```

The output is `build/proof.pdf`, leaving the published PDF untouched. Minimal TeX Live installations may also need the `needspace`, `mathpazo`, `fpl` and `palatino` packages.
