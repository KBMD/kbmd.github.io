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
= \iint_{\mathbb{R}^2} e^{-(x^2+y^2)} \ dx \ dy
$$

$$
= \iint_{\mathbb{R}^2} e^{-r^2} \ r\ dr \ d\theta
$$

$$
= -\frac{1}{2} \int_0^{2\pi} \int_0^\infty -2r\ e^{-r^2} \ dr\ d\theta
$$

$$
= -\frac{1}{2} \int_0^{2\pi} \left[ e^{-r^2} \right]_0^{\infty} \ d\theta
$$

$$
= -\frac{1}{2} \int_0^{2\pi} [ 0 - 1] \ d\theta
$$

$$
= -\frac{1}{2} \ (-1) (2\pi)
$$

$$
A^2 = \pi
$$

So $$ A = \sqrt{\pi} $$.
