---
title: "Chaos from First Principles: My First Summer of Research"
date: 2026-12-01
tags: [physics, chaos theory, nonlinear dynamics, research, python]
summary: "A summer of chaos theory with Dr. Sudeshna Sinha at IISER Mohali: a chaotic map that dies on a computer after 53 steps, the road from the logistic map to the Lorenz attractor, and the open repository that grew out of it."
draft: false
---

## How it started

I wanted to explore the field. So I wrote to **Dr. Sudeshna Sinha** at IISER Mohali and we talked, and the summer was set: study chaos theory, from Strogatz.

The format was simple. I studied from Strogatz, and Dr. Sinha shared her own recorded lectures with me. We met **once a week, one on one**. The order of topics in everything below follows those lectures.

## What is chaos, exactly?

Chaos is random-looking, unpredictable behaviour in a system whose equations contain *no randomness at all*. The three-body problem is the classic example. Two kinds of system matter:

- **Maps** evolve in discrete steps: \(x_{n+1}=F(x_n)\). The whole dynamics is iterating a function.
- **Flows** evolve continuously: \(\dot{\mathbf x}=\mathbf F(\mathbf x)\).

The dimension \(N\) decides who is allowed to be chaotic. A flow needs \(N\ge3\). An invertible map needs \(N\ge2\). But a **non-invertible** map can be chaotic already at \(N=1\), because it can *fold*: two different points land on the same one. That made one-dimensional maps the natural place to start.

## Part 1: stretching and folding

The first maps I met were the **tent map**,

\[
  x_{n+1}=1-2\left|x_n-\tfrac12\right|,
\]

and the **shift (doubling) map**, \(x_{n+1}=2x_n \bmod 1\).

![The tent map](/assets/images/01_tent_map.png)
![The shift map](/assets/images/02_shift_map.png)

Each does two jobs. **Stretching** pulls nearby points apart by a factor of \(2\) every step, which is exponential divergence of trajectories. **Folding** (or wrapping) keeps everything inside \([0,1]\).

The shift map shows the idea most clearly in binary. Write \(x_0=0.a_1a_2a_3\ldots_2\). Doubling and dropping the integer part gives \(x_1=0.a_2a_3a_4\ldots_2\): **every iteration shifts the digits one place to the left.** A digit far out in the expansion has no effect at first, but step by step it moves to the front. An exact start gives an exact orbit; an approximate start does not give an approximate orbit.

## Part 2: the chaotic map that dies on a computer

To see this, I iterated both maps in Python from a random start: first Python's `random.random()`, then 64 random bits straight from the operating system (`os.urandom`).

Every run did the same thing. The orbit looked chaotic for about 50 steps, then went to exactly \(0\) and stayed there. My comment in the original script reads "weird but understandable", with a guess that it was an error "at the 65th bit".

![Tent map at slope 2 collapses to 0](/assets/images/03_tent_collapse_mu2.png)
*Tent map at slope 2, \(x_0=0.5118216247002567\). Chaotic, then exactly \(0\) at step 52.*

The guess was close, and the real reason is clean. A 64-bit float stores **53 significant bits**. For a start of the form \(x_0=k/2^{53}\) (which is what `random.random()` produces), write \(k=2^t m\) with \(m\) odd. Multiplying by \(2\) and subtracting \(1\) are both exact in binary, so the float orbit *is* the exact orbit:

\[
  x_n=\frac{2^n k \bmod 2^{53}}{2^{53}}.
\]

Now \(2^n k=2^{n+t}m\) with \(m\) odd, and that is divisible by \(2^{53}\) exactly when \(n+t\ge53\). So the orbit hits exactly \(0\) at step \(n=53-t\), and zero maps to zero. For odd \(k\), half of all starts, that is step \(53\) on the nose. The computer is not generating chaos. It is *consuming* the 53 binary digits it started with.

![Float orbit versus exact orbit](/assets/images/06_float_vs_exact.png)
*Error of the float64 doubling map against the exact orbit (computed with rational arithmetic) from \(x_0=\tfrac13\). The error doubles every step until it is as large as the interval, near step 54.*

