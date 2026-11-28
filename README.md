# Kimberling–Moses Conjecture 6 on dilated subscripts

For complementary sequences satisfying $a_n=b_{hn}+b_{khn}$ with $h,k\ge2$, do the proposed recurrences, initial values and residue classes hold?

## Counterexample

The recurrence and initial values for $a$ hold. The proposed modulus fails at $(h,k)=(3,2)$ and the recurrence for $b$ fails at $(2,2)$. The corrected modulus is $(h(k+1)+1)(k+1)$, and the first differences of $b$ have period $h(k+1)^2$.

## Proof

The main Lean files are listed in reading order.

- [KimberlingGeneral](sequences/KimberlingGeneral.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://cs.uwaterloo.ca/journals/JIS/VOL24/Kimberling/kimb23.pdf#page=8)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
