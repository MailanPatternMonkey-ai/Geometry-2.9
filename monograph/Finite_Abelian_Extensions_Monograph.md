# Finite Abelian Extensions

*From obstruction classes to constructive group reconstruction*

**Technical monograph · Revised working copy · 27 December 2026**

## Abstract

An exact sequence can carry more information than the isomorphism type of its middle group. For kernel $C_8\oplus C_2$ and quotient $C_4\oplus C_2$, we compute 32 classes with fixed endpoints, 10 orbits under endpoint automorphisms and 8 middle-group types. Seven classes share the middle group $C_2\oplus C_4\oplus C_{16}$. Two restricted connecting maps distinguish their three orbits.

We construct one of these seven extensions in detail. A relation that prevents a homomorphic section reappears as a carry in the group law. A Smith certificate and two inverse coordinate maps identify the resulting group, and exhaustive checks cover all 128 elements, all ordered pairs and all ordered triples.

**Keywords** · Finite abelian groups, extension classes, Smith normal form, connecting maps, normalized cocycles, endpoint automorphisms.

## Part I · Construction and comparison

## 1. Three classification questions

Fix abelian groups $K$ and $B$ and a short exact sequence

$$
0\longrightarrow K\xrightarrow{\iota}A\xrightarrow{\pi}B\longrightarrow0.
$$

The map $\iota$ embeds the kernel, $\pi$ is onto, and $\operatorname{im}\iota=\ker\pi$. With the endpoints fixed, an equivalence must commute with both maps and act as the identity on $K$ and $B$. Allowing automorphisms of the endpoints gives a second classification. Forgetting both maps leaves only the abstract group $A$ [1–4]. Section 9 computes all three answers for the same endpoints.

The sequence **splits** if $\pi$ has a homomorphic right inverse. For $B=C_m$, lift its generator to $x\in A$ and write $mx=\iota(k)$. Replacing $x$ by $x+\iota(t)$ changes $k$ by $mt$. Thus $[k]\in K/mK$ is independent of the lift. Its vanishing is equivalent to the existence of a lift killed by $m$. In particular,

$$
\operatorname{Ext}^1_{\mathbb Z}(C_m,K)\cong K/mK.
$$

For $K=\bigoplus_i C_{2^i}^{a_i}$ and $B=\bigoplus_j C_{2^j}^{b_j}$, additivity gives

$$
\operatorname{Ext}^1_{\mathbb Z}(B,K)\cong\bigoplus_{i,j}C_{2^{\min(i,j)}}^{a_i b_j}.
$$

This describes the classes with fixed endpoints. To recover the structure of $A$ for a particular class, we now build its presentation.

## 2. From lifts to a relation matrix

Write $C_n=\mathbb Z/n\mathbb Z$ and use additive notation. Identify $K$ with its image when writing relations in $A$. Let $u_i$ be cyclic generators of $K$ of orders $m_i$, and choose lifts $x_j$ of the cyclic generators of $B$ of orders $n_j$. The $n_j$ refer to the quotient generators. Their lifts can have larger orders.

With $D_K=\operatorname{diag}(m_i)$ and $D_B=\operatorname{diag}(n_j)$, the relations and their matrix are

$$
m_i u_i=0,\qquad n_jx_j=\sum_i M_{ij}u_i,\qquad
R=\begin{pmatrix}D_K&0\\-M^{\mathsf T}&D_B\end{pmatrix}.
$$

Rows give relations. Each element reduces to a sum with lift coefficients in $[0,n_j)$ and kernel coefficients in $[0,m_i)$. Projecting to $B$ fixes the first set of coefficients. Injectivity of $\iota$ fixes the rest. This proves that the displayed relations suffice. Conversely, starting with this presentation, a combination of rows containing only kernel terms must have zero coefficient on every lift relation. The kernel embeds, and killing it leaves precisely $B$.

If $URV=D$ is a Smith reduction, the entries of $D$ greater than one give the invariant factors [1, 2]. An original **row** of coefficients $z$ has Smith coordinates $zV$. To see this, observe that right multiplication by $V$ takes the row lattice of $R$ onto that of $D$. The rows of $V^{-1}$ therefore express the Smith generators in the original basis.

## 3. One presentation, three cyclic factors

Set $K=C_8\oplus C_2$, with generators $u,v$, and $B=C_4\oplus C_2$, with lifts $x,y$. Impose

$$
8u=0,\quad2v=0,\quad4x=2u+v,\quad2y=4u.
$$

The relation matrix is

$$
R=\begin{pmatrix}8&0&0&0\\0&2&0&0\\-2&-1&4&0\\-4&0&0&2\end{pmatrix}.
$$

One explicit Smith certificate is

$$
U=\begin{pmatrix}0&0&-1&0\\0&0&0&1\\0&-1&-2&0\\1&2&4&0\end{pmatrix},\qquad V=\begin{pmatrix}0&0&1&2\\1&0&-2&0\\0&0&0&1\\0&1&2&4\end{pmatrix}.
$$

Both have determinant $-1$, and direct multiplication yields

$$
URV=\operatorname{diag}(1,2,4,16).
$$

Therefore

$$
\boxed{A\cong C_2\oplus C_4\oplus C_{16}}.
$$

