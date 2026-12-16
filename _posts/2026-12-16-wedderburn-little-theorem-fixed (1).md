---
title: "When finiteness forces commutativity"
category: "Algebra"
description: "From Hamilton's quaternions to Wedderburn's little theorem: why a finite world cannot sustain noncommutative division."
author: "Amit Phogat"
symbol: "𝔽"
---

<div markdown="0" class="epsilon-essay-body" style="min-width:0;max-width:100%;overflow-wrap:break-word;">
<p>There are mathematical rules that become so familiar that we forget they are rules at all. Multiplication is a good example. Whether we write two times three or three times two, the answer is the same. The order seems irrelevant.</p>
<p>But must multiplication always behave this way? And, more interestingly, if we allow multiplication to be noncommutative, can the resulting number system still admit division?</p>
<p>The answer to the second question is yes. The answer changes dramatically, however, when we insist that the number system have only finitely many elements.</p>
<h2>A discovery on a bridge</h2>
<p>On 16 October 1843, William Rowan Hamilton discovered the quaternions while walking in Dublin. In the famous account of the discovery, he carved their defining relations into Brougham Bridge:</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[i^2=j^2=k^2=ijk=-1.\]</div>
<p>Hamilton had found a way of extending the complex numbers to a four-dimensional real algebra. A quaternion is an expression of the form</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{gathered}x=a+bi+cj+dk,\\a,b,c,d\in\mathbb R.\end{gathered}\]</div>
<p>Its multiplication is associative, but something familiar has been lost:</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[ij=k,
\qquad ji=-k.\]</div>
<p>Thus the order of multiplication matters. Yet division survives. If we define</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\overline{x}=a-bi-cj-dk,\]</div>
<p>then</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{aligned}x\overline{x}&amp;=\overline{x}x\\&amp;=a^2+b^2+c^2+d^2.\end{aligned}\]</div>
<p>For every nonzero quaternion, the right-hand side is positive. Hence</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[x^{-1}=\frac{\overline{x}}{a^2+b^2+c^2+d^2}.\]</div>
<p>The quaternions, denoted by <span>\(\mathbb H\)</span>, form a <em>division ring</em>, but not a field. We can divide without being able to interchange the factors of a product.</p>
<figure style="margin: 2rem auto; max-width: 420px; text-align:center;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 210" width="100%" role="img" aria-label="Cyclic products ij equals k, jk equals i, ki equals j" style="display:block;height:auto;background:#f5f3e9;border-radius:6px;">
<defs><marker id="wed-cycle" markerWidth="7" markerHeight="7" refX="6" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#59735a"/></marker></defs>
<g fill="none" stroke="#59735a" stroke-width="1.5" marker-end="url(#wed-cycle)"><path d="M145 42 Q90 50 73 132"/><path d="M91 155 Q160 180 229 155"/><path d="M247 132 Q230 50 175 42"/></g>
<g fill="#344e41" font-family="Georgia,serif" font-size="23" text-anchor="middle" font-style="italic"><text x="160" y="40">i</text><text x="69" y="157">j</text><text x="251" y="157">k</text></g>
<g fill="#836044" font-family="Georgia,serif" font-size="15" text-anchor="middle"><text x="80" y="76">ij = k</text><text x="160" y="190">jk = i</text><text x="240" y="76">ki = j</text></g>
</svg><figcaption style="font-size:.82em;line-height:1.45;margin-top:.6rem;">Following the arrows gives the positive products. Reversing either pair changes the sign.</figcaption></figure>

