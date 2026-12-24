# Weisstein’s conjecture on the orientable genus of path complements

## Original statement

Let $G_n$ have vertices $1,\ldots,n$, with $i$ and $j$ adjacent exactly when $|i-j|>1$. Thus $G_n$ is obtained from $K_n$ by deleting the edges of a spanning path. Write $a(n)$ for the least genus of a closed connected orientable surface in which $G_n$ embeds without crossings. Put $B(n)=\left\lceil\frac{n^2-9n+14}{12}\right\rceil$.

Is $a(10)=3$, with $a(n)=B(n)$ for every integer $n\ge8$ other than $10$?

## Source or original work

Eric W. Weisstein entered the conjecture in revision twenty on July 25, 2026. Open Math Agents credits max-otc for its Lean statement. L-sky’s work in Open Math Agents pull request 302905 establishes genus three at order ten. From order eight it attains the Euler bound for residues zero, four, five, eight and nine modulo twelve, and for orders twelve times a positive integer plus one when that integer is not divisible by three. The reduction still needs the third and fourth groups. The question retains Weisstein’s original range.

## Definitions and assumptions

Use the ordinary simple path on $n$ vertices. The surface is orientable, with genus $0$ for the sphere. The endpoints of the path are not joined by a further deleted edge.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The orientable genus of the complement of a path

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A393/A393289.seq

Paper 6b2b079c5291bc5a93a92ecc / 5 / root

SHA-256: 677ee2ceaf48176a1eb370dc4f5cce570401758eeb6b7d274ce8b5c79a0e7f82

OEIS A393289, revision 27, lines 3 to 5, genus of the path complement, conjecture and exceptional order

%N A393289 Genus of the n-path complement graph.
%C A393289 Known a(n) agree with the Euler lower bound ceil((n^2 - 9 n + 14)/12) except for n = 1, 7, 10.
%C A393289 It is conjectured that a(n) = ceiling((n^2 - 9*n + 14)/12) for all n >= 8 except a(10) = 3. - _Eric W. Weisstein_, Jul 25 2026
