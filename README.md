# Amer Karim — Maths Lab / معمل الرياضيات

A static study tool that takes the Thanawiya calculus and geometry work from the
sheet to the screen. The page itself is in Arabic, because that is how the
student meets it in the book.

Live page: <https://amerkarim114-hab.github.io/Amer-Karim-Maths-Lab/>

## What is on the page

- **Binomial theorem** — expand (axᵖ + bx^q)ⁿ with exact whole-number
  coefficients, find the coefficient of a chosen power of x, and see the middle
  term; the coefficient sum is checked against (a + b)ⁿ.
- **Compound interest** as an application of the binomial expansion.
- **Derivative and tangent** — type a function, get its derivative symbolically
  and the tangent line at a point.
- **Related rates** — the sliding ladder, the expanding circle, the growing
  sphere, and two cars leaving a junction.
- **Maxima and minima** — the turning points of a function in a window, named.
- **Optimisation** — the biggest open box from a square sheet, and the least
  material for a closed can of fixed volume.
- **Vectors in space and the plane** — dot and cross product, the angle between
  vectors, the plane through three points, the distance from a point to a plane,
  the angle between a line and a plane, and surds in simplest form.

## Why the numbers can be trusted

`mathcore.js` holds all the maths and is loaded by the page and by both test
files. `test.js` is the original smoke test that came with the tool and still
runs unchanged; `test/mathcore.test.mjs` is a fuller suite:

- exact binomial coefficients as BigInt (C(30,15) has no rounding), the
  coefficient sum, the middle term, and the terms that do not exist;
- the parser on the way a student writes an expression (implicit
  multiplication, right-grouping powers, `-x^2`), and the refusals;
- the symbolic derivative checked against a numerical one for six functions;
- turning points, related rates, vectors, planes, surds, and the two
  optimisation answers.

Both suites run in CI on Node 18, 20 and 22.

## Run it

```sh
git clone https://github.com/amerkarim114-hab/Amer-Karim-Maths-Lab.git
cd Amer-Karim-Maths-Lab
node test.js       # the original smoke test
node --test        # 14 test groups
```

Open `index.html` in a browser for the page. No build step, no dependencies, no
network calls.

## Files

- `mathcore.js` — the maths: binomial theorem, parser, derivative, critical
  points, related rates, vectors, surds, optimisation.
- `app.js` — the page logic.
- `index.html`, `style.css` — the page.
- `test.js` — the original smoke test, kept as it was.
- `test/mathcore.test.mjs` — the fuller suite.
- `.github/workflows/ci.yml` — runs both suites on Node 18, 20 and 22.

## Licence

MIT. See `LICENSE`.

Built by Amer Karim.