<p>This is the distinction that makes our theorem interesting.</p>
<h2>What happens in a finite world?</h2>
<p>A division ring is a nonzero associative ring with identity in which every nonzero element has a multiplicative inverse. A field is a commutative division ring.</p>
<p>We already know finite examples of fields. Arithmetic modulo a prime gives us the field</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\mathbb F_p=\mathbb Z/p\mathbb Z.\]</div>
<p>But finite fields need not have prime cardinality. Consider, for example,</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\mathbb F_4=\mathbb F_2[t]/(t^2+t+1).\]</div>
<p>The polynomial in the denominator is irreducible over <span>\(\mathbb F_2\)</span>. Writing <span>\(\alpha\)</span> for the residue class of <span>\(t\)</span>, the four elements are</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[0,\quad 1,\quad \alpha,\quad \alpha+1.\]</div>
<p>Since <span>\(\alpha^2=\alpha+1\)</span>, we have</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\alpha(\alpha+1)=1.\]</div>
<p>Every nonzero element is invertible, and multiplication is commutative.</p>
<p>The quaternions give us noncommutative division; finite fields give us finite division. Can we combine these two features? Is there a finite analogue of the quaternions, at least in the sense of a noncommutative division ring?</p>
<h2>Chicago, 1905</h2>
<p>During the academic year 1904–1905, the Scottish mathematician Joseph H. M. Wedderburn spent time at the University of Chicago, where he worked in close contact with Leonard Eugene Dickson. The structure of finite division algebras was a natural question in the algebraic research of the time.</p>
<p>In July 1905, Wedderburn's paper <em>A Theorem on Finite Algebras</em> appeared in the Transactions of the American Mathematical Society. It contained three arguments for a striking result.</p>
<blockquote>
<p><strong>Wedderburn's little theorem (1905).</strong> Every finite division ring is a field.</p>
</blockquote>
<p>The history of the proof is subtler than the theorem's name suggests. Dickson also found a proof in 1905, but acknowledged Wedderburn's priority. Later historical work of Karen Hunger Parshall pointed out a gap in Wedderburn's first argument and argued that Dickson had obtained the first correct proof.</p>
<p>Several proofs followed over the years. The one we explore here is due to Ernst Witt, from 1931. Its central idea is to turn a failure of commutativity into an impossible divisibility relation between integers.</p>
<h2>Counting what commutes</h2>
<p>Let <span>\(D\)</span> be a finite division ring. Rather than studying all products at once, we first look at the elements that commute with everything:</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{aligned}F&amp;=Z(D)\\&amp;=\{a\in D: ax=xa\ \\&amp;\qquad\text{for all }x\in D\}.\end{aligned}\]</div>
<p>This is the centre of <span>\(D\)</span>. It is a field: it is closed under the ring operations, its nonzero elements have inverses in the centre, and its multiplication is commutative by definition.</p>
<p>Suppose <span>\(|F|=q\)</span> and <span>\([D:F]=n\)</span>. Since <span>\(D\)</span> is an <span>\(n\)</span>-dimensional vector space over <span>\(F\)</span>, we have</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[|D|=q^n.\]</div>
<p>Our task is now to prove that <span>\(n=1\)</span>. Assume, for a contradiction, that <span>\(n&gt;1\)</span>.</p>
<p>For an element <span>\(a\in D\)</span> outside the centre, consider its centralizer</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[C_D(a)=\{x\in D:xa=ax\}.\]</div>
<p>This is a proper division subring containing <span>\(F\)</span>. In particular, if <span>\([C_D(a):F]=d_a\)</span>, then</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[|C_D(a)|=q^{d_a}.\]</div>
<p>We may regard <span>\(D\)</span> as a left vector space over <span>\(C_D(a)\)</span>. Taking dimensions over <span>\(F\)</span> shows that <span>\(d_a\mid n\)</span>. Since the centralizer is proper, <span>\(d_a&lt;n\)</span>.</p>
<p>Now let the multiplicative group <span>\(G=D^\times\)</span> act on itself by conjugation. The orbit of a noncentral element <span>\(a\)</span> has size</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\frac{|G|}{|C_G(a)|}=\frac{q^n-1}{q^{d_a}-1}.\]</div>
<p>Central nonzero elements have singleton orbits, and there are exactly <span>\(q-1\)</span> of them. Choosing one representative from each noncentral conjugacy class, the class equation becomes</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{aligned}q^n-1&amp;=q-1\\&amp;\quad+\sum_{r=1}^{s}\frac{q^n-1}{q^{d_r}-1},\end{aligned}\]</div>
<p>where each <span>\(d_r\)</span> is a proper divisor of <span>\(n\)</span>.</p>
<p>Here is the turning point. A question about the commutativity of a ring has become an equation involving ordinary integers. What can we say about the common divisors of the terms on its right-hand side?</p>
<h2>An unexpected visit to the complex plane</h2>
<p>For a positive integer <span>\(m\)</span>, let <span>\(\Phi_m(X)\)</span> denote the <span>\(m\)</span>-th cyclotomic polynomial. Its roots are precisely the primitive <span>\(m\)</span>-th roots of unity. The familiar factorization</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[X^m-1=\prod_{e\mid m}\Phi_e(X)\]</div>
<p>comes from partitioning all the <span>\(m\)</span>-th roots of unity according to their exact orders. The cyclotomic polynomials have integer coefficients, as follows inductively from this factorization and division by monic polynomials.</p>
<p>For example, the roots of <span>\(X^4-1\)</span> are <span>\(1,-1,i,-i\)</span>, and</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[X^4-1=(X-1)(X+1)(X^2+1).\]</div>
<p>Here <span>\(\Phi_4(X)=X^2+1\)</span>.</p>
<p>The important observation is that whenever <span>\(d\mid n\)</span> and <span>\(d&lt;n\)</span>,</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\frac{X^n-1}{X^d-1}=\prod_{\substack{e\mid n\\e\nmid d}}\Phi_e(X).\]</div>
<p>In particular, <span>\(\Phi_n(X)\)</span> occurs in the product, because <span>\(n\)</span> does not divide <span>\(d\)</span>. Evaluating at <span>\(X=q\)</span>, we find that <span>\(\Phi_n(q)\)</span> divides every noncentral summand in the class equation. It also divides <span>\(q^n-1\)</span> itself.</p>
<p>Subtracting these summands from the left-hand side, we conclude that</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\Phi_n(q)\mid(q-1).\]</div>
<p>But this divisibility is impossible. To understand why, we need only look at the unit circle.</p>
<p>If <span>\(\zeta\)</span> is a primitive <span>\(n\)</span>-th root of unity and <span>\(n&gt;1\)</span>, then <span>\(\zeta\neq 1\)</span>. Consequently,</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{aligned}|q-\zeta|^2&amp;=(q-1)^2\\&amp;\quad+2q(1-\operatorname{Re}\zeta)\\&amp;&gt;(q-1)^2.\end{aligned}\]</div>
<p>Geometrically, among all points on the unit circle, the point <span>\(1\)</span> is closest to the real number <span>\(q&gt;1\)</span>. Every other point lies strictly farther away.</p>
<figure style="margin: 2rem auto; max-width: 460px; text-align:center;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 220" width="100%" role="img" aria-label="Unit circle showing the distance from q to zeta exceeds the distance from q to 1" style="display:block;height:auto;background:#f5f3e9;border-radius:6px;">
<g stroke="#b0b5a7" stroke-width=".8"><path d="M20 110H320M110 15V205"/></g>
<circle cx="110" cy="110" r="72" stroke="#59735a" stroke-width="1.3" fill="none"/>
<g fill="#93a98b"><circle cx="182.000" cy="110.000" r="2.5"/><circle cx="160.912" cy="59.088" r="2.5"/><circle cx="110.000" cy="38.000" r="2.5"/><circle cx="59.088" cy="59.088" r="2.5"/><circle cx="38.000" cy="110.000" r="2.5"/><circle cx="59.088" cy="160.912" r="2.5"/><circle cx="110.000" cy="182.000" r="2.5"/><circle cx="160.912" cy="160.912" r="2.5"/></g>
<path d="M110 110L160.912 59.088" fill="none" stroke="#93a98b" stroke-dasharray="3 4"/>
<path d="M182 110H254" stroke="#59735a" stroke-width="2.3"/>
<path d="M160.912 59.088L254 110" stroke="#a26e4e" stroke-width="2.1"/>
<g fill="#344e41"><circle cx="110" cy="110" r="2.5"/><circle cx="182" cy="110" r="3"/><circle cx="254" cy="110" r="3.5"/><circle cx="160.912" cy="59.088" r="3.5"/></g>
<g fill="#344e41" font-size="14" font-family="Georgia,serif"><text x="97" y="127">0</text><text x="177" y="129">1</text><text x="250" y="129">q</text><text x="164" y="51">ζ</text><text x="204" y="103">q − 1</text><text x="214" y="72" fill="#a26e4e">|q − ζ|</text><text x="305" y="128">Re</text><text x="116" y="24">Im</text></g>
</svg><figcaption style="font-size:.82em;line-height:1.45;margin-top:.6rem;">The geometric heart of Witt's proof. The distance from q to any point on the unit circle other than 1 exceeds q − 1. (Illustrated with q = 2.)</figcaption></figure>

