# Can Harper replace the GRH input?

**The outer minor-arc bound has an unconditional replacement. The quantitative binary filter still needs its GRH major-arc argument.** Harper’s estimates do not supply the required common approximation for intermediate denominators. This conclusion concerns the proposed substitution and leaves other possible unconditional methods open.

## Minor arcs

For \(d\le X^\rho\), put \(Z=X/d\). Partial summation against the fixed smooth bump reduces the estimate for \(E_d\) to sharp sums with upper endpoint \(x\in[Z/10,4Z/5]\). The total variation of the bump is absolute. Here \(x\asymp Z\), \(y\le x^{.01}\), \(\log^3x\le y\), and \(\alpha(x,y)\ge .97\), by the same saddle argument as in the manuscript. The last three inequalities hold uniformly after enlarging \(D\).

For each such endpoint, approximate \(d\theta=a/r+\beta\) modulo one at Dirichlet scale \(x^{.55}\). Thus \(r\le x^{.55}\) and \(r|\beta|x\le x^{.45}\). Write \(R=r(1+|\beta|x)\). On the minor arcs one has \(R\gg X^{\nu-\rho}\). Indeed if \(R\le cX^{\nu-\rho}\) for a sufficiently small absolute \(c\), the approximant to \(\theta\) has denominator at most \(dr\le X^\nu\) and displacement \(|\beta|/d\le X^{-1+\nu}\), since \(x\asymp X/d\).

For \(r\le x^{.48}\) we have \(R\le x^{.48}+x^{.45}\). Hence \(2Ry^{3/2}\le\sqrt{x}\) for sufficiently large \(x\), exactly the varying-\(y\) side condition in Harper’s Theorem 1. The normalized bound there is at most \(R^{-1/2+(3/2)(1-\alpha)}(\log x)^{O(1)}\). The factors involving \(u=\log x/\log y\) are included in the logarithmic loss. Thus the power saving in \(X\) is at least
\[
 .455(\nu-\rho)-o(1)=.0004095-o(1)>\nu/4=.00025 .
\]
The \(o(1)\) is uniform. [Harper, Theorem 1 and discussion, pp. 7–8](https://arxiv.org/pdf/1408.1662#page=7)

For \(x^{.48}<r\le x^{.55}\), Harper’s Theorem 1 need not meet its side condition, even at zero displacement near \(r=\sqrt x\). Here \(|\beta|x\le x^{-.03}\) and \(|\beta|\le1/r^2\). The Fouvry–Tenenbaum estimate reproduced by Harper bounds the sharp sum by
\[
 O\!\left(x(1+|\beta|x)\log^3x
 (\sqrt y\,x^{-1/4}+r^{-1/2}+\sqrt{ry/x})\right).
\]
The three savings are at least \(x^{-.245},x^{-.24},x^{-.22}\), respectively. This is \(O(x^{.79})\), while \(\Psi(x,y)\ge x^{.98}\) by comparison with smoothness \((\log x)^{1000}\). Thus this range also saves \(X^{-\nu/4}\) relative to \(\Psi(Z,y)\). Summing over \(d\) uses \(\sum_d d^{-\alpha(X,y)}\ll1\) exactly as in the manuscript. This gives the original minor-arc supremum and fourth-moment estimate. [Harper, pp. 5, 7–8](https://arxiv.org/pdf/1408.1662#page=5)

## Major arcs and the intermediate range

At \(d=1\), the paper takes every denominator \(q\le X^\nu\) and displacement \(|\lambda|=X|\theta-a/q|\le X^\nu\). Harper’s Major Arc Estimate 1 has a numerator-independent main term for \(q\le y^{c_2}\). Its error includes a factor \((1+|\lambda|)y^{-c_2}\). Major Arc Estimate 2 identifies the resulting main term under \(q\le y^{1/4}\) and \(|\lambda|\le\min(y^{c_2'},\exp(c_2'(\log X)^{1/4}))\). Thus both the denominator and the displacement encounter restrictions. The numerator-independence of the main term does not extend past Estimate 1's denominator bound. The related true-saddle approximation of Drappeau and Shao also assumes \(q(1+|\lambda|)\le(\log X)^B\) and \(y\ge(\log X)^{CB}\). [Harper, §2.2](https://arxiv.org/pdf/1408.1662#page=15) · [Drappeau and Shao, Theorem 2.1](https://arxiv.org/pdf/1602.07885#page=4)

Fix \(\eta=1/2\), so \(K\) is fixed, and choose \(q=\lceil\exp(\sqrt{\log X})\rceil\) and \(\theta=1/q\). Then \(y^{c_2}\ll q\ll X^\nu\) eventually. The displacement is zero. The point lies squarely on a manuscript major arc. If reclassified as minor it falls under Harper’s Theorem 1, but the saving furnished there is only \(\exp(-O(\sqrt{\log X}))=X^{-o(1)}\). For an alternative approximant \(a'/r\ne1/q\), \(r|\theta-a'/r|X\ge X/q\), too large for Theorem 1. The example persists across \(|\lambda|\le1\) on this arc, so isolating a measure-zero rational does not account for the mismatch. The same example works with \(q=1\) and \(|\lambda|\asymp\exp(\sqrt{\log X})\) for the displacement restrictions on the common approximation.

Shrinking the major arcs to powers of \(\log X\) therefore loses the polynomial minor-arc saving. Feeding the pointwise \(X^{-o(1)}\) saving into the existing moment-and-Bessel argument cannot give \(O(X^{1-\rho\eta/8})\) exceptions, even before its divisor loss. At the other extreme, retaining the manuscript arcs and inserting the Theorem 1 upper bound gives no numerator-independent error there with which to obtain \(\sum_{(a,q)=1}e(-pa/q)=\mu(q)\). A cancellation or exceptional-set theorem for the missing intermediate contribution would be additional mathematics.

**Decision.** Keep Theorem 2 conditional. The narrower external dependence can be stated precisely if desired. GRH supplies the wide major-arc approximation, while the outer minor arcs may instead use the unconditional estimates above. No manuscript changes made.
