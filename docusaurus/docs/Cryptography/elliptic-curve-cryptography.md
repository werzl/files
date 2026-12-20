# TODO - Elliptic Curve Cryptography
Elliptic-curve cryptography (ECC) is a public-key cryptography approach that builds keys and signatures from the math of elliptic curves over finite fields, delivering comparable security to RSA with much smaller keys (for instance, 256-bit ECC vs. 3072-bit RSA).

![Graph on a Cartesian plane illustrating point addition on a symmetric elliptic curve. A straight line passes through points P and Q on the curve and intersects it at a third point labeled -R above the x-axis. A dashed vertical line reflects -R downward across the x-axis to the resulting sum point labeled R.
](elliptic-curve-graph.png)

> Graph on a Cartesian plane illustrating point addition on a symmetric elliptic curve. A straight line passes through points P and Q on the curve and intersects it at a third point labeled -R above the x-axis. A dashed vertical line reflects -R downward across the x-axis to the resulting sum point labeled R.

## How the math works

- **The curve**: Most standard curves follow a Weierstrass-style formula like y² = x³ + ax + b, restricted to a finite field so coordinates wrap around cleanly instead of running off to infinity.
- **Point addition & "doubling"**: Draw a line through two points on the curve (or take the tangent for a single point), find where it hits the curve again, and reflect across the x-axis.
**Trapdoor (ECDLP)**: Starting from a public base point G and adding it to itself n times gives nG. Your private key is n, your public key is nG, and working backward from nG to n is the elliptic curve discrete logarithm problem.

## References
- https://en.wikipedia.org/wiki/Elliptic-curve_cryptography
- https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/