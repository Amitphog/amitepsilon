---
title: "When finiteness forces commutativity"
category: "Algebra"
description: "From Hamilton's quaternions to Wedderburn's little theorem: why a finite world cannot sustain noncommutative division."
author: "Amit Phogat"
symbol: "𝔽"
---

There are mathematical rules that become so familiar that we forget they are rules at all. Multiplication is a good example. Whether we write two times three or three times two, the answer is the same. The order seems irrelevant.

But must multiplication always behave this way? And, more interestingly, if we allow multiplication to be noncommutative, can the resulting number system still admit division?

The answer to the second question is yes. The answer changes dramatically, however, when we insist that the number system have only finitely many elements.

## A discovery on a bridge

On 16 October 1843, William Rowan Hamilton discovered the quaternions while walking in Dublin. In the famous account of the discovery, he carved their defining relations into Brougham Bridge:

\[
i^2=j^2=k^2=ijk=-1.
\]

Hamilton had found a way of extending the complex numbers to a four-dimensional real algebra. A quaternion is an expression of the form

\[
x=a+bi+cj+dk,
\qquad a,b,c,d\in\mathbb R.
\]

Its multiplication is associative, but something familiar has been lost:

\[
ij=k,
\qquad ji=-k.
\]

Thus the order of multiplication matters. Yet division survives. If we define

\[
\overline{x}=a-bi-cj-dk,
\]

then

\[
x\overline{x}=\overline{x}x=a^2+b^2+c^2+d^2.
\]

For every nonzero quaternion, the right-hand side is positive. Hence

\[
x^{-1}=\frac{\overline{x}}{a^2+b^2+c^2+d^2}.
\]

The quaternions, denoted by \(\mathbb H\), form a *division ring*, but not a field. We can divide without being able to interchange the factors of a product.

<div style="margin: 1.75rem 0; text-align: center;">
<svg viewBox="0 0 320 180" width="100%" style="max-width: 420px; height: auto; border: 1px solid #d9d2c5; border-radius: 10px; background: #f8f5ee;">
  <defs>
    <marker id="arrow" markerWidth="8" markerHeight="8" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="#6a7b65"/>
    </marker>
  </defs>
  <circle cx="160" cy="90" r="56" fill="none" stroke="#9c8764" stroke-width="1.5"/>
  <circle cx="160" cy="34" r="4" fill="#6a7b65"/>
  <circle cx="111" cy="118" r="4" fill="#6a7b65"/>
  <circle cx="209" cy="118" r="4" fill="#6a7b65"/>
  <text x="160" y="23" text-anchor="middle" font-size="18" fill="#37453a" font-family="Georgia, serif">i</text>
  <text x="99" y="136" text-anchor="middle" font-size="18" fill="#37453a" font-family="Georgia, serif">j</text>
  <text x="221" y="136" text-anchor="middle" font-size="18" fill="#37453a" font-family="Georgia, serif">k</text>
  <path d="M160 40 L116 112" stroke="#6a7b65" stroke-width="1.5" marker-end="url(#arrow)"/>
  <path d="M111 112 L203 112" stroke="#6a7b65" stroke-width="1.5" marker-end="url(#arrow)"/>
  <path d="M206 112 L163 40" stroke="#6a7b65" stroke-width="1.5" marker-end="url(#arrow)"/>
  <text x="132" y="73" font-size="16" fill="#9c8764" font-family="Georgia, serif">ij = k</text>
  <text x="152" y="105" font-size="16" fill="#9c8764" font-family="Georgia, serif">jk = i</text>
  <text x="177" y="72" font-size="16" fill="#9c8764" font-family="Georgia, serif">ki = j</text>
  <text x="160" y="165" text-anchor="middle" font-size="13" fill="#5c5a54" font-family="Georgia, serif">Reversing the order introduces a minus sign.</text>
</svg>
<p style="margin-top: 0.55rem;"><em>Quaternion multiplication is cyclic in one direction and changes sign in the other.</em></p>
</div>

This is the distinction that makes our theorem interesting.

## What happens in a finite world?

A division ring is a nonzero associative ring with identity in which every nonzero element has a multiplicative inverse. A field is a commutative division ring.

We already know finite examples of fields. Arithmetic modulo a prime gives us the field

\[
\mathbb F_p=\mathbb Z/p\mathbb Z.
\]

But finite fields need not have prime cardinality. Consider, for example,

\[
\mathbb F_4=\mathbb F_2[t]/(t^2+t+1).
\]

The polynomial in the denominator is irreducible over \(\mathbb F_2\). Writing \(\alpha\) for the residue class of \(t\), the four elements are

\[
0,\quad 1,\quad \alpha,\quad \alpha+1.
\]

