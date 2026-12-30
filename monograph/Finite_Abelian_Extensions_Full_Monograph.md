# Finite Abelian Extensions: From Obstruction Classes to Constructive Group Reconstruction

*Smith Normal Forms, Torsion Filtrations, Connecting Homomorphisms, 2-Cocycles, and Explicit Coordinate Isomorphisms*

**Manuscript status:** Expanded technical monograph draft with full central-example proofs, general extension framework, detailed Smith and Snake Lemma calculations, and reproducibility record. General higher-exponent orbit classification remains open.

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



# Part II. Detailed proofs and constructive methods

## 10. Exact sequences, equivalence, and the classification question

**Definition 10.1 (Abelian extension).** An extension of an abelian group $B$ by an abelian group $K$ is a short exact sequence of abelian groups

$$0\to K\xrightarrow{\iota}A\xrightarrow{\pi}B\to0.$$

Two extensions with fixed endpoints are equivalent when there is an isomorphism between the middle groups commuting with both the inclusion and projection maps and acting as the identity on the specified endpoint groups. This is a stronger condition than $A\cong A'$ as abstract groups. A *split extension* has a homomorphic right inverse $s$ to $\pi$. For abelian groups, splitting implies $A\cong K\oplus B$, with the isomorphism compatible with the specified inclusion and projection [3, 4].

**Proposition 10.2.** If $s:B\to A$ is a homomorphic section, then $F:K\oplus B\to A$, $F(k,b)=\iota(k)+s(b)$, is an isomorphism.

*Proof.* The map is a homomorphism because $A$ is abelian. If $F(k,b)=0$, applying $\pi$ gives $b=0$, then injectivity of $\iota$ gives $k=0$. For $a\in A$, let $b=\pi(a)$. The difference $a-s(b)$ belongs to $\ker\pi=\operatorname{im}\iota$, hence $a=F(k,b)$ for some $k$. $\square$

**Warning.** A set-theoretic section exists for any surjection of sets, but need not respect addition. Its defect is the source of the cocycle used later.

## 11. Deriving $\operatorname{Ext}^1$ for cyclic quotients

For $m\ge1$, use the free resolution

$$0\longrightarrow\mathbb Z\xrightarrow{\times m}\mathbb Z\longrightarrow C_m\longrightarrow0.$$

Applying $\operatorname{Hom}_{\mathbb Z}(-,K)$ gives the cochain map $K\xrightarrow{\times m}K$. Its first cohomology is its cokernel, so

$$\operatorname{Ext}^1_{\mathbb Z}(C_m,K)\cong K/mK.$$

This agrees with the lift construction. If $e$ generates $C_m$ and $x\in A$ lifts $e$, then $mx=\iota(k)$ for a unique $k\in K$. Replacing $x$ by $x+\iota(t)$ changes $k$ to $k+mt$. The class $[k]\in K/mK$ is therefore intrinsic to the extension and chosen quotient generator. It vanishes precisely when a lift can be adjusted to satisfy $mx'=0$.

For $C_m$ and $C_n$, multiplication by $m$ on $C_n$ has image of size $n/\gcd(m,n)$; hence

$$C_n/mC_n\cong C_{\gcd(m,n)}.$$

The direct-sum rule for $\operatorname{Ext}^1$ on finite direct sums now gives the mixed-exponent formula. In particular, for our endpoints,

$$\operatorname{Ext}^1(C_4\oplus C_2,C_8\oplus C_2)\cong (C_4\oplus C_2)\oplus(C_2\oplus C_2)\cong C_4\oplus C_2^3.$$

There are $4\cdot2^3=32$ endpoint-fixed extension classes. This count is **not** the number of isomorphism types of middle groups. The chosen example has obstruction $((2,1),(0,0))$; changing the $C_8$ coefficient from $2$ to $1$ changes the Smith form and can change the middle-group exponent.

## 12. Canonical binary obstruction matrices for elementary quotients

Suppose $B=C_2^n$ and $K=\bigoplus_{j=1}^d C_{2^j}^{a_j}$. Set $N=\sum_j a_j$. Since $K/2K\cong C_2^N$, a fixed-endpoint extension class can be represented by an $N\times n$ binary matrix $M$. Order its row blocks $M_d,M_{d-1},\dots,M_1$ from highest to lowest kernel exponent.

