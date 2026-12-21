# SuperCollision Quantum Security of Balanced Feistel Networks

**[Read the paper (PDF, 74 pages)](main.pdf)**

Chongxu Ren · Joint work with two coauthors who remain anonymous in this version.

## Results

How many adaptive quantum queries distinguish a balanced Feistel network from a uniform random permutation? We study $2n$-bit blocks with independent, uniformly random private round functions on $n$-bit words.

| Rounds | Oracle access | Advantage after $q$ queries | Queries for constant advantage |
| --- | --- | --- | --- |
| Five | Forward (Q2-CPA) | $O(q/2^{n/2}+q^{5/2}/2^n)$ | $\Omega(2^{2n/5})$ |
| Six | Coherent forward and inverse (Q2-CCA) | $O(q/2^{n/2})$ | $\Omega(2^{n/2})$ |

Both proofs use a geometric comparison on partial permutations. The comparison keeps track of interference between paths that share round-function entries. In five rounds, we average compatible path assignments in the Walsh basis. In six rounds, we use the two middle addresses to recover paths in either direction.

## PDF fingerprint

SHA-256 of [main.pdf](main.pdf)

```text
9a2b2c4fabe59d135414ab304cb30de907f3021447ffccd978a2e2e8e4ecab9f
```