<p>Taking the product over the primitive roots gives</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[\begin{aligned}
|\Phi_n(q)|
&amp;=\prod_{\zeta\,\text{primitive}}|q-\zeta|\\
&amp;&gt;(q-1)^{\varphi(n)}\\
&amp;\ge q-1,
\end{aligned}\]</div>
<p>where <span>\(\varphi\)</span> is Euler's totient function. A nonzero integer whose absolute value exceeds <span>\(q-1\)</span> cannot divide <span>\(q-1\)</span>. This contradiction shows that our assumption <span>\(n&gt;1\)</span> was false.</p>
<p>Therefore <span>\(n=1\)</span>, so <span>\(D=F=Z(D)\)</span>. Multiplication in <span>\(D\)</span> is commutative, and <span>\(D\)</span> is a field. <span>\(\square\)</span></p>
<h2>What finiteness has given us</h2>
<p>There is a useful consequence that extends the reach of the theorem. Suppose <span>\(R\)</span> is a finite nonzero associative ring with identity and no zero divisors, without assuming commutativity.</p>
<p>For any nonzero <span>\(a\in R\)</span>, the map</p>
<div class="epsilon-equation" style="max-width:100%;overflow-x:auto;">\[R\longrightarrow R,
\qquad x\longmapsto ax\]</div>
<p>is injective by cancellation. Since <span>\(R\)</span> is finite, it is also surjective. Thus <span>\(ax=1\)</span> for some <span>\(x\in R\)</span>. The same argument for right multiplication gives a left inverse, which necessarily agrees with the right inverse.</p>
<p>So <span>\(R\)</span> is a division ring, and Wedderburn's theorem tells us that it is a field. Finiteness gives us both division and commutativity, once zero divisors have been excluded.</p>
<p>Notice that finite noncommutative rings certainly exist: the ring of two-by-two matrices over <span>\(\mathbb F_2\)</span> has sixteen elements. But it contains nonzero singular matrices, so it is not a division ring. The theorem forbids a very particular combination of properties, not noncommutativity itself.</p>
<h2>Why I like this theorem</h2>
<p>The proof starts with a ring, passes through the conjugacy classes of a group, discovers a divisibility condition in the integers, and finally resolves it using distances in the complex plane.</p>
<p>None of these transitions is accidental. The centre measures commutativity, the class equation measures its failure, and the roots of unity reveal that this failure is incompatible with finiteness.</p>
<p>What I find particularly beautiful is that commutativity was never assumed. It emerged as a consequence of other axioms and a restriction on size.</p>
<p>Hamilton showed us that division does not require commutativity. Wedderburn and Dickson showed us that, in a finite world, it does.</p>
<h2>Further reading</h2>
<ul>
<li>John Voight, <a href="https://doi.org/10.1007/978-3-030-56694-4_1">Quaternion Algebras: Introduction</a>, 2021.</li>
<li>J. H. Maclagan-Wedderburn, <a href="https://doi.org/10.1090/S0002-9947-1905-1500717-7">A Theorem on Finite Algebras</a>, <em>Transactions of the American Mathematical Society</em> <strong>6</strong> (1905), 349–352.</li>
<li>Karen Hunger Parshall, work on the Wedderburn–Dickson priority question.</li>
<li>Martin Aigner and Günter M. Ziegler, <em>Proofs from THE BOOK</em>, chapter on Wedderburn's little theorem.</li>
</ul>

</div>