I checked this on 500 random seeds: the collapse step equalled \(53-t\) in every single case, ranging from step 39 to 53, with 237 of the 500 at exactly 53. The `os.urandom` seeds behave slightly differently, because a 64-bit integer divided by \(2^{64}-1\) keeps finer bits than \(k/2^{53}\): those collapsed between steps 40 and 61, and 34% after step 53. The tent map collapses exactly one step after the doubling map in all 500 seeds, since just before the doubling orbit reaches \(0\) it passes through \(\tfrac12\), and the tent map sends \(\tfrac12\to1\to0\).

![Histogram of collapse step](/assets/images/05_collapse_histogram.png)
*Step at which the doubling map hits \(0\), for 500 seeds. The peak sits at 53, the width of the float64 significand.*

The control experiment is to change the slope from \(2\) to \(1.99\). Multiplying by \(1.99\) is not a bit shift, every product rounds and creates new low-order bits, and the orbit never collapses:

![Tent map at slope 1.99 does not collapse](/assets/images/04_tent_no_collapse_mu1p99.png)
*Same start, slope 1.99. None of the 500 seeds reached \(0\) in 300 iterations.*

I do not have a proof of why \(1.99\) never collapses, and the report says so. What I take from it: **finite precision does not merely add small errors to a chaotic orbit. At slope exactly \(2\) it replaces the orbit with a different one that ends at a fixed point.**

## Part 3: the logistic map and the road to chaos

The logistic map is chaos from a one-line rule:

\[
  x_{n+1}=r\,x_n(1-x_n),\qquad0\le r\le4.
\]

It began as a population model: \(r x_n\) is growth and \(-r x_n^{2}\) is the brake. It stays inside \([0,1]\) because its maximum is \(F\left(\tfrac12\right)=\tfrac r4\le1\).

