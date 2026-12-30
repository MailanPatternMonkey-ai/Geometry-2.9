# Finite Abelian Extensions: From Obstruction Classes to Constructive Group Reconstruction

*Smith Normal Forms, Torsion Filtrations, Connecting Homomorphisms, 2-Cocycles, and Explicit Coordinate Isomorphisms*

**Manuscript status:** Consolidated mathematical draft. The principal example and its certificates are developed below; broad endpoint-orbit classification is identified as further work, not claimed as completed.

## Abstract

This monograph presents a constructive treatment of finite abelian group extensions, connecting extension classes, Smith normal form, homological obstructions, and group cohomology. A nonsplit extension of $C_4\oplus C_2$ by $C_8\oplus C_2$ serves as a continuous worked example, yielding a middle group isomorphic to $C_2\oplus C_4\oplus C_{16}$. Explicit kernel embeddings, quotient projections, connecting homomorphisms, normalized $2$-cocycles, and mutually inverse coordinate isomorphisms establish the relationships among these representations. Algebraic proofs are supplemented by exhaustive computational verification of the resulting 128-element group. The work provides a reproducible framework linking abstract classification, constructive reconstruction, and mathematical verification.

**Keywords:** Finite abelian groups; group extensions; $\operatorname{Ext}^1$; Smith normal form; short exact sequences; splitting obstructions; Snake Lemma; group cohomology; $2$-cocycles; twisted products; constructive algebra; computational verification.

## 1. Introduction

The fundamental theorem of finite abelian groups describes every finite abelian group as a direct sum of cyclic prime-power groups [1, 2]. An extension asks for more: given $K$ and $B$, determine the structure of a short exact sequence

$$0\longrightarrow K\xrightarrow{\iota}A\xrightarrow{\pi}B\longrightarrow0.$$

Here $\iota$ is injective, $\pi$ is surjective, and $\operatorname{im}\iota=\ker\pi$. Abstract isomorphism of the middle groups is not the same as equivalence of extensions with fixed endpoint identifications [3, 4]. The extension splits if a homomorphism $\sigma:B\to A$ satisfies $\pi\sigma=\operatorname{id}_B$ [3].

For a cyclic quotient, a generator lift $x$ produces the obstruction $mx\bmod mK$ and the standard formula

$$\operatorname{Ext}^1_{\mathbb Z}(C_m,K)\cong K/mK.$$

For finite abelian $2$-groups $K=\bigoplus_i C_{2^i}^{a_i}$ and $B=\bigoplus_j C_{2^j}^{b_j}$, additivity yields

$$\operatorname{Ext}^1_{\mathbb Z}(B,K)\cong\bigoplus_{i,j}C_{2^{\min(i,j)}}^{a_i b_j}.$$

This classifies endpoint-fixed abelian extension classes, but does not alone supply the invariant factors of each middle group. Integer presentations and Smith normal form provide the constructive bridge [1, 2]. The Snake Lemma and second cohomology provide complementary descriptions of liftability and section defects [3, 5].

The central example below is an explicit, nonsplit extension of order 128. Its matrices, maps, cocycle, cyclic generators, and finite checks are given so that the main construction can be independently reproduced.

## 2. General framework and conventions

Write $C_n=\mathbb Z/n\mathbb Z$ and use additive notation. A finite abelian extension with cyclic kernel generators $u_i$ of orders $m_i$ and quotient-generator lifts $x_j$ of quotient orders $n_j$ can be presented by

$$m_i u_i=0,\qquad n_jx_j=\sum_i M_{ij}u_i.$$

With rows as relations and columns as generators, the integer relation matrix is

$$R=\begin{pmatrix}D_K&0\\-M^{\mathsf T}&D_B\end{pmatrix}.$$

Unimodular matrices $U,V$ give $URV=D$ in Smith normal form. The nontrivial diagonal entries of $D$ are the invariant factors of the presented abelian group [1, 2]. The matrices must be retained if explicit changes of generators are needed.

For elementary quotient $C_2^n$, obstruction classes can be recorded in a binary matrix, with block structure respecting the kernel's exponent filtration. For higher-exponent quotients, coefficients belong to cyclic groups of varying $2$-power moduli; binary rank alone is insufficient. A general orbit classification under all endpoint automorphisms is not asserted here.

## 3. The mixed-exponent presentation

Set $K=C_8\oplus C_2$, with generators $u,v$, and $B=C_4\oplus C_2$, with lifts $x,y$. Impose

$$8u=0,\quad2v=0,\quad4x=2u+v,\quad2y=4u.$$

The relation matrix is

$$R=\begin{pmatrix}8&0&0&0\\0&2&0&0\\-2&-1&4&0\\-4&0&0&2\end{pmatrix}.$$

One explicit Smith certificate is

$$U=\begin{pmatrix}0&0&-1&0\\0&0&0&1\\0&-1&-2&0\\1&2&4&0\end{pmatrix},\qquad V=\begin{pmatrix}0&0&1&2\\1&0&-2&0\\0&0&0&1\\0&1&2&4\end{pmatrix}.$$