Since \(\alpha^2=\alpha+1\), we have

\[
\alpha(\alpha+1)=1.
\]

Every nonzero element is invertible, and multiplication is commutative.

The quaternions give us noncommutative division; finite fields give us finite division. Can we combine these two features? Is there a finite analogue of the quaternions, at least in the sense of a noncommutative division ring?

## Chicago, 1905

During the academic year 1904–1905, the Scottish mathematician Joseph H. M. Wedderburn spent time at the University of Chicago, where he worked in close contact with Leonard Eugene Dickson. The structure of finite division algebras was a natural question in the algebraic research of the time.

In July 1905, Wedderburn's paper *A Theorem on Finite Algebras* appeared in the Transactions of the American Mathematical Society. It contained three arguments for a striking result.

> **Wedderburn's little theorem (1905).** Every finite division ring is a field.

The history of the proof is subtler than the theorem's name suggests. Dickson also found a proof in 1905, but acknowledged Wedderburn's priority. Later historical work of Karen Hunger Parshall pointed out a gap in Wedderburn's first argument and argued that Dickson had obtained the first correct proof.

Several proofs followed over the years. The one we explore here is due to Ernst Witt, from 1931. Its central idea is to turn a failure of commutativity into an impossible divisibility relation between integers.

## Counting what commutes

Let \(D\) be a finite division ring. Rather than studying all products at once, we first look at the elements that commute with everything:

\[
F=Z(D)=\{a\in D: ax=xa\text{ for all }x\in D\}.
\]

This is the centre of \(D\). It is a field: it is closed under the ring operations, its nonzero elements have inverses in the centre, and its multiplication is commutative by definition.

Suppose \(|F|=q\) and \([D:F]=n\). Since \(D\) is an \(n\)-dimensional vector space over \(F\), we have

\[
|D|=q^n.
\]

Our task is now to prove that \(n=1\). Assume, for a contradiction, that \(n>1\).

For an element \(a\in D\) outside the centre, consider its centralizer

\[
C_D(a)=\{x\in D:xa=ax\}.
\]

This is a proper division subring containing \(F\). In particular, if \([C_D(a):F]=d_a\), then

\[
|C_D(a)|=q^{d_a}.
\]

We may regard \(D\) as a left vector space over \(C_D(a)\). Taking dimensions over \(F\) shows that \(d_a\mid n\). Since the centralizer is proper, \(d_a<n\).

Now let the multiplicative group \(G=D^\times\) act on itself by conjugation. The orbit of a noncentral element \(a\) has size

\[
\frac{|G|}{|C_G(a)|}=\frac{q^n-1}{q^{d_a}-1}.
\]

Central nonzero elements have singleton orbits, and there are exactly \(q-1\) of them. Choosing one representative from each noncentral conjugacy class, the class equation becomes

\[
q^n-1=q-1+\sum_{r=1}^{s}\frac{q^n-1}{q^{d_r}-1},
\]

where each \(d_r\) is a proper divisor of \(n\).

Here is the turning point. A question about the commutativity of a ring has become an equation involving ordinary integers. What can we say about the common divisors of the terms on its right-hand side?

## An unexpected visit to the complex plane

For a positive integer \(m\), let \(\Phi_m(X)\) denote the \(m\)-th cyclotomic polynomial. Its roots are precisely the primitive \(m\)-th roots of unity. The familiar factorization

\[
X^m-1=\prod_{e\mid m}\Phi_e(X)
\]

comes from partitioning all the \(m\)-th roots of unity according to their exact orders.

For example, the roots of \(X^4-1\) are \(1,-1,i,-i\), and

\[
X^4-1=(X-1)(X+1)(X^2+1).
\]

Here \(\Phi_4(X)=X^2+1\).

The important observation is that whenever \(d\mid n\) and \(d<n\),

\[
\frac{X^n-1}{X^d-1}=\prod_{\substack{e\mid n\\e\nmid d}}\Phi_e(X).
\]

In particular, \(\Phi_n(X)\) occurs in the product, because \(n\) does not divide \(d\). Evaluating at \(X=q\), we find that \(\Phi_n(q)\) divides every noncentral summand in the class equation. It also divides \(q^n-1\) itself.

Subtracting these summands from the left-hand side, we conclude that

\[
\Phi_n(q)\mid(q-1).
\]

But this divisibility is impossible. To understand why, we need only look at the unit circle.

If \(\zeta\) is a primitive \(n\)-th root of unity and \(n>1\), then \(\zeta\neq 1\). Consequently,

\[
|q-\zeta|^2=(q-1)^2+2q(1-\operatorname{Re}\zeta)>(q-1)^2.
\]