A kernel automorphism induces a block-lower-triangular transformation on $K/2K$ with invertible diagonal blocks; quotient automorphisms act on the right by $GL(n,2)$. The triangular restriction reflects the fact that maps from a lower-order cyclic factor to a higher-order factor have even image and hence vanish in the higher factor modulo two. Conversely, the permitted lower blocks lift to kernel homomorphisms, and invertible diagonal reductions lift to automorphisms.

Define

$$R_j=\operatorname{rank}\begin{pmatrix}M_d\\M_{d-1}\\\vdots\\M_j\end{pmatrix},\qquad R_{d+1}=0,\qquad s_j=R_j-R_{j+1}.$$

**Theorem 12.1 (Flag-rank canonical form).** Two obstruction matrices are in the same orbit under the induced kernel automorphisms and quotient automorphisms if and only if their sequences $(s_d,\dots,s_1)$ agree. The admissible sequences satisfy $0\le s_j\le a_j$ and $\sum_j s_j\le n$.

*Proof.* Work from the top row block downward. Invertible operations in $M_d$ and quotient-column operations put $s_d$ pivots into an identity block. Lower-block additions clear all entries beneath those pivots. On the remaining columns, the next block contributes $s_{d-1}=R_{d-1}-R_d$ independent pivots. Continue by induction. The result is a matrix with disjoint identity blocks of sizes $s_d,\dots,s_1$. The cumulative ranks are invariant under the block-triangular row action and invertible column action, proving uniqueness of the orbit labels. $\square$

For the canonical obstruction, each pivot at kernel level $j$ combines a $C_{2^j}$ kernel generator with a $C_2$ quotient lift to give a $C_{2^{j+1}}$ factor. Thus, setting $S=\sum_j s_j$,

$$A\cong C_{2^{d+1}}^{s_d}\oplus\bigoplus_{j=2}^d C_{2^j}^{a_j-s_j+s_{j-1}}\oplus C_2^{a_1+n-S-s_1}.$$

This theorem assumes **abelian** middle groups and **elementary** quotient. For arbitrary higher-exponent quotients, the obstruction entries live in different cyclic rings and this rank theorem is not a complete classification.

## 13. Integer presentations and the Smith algorithm

Let $R$ be a full-rank integer relation matrix with rows expressing relations in the free abelian group on the chosen generators. Three elementary integer row operations are permitted: swapping two rows, multiplying a row by $-1$, and adding an integer multiple of one row to another. Corresponding column operations change the free generator basis. All are invertible over $\mathbb Z$, with determinant $\pm1$ [1, 2].

The Smith algorithm repeatedly uses the Euclidean algorithm to obtain a pivot dividing the other entries in its row and column, clears that row and column, and recurses. If a pivot fails to divide an entry in the remaining submatrix, further row and column combinations decrease it. The resulting diagonal entries can be normalized to satisfy $d_i\mid d_{i+1}$.

For the principal matrix, one valid reduction is summarized by the following **ordered** operations (indices start at one):

1. $R_1\leftrightarrow R_3$.
2. $C_1\leftrightarrow C_2$.
3. $R_1\leftarrow-R_1$.
4. $R_2\leftarrow R_2-2R_1$.
5. $C_2\leftarrow C_2-2C_1$.
6. $C_3\leftarrow C_3+4C_1$.
7. $R_2\leftrightarrow R_4$.
8. $C_2\leftrightarrow C_4$.
9. $C_4\leftarrow C_4+2C_2$.
10. $R_3\leftrightarrow R_4$.
11. $C_3\leftrightarrow C_4$.
12. $R_3\leftarrow-R_3$.
13. $R_4\leftarrow R_4-2R_3$.
14. $C_4\leftarrow C_4+2C_3$.

The accumulated matrices $U,V$ are displayed in §3 and satisfy $URV=\operatorname{diag}(1,2,4,16)$. This is a stronger certificate than simply listing the invariant factors, because it can be verified by integer matrix multiplication.

The inverses, useful for reconstructing the original presentation, are

$$U^{-1}=\begin{pmatrix}0&0&2&1\\2&0&-1&0\\-1&0&0&0\\0&1&0&0\end{pmatrix},\quad V^{-1}=\begin{pmatrix}2&1&-4&0\\-2&0&0&1\\1&0&-2&0\\0&0&1&0\end{pmatrix}.$$