Both have determinant $-1$, and direct multiplication yields

$$URV=\operatorname{diag}(1,2,4,16).$$

Therefore

$$\boxed{A\cong C_2\oplus C_4\oplus C_{16}}.$$

The independent generators are

$$g_2=y-2u,\qquad g_4=u-2x,\qquad g_{16}=x,$$

with respective exact orders $2,4,16$. Conversely,

$$u=g_4+2g_{16},\quad v=2g_4,\quad x=g_{16},\quad y=g_2+2g_4+4g_{16}.$$

Substitution reduces the four original relations to $2g_2=0$, $4g_4=0$, and $16g_{16}=0$, with no further cross-relations.

## 4. Explicit short exact sequence and nonsplitting

Use Smith coordinates $(a,b,c)$ with moduli $(2,4,16)$ and kernel coordinates $(r,s)$ with moduli $(8,2)$. Define

$$\iota(r,s)=(0,r-2s\bmod4,2r\bmod16),$$

$$\pi(a,b,c)=(2b+c\bmod4,a\bmod2).$$

These are well-defined additive maps. If $\iota(r,s)=0$, then $2r=0\pmod{16}$ forces $r=0\pmod8$, and then $r-2s=0\pmod4$ forces $s=0\pmod2$. Thus $\iota$ is injective. Direct substitution gives $\pi\iota=0$. Every $(p,q)\in B$ has a preimage $(q,0,\widehat p)$, so $\pi$ is surjective. Since $|K|=16$ and $|A|/|B|=128/8=16$, $\operatorname{im}\iota=\ker\pi$.

The sequence is nevertheless nonsplit. Any lift $z=(a,b,c)$ of $(1,0)\in C_4\oplus C_2$ has $a=0$ and $2b+c=1\pmod4$, so $c$ is odd. If $4z=0$, then $4c=0\pmod{16}$, requiring $c=0\pmod4$, a contradiction. Equivalently, the cyclic-generator obstruction is

$$[4x]=[2u+v]=(2,1)\ne0\quad\text{in }K/4K\cong C_4\oplus C_2.$$

The second quotient-generator obstruction vanishes: $[2y]=[4u]=0$ in $K/2K$. The adjusted lift $y-2u$ has order two.

## 5. Multiplication-by-four and the Snake Lemma

Applying multiplication by four vertically to the original short exact sequence gives the Snake Lemma exact sequence [5]:

$$0\to K[4]\to A[4]\to B[4]\xrightarrow{\delta_4}K/4K\to A/4A\to B/4B\to0.$$

For a quotient element $b$ killed by four, $\delta_4(b)=[4\widetilde b]$, independent of the lift. In the example,

$$\delta_4(p,q)=(2p\bmod4,p\bmod2).$$

Its kernel is the four-element subgroup $\{(0,0),(2,0),(0,1),(2,1)\}$, exactly the image of $A[4]\to B[4]$. Its image is $\{(0,0),(2,1)\}$, exactly the kernel of $K/4K\to A/4A$. The other exactness equalities follow from the explicit induced maps and the injectivity and surjectivity established above.

## 6. Section, cocycle, and twisted product

Choose the set-theoretic section

$$\sigma(p,q)=(q,0,\widehat p),\qquad \widehat p\in\{0,1,2,3\}.$$

It satisfies $\pi\sigma=\operatorname{id}_B$, but it is not additive. Its defect is

$$\sigma(b)+\sigma(b')-\sigma(b+b')=(0,0,4\gamma),$$

