**Problem:** find the exact value of

$$
  \int_{-\infty}^{\infty} e^{-x^2} dx 
$$

**Solution** (I don't know who gets credit for this longstanding solution)

Let A = the definite integral above. Then Consider $A^2$:

$$
A^2 = \int_{-\infty}^{\infty} e^{-x^2} dx \int_{-\infty}^{\infty} e^{-y^2} dy \\
$$

$$
\qquad = \iint_{\mathbb{R}^2} e^{-(x^2+y^2)} \ dx \ dy
$$

$$
\qquad = \iint_{\mathbb{R}^2} e^{-r^2} \ r\ dr \ d\theta
$$