Geometrically, among all points on the unit circle, the point \(1\) is closest to the real number \(q>1\). Every other point lies strictly farther away.

<div style="margin: 1.8rem 0; text-align: center;">
<svg viewBox="0 0 360 230" width="100%" style="max-width: 470px; height: auto; border: 1px solid #d9d2c5; border-radius: 10px; background: #f8f5ee;">
  <line x1="40" y1="115" x2="320" y2="115" stroke="#c8c1b5"/>
  <line x1="150" y1="25" x2="150" y2="205" stroke="#c8c1b5"/>
  <circle cx="150" cy="115" r="70" fill="none" stroke="#9c8764" stroke-width="1.5"/>
  <circle cx="220" cy="115" r="3.5" fill="#6a7b65"/>
  <text x="220" y="106" text-anchor="middle" font-size="15" fill="#37453a" font-family="Georgia, serif">1</text>
  <circle cx="193" cy="58" r="3.5" fill="#6a7b65"/>
  <text x="201" y="52" font-size="15" fill="#37453a" font-family="Georgia, serif">ζ</text>
  <circle cx="295" cy="115" r="4" fill="#b07e47"/>
  <text x="295" y="104" text-anchor="middle" font-size="15" fill="#37453a" font-family="Georgia, serif">q</text>
  <line x1="295" y1="115" x2="220" y2="115" stroke="#6a7b65" stroke-width="1.7"/>
  <line x1="295" y1="115" x2="193" y2="58" stroke="#9c8764" stroke-width="1.7"/>
  <text x="250" y="106" font-size="14" fill="#37453a" font-family="Georgia, serif">q − 1</text>
  <text x="240" y="74" font-size="14" fill="#37453a" font-family="Georgia, serif">|q − ζ|</text>
  <text x="180" y="213" text-anchor="middle" font-size="13" fill="#5c5a54" font-family="Georgia, serif">Every primitive root ζ ≠ 1 lies farther from q than the point 1 does.</text>
</svg>
<p style="margin-top: 0.55rem;"><em>The geometric core of Witt's proof.</em></p>
</div>

Taking the product over the primitive roots gives

\[
\begin{aligned}
|\Phi_n(q)|
&=\prod_{\zeta\,\text{primitive}}|q-\zeta|\\
&>(q-1)^{\varphi(n)}\\
&\ge q-1,
\end{aligned}
\]

where \(\varphi\) is Euler's totient function. A nonzero integer whose absolute value exceeds \(q-1\) cannot divide \(q-1\). This contradiction shows that our assumption \(n>1\) was false.

Therefore \(n=1\), so \(D=F=Z(D)\). Multiplication in \(D\) is commutative, and \(D\) is a field. \(\square\)

## What finiteness has given us

There is a useful consequence that extends the reach of the theorem. Suppose \(R\) is a finite nonzero associative ring with identity and no zero divisors, without assuming commutativity.

For any nonzero \(a\in R\), the map

\[
R\longrightarrow R,
\qquad x\longmapsto ax
\]

is injective by cancellation. Since \(R\) is finite, it is also surjective. Thus \(ax=1\) for some \(x\in R\). The same argument for right multiplication gives a left inverse, which necessarily agrees with the right inverse.

So \(R\) is a division ring, and Wedderburn's theorem tells us that it is a field. Finiteness gives us both division and commutativity, once zero divisors have been excluded.

Notice that finite noncommutative rings certainly exist: the ring of two-by-two matrices over \(\mathbb F_2\) has sixteen elements. But it contains nonzero singular matrices, so it is not a division ring. The theorem forbids a very particular combination of properties, not noncommutativity itself.

## Why I like this theorem

The proof starts with a ring, passes through the conjugacy classes of a group, discovers a divisibility condition in the integers, and finally resolves it using distances in the complex plane.

None of these transitions is accidental. The centre measures commutativity, the class equation measures its failure, and the roots of unity reveal that this failure is incompatible with finiteness.

What I find particularly beautiful is that commutativity was never assumed. It emerged as a consequence of other axioms and a restriction on size.

Hamilton showed us that division does not require commutativity. Wedderburn and Dickson showed us that, in a finite world, it does.

## Further reading

- John Voight, [Quaternion Algebras: Introduction](https://doi.org/10.1007/978-3-030-56694-4_1), 2021.
- J. H. Maclagan-Wedderburn, [A Theorem on Finite Algebras](https://doi.org/10.1090/S0002-9947-1905-1500717-7), *Transactions of the American Mathematical Society* **6** (1905), 349–352.
- Karen Hunger Parshall, work on the Wedderburn–Dickson priority question.
- Martin Aigner and Günter M. Ziegler, *Proofs from THE BOOK*, chapter on Wedderburn's little theorem.
