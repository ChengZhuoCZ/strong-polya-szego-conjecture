# The strong Pólya–Szegő conjecture for polygons

[Read the paper (PDF, 35 pages)](./proof.pdf) · [LaTeX source](./proof.tex) · [Proof guide](#proof-guide) · [中文摘要](#中文摘要)

This preprint presents a candidate proof for the **full interval $1\leq q\leq 2$**. Consider simple planar polygons of fixed area with at most $N$ strictly convex vertices. For each polygon, minimize the Dirichlet energy over functions with zero boundary values and unit $L^q$ norm. The manuscript claims that the **regular $N$-gon** gives the smallest possible value, uniquely up to congruence.

The manuscript has not been peer reviewed. The [earlier version](https://github.com/ChengZhuoCZ/strong-polya-szego-conjecture/blob/2d3e1c522556dc0b2ce440597e9e4b242d34d1ea/proof.pdf) covers $q=1$ and $q=2$.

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

Let $N\geq 3$ be an integer and let $R_N$ be a regular $N$-gon. Write $n_+(P)$ for the number of strictly convex vertices of $P$. The [main theorem](./proof.tex#L74-L96) asserts

$$
n_+(P)\leq N \quad\Longrightarrow\quad
J_q(P)\geq J_q(R_N) \qquad (1\leq q\leq 2).
$$

For each fixed $q$, equality holds exactly when $P$ is similar to $R_N$. At fixed area this means congruence. If $n_+(P)<N$, [inequality (M)](./proof.tex#L235-L247) gives a strictly positive gap.

| Exponent | Quantity minimized at fixed area | Consequence for the regular polygon |
| --- | --- | --- |
| $q=1$ | $\Lambda_1(P)=1/T(P)$ | Maximizes torsional rigidity $T$ |
| $1<q<2$ | $\Lambda_q(P)$ | Minimizes the nonlinear Sobolev quotient |
| $q=2$ | $\Lambda_2(P)=\lambda_1(P)$ | Minimizes the first Dirichlet eigenvalue |

## Proof guide

Start with [§1.3](./proof.tex#L214-L247). It shows how a lower bound for each cell in terms of its opening **(L)** and a geometric bound for that opening in terms of area **(G)** combine through the [partition inequality **(S)**](./proof.tex#L152-L174).

The argument treats each exponent directly. For $1<q<2$, the normalized positive minimizer satisfies $-\Delta u=\Lambda_q(P)u^{q-1}$. Two steps are central to the extension from the endpoints.

- [§2.3](./proof.tex#L338-L405) uses a Picone inequality to control the singular weight $u_M^{q-2}$ in an approximating problem. This yields radial monotonicity on a half-wedge.
- [§§4.5–4.6](./proof.tex#L952-L1066) bound the $L^q$ mass of the rearranged function separately in the central region and in the extra angular sectors. Hölder’s inequality combines the two estimates for $q<2$. At $q=2$ they add directly.

Three geometric steps connect the estimates to the polygon.

1. [§1.2](./proof.tex#L177-L211) uses strict convexity of the isosceles triangle profile from [Hedong Wang, Theorem A](https://arxiv.org/pdf/2611.22305v2#page=3). For $N\geq 5$, Wang states the problem in [Question 20.1](https://arxiv.org/pdf/2611.22305v2#page=114).
2. [§3](./proof.tex#L476-L643) represents a weighted geometric mean of kernels by a positive measure. [§4.1](./proof.tex#L666-L763) reduces the comparison to surfaces with one point of positive curvature. In the [equality case of §4.7](./proof.tex#L1069-L1091), the measure must concentrate at a single point. [§5](./proof.tex#L1094-L1222) extends the local bound to a general base chain.
3. [§6](./proof.tex#L1225-L1420) partitions the polygon by geodesics. [§7](./proof.tex#L1423-L1531) excludes reflex vertices in the equality case and recovers the regular polygon from $N$ congruent isosceles triangles.

## 中文摘要

这份 [35 页英文预印本](./proof.pdf) 给出了强 Pólya–Szegő 猜想在整个 $1\leq q\leq 2$ 区间上的候选证明，尚未经同行评审。

设 $N\geq 3$ 为整数，$P$ 是简单平面多边形，$R_N$ 是正 $N$ 边形。只计内角小于 $\pi$ 的严格凸顶点，反角顶点的数量不限。若严格凸顶点至多有 $N$ 个，[主定理](./proof.tex#L74-L96) 断言

$$
|P|^{2/q}\Lambda_q(P)\geq |R_N|^{2/q}\Lambda_q(R_N)
\qquad (1\leq q\leq 2).
$$

对每个固定的 $q$，等号成立当且仅当 $P$ 与 $R_N$ 相似。固定面积时，取等意味着全等。此时 $q=1$ 对应扭转刚度最大，$q=2$ 对应第一 Dirichlet 特征值最小。

对中间指数 $1<q<2$，[第 2.3 节](./proof.tex#L338-L405) 用加权 Picone 不等式控制近似方程中的奇异权重 $u_M^{q-2}$，得到径向单调性。[第 4.5–4.6 节](./proof.tex#L952-L1066) 分别估计重排函数在中心区域和额外角域上的 $L^q$ 积分，再用 Hölder 不等式合并。

[第 3 节](./proof.tex#L476-L643) 用正测度表示核函数的几何平均。[第 4.7 节](./proof.tex#L1069-L1091) 证明，在该节讨论的取等情形下，表示测度必须集中在一个点上。[第 6 节](./proof.tex#L1225-L1420) 的测地分割把局部估计推广到整个多边形，[第 7 节](./proof.tex#L1423-L1531) 处理等号条件。

## Build the PDF

With TeX Live, pdfLaTeX and `latexmk` installed, run this command from the repository root.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build proof.tex
```

The output is `build/proof.pdf`, leaving the published PDF untouched. Minimal TeX Live installations may also need the `needspace`, `mathpazo`, `fpl` and `palatino` packages.
