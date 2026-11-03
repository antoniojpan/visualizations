# Visualizations

Interactive HTML visualizations used as teaching support material, served with GitHub Pages.

Site: <https://antoniojpan.github.io/visualizations/>

Each page is a self-contained HTML file. Dependencies (Tailwind, Chart.js, Three.js, MathJax, Plotly, D3) are loaded from CDNs, so an internet connection is required. `index.html` is only a catalogue; every visualization has its own stable URL and can be linked directly.

## Contents

### Complex analysis

| Page | Description |
|---|---|
| [`complexvisual.html`](https://antoniojpan.github.io/visualizations/complexvisual.html) | Holomorphic function visualizer (plane grid mapped by $f$). |
| [`complexexponential.html`](https://antoniojpan.github.io/visualizations/complexexponential.html) | Complex exponential $z \mapsto e^z$: horizontal strips wrap around. |
| [`complex-integral.html`](https://antoniojpan.github.io/visualizations/complex-integral.html) | Contour integration as a sum of segments amplitwisted by $f(\gamma(\tau_j))$. |
| [`residuetheorem.html`](https://antoniojpan.github.io/visualizations/residuetheorem.html) | Residue theorem with interactive contours and poles. |

### Fourier series, primes and rhythm

| Page | Description |
|---|---|
| [`fourier.html`](https://antoniojpan.github.io/visualizations/fourier.html) | Fourier epicycles: a drawing decomposed into rotating vectors. |
| [`chebyshev.html`](https://antoniojpan.github.io/visualizations/chebyshev.html) | Prime counting $\pi(x)$ vs. Chebyshev functions. |
| [`locating_ticks.html`](https://antoniojpan.github.io/visualizations/locating_ticks.html) | Dual impulse trains: exponential Fourier convergence. |
| [`locating_ticks_primes.html`](https://antoniojpan.github.io/visualizations/locating_ticks_primes.html) | Mollified zeta zeros vs. prime-power impulse weights. |
| [`polyrhythm_general.html`](https://antoniojpan.github.io/visualizations/polyrhythm_general.html) | Direct tick separation metronome. |
| [`polyrhythm_primes.html`](https://antoniojpan.github.io/visualizations/polyrhythm_primes.html) | Chebyshev polyphony: distributional rhythms of $\psi(e^t)$. |

### Probability and stochastic processes

| Page | Description |
|---|---|
| [`boltzmannD.html`](https://antoniojpan.github.io/visualizations/boltzmannD.html) | Maximum entropy, discrete case (12-sided die). |
| [`boltzmannC.html`](https://antoniojpan.github.io/visualizations/boltzmannC.html) | Maximum entropy, continuous case. |
| [`sdeboat.html`](https://antoniojpan.github.io/visualizations/sdeboat.html) | Boat on a choppy sea: SDE simulation. |
| [`sdetree.html`](https://antoniojpan.github.io/visualizations/sdetree.html) | Stochastic tree growth. |
| [`sdelotkavolterra.html`](https://antoniojpan.github.io/visualizations/sdelotkavolterra.html) | Stochastic Lotka–Volterra. |

### Geometry and linear algebra

| Page | Description |
|---|---|
| [`matrix.html`](https://antoniojpan.github.io/visualizations/matrix.html) | $2\times2$ matrix transformations of the plane. |
| [`4Drepres.html`](https://antoniojpan.github.io/visualizations/4Drepres.html) | Planes, hyperplanes and lines in $\mathbb{R}^4$. |
| [`rotaciongeodesicas.html`](https://antoniojpan.github.io/visualizations/rotaciongeodesicas.html) | Geodesics on an ODE surface, Jacobi twist diagnostics. |

### Teaching (Mat-CCMar)

| Page | Description |
|---|---|
| [`piscina-optimizacion.html`](https://antoniojpan.github.io/visualizations/piscina-optimizacion.html) | Constrained optimization of a swimming pool (Tema 4, Ejercicio 3c): 3D model and the curve $A(h) = 2h^2 + 843.75/h$, comparing the free minimum ($h \approx 5.95$ m) with the feasible optimum ($h = 3$ m). |

## Migration from `ajpancollantes.github.io/cajondes/`

These pages were originally published as `https://ajpancollantes.github.io/cajondes/<name>.html` inside the `ajpancollantes/ajpancollantes.github.io` repository. They now live here and the vault links were rewritten. The old copies are still online; the mapping is one to one:

```
ajpancollantes.github.io/cajondes/<name>.html  ->  antoniojpan.github.io/visualizations/<name>.html
ajpancollantes.github.io/matrix.html           ->  antoniojpan.github.io/visualizations/matrix.html
```

Not migrated here: they are tools and personal pages, not visualizations. They now live in <https://github.com/antoniojpan/tools> (`antoniojpan.github.io/tools/<name>.html`):

| Page | Description |
|---|---|
| `delimiters.html` | LaTeX delimiter converter. |
| `editorxml.html` | Moodle XML question editor (linked from `00 documentacion/10 INNOVA 25-26`). |
| `impresoras_mat.html` | Department printers (internal). |
| `jid26.html` | Moodle quizzes talk, V Jornadas de Innovación Docente UCA. |
| `ligalibros.html` | Family book league. |
| `mezclartablas.html` | Grade mixer. |
| `personajesESDLA.html` | Lord of the Rings character relations. |
| `youtubeplaylists.html` | SheetsTube player. |