where $\gamma=\lfloor(\widehat p+\widehat p')/4\rfloor$. Since $\iota(2,1)=(0,0,4)$, the normalized cocycle is

$$f((p,q),(p',q'))=\gamma(2,1).$$

The carry identity

$$\gamma(p,p')+\gamma(p+p'\bmod4,p'')=\gamma(p',p'')+\gamma(p,p'+p''\bmod4)$$

proves the $2$-cocycle condition. The standard extension-cocycle correspondence is discussed in [3, 4].

Define $G=K\times B$ as a set, with moduli $(8,2;4,2)$ and twisted operation

$$\boxed{(r,s;p,q)\star(r',s';p',q')=(r+r'+2\gamma\bmod8,\ s+s'+\gamma\bmod2;\ p+p'\bmod4,\ q+q'\bmod2).}$$

Canonical representatives for $p,p'$ are essential when calculating $\gamma$. The carry identity gives associativity; symmetry gives commutativity. The identity is $(0,0;0,0)$. With $\epsilon(p)=0$ for $p=0$ and $1$ otherwise, the inverse is

$$(r,s;p,q)^{-1}=(-r-2\epsilon\bmod8,-s-\epsilon\bmod2;-p\bmod4,q).$$

Changing the section by $h:B\to K$ changes $f$ by the coboundary $\delta h(b,b')=h(b)+h(b')-h(b+b')$; the corresponding twisted products are isomorphic via $(k,b)\mapsto(k-h(b),b)$.

## 7. Explicit Smith-coordinate isomorphism

Define

$$\boxed{\Phi(r,s;p,q)=(q\bmod2,r-2s\bmod4,2r+\widehat p\bmod16).}$$

For a twisted sum, the kernel carry contributes $+2\gamma$ to the first kernel coordinate and $+\gamma$ to the second; reduction of $p+p'$ contributes $-4\gamma$ to its canonical representative. Consequently these terms cancel and $\Phi(g\star h)=\Phi(g)+\Phi(h)$.

The inverse $\Psi=\Phi^{-1}$ is explicit. Given $(a,b,c)$, choose integer representatives and put

$$p=(2b+c)\bmod4,\qquad \widehat p\in\{0,1,2,3\},$$

$$\boxed{\Psi(a,b,c)=\left(\frac{c-\widehat p}{2}\bmod8,\frac{c-\widehat p-2b}{4}\bmod2;\ p,a\bmod2\right).}$$

The numerator $c-\widehat p$ is even and $c-\widehat p-2b$ is divisible by four. Changing $b$ by four or $c$ by sixteen changes the first two output coordinates only by multiples of eight or two, respectively. Direct substitution proves $\Phi\Psi=\operatorname{id}_A$ and $\Psi\Phi=\operatorname{id}_G$.

The standard basis of $C_2\oplus C_4\oplus C_{16}$ corresponds to

$$g_2=(0,0;0,1),\quad g_4=(7,1;2,0),\quad g_{16}=(0,0;1,0).$$

Their exact orders are $2,4,16$, and they generate an internal direct sum.

## 8. Finite computational certificates

Exhaustive computations previously performed on the 128-element coordinate set gave:

| Test | Cases | Failures |
|---|---:|---:|
| Associativity | 2,097,152 ordered triples | 0 |
| Left and right identity | 256 checks | 0 |
| Left and right inverses | 256 checks | 0 |
| Commutativity | 16,384 ordered pairs | 0 |
| Canonical inverse reconstruction | 128 inputs | 0 |

The exact element-order distribution is

| Order | 1 | 2 | 4 | 8 | 16 |
|---|---:|---:|---:|---:|---:|
| Count | 1 | 7 | 24 | 32 | 64 |

These counts also follow algebraically from $|G[2^k]|=2^{\min(k,1)+\min(k,2)+\min(k,4)}$. The computations verify this particular finite construction; they are not substitutes for the general proofs.

## 9. Conclusion

Finite abelian extension theory becomes particularly transparent when abstract classification and explicit reconstruction are pursued together. The extension class identifies the obstruction to splitting. The integer presentation records relations. Smith normal form gives invariant factors and unimodular changes of generators. The Snake Lemma detects failures of relation-preserving lifts. A section defect gives a $2$-cocycle, and its twisted product reconstructs the middle group. Finally, explicit mutually inverse coordinate maps certify that the different descriptions are equivalent.

For the central example, the result is a complete short exact sequence with a nonsplit obstruction, a verified presentation, a normalized carry cocycle, and a group law isomorphic to $C_2\oplus C_4\oplus C_{16}$. The general mathematical ingredients are classical [1–5]; the value of this treatment is their integrated, concrete, checkable realization.

Future work includes systematic orbit classification under endpoint automorphisms for higher-exponent kernels and quotients, odd-prime analogues, and a reusable program producing extension, Smith, and cocycle certificates from arbitrary finite abelian presentations.

> **Classification identifies the structure. Construction exhibits it. Verification makes the exhibition accountable.**

## References

1. W. Holzmann, *Classification of Finitely Generated Abelian Groups*, University of Lethbridge notes. https://www.cs.uleth.ca/~holzmann/notes/abelian.pdf
2. D. Perkinson, *Outline of General Smith Normal Form Algorithm*, Reed College Math 332 lecture notes. https://people.reed.edu/~davidp/332/lectures/13lecture.pdf
3. K. S. Brown, *Cohomology of Groups*, Graduate Texts in Mathematics 87, Springer, 1982, especially Chapters III–IV. https://link.springer.com/book/10.1007/978-1-4684-9327-6
4. J. J. Rotman, *An Introduction to the Theory of Groups*, Springer, 1995, Chapter 7, “Extensions and Cohomology.” https://link.springer.com/content/pdf/10.1007/978-1-4612-4176-8_7.pdf
5. E. W. Weisstein, M. Barile, and C. Stover, “Snake Lemma,” *Wolfram MathWorld*. https://mathworld.wolfram.com/SnakeLemma.html
6. *Ext Groups in Homotopy Type Theory*, arXiv:2305.09639 (supplementary modern treatment). https://arxiv.org/pdf/2305.09639v1

## Appendix: Expansion plan

This is a consolidated manuscript draft, not a claim that the proposed 50–65-page monograph has been fully written. A longer edition can expand the proofs of torsion-filtration canonical forms, the full sequence of Smith elementary operations, the six-term Snake Lemma coordinate checks, and annotated computational listings. The complete high-exponent endpoint-automorphism orbit problem remains outside the established claims of this draft.