Stability analysis told the story step by step. A fixed point \(x^*\) is stable when its multiplier \(\lambda=F'(x^*)\) satisfies \(\lvert\lambda\rvert<1\).

- \(x^*=0\) is stable for \(r<1\).
- At \(r=1\) stability passes to \(x^*=1-\tfrac1r\) (a **transcritical bifurcation**), whose multiplier is \(2-r\), so it is stable for \(1<r<3\).
- At \(r=3\) the multiplier hits \(-1\) and a **period-2 cycle** is born. Multiplying \(F'\) around the two points of the cycle gives \(\lambda_2=-r^{2}+2r+4\), so the cycle is stable for \(3<r<1+\sqrt6\approx3.449\).

After that the algebra is impossible by hand but the pattern continues: periods 4, 8, 16, piling up near \(r_\infty\approx3.5699\), and beyond that, chaos threaded with windows of order. The widest is the period-3 window at \(r=1+\sqrt8\), born from nothing in a tangent (saddle-node) bifurcation and surrounded by **intermittency**: long, almost periodic stretches broken by chaotic bursts.

My first time series, at \(r=3.5\), \(x_0=0.456\), showed a transient and then a clean cycle. My original notes described it as period 3. The numbers say period 4, with values \(0.3828,\ 0.5009,\ 0.8269,\ 0.8750\). I corrected the notes, and that is exactly why a bifurcation diagram throws the transient away.

![Time series at r = 3.5](/assets/images/07_logistic_r3p5.png)

![Bifurcation diagram of the logistic map](/assets/images/08_bifurcation_diagram.png)
*For each \(r\), the long-run values of \(x_n\).*

My first version of this plot included the transients and came out as a grey smear. The final one discards the transient for each of \(10^4\) values of \(r\) and plots only what the orbit settles to.

Two more numbers came out of it. The **Lyapunov exponent**, which measures how fast nearby orbits separate, is negative on stable cycles, zero at each doubling, and positive in the chaos. At \(r=4\) I get \(0.6932\), against the exact \(\ln2=0.6931\).

![Bifurcation diagram with Lyapunov exponent](/assets/images/09_bifurcation_with_lyapunov.png)

And the cascade is universal: the ratio of successive bifurcation intervals tends to \(\delta=4.6692\ldots\) I measured \(\delta_8=4.669199\) from the superstable parameters, and the second constant (the scaling of the prong widths) comes out at \(\alpha_7=-2.50291\) against the literature \(-2.502907875\). My lecture notes had quoted \(-2.5028\); the fourth decimal place was off, and the computation settled it.

## Part 4: flows, potentials and bifurcations

The second half of the summer moved from maps to flows, \(\dot x=f(x)\). A one-dimensional flow cannot oscillate: trajectories cannot cross, so the point just slides to a fixed point or off to infinity. For a small deviation \(\eta=x-x^*\),

\[
  \dot\eta=f'(x^*)\,\eta\quad\Longrightarrow\quad\eta(t)=\eta_0\,e^{f'(x^*)t},
\]

so the point is stable if \(f'(x^*)<0\) and unstable if \(f'(x^*)>0\).

The **overdamped** picture made it click. Write \(f(x)=-V'(x)\) and the particle simply rolls downhill in a potential: minima are stable, maxima unstable. For \(\dot x=x-x^{3}\) the potential is \(V=-\tfrac12x^{2}+\tfrac14x^{4}\), a double well with stable states at \(x=\pm1\).

Then came the zoo of bifurcations, each with its normal form:

| Bifurcation | Normal form | What happens |
|---|---|---|
| Saddle-node | \(\dot x=r+x^{2}\) | two fixed points collide and annihilate |
| Transcritical | \(\dot x=rx-x^{2}\) | two fixed points swap stability |
| Supercritical pitchfork | \(\dot x=rx-x^{3}\) | a stable point splits into two |
| Subcritical pitchfork | \(\dot x=rx+x^{3}-x^{5}\) | coexisting states, jumps and hysteresis |

The subcritical pitchfork surprised me most. Setting \(f(x)=0\) gives \(x^2=\tfrac{1\pm\sqrt{1+4r}}{2}\), real only for \(r\ge-\tfrac14\). On a fixed point the slope simplifies to \(f'=2x^2\left(1-2x^2\right)\), so the outer branch is stable and the inner one unstable, and for \(-\tfrac14<r<0\) the origin and the large-amplitude states are *all* stable at once. Which one you reach depends on where you start. Sweep \(r\) up and back down and you do not retrace your path:

![Hysteresis in the subcritical pitchfork](/assets/images/10_hysteresis.png)
*Blue: \(r\) swept up. Orange: swept back down. The jump up happens near \(r=0.021\) rather than exactly \(0\), because near the bifurcation the relaxation is slow.*

That lack of reversibility is **hysteresis**, the idea behind switching and memory in real systems.

## Part 5: three dimensions

Chaos in a flow needs three dimensions, so I ended the summer on the **Lorenz** system,

\[
  \dot x=\sigma(y-x),\qquad\dot y=x(\rho-z)-y,\qquad\dot z=xy-\beta z,
\]

with \(\sigma=10\), \(\beta=\tfrac83\), \(\rho=28\), integrated with SciPy.

![The Lorenz attractor](/assets/images/11_lorenz.png)

The trajectory never repeats and never leaves a bounded region. To check that it is really chaotic I started pairs of trajectories \(10^{-10}\) apart and fitted the growth of their separation: the slope is \(0.902\), which is \(0.4\%\) from the literature value \(0.9056\) for the largest Lyapunov exponent. The full spectrum I computed is \((+0.9095,\,-0.0008,\,-14.5754)\), and the three add up to \(-13.666667=-(\sigma+1+\beta)\), as they must.

There is also a hidden one-dimensional map. Record only the successive maxima of \(z\), and plot each against the previous one:

![Lorenz maxima map](/assets/images/12_lorenz_zmax_map.png)

A tent-shaped curve appears. A three-dimensional flow, reduced to a one-dimensional map, and we are back at Part 1.

The **Rössler** system (\(a=b=0.2\), \(c=5.7\)) gave me a bifurcation diagram of a flow, by recording the local maxima of \(x(t)\) for each value of the parameter \(c\). It shows the same period-doubling route to chaos as the logistic map:

![Rössler bifurcation diagram](/assets/images/13_rossler_bifurcation.png)

## What came after the summer

The internship ended with scripts and handwritten notes. In 2026 I rebuilt it as a repository, and kept going in the same spirit: take an idea, derive it, code it, and compare against a known value. A few highlights:

- **Universality.** A completely different map, \(r\sin(\pi x)\), has the same Feigenbaum constants. Different formula, same \(4.669\ldots\) and \(-2.5029\ldots\).
- **Synchronisation.** Two logistic maps at \(r=4\), coupled with strength \(\epsilon\), lock onto the same chaotic orbit exactly when the transverse Lyapunov exponent \(\ln 2+\ln|1-2\epsilon|\) is negative, which gives \(\tfrac14<\epsilon<\tfrac34\). The simulation agrees: on a grid of 400 values it syncs for \(0.251\le\epsilon\le0.749\).

  ![Synchronisation window](/assets/images/14_synchronisation.png)

- **Controlling chaos.** At \(r_0=3.9\) the fixed point repels, but waiting for the chaotic orbit to wander near it and then nudging \(r\) by a small amount pins it there. All 1000 starting points were captured; median capture took 52 steps.

  ![OGY control](/assets/images/15_ogy_control.png)

- **Higher dimensions.** The Hénon map (an invertible 2D map, chaotic as the \(N\ge2\) rule says), Arnold's cat map and the standard map.

  ![The Hénon attractor](/assets/images/16_henon.png)

- **The Mandelbrot connection.** The logistic map's bifurcation diagram is a slice through the Mandelbrot set.

  ![Mandelbrot set and logistic bifurcation diagram](/assets/images/17_mandelbrot.png)

- **Measuring chaos from data.** Delay embedding, false nearest neighbours, correlation dimension, the 0-1 test, and the predictability horizon.
- **Chaos as a random number source.** The logistic map at \(r=4\) passes the simple statistical tests on \(10^6\) bits, and the tent map fails them. But its whole future is set by one 53-bit number, so this is a demonstration, not a random number generator.

Some things I could not settle, and the report says so rather than hiding it: why the slope-\(1.99\) tent map never collapses, and why my Rössler Lyapunov exponent sits \(7.6\%\) above the literature value.

## What I took away

1. **Simple rules can hide enormous complexity.** One line, \(rx(1-x)\), contains period doubling, universality and chaos.
2. **Simulations are only as good as their arithmetic.** The most memorable result of the summer was a map that "died" because of the 53-bit significand.
3. **Analysis and numerics need each other.** Pencil-and-paper stability analysis told me *where* to look; the plots showed me what was there. And a plot caught my notes being wrong more than once (period 3 versus 4, and a fourth decimal place).
4. **Plot everything.** Almost every idea I understood properly, I understood because I plotted it first.
5. **Say what you did not do.** Every number in the report comes with the script that made it, literature values are labelled as comparisons, and there is a section of things not yet done.

## Everything is open

The repository has the full report ("Maps, flows and chaos", with every derivation written step by step), 33 experiment scripts that regenerate every figure, a test suite, and CI: [github.com/nirbhik-cell/Chaos](https://github.com/nirbhik-cell/Chaos). To rebuild every figure:

```
pip install -e ".[dev]"
python -m chaos.cli figures --all
```

## Thank you

To **Dr. Sudeshna Sinha** for taking me on, for the lectures, and for the weekly one-on-one conversations that shaped the whole summer.

## References

- S. H. Strogatz, *Nonlinear Dynamics and Chaos*.
- Dr. Sudeshna Sinha's recorded lectures on nonlinear dynamics and chaos.
- R. M. May, "Simple mathematical models with very complicated dynamics", *Nature* **261**, 459 (1976).
- M. J. Feigenbaum, "Quantitative universality for a class of nonlinear transformations", *J. Stat. Phys.* **19**, 25 (1978).
- E. N. Lorenz, "Deterministic nonperiodic flow", *J. Atmos. Sci.* **20**, 130 (1963).
- O. E. Rössler, "An equation for continuous chaos", *Phys. Lett. A* **57**, 397 (1976).
- J. Sundnes, *Solving Ordinary Differential Equations in Python*, <https://sundnes.github.io/solving_odes_in_python/ode_book.pdf>.