The first Smith factor is trivial. Rows two through four of $V^{-1}$ give independent generators

$$
g_2=y-2u,\qquad g_4=u-2x,\qquad g_{16}=x,
$$

with respective exact orders $2,4,16$. Conversely,

$$
u=g_4+2g_{16},\quad v=2g_4,\quad x=g_{16},\quad y=g_2+2g_4+4g_{16}.
$$

Substitution reduces the four original relations to $2g_2=0$, $4g_4=0$, and $16g_{16}=0$, with no further cross-relations.

## 4. Explicit short exact sequence and nonsplitting

Use Smith coordinates $(a,b,c)$ with moduli $(2,4,16)$ and kernel coordinates $(r,s)$ with moduli $(8,2)$. Define

$$
\iota(r,s)=(0,r-2s,2r),\qquad\pi(a,b,c)=(2b+c,a).
$$

Write $\widehat p\in\{0,1,2,3\}$ for the least nonnegative representative of $p\in C_4$. Reduce each output coordinate in its target group. Both maps are additive. If $\iota(r,s)=0$, then $2r\equiv0\pmod{16}$ forces $r\equiv0\pmod8$, and then $r-2s\equiv0\pmod4$ forces $s\equiv0\pmod2$. Thus $\iota$ is injective. Direct substitution gives $\pi\iota=0$. Every $(p,q)\in B$ has a preimage $(q,0,\widehat p)$, so $\pi$ is surjective. Since $|K|=16$ and $|A|/|B|=128/8=16$, $\operatorname{im}\iota=\ker\pi$.

**Why the sequence fails to split.** Any lift $z=(a,b,c)$ of $(1,0)\in C_4\oplus C_2$ has $a=0$ and $2b+c\equiv1\pmod4$, so $c$ is odd. If $4z=0$, then $4c\equiv0\pmod{16}$, requiring $c\equiv0\pmod4$, a contradiction. Equivalently, the cyclic-generator obstruction is

$$
[4x]=[2u+v]=(2,1)\ne0\quad\text{in }K/4K\cong C_4\oplus C_2.
$$

The other obstruction vanishes because $[2y]=[4u]=0$ in $K/2K$. The original $y$ has order four. The adjusted lift $y-2u$ has order two. Adjusting this one lift leaves the obstruction at $(1,0)$ in place.

## 5. Multiplication by four and the Snake Lemma

Write $H[m]=\{h\in H:mh=0\}$. Applying the Snake Lemma to multiplication by four on the short exact sequence gives [5]

$$
0\to K[4]\to A[4]\to B[4]\xrightarrow{\delta_4}K/4K\to A/4A\to B/4B\to0.
$$

For a quotient element $b$ killed by four, write $4\widetilde b=\iota(k)$. The connecting map sends $b$ to $[k]\in K/4K$. Changing the lift by $\iota(t)$ changes $k$ by $4t$, leaving its class fixed. In the example,

$$
\delta_4(p,q)=(2p\bmod4,p\bmod2).
$$

Its kernel is the four-element subgroup $\{(0,0),(2,0),(0,1),(2,1)\}$, exactly the image of $A[4]\to B[4]$. Its image is $\{(0,0),(2,1)\}$, exactly the kernel of $K/4K\to A/4A$. Thus an element of $B$ has a lift killed by four exactly when its first coordinate is even. In particular, the failure at $(1,0)$ is the obstruction found in §4.

## 6. Section, cocycle, and twisted product

Choose the set-theoretic section

$$
\sigma(p,q)=(q,0,\widehat p),\qquad \widehat p\in\{0,1,2,3\}.
$$

This section chooses $x$ and $y-2u$ for the two quotient generators. Hence only the first quotient coordinate contributes a carry. Although $\pi\sigma=\operatorname{id}_B$, the section has additive defect

$$
\sigma(b)+\sigma(b')-\sigma(b+b')=(0,0,4\gamma),
$$

where $\gamma=\gamma(p,p')=\lfloor(\widehat p+\widehat{p'})/4\rfloor$. Since $\iota(2,1)=(0,0,4)$, the normalized cocycle is

$$
f((p,q),(p',q'))=\gamma(2,1).
$$

The carry identity

$$
\gamma(p,p')+\gamma(p+p'\bmod4,p'')=\gamma(p',p'')+\gamma(p,p'+p''\bmod4)
$$

proves the $2$-cocycle condition. See [3, 4] for the extension–cocycle correspondence.

Define $G=K\times B$ as a set, with moduli $(8,2;4,2)$ and twisted operation

$$
\begin{aligned}
(r,s;p,q)\star(r',s';p',q')&=(r+r'+2\gamma,\ s+s'+\gamma\,;\ p+p',\ q+q').
\end{aligned}
$$

Reduce the four outputs modulo $8,2,4,2$ respectively. For example, adding the lifts of $(3,0)$ and $(1,0)$ gives $(2,1;0,0)$. The carry records exactly $4x=2u+v$.

Canonical representatives for $p,p'$ are essential when calculating $\gamma$. The carry identity gives associativity, and symmetry gives commutativity. The identity is $(0,0;0,0)$. With $\epsilon(p)=0$ for $p=0$ and $1$ otherwise, the inverse is