In particular $R=U^{-1}DV^{-1}$. The first diagonal factor $1$ is trivial, leaving exactly $C_2\oplus C_4\oplus C_{16}$.

## 14. Coordinate-level exactness audit

For $K=C_8\oplus C_2$, $A=C_2\oplus C_4\oplus C_{16}$, and $B=C_4\oplus C_2$, the maps are

$$\iota(r,s)=(0,r-2s,2r),\qquad\pi(a,b,c)=(2b+c,a).$$

All coordinates are reduced in their target groups. Their representative independence follows because $r\mapsto r+8$ changes the second and third coordinates of $\iota$ by $8,16$; $s\mapsto s+2$ changes the second by $-4$. Likewise $b\mapsto b+4$ changes the first output of $\pi$ by $8$, and $c\mapsto c+16$ changes it by $16$.

The kernel equations for $\iota$ are $2r\equiv0\pmod{16}$ and $r-2s\equiv0\pmod4$, giving $r\equiv0\pmod8$ and $s\equiv0\pmod2$. For $\pi$, every $(p,q)$ is the image of $(q,0,\widehat p)$. The composite is $(4r-4s,0)=0$.

For a constructive proof of $\ker\pi\subseteq\operatorname{im}\iota$, let $(a,b,c)$ satisfy $a=0$ and $2b+c\equiv0\pmod4$. Then $c$ is even. Set $r=c/2\pmod8$ and $s=(r-b)/2\pmod2$. The latter is integral because $r\equiv b\pmod2$. One obtains $\iota(r,s)=(0,b,c)$. This proves exactness without relying on cardinality alone.

## 15. Six-term Snake Lemma audit with coordinate moduli

The groups in the multiplication-by-four sequence are:

| Term | Coordinate description | Cardinality |
|---|---|---:|
| $K[4]$ | $(2m,s)$, $m\in C_4,s\in C_2$; ambient moduli $(8,2)$ | 8 |
| $A[4]$ | $(a,b,4t)$, $a\in C_2,b,t\in C_4$; ambient moduli $(2,4,16)$ | 32 |
| $B[4]$ | $C_4\oplus C_2$ | 8 |
| $K/4K$ | $C_4\oplus C_2$ | 8 |
| $A/4A$ | $C_2\oplus C_4\oplus C_4$ | 32 |
| $B/4B$ | $C_4\oplus C_2$ | 8 |

At $K[4]$, injectivity of $\iota$ gives zero kernel. At $A[4]$, the kernel of the restricted projection is $\{(0,2j,4t):j\in C_2,t\in C_4\}$; choosing $m=t$ and $s\equiv t-j\pmod2$ gives a preimage $(2m,s)$ under $\iota$. At $B[4]$, $\ker\delta_4=\{(2j,s)\}$, exactly the image of $(a,b,4t)\mapsto(2b,a)$.

At $K/4K$, the induced inclusion is $\bar\iota(r,s)=(0,r-2s,2r\bmod4)$. Its kernel is $\{(0,0),(2,1)\}=\operatorname{im}\delta_4$. At $A/4A$, the induced projection is $\bar\pi(a,b,c)=(2b+c,a)$ with $c\bmod4$. Its kernel is $\{(0,b,-2b):b\in C_4\}$. Each such element equals $\bar\iota(b,0)$, since $2b\equiv-2b\pmod4$. Finally $\bar\pi$ is onto, as $(p,q)=\bar\pi(q,0,p)$. Hence every image equals the next kernel.

## 16. Cocycle normalization, section changes, and sign conventions

For a section $\sigma:B\to A$ with $\sigma(0)=0$, define the **positive defect** by

