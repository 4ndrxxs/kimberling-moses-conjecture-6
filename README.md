# Kimberling–Moses Conjecture 6 on complementary sequences

Conjecture 6 makes four predictions about two increasing sequences that partition the positive integers. The recurrence and initial values for the first sequence hold for every allowed parameter pair. The proposed residue modulus and the recurrence for the second sequence both fail. This Lean formalization gives explicit counterexamples and proves corrected formulas for all parameters. [Kimberling and Moses, *Complementary Equations with Advanced Subscripts*, J. Integer Sequences 24 (2021), p. 8](https://cs.uwaterloo.ca/journals/JIS/VOL24/Kimberling/kimb23.pdf#page=8)

## The theorem

Take integers $h,k\ge 2$. Index both sequences from zero. Require that $a$ and $b$ be strictly increasing, that each positive integer occur exactly once between them, and that $b_0=1$ and $a_n=b_{hn}+b_{khn}$ for every $n\ge 0$. There is exactly one such pair of sequences of positive integers. Write $P=k+1$ and $S=hP+1$. Then

$$
a_n=Sn+\begin{cases}2 & P\mid n,\\3 & P\nmid n.\end{cases}
$$

In particular, $a_0=2$, $a_j=Sj+3$ for $1\le j\le k$, and $a_{n+P+1}-a_{n+P}=a_{n+1}-a_n$. The values of $a$ occupy exactly the residue classes of $a_0,\ldots,a_k$ modulo $SP$. The second sequence satisfies $b_{n+hP^2}=b_n+SP$, so $hP^2$ is a period of its first differences. [Formulas and recurrences in Lean](sequences/KimberlingGeneral.lean)

| Prediction in the paper | Counterexample |
| --- | --- |
| The residues of $a_0,\ldots,a_k$ modulo $(k+1)(2k+h+1)$ contain every term of $a$. | At $(h,k)=(3,2)$ the proposed modulus is $24$. The initial residues are $2,13,23$, but $a_3=32$ has residue $8$. |
| The first differences of $b$ repeat after $m=(k+2)hk+h-5$ terms. | At $(h,k)=(2,2)$ the proposed period is $13$. At index $19$ the recurrence gives $b_{18}+b_6-b_5=22+8-7=23$, while $b_{19}=24$. |

## How the proof works

Partition the positive integers into consecutive blocks of length $S$. In block $n$, counted from zero, place the second entry in $a$ when $P$ divides $n$, and the third entry otherwise. Put the remaining $hP$ entries in $b$, in increasing order. Evaluating $b_{hn}$ and $b_{khn}$ shows that their sum is exactly the selected entry. Uniqueness follows by considering the first index at which two proposed solutions differ. Shifting the block index by $P$ gives the residue and period formulas. [Block construction and uniqueness](sequences/KimberlingBlocks.lean) · [Parameter calculation and counterexamples](sequences/KimberlingGeneral.lean)

## Earlier work and shared sources

For $h=k=2$, Theorem 3 and Corollary 5 in the original paper give an earlier solution. Ilya Bogdanov also published the explicit formula in this case in 2019. Two OEIS entries on GitHub record the sequences and link to finite tables. The theorem above applies to every $h,k\ge2$. [Original paper](https://cs.uwaterloo.ca/journals/JIS/VOL24/Kimberling/kimb23.pdf) · [Bogdanov’s argument](https://mathoverflow.net/questions/342867/difference-of-two-integer-sequences-all-zeros-and-ones) · [OEIS A304809](https://github.com/oeis/oeisdata/blob/091a90f51479669655f4e46343867ea2abd5d4ff/seq/A304/A304809.seq) · [OEIS A304810](https://github.com/oeis/oeisdata/blob/091a90f51479669655f4e46343867ea2abd5d4ff/seq/A304/A304810.seq)

These proof sources also appear in the author's earlier combined repository. The companion project for Conjecture 14 shares the block construction and compares two equations with different offsets. [Archived source](https://github.com/4ndrxxs/formal-combinatorics/blob/1024b8d59eca29300691c87cb92c1c1fa51940c6/sequences/KimberlingGeneral.lean) · [Conjecture 14](https://github.com/4ndrxxs/kimberling-moses-conjecture-14)

## English manuscript

The manuscript treats the advanced-subscript equations in Conjectures 6 and 14. The formal development of the offset-by-two case has its own repository. [Conjecture 14](https://github.com/4ndrxxs/kimberling-moses-conjecture-14)

[Read the manuscript (PDF)](paper/main.pdf) · [LaTeX source](paper/complementary-sequences.tex)

## Check the proof

From the repository root, with [elan](https://github.com/leanprover/elan) installed, run

~~~sh
lake exe cache get
lake build
lake env leanchecker -v KimberlingGeneral
lake env lean Result.lean
~~~

The project pins Lean 4.36.0 and its mathlib revision. `KimberlingGeneral` defines `KimberlingMoses.general_formula` and the counterexamples. The final command prints the axiom dependencies of each named result. [Toolchain](lean-toolchain) · [Dependency versions](lake-manifest.json) · [Result.lean](Result.lean)