$$
(r,s;p,q)^{-1}=(-r-2\epsilon\bmod8,-s-\epsilon\bmod2;-p\bmod4,q).
$$

Replacing $\sigma$ by $\sigma+\iota h$ with $h:B\to K$ and $h(0)=0$ adds the coboundary $\delta h(b,b')=h(b)+h(b')-h(b+b')$. The map from the old product to the new one is the isomorphism $(k,b)\mapsto(k-h(b),b)$.

## 7. Explicit Smith-coordinate isomorphism

Define

$$
\boxed{\Phi(r,s;p,q)=\iota(r,s)+\sigma(p,q)=(q,r-2s,2r+\widehat p)\in A.}
$$

For a twisted sum, the kernel carry contributes $+2\gamma$ to the first kernel coordinate and $+\gamma$ to the second. Reduction of $p+p'$ contributes $-4\gamma$ to its canonical representative. Consequently these terms cancel and $\Phi(g\star h)=\Phi(g)+\Phi(h)$.

The inverse $\Psi=\Phi^{-1}$ is explicit. Given $(a,b,c)$, choose integer representatives and put

$$
p=(2b+c)\bmod4,\qquad \widehat p\in\{0,1,2,3\},
$$

$$
\boxed{\Psi(a,b,c)=\left(\frac{c-\widehat p}{2}\bmod8,\frac{c-\widehat p-2b}{4}\bmod2;\ p,a\bmod2\right).}
$$

The numerator $c-\widehat p$ is even and $c-\widehat p-2b$ is divisible by four. Increasing $b$ by four leaves the first fraction fixed and decreases the second by two. Increasing $c$ by sixteen adds eight to the first and four to the second. All three input coordinates therefore give well-defined residues. Direct substitution proves $\Phi\Psi=\operatorname{id}_A$ and $\Psi\Phi=\operatorname{id}_G$.

**Check with a negative representative.** The input $(-1,-1,-1)$ represents $(1,3,15)$. Here $\widehat p=1$, so $\Psi$ returns $(7,0;1,1)$, and $\Phi$ sends that tuple back to $(1,3,15)$.

The standard basis of $C_2\oplus C_4\oplus C_{16}$ corresponds to

$$
g_2=(0,0;0,1),\quad g_4=(7,1;2,0),\quad g_{16}=(0,0;1,0).
$$

Their exact orders are $2,4,16$, and they generate an internal direct sum.

## 8. Finite computational certificates

The accompanying verifier enumerates the finite operation and both coordinate maps. Its checks distinguish canonical tuples from shifted integer representatives.

| Test | Cases | Failures |
|:---|---:|---:|
| Associativity | 2,097,152 | 0 |
| Identity, both sides | 256 | 0 |
| Inverse, both sides | 256 | 0 |
| Commutativity and additivity of $\Phi$ | 16,384 pairs | 0 |
| $\Phi\Psi$ and $\Psi\Phi$ | 128 each | 0 |
| $\Psi$ on shifted inputs, including canonical | 3,456 | 0 |
| $\Phi$ on shifted inputs, including canonical | 10,368 | 0 |

The exact element-order distribution is

| Order | 1 | 2 | 4 | 8 | 16 |
|---|---:|---:|---:|---:|---:|
| Count | 1 | 7 | 24 | 32 | 64 |

These counts also follow algebraically from $|G[2^k]|=2^{\min(k,1)+\min(k,2)+\min(k,4)}$. The finite checks apply to this construction. The proofs give the general statements.

## 9. How much does the middle group forget?

Keep $K=C_8\oplus C_2$ and $B=C_4\oplus C_2$. The answer depends on what an isomorphism must preserve. With fixed endpoints there are **32 extension classes**. Allowing automorphisms of both endpoints gives **10 orbits**. Retaining only the abstract middle group gives **8 isomorphism types**.

### The action on the two lift relations

Write $(a,b,c,d)$ for the class with $\alpha=[4x]=(a,b)\in K/4K$ and $\beta=[2y]=(c,d)\in K/2K$. Here $a$ is taken modulo four and $b,c,d$ modulo two. Choose $(a,b)$ and $(c,d)$ as representatives in $K$. The worked example has label $(2,1,0,0)$ because $4u$ vanishes in $K/2K$.

Every automorphism of $C_n\oplus C_2$ for $n=4,8$ has the form

$$
(r,s)\longmapsto (t r+(n/2)e s,\ z r+s),\qquad t\text{ odd},\qquad e,z\in\{0,1\}.
$$

Indeed, the second generator is killed by two. Reduction modulo two forces the two diagonal coefficients to be odd. Conversely, a zero output first forces $r$ to be even, then $s=0$, then $r=0$. Thus there are 8 quotient automorphisms and 16 kernel automorphisms.

For a quotient change, use lifts $jx+\ell y$ and $2kx+y$, with $j$ odd modulo four and $k,\ell\in\{0,1\}$. Taking four times the first and twice the second gives

$$
(\alpha,\beta)\longmapsto (j\alpha+2\ell\beta\bmod 4K,\ k\alpha+\beta\bmod 2K).
$$

Here $2\beta$ in $K/4K$ means twice any representative of $\beta$. Changing that representative by $2t$ changes the result by $4t$. Apply the kernel automorphism to both entries in their respective quotients. These two operations exhaust the endpoint changes.

### Orbit representatives and sizes

Each row uses the lexicographically least label in its orbit. The last column lists the nontrivial cyclic orders of the middle group. The orbit sizes sum to 32.

| Orbit | $(a,b,c,d)$ | Classes | Invariant factors |
|---:|:---:|---:|:---|
| 1 | $(0,0,0,0)$ | 1 | $2,2,4,8$ |
| 2 | $(0,0,0,1)$ | 1 | $4,4,8$ |
| 3 | $(0,0,1,0)$ | 4 | $2,4,16$ |
| 4 | $(0,1,0,0)$ | 2 | $2,8,8$ |
| 5 | $(0,1,1,0)$ | 4 | $8,16$ |
| 6 | $(1,0,0,0)$ | 8 | $2,2,32$ |
| 7 | $(1,0,0,1)$ | 8 | $4,32$ |
| 8 | $(2,0,0,0)$ | 1 | $2,2,2,16$ |
| 9 | $(2,0,0,1)$ | 1 | $2,4,16$ |
| 10 | $(2,1,0,0)$ | 2 | $2,4,16$ |

### Why there are exactly ten orbits

**Even $a$.** Both $b$ and $c$ are fixed. In binary coordinates the remaining changes are

$$
a/2\longmapsto a/2+\ell c,\qquad d\longmapsto d+kb+zc.
$$

If $b=c=0$, the four choices of $(a/2,d)$ are fixed. For $(b,c)=(1,0)$ only $d$ can change, giving two orbits. For each choice with $c=1$, both bits can change independently, giving one orbit per choice of $b$. This accounts for eight orbits.

**Odd $a$.** The new bits are $b'=b+z$, $c'=c+k$ and $d'=d+kb+z(c+k)$. Hence $d'+b'c'=d+bc$ over $\mathbb F_2$. Taking $z=b$ and $k=c$ clears both middle bits. An odd unit brings $a$ to 1. The two values of $d+bc$ therefore give precisely two more orbits.

### Three orbits with the same middle group

Seven classes have middle group $C_2\oplus C_4\oplus C_{16}$. Orbits 3, 9 and 10 contribute four, one and two classes respectively. Two tests using the connecting maps distinguish them without enumerating the automorphisms.

For $m=2,4$, write $\delta_m(b)=[m\widetilde b]$ on $B[m]$. Both $2B$ and $B[2]$ are preserved by every automorphism of $B$. Whether $\delta_2(2B)$ or $\delta_4(B[2])$ vanishes is therefore independent of the endpoint coordinates. If $e_1,e_2$ are the chosen generators of $B$, then

$$
\delta_2(2e_1)=(a\bmod 2,b),\qquad
\delta_4(2e_1)=(2a\bmod 4,0),\qquad
\delta_4(e_2)=(2c\bmod 4,0).
$$

The subgroup $2B$ is generated by $2e_1$, and $B[2]$ by $2e_1,e_2$. These formulas give three distinct outcomes.

| Orbit | $\delta_2(2B)$ | $\delta_4(B[2])$ |
|---:|:---:|:---:|
| 3 | Zero | Nonzero |
| 9 | Zero | Zero |
| 10 | Nonzero | Zero |

Orbit 9 illustrates the limit of these tests. Both restricted images vanish, yet $\delta_4(e_1)=(2,0)\ne 0$, so this extension is nonsplit. In the worked example, orbit 10, the nonzero value of $\delta_2(2e_1)$ already detects the obstruction.

### Reproducing the enumeration

For each label, use the relations $4x=au+bv$ and $2y=cu+dv$. By §2 the unique normal form is $ru+sv+px+qy$ with $(r,s,p,q)$ reduced modulo $(8,2,4,2)$.

The script `endpoint_orbits.py` tries all 128 endpoint changes per label and checks the orbit labels against the parity proof. If $t_i=|A[2^i]|$ and $t_0=1$, then $\log_2(t_i/t_{i-1})$ counts the cyclic factors of order at least $2^i$. Each such factor contributes exactly one new factor of two to the ratio. Consecutive differences recover the multiplicities.

The file `endpoint_classes.csv` records the 32 labels. The verifier `check_inverse_edges.py` recovers the same invariant factors from integer minors.

## Part II · Proofs and computational checks

## 10. Equivalence and splitting

**Definition 10.1 (Abelian extension).** An extension of an abelian group $B$ by an abelian group $K$ is a short exact sequence of abelian groups

$$
0\to K\xrightarrow{\iota}A\xrightarrow{\pi}B\to0.
$$

Two extensions with fixed endpoints are equivalent when there is an isomorphism between the middle groups commuting with both the inclusion and projection maps and acting as the identity on the specified endpoint groups. This is a stronger condition than $A\cong A'$ as abstract groups. A *split extension* has a homomorphic right inverse $s$ to $\pi$. For abelian groups, splitting implies $A\cong K\oplus B$, with the isomorphism compatible with the specified inclusion and projection [3, 4].

**Proposition 10.2.** If $s:B\to A$ is a homomorphic section, then $F:K\oplus B\to A$, $F(k,b)=\iota(k)+s(b)$, is an isomorphism.

*Proof.* The map is a homomorphism because $A$ is abelian. If $F(k,b)=0$, applying $\pi$ gives $b=0$, then injectivity of $\iota$ gives $k=0$. For $a\in A$, let $b=\pi(a)$. The difference $a-s(b)$ belongs to $\ker\pi=\operatorname{im}\iota$, hence $a=F(k,b)$ for some $k$. $\square$

**Warning.** For these finite sets one can select a preimage for every quotient element. This choice gives a section of sets. Its failure to preserve addition is measured by the cocycle in §16.

## 11. The obstruction for a cyclic quotient

For $m\ge1$, use the free resolution

$$
0\longrightarrow\mathbb Z\xrightarrow{\times m}\mathbb Z\longrightarrow C_m\longrightarrow0.
$$

Applying $\operatorname{Hom}_{\mathbb Z}(-,K)$ gives the cochain map $K\xrightarrow{\times m}K$. Its first cohomology is its cokernel, so

$$
\operatorname{Ext}^1_{\mathbb Z}(C_m,K)\cong K/mK.
$$

This agrees with the lift construction. If $e$ generates $C_m$ and $x\in A$ lifts $e$, then $mx=\iota(k)$ for a unique $k\in K$. Replacing $x$ by $x+\iota(t)$ changes $k$ to $k+mt$. The class $[k]\in K/mK$ is therefore intrinsic to the extension and chosen quotient generator. It vanishes precisely when a lift can be adjusted to satisfy $mx'=0$.

For $C_m$ and $C_n$, multiplication by $m$ on $C_n$ has image of size $n/\gcd(m,n)$. It follows that

$$
C_n/mC_n\cong C_{\gcd(m,n)}.
$$

The direct-sum rule for $\operatorname{Ext}^1$ on finite direct sums now gives the mixed-exponent formula. In particular, for our endpoints,

$$
\operatorname{Ext}^1(C_4\oplus C_2,C_8\oplus C_2)\cong (C_4\oplus C_2)\oplus(C_2\oplus C_2)\cong C_4\oplus C_2^3.
$$

There are $4\cdot2^3=32$ endpoint-fixed extension classes. The chosen example has obstruction $((2,1),(0,0))$. Replacing $2u+v$ by $u+v$ makes $4x$ have order eight, so $x$ now has order 32. The label $(1,1,0,0)$ has $d+bc=0$, placing it in orbit 6 of §9. The middle group becomes $C_2\oplus C_2\oplus C_{32}$.

## 12. A normal form for elementary quotients

Suppose $B=C_2^n$ and $K=\bigoplus_{j=1}^d C_{2^j}^{a_j}$. Set $N=\sum_j a_j$. Since $K/2K\cong C_2^N$, a fixed-endpoint extension class can be represented by an $N\times n$ binary matrix $M$. Order its row blocks $M_d,M_{d-1},\dots,M_1$ from highest to lowest kernel exponent.

A kernel automorphism induces a block-lower-triangular transformation on $K/2K$ with invertible diagonal blocks. Quotient automorphisms act on the right by $GL(n,2)$. The triangular restriction reflects the fact that maps from a lower-order cyclic factor to a higher-order factor have even image and hence vanish in the higher factor modulo two. Conversely, a generator of higher order can map to any element of a lower block. Lift the lower blocks this way and lift each diagonal block by integer representatives. The resulting endomorphism $F$ is onto modulo two. Thus $K=F(K)+2K$. Repeated substitution yields $K=F(K)+2^dK=F(K)$, so finiteness makes $F$ invertible.

Define

$$
R_j=\operatorname{rank}\begin{pmatrix}M_d\\M_{d-1}\\\vdots\\M_j\end{pmatrix},\qquad R_{d+1}=0,\qquad s_j=R_j-R_{j+1}.
$$

**Theorem 12.1 (Flag-rank canonical form).** Two obstruction matrices are in the same orbit under the induced kernel automorphisms and quotient automorphisms if and only if their sequences $(s_d,\dots,s_1)$ agree. The admissible sequences satisfy $0\le s_j\le a_j$ and $\sum_j s_j\le n$.

*Proof.* Work from the top row block downward. Invertible operations in $M_d$ and quotient-column operations put $s_d$ pivots into an identity block. Lower-block additions clear all entries beneath those pivots. On the remaining columns, the next block contributes $s_{d-1}=R_{d-1}-R_d$ independent pivots. Continue by induction. The result is a matrix with disjoint identity blocks of sizes $s_d,\dots,s_1$. The cumulative ranks are invariant under the block-triangular row action and invertible column action, proving uniqueness of the orbit labels. $\square$

For the canonical obstruction, each pivot at kernel level $j$ combines a $C_{2^j}$ kernel generator with a $C_2$ quotient lift to give a $C_{2^{j+1}}$ factor. Thus, setting $S=\sum_j s_j$,

$$
A\cong C_{2^{d+1}}^{s_d}\oplus\bigoplus_{j=2}^d C_{2^j}^{a_j-s_j+s_{j-1}}\oplus C_2^{a_1+n-S-s_1}.
$$

**Why the levels matter.** Take $K=C_8\oplus C_2$ and $B=C_2$. A single pivot in the $C_8$ row gives $C_{16}\oplus C_2$. A pivot in the $C_2$ row gives $C_8\oplus C_4$. Both matrices have rank one, and their level ranks distinguish the two orbits.

The theorem assumes an abelian middle group and an elementary quotient. Section 9 treats a particular mixed quotient by a separate finite computation. The rank argument alone does not extend to arbitrary higher exponents.

## 13. Integer presentations and the Smith algorithm

Let $R$ be a full-rank integer relation matrix with rows expressing relations in the free abelian group on the chosen generators. One may swap rows, multiply a row by $-1$, or add an integer multiple of one row to another. Corresponding column operations change the free generator basis. All are invertible over $\mathbb Z$, with determinant $\pm1$ [1, 2].

The Smith algorithm repeatedly uses the Euclidean algorithm to obtain a pivot dividing the other entries in its row and column, clears that row and column, and recurses. If a pivot fails to divide an entry in the remaining submatrix, further row and column combinations decrease it. The resulting diagonal entries can be normalized to satisfy $d_i\mid d_{i+1}$.

For the matrix in §3, use the operations below in order. Indices start at one.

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

$$
U^{-1}=\begin{pmatrix}0&0&2&1\\2&0&-1&0\\-1&0&0&0\\0&1&0&0\end{pmatrix},\quad V^{-1}=\begin{pmatrix}2&1&-4&0\\-2&0&0&1\\1&0&-2&0\\0&0&1&0\end{pmatrix}.
$$

In particular $R=U^{-1}DV^{-1}$. The first diagonal factor $1$ is trivial, leaving exactly $C_2\oplus C_4\oplus C_{16}$.

## 14. Coordinate-level exactness audit

For $K=C_8\oplus C_2$, $A=C_2\oplus C_4\oplus C_{16}$, and $B=C_4\oplus C_2$, the maps are

$$
\iota(r,s)=(0,r-2s,2r),\qquad\pi(a,b,c)=(2b+c,a).
$$

All coordinates are reduced in their target groups. Their representative independence follows because $r\mapsto r+8$ changes the second and third coordinates of $\iota$ by $8,16$ respectively. The shift $s\mapsto s+2$ changes the second by $-4$. Likewise $b\mapsto b+4$ changes the first output of $\pi$ by $8$, and $c\mapsto c+16$ changes it by $16$.

The kernel equations for $\iota$ are $2r\equiv0\pmod{16}$ and $r-2s\equiv0\pmod4$, giving $r\equiv0\pmod8$ and $s\equiv0\pmod2$. For $\pi$, every $(p,q)$ is the image of $(q,0,\widehat p)$. The composite is $(4r-4s,0)=0$.

For a constructive proof of $\ker\pi\subseteq\operatorname{im}\iota$, let $(a,b,c)$ satisfy $a=0$ and $2b+c\equiv0\pmod4$. Then $c$ is even. Set $r=c/2\pmod8$ and $s=(r-b)/2\pmod2$. The latter is integral because $r\equiv b\pmod2$. One obtains $\iota(r,s)=(0,b,c)$. This proves exactness without relying on cardinality alone.

## 15. Exactness at all six terms

The maps commute with multiplication by four, so both squares in the following diagram commute.

$$
\begin{array}{ccccccccc}
0&\longrightarrow& K &\xrightarrow{\iota}& A &\xrightarrow{\pi}& B &\longrightarrow& 0\\
&&\downarrow{\scriptstyle\,4} &&\downarrow{\scriptstyle\,4} &&\downarrow{\scriptstyle\,4}\\
0&\longrightarrow& K &\xrightarrow{\iota}& A &\xrightarrow{\pi}& B &\longrightarrow& 0
\end{array}
$$

The vertical kernels give the first three terms in §5. The vertical cokernels give the last three. The connecting map goes from $B[4]$ to $K/4K$.

| Term | Coordinate description | Cardinality |
|---|---|---:|
| $K[4]$ | $(2m,s)$, $m\in C_4$, $s\in C_2$ in $K$ | 8 |
| $A[4]$ | $(a,b,4t)$, $a\in C_2$, $b,t\in C_4$ in $A$ | 32 |
| $B[4]$ | $C_4\oplus C_2$ | 8 |
| $K/4K$ | $C_4\oplus C_2$ | 8 |
| $A/4A$ | $C_2\oplus C_4\oplus C_4$ | 32 |
| $B/4B$ | $C_4\oplus C_2$ | 8 |

At $K[4]$, injectivity of $\iota$ gives zero kernel. At $A[4]$, the kernel of the restricted projection is $\{(0,2j,4t):j\in C_2,t\in C_4\}$. Choosing $m=t$ and $s\equiv t-j\pmod2$ gives a preimage $(2m,s)$ under $\iota$. At $B[4]$, $\ker\delta_4=\{(2j,s):j,s\in C_2\}$, exactly the image of $(a,b,4t)\mapsto(2b,a)$.

At $K/4K$, the induced map is $\bar\iota(r,s)=(0,r-2s,2r\bmod4)$. Its kernel is $\{(0,0),(2,1)\}=\operatorname{im}\delta_4$. At $A/4A$, the induced projection is $\bar\pi(a,b,c)=(2b+c,a)$ with $c\bmod4$. Its kernel is $\{(0,b,-2b):b\in C_4\}$. Each such element equals $\bar\iota(b,0)$, since $2b\equiv-2b\pmod4$. Finally $\bar\pi$ is onto, as $(p,q)=\bar\pi(q,0,p)$. Hence every image equals the next kernel.

## 16. Changing the section and tracking the sign

For a section $\sigma:B\to A$ with $\sigma(0)=0$, define the **positive defect** by

$$
\iota(f(b,b'))=\sigma(b)+\sigma(b')-\sigma(b+b').
$$

Associativity in $A$ implies $f(a,b)+f(a+b,c)=f(b,c)+f(a,b+c)$. The twisted addition is $(k,b)+_f(k',b')=(k+k'+f(b,b'),b+b')$. With these signs the reconstruction map $(k,b)\mapsto\iota(k)+\sigma(b)$ is additive.

For any normalized function $h:B\to K$, let $\sigma_h(b)=\sigma(b)+\iota(h(b))$. Then

$$
f_h=f+\delta h,\qquad\delta h(b,b')=h(b)+h(b')-h(b+b').
$$

The coordinate change from the $f$-twisted product to the $f_h$-twisted product is

$$
T(k,b)=(k-h(b),b),
$$

because $\iota(k-h(b))+\sigma_h(b)=\iota(k)+\sigma(b)$. The inverse change uses $+h(b)$. This is the precise sign convention used throughout.

For example $h(p,q)=(\widehat p,0)$ gives $\delta h=\gamma(4,0)$ and $f_h=\gamma(6,1)$ in $C_8\oplus C_2$. Both cocycles represent the same extension class. For instance, the carry on $3+1$ changes by $(4,0)$ because the new section contributes $(3,0)+(1,0)-(0,0)$.

In this abelian setting $f$ is symmetric because addition in $A$ commutes. Conversely, the twisted operation with trivial action is commutative exactly when the cocycle is symmetric. This is the condition used here when passing from the general cocycle description to abelian extensions.

## 17. A direct proof of the group axioms

The underlying set contains $8\cdot2\cdot4\cdot2=128$ elements. Closure follows from reducing each coordinate modulo its cyclic order. The carry is a function of residue classes because canonical representatives are chosen before taking the floor. The identity is $(0,0;0,0)$, since adding zero creates no carry.

Let $\epsilon(p)=0$ for $p=0$ and $1$ otherwise. Because $\gamma(p,-p)=\epsilon(p)$, a two-sided inverse of $(r,s;p,q)$ is $(-r-2\epsilon,-s-\epsilon;-p,q)$, with the usual modular reductions. Symmetry of $\gamma$ proves commutativity.

For associativity, let $a,b,c\in\{0,1,2,3\}$ represent three $C_4$ coordinates. Writing $a+b=4\gamma_1+t$, then $t+c=4\gamma_2+w$, shows $\gamma_1+\gamma_2=\lfloor(a+b+c)/4\rfloor$. Grouping $b+c$ first yields the same integer. Hence both parenthesizations have identical total carry, establishing associativity directly, independently of Smith form.

## 18. Explicit inverse and independent cyclic generators

For $\Phi(r,s;p,q)=(q,r-2s,2r+\widehat p)$, the carry $+2\gamma$ cancels with $-2\gamma$ in its middle coordinate and $+4\gamma$ cancels with the quotient representative change $-4\gamma$ in its final coordinate.

For the inverse, let $(a,b,c)\in C_2\oplus C_4\oplus C_{16}$ and put $p=(2b+c)\bmod4$. The congruence $c-\widehat p\equiv-2b\pmod4$ ensures the fractions

$$
r=(c-\widehat p)/2\pmod8,\qquad s=(c-\widehat p-2b)/4\pmod2
$$

are integers. Substitution gives $r-2s\equiv b\pmod4$ and $2r+\widehat p\equiv c\pmod{16}$. For the other composition, begin with $(r,s;p,q)$. The new first quotient coordinate is

$$
2(r-2s)+(2r+\widehat p)\equiv p\pmod4.
$$

Use $b=r-2s$ and $c=2r+\widehat p$ as integer representatives. The first fraction is $r$, and the second is $(2r-2(r-2s))/4=s$. The first Smith coordinate gives $q$ directly. This proves both identities without counting elements.

The three generators $(0,0;0,1)$, $(7,1;2,0)$, $(0,0;1,0)$ map to the standard basis of $C_2\oplus C_4\oplus C_{16}$. Hence they are independent and span all 128 elements. In original presentation coordinates they are $y-2u$, $u-2x$, and $x$. In twisted coordinates $y=(2,0;0,1)$, whereas $y-2u=(0,0;0,1)$.

## 19. Reproducing the checks

Run the two scripts from the directory containing the algebra files. They use Python 3.8 or later and the standard library.

```sh
python3 check_inverse_edges.py
python3 endpoint_orbits.py
python3 endpoint_orbits.py --csv > new_classes.csv
```

The first command replays the 14 Smith operations and tests $U,V$ and both inverses. It checks every map in the exact sequence, the six terms in §15, the section change in §16 and the group axioms in §17. The transcript is in `verification.txt`. On each coordinate it also tests the canonical representative and its shifts by one modulus in either direction. This gives $128\cdot3^3=3{,}456$ Smith inputs and $128\cdot3^4=10{,}368$ twisted inputs.

The second command prints the orbit representatives in §9. The third writes all memberships to a fresh comparison file. For a separate check, the first script computes the gcd of the $i$-rowed minors of each relation matrix. Dividing each gcd by its predecessor, starting with 1, recovers the Smith entries. It checks the predicted torsion sizes for seven powers of two on each of the 32 classes.

These programs test the formulas transcribed into them. They do not parse the text of the manuscript. The representative tests sample shifts, while the divisibility argument in §§7 and 18 covers all integer representatives.

## 20. A reconstruction procedure

Begin with the kernel and quotient decompositions. Choose lifts of the quotient generators and record the classes of their defining multiples. If all classes vanish, adjusting the lifts gives a homomorphic section. Otherwise, a nonzero class locates an obstruction. In either case the lift relations give an integer presentation.

Keep both transformation matrices during Smith reduction. The columns of the change of coordinates determine how to evaluate elements in the new basis. The inverse returns generators in the original presentation. Transport the endpoint maps along that change, then choose a normalized section. Its defect determines the twisted addition. Writing each element as a kernel element plus the chosen lift produces the inverse coordinates.

For a finite family, state which endpoint identifications may change before grouping the results. The counts in §9 answer three different questions about the same family.

## 21. Conclusion

The relation $4x=2u+v$ appears four times. Modulo $4K$ it obstructs splitting. In the exact sequence it gives $\delta_4(1,0)$. In the chosen section it contributes the carry $(2,1)$. In Smith coordinates it becomes $(0,0,4)$. The equality $\iota(2,1)=(0,0,4)$ ties those calculations together.

The invariant factors alone lose information about the maps. For these endpoints, even after both endpoints may be relabeled, three different orbits yield the same group $C_2\oplus C_4\oplus C_{16}$. The elementary-quotient theorem of §12 and the finite enumeration of §9 have different hypotheses. A general orbit classification for mixed higher exponents lies outside this treatment.

## Appendix A · Independent arithmetic checks

- $\det R=128$, matching $|K||B|=16\cdot8$.
- $\det U=\det V=-1$. Therefore the displayed Smith certificate is unimodular.
- $|G[2]|=2^{1+1+1}=8$, giving seven elements of exact order two.
- $|G[4]|=2^{1+2+2}=32$, giving 24 elements of exact order four.
- $|G[8]|=2^{1+2+3}=64$, giving 32 elements of exact order eight.
- $|G[16]|=128$, giving 64 elements of exact order sixteen.
- The original lift $y=(2,0;0,1)$ has order four, while $y-2u=(0,0;0,1)$ has order two.

## Appendix B · Coordinate conventions

| Symbol | Meaning |
|:---|:---|
| $K$ | Kernel with coordinates $(r,s)$ modulo $(8,2)$ |
| $B$ | Quotient with coordinates $(p,q)$ modulo $(4,2)$ |
| $A$ | Middle group in Smith coordinates $(a,b,c)$ modulo $(2,4,16)$ |
| $G$ | Twisted coordinates $(r,s;p,q)$ with the operation in §6 |
| $\widehat p$ | Least nonnegative representative of $p$ in the carry |
| $H[m]$ | Elements of $H$ annihilated by $m$ |
| $H/mH$ | Cosets modulo the image of multiplication by $m$ |
| $\bar\iota,\bar\pi$ | Maps induced on quotients by multiplication images |
| $(a,b,c,d)$ in §9 | Four coefficients of the two obstruction classes |

Always read coordinates in their specified group. For example, changing a twisted representative from $p=0$ to $p=4$ leaves $\widehat p=0$. Adding four copies of the lift $x$ instead changes the kernel component by $2u+v$.

## References

References [1–5] give background on the classical results. Reference [6] offers further reading. The matrices, finite checks and orbit table are specific to the construction above.

1. W. Holzmann, *Classification of Finitely Generated Abelian Groups*, University of Lethbridge notes. <https://www.cs.uleth.ca/~holzmann/notes/abelian.pdf>
2. D. Perkinson, *Outline of General Smith Normal Form Algorithm*, Reed College Math 332 lecture notes. <https://people.reed.edu/~davidp/332/lectures/13lecture.pdf>
3. K. S. Brown, *Cohomology of Groups*, Graduate Texts in Mathematics 87, Springer, 1982, especially Chapters III–IV. <https://link.springer.com/book/10.1007/978-1-4684-9327-6>
4. J. J. Rotman, *An Introduction to the Theory of Groups*, Springer, 1995, Chapter 7, “Extensions and Cohomology.” <https://link.springer.com/content/pdf/10.1007/978-1-4612-4176-8_7.pdf>
5. E. W. Weisstein, M. Barile, and C. Stover, “Snake Lemma,” *Wolfram MathWorld*. <https://mathworld.wolfram.com/SnakeLemma.html>
6. *Ext Groups in Homotopy Type Theory*, arXiv:2305.09639 (supplementary modern treatment). <https://arxiv.org/pdf/2305.09639v1>