$$\iota(f(b,b'))=\sigma(b)+\sigma(b')-\sigma(b+b').$$

Associativity in $A$ implies $f(a,b)+f(a+b,c)=f(b,c)+f(a,b+c)$. The twisted addition is $(k,b)+_f(k',b')=(k+k'+f(b,b'),b+b')$. These conventions are mutually consistent: the reconstruction map $(k,b)\mapsto\iota(k)+\sigma(b)$ is additive.

For any normalized function $h:B\to K$, let $\sigma_h(b)=\sigma(b)+\iota(h(b))$. Then

$$f_h=f+\delta h,\qquad\delta h(b,b')=h(b)+h(b')-h(b+b').$$

The coordinate change from the $f$-twisted product to the $f_h$-twisted product is

$$T(k,b)=(k-h(b),b),$$

because $\iota(k-h(b))+\sigma_h(b)=\iota(k)+\sigma(b)$. The inverse change uses $+h(b)$. This is the precise sign convention used throughout.

For example $h(p,q)=(\widehat p,0)$ gives $\delta h=\gamma(4,0)$ and $f_h=\gamma(6,1)$ in $C_8\oplus C_2$. Both cocycles represent the same extension class.

## 17. A direct proof of the twisted-product group axioms

The underlying set contains $8\cdot2\cdot4\cdot2=128$ elements. Closure follows from reducing each coordinate modulo its cyclic order. The carry is a function of residue classes because canonical representatives are chosen before taking the floor. The identity is $(0,0;0,0)$, since adding zero creates no carry.

Let $\epsilon(p)=0$ for $p=0$ and $1$ otherwise. Because $\gamma(p,-p)=\epsilon(p)$, a two-sided inverse of $(r,s;p,q)$ is $(-r-2\epsilon,-s-\epsilon;-p,q)$, with the usual modular reductions. Symmetry of $\gamma$ proves commutativity.

For associativity, let $a,b,c\in\{0,1,2,3\}$ represent three $C_4$ coordinates. Writing $a+b=4\gamma_1+t$, then $t+c=4\gamma_2+w$, shows $\gamma_1+\gamma_2=\lfloor(a+b+c)/4\rfloor$. Grouping $b+c$ first yields the same integer. Hence both parenthesizations have identical total carry, establishing associativity directly, independently of Smith form.

## 18. Explicit inverse and independent cyclic generators

The forward map $\Phi(r,s;p,q)=(q,r-2s,2r+\widehat p)$ is additive: the carry $+2\gamma$ cancels with $-2\gamma$ in its middle coordinate and $+4\gamma$ cancels with the quotient representative change $-4\gamma$ in its final coordinate.

For the inverse, let $(a,b,c)\in C_2\oplus C_4\oplus C_{16}$ and put $p=(2b+c)\bmod4$. The congruence $c-\widehat p\equiv-2b\pmod4$ ensures the fractions

$$r=(c-\widehat p)/2\pmod8,\qquad s=(c-\widehat p-2b)/4\pmod2$$

are integers. Substitution gives $r-2s\equiv b\pmod4$ and $2r+\widehat p\equiv c\pmod{16}$. Conversely, starting with twisted coordinates and applying $\Phi$ followed by these formulas recovers $p,q,r,s$ in their respective cyclic groups. Thus $\Psi=\Phi^{-1}$.

The three generators $(0,0;0,1)$, $(7,1;2,0)$, $(0,0;1,0)$ map to the standard basis of $C_2\oplus C_4\oplus C_{16}$. Hence they are independent and span all 128 elements. In original presentation coordinates they are $y-2u$, $u-2x$, and $x$. **The original lift $y$ is not the adjusted order-two lift**: in twisted coordinates $y=(2,0;0,1)$, whereas $y-2u=(0,0;0,1)$.

## 19. Computational reproducibility and evidence boundaries

The finite checks recorded in §8 are exhaustive over the stated 128-element set. The associativity test enumerates all $128^3$ triples; commutativity enumerates all $128^2$ pairs; the identity and inverse tests check both sides for every element. The order-count test repeatedly adds each element until it returns to zero. An inverse-reconstruction test evaluates $\Phi\Psi$ on all canonical elements of $A$.

These results can detect errors in the finite operation or coordinate formulas. They do not certify arbitrary group extensions, validate a proposed physical interpretation, or establish that the endpoint-orbit problem for general higher-exponent quotients is solved. The manuscript's theoretical claims are supported by proofs, while the finite instance is additionally supported by executable checks.

## 20. Synthesis and future work

A practical constructive workflow is: (1) fix endpoint decompositions; (2) compute the cyclic obstruction classes in $K/mK$; (3) assemble an integer presentation; (4) compute Smith form while retaining unimodular matrices; (5) recover exact-sequence maps; (6) test splitting; (7) choose a normalized section and derive a cocycle; (8) reconstruct a twisted product; (9) prove a coordinate isomorphism; (10) perform finite exhaustive checks where feasible.

For arbitrary finite abelian groups, primary decomposition separates distinct prime-power components. A more difficult problem is a canonical classification of extension classes under simultaneous endpoint automorphisms when the quotient contains several exponent levels. The present monograph gives the obstruction modules and a Smith-based constructive procedure, but does not assert a complete orbit normal form in that generality.

## 21. Conclusion

Finite abelian extension theory becomes particularly transparent when abstract classification and explicit reconstruction are pursued together. The extension class identifies the obstruction to splitting. The integer presentation records relations. Smith normal form gives invariant factors and unimodular changes of generators. The Snake Lemma detects failures of relation-preserving lifts. A section defect gives a $2$-cocycle, and its twisted product reconstructs the middle group. Finally, explicit mutually inverse coordinate maps certify that the different descriptions are equivalent.

For the central example, the result is a complete short exact sequence with a nonsplit obstruction, a verified presentation, a normalized carry cocycle, and a group law isomorphic to $C_2\oplus C_4\oplus C_{16}$. The general mathematical ingredients are classical [1–5]; the value of this treatment is their integrated, concrete, checkable realization.

Future work includes systematic orbit classification under endpoint automorphisms for higher-exponent kernels and quotients, odd-prime analogues, and a reusable program producing extension, Smith, and cocycle certificates from arbitrary finite abelian presentations.

> **Classification identifies the structure. Construction exhibits it. Verification makes the exhibition accountable.**

# Appendix A. Independent arithmetic checks

- $\det R=128$, matching $|K||B|=16\cdot8$.
- $\det U=\det V=-1$; therefore the displayed Smith certificate is unimodular.
- $|G[2]|=2^{1+1+1}=8$, giving seven elements of exact order two.
- $|G[4]|=2^{1+2+2}=32$, giving 24 elements of exact order four.
- $|G[8]|=2^{1+2+3}=64$, giving 32 elements of exact order eight.
- $|G[16]|=128$, giving 64 elements of exact order sixteen.
- The original lift $y=(2,0;0,1)$ has order four, while $y-2u=(0,0;0,1)$ has order two.

# Appendix B. Notation and citation policy

- $G[m]$ denotes the subgroup annihilated by $m$; $G/mG$ denotes a quotient. These are not interchangeable coordinate systems.
- A bar or hat over a quotient coordinate denotes the standard integer representative used in carry calculations.
- External references [1–6] support classical structure theorems, Smith reduction, group extensions, and the Snake Lemma. The explicit 128-element example, its matrices, and computational counts are internal derivations and tests.
- Statements about arbitrary higher-exponent endpoint-automorphism orbits are designated as open development rather than established classification results.



## References

1. W. Holzmann, *Classification of Finitely Generated Abelian Groups*, University of Lethbridge notes. https://www.cs.uleth.ca/~holzmann/notes/abelian.pdf
2. D. Perkinson, *Outline of General Smith Normal Form Algorithm*, Reed College Math 332 lecture notes. https://people.reed.edu/~davidp/332/lectures/13lecture.pdf
3. K. S. Brown, *Cohomology of Groups*, Graduate Texts in Mathematics 87, Springer, 1982, especially Chapters III–IV. https://link.springer.com/book/10.1007/978-1-4684-9327-6
4. J. J. Rotman, *An Introduction to the Theory of Groups*, Springer, 1995, Chapter 7, “Extensions and Cohomology.” https://link.springer.com/content/pdf/10.1007/978-1-4612-4176-8_7.pdf
5. E. W. Weisstein, M. Barile, and C. Stover, “Snake Lemma,” *Wolfram MathWorld*. https://mathworld.wolfram.com/SnakeLemma.html
6. *Ext Groups in Homotopy Type Theory*, arXiv:2305.09639 (supplementary modern treatment). https://arxiv.org/pdf/2305.09639v1

## Appendix C. Further expansion plan

This expanded monograph draft is not yet the originally proposed 50–65-page typeset edition. A longer edition can expand the proofs of torsion-filtration canonical forms, the full sequence of Smith elementary operations, the six-term Snake Lemma coordinate checks, and annotated computational listings. The complete high-exponent endpoint-automorphism orbit problem remains outside the established claims of this draft.
