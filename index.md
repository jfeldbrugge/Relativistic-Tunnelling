---
title: Additional Video Material - *Relativistic Tunnelling*
author: Job Feldbrugge
header-includes:
  - |
    ```{=html}
    <link rel="icon" href="figures/icon.png" type="image/x-icon">
    ```
include-before:
  - |
    ```{=html}
    <div class="topnav">
      <a href="https://jfeldbrugge.github.io/">Home</a>
      <a href="https://jfeldbrugge.github.io/Projects-and-Codes/">Projects and Code</a>
    </div>
    ```
---

This page accompanies the notes *Relativistic Tunnelling* [link to follow]. A relativistic particle of mass $m$ crosses the static Lorentz scalar barrier $V(x) = V_0\,\mathrm{sech}^2(x/L)$ in $1+1$ dimensions, and its Feynman propagator sums over the worldlines between two events. The animations follow the classical worldlines along a deformation from the free Euclidean particle, where a single worldline contributes beyond doubt, to the physical propagator, and decide which worldlines contribute at five final events. All animations use $m = c = L = 1$, the barrier height $v = V_0/(mc^2) = 0.5$ and the initial event $x_0 = -3$ or $x_0 = -5$.

---

**How to read the animations.** The deformation rotates the lapse and the time metric by an angle $\theta$, $N = e^{-\mathrm{i}\theta}n$ with $n > 0$ and $g_{00} = -e^{-2\mathrm{i}\theta}$, and scales the barrier height $v$. The worldline action becomes
$$
S_{\theta, v}[t, x; n] = \int_0^1 \left[\frac{-e^{-\mathrm{i}\theta}\,\dot t^{2} + e^{\mathrm{i}\theta}\,\dot x^2}{2n} - e^{-\mathrm{i}\theta}\,n\left(\frac12 + v\,\mathrm{sech}^2x\right)\right]\mathrm{d}\lambda\,,
$$
and the deformed propagator equals the Feynman propagator at the complex time difference $e^{-\mathrm{i}\theta}T$, which a spectral sum over the scattering states of the barrier evaluates exactly. At $\theta = \pi/2$ the weight $e^{\mathrm{i}S/\hbar}$ is real and bounded, because $\frac12 + V > 0$. With the barrier switched off there, the integral is Gaussian and the free Euclidean worldline, with $S = \mathrm{i}\sqrt{T^2 + \Delta x^2}$, is its only saddle point. The path has two legs, shown in the right panel. Leg A raises the barrier from $v = 0.002$ to $v = 0.5$ at $\theta = \pi/2$, while the weight stays real. Leg C rotates $\theta$ from $\pi/2$ to $0$ at $v = 0.5$, back to real time. Any path between the same endpoints ends in the same set of contributing worldlines, since the decomposition of the real integration cycle into steepest-descent cycles at the end is unique. Paths differ only in where the Stokes jumps occur.

The left panel shows the energies $\varepsilon$ of all worldlines in the complex plane, which solve $\Delta t = \varepsilon N(\varepsilon)$ on the sheets of the closed-form lapse. The middle panel shows the Borel plane, with each worldline at the absolute position $\tau = -\mathrm{i}S$ and a trail of its past positions. The dashed line is the Stokes ray of each relevant worldline, $\mathrm{Im}\,\tau = \mathrm{Im}\,\tau_r$ with $\mathrm{Re}\,\tau > \mathrm{Re}\,\tau_r$. A worldline can change its weight only where it crosses this ray, where it is subdominant to the relevant one. The crossing is a necessary condition. Whether the jump occurs depends on the Stokes constant $K_{jl}$ between the two worldlines, the residue of the Borel transform of the series of $j$ at the singularity of $l$. The animations at $x_0 = -5$ draw these constants as red adjacency edges. At the final event the Borel–Padé analysis of the series of each worldline measures them, and the higher-order Stokes update $K_{jl} \to K_{jl} \pm K_{jk}K_{kl}$ carries them back along the path, wherever a worldline crosses the edge between two others. When a worldline crosses the Stokes ray of a relevant one with a nonzero edge, the South-East rule $n_l \to n_l \pm n_jK_{jl}$ fires: the edge glows gold, a label gives the new weight, and the animation pauses. The box in the middle panel lists the relevant worldlines and their weights. In the normalisation continued along the homotopy the constants come out as Gaussian integers. The right panel shows the path in $(\theta, v)$ and the ratio of the exact propagator to the one-loop term $A\,e^{\mathrm{i}S/\hbar}$ of the relevant worldline at $\hbar = 0.5$, which tends to $1$ when the relevant worldline alone builds the propagator.

The closed-form action fixes each worldline only up to its windings about the poles of the barrier at $x = \mathrm{i}\pi/2 + \mathrm{i}\pi k$, each of which shifts $\tau$ by $2\pi\sqrt{2v}$. The homotopy follows the winding by continuity from its start, so a grey track may show a member of the tower other than the one that ends at the final event (Section VIII of the notes).

---

## The crossing at $(x_0, x_1, \Delta t) = (-3, 3, 8)$

**Description:** The events lie across the barrier, inside the light cone. The free Euclidean worldline deforms into the real worldline that crosses the barrier above its top, at $\varepsilon = 1.77932$ with the real action $S = -6.14565$. No other worldline crosses its Stokes ray, and the ratio to the exact propagator ends at $1.014 + 0.057\,\mathrm{i}$, the first correction of the asymptotic series at $\hbar = 0.5$. The Borel–Padé sum of that series reproduces the exact propagator to $10^{-9}$.

**Referenced in:** Sections VII and IX

The animation adds the tower members and their Stokes constants. The Borel–Padé sum of the series of the real worldline, at order 32, sees the complex worldline $m_8$ with the constant $1.11 + 0.06\,\mathrm{i}$, the $+1$ we also find when we carry the constants of $(-5, 5, 22)$ through event space to this event. Three higher-order Stokes events reshape the graph along the path, but no member crosses the Stokes ray of the real worldline, which stays the only relevant one.

**Animation:** [wp6_homotopy_x3_T8.mp4](figures/wp6_homotopy_x3_T8.mp4)

![The homotopy for the crossing at (-3, 3, 8)](figures/wp6_homotopy_x3_T8.mp4){width=100%}

---

## Outside the light cone at $(x_0, x_1, \Delta t) = (-3, 3, 5)$

**Description:** The events are spacelike separated. The free Euclidean worldline deforms into the Euclidean worldline with the purely imaginary energy $\varepsilon = 1.72750\,\mathrm{i}$ and action $S = 3.81827\,\mathrm{i}$, which runs outside the light cone with real $x$ and $t$. Its weight $e^{-3.81827/\hbar}$ and its amplitude are real, so its contribution is real, as causality demands of the Feynman propagator outside the light cone. The barrier adds the suppression $e^{-0.50165/\hbar}$ to the free particle.

**Referenced in:** Sections III and IX

The animation adds the tower members and their Stokes constants at order 32. Five higher-order Stokes events reshape the graph, but the Euclidean worldline $m_1$ keeps its Stokes ray clear and stays the only relevant worldline, as causality demands.

**Animation:** [wp6_homotopy_x3_T5.mp4](figures/wp6_homotopy_x3_T5.mp4)

![The homotopy for the spacelike events at (-3, 3, 5)](figures/wp6_homotopy_x3_T5.mp4){width=100%}

---

## The reflection at $(x_0, x_1, \Delta t) = (-3, -1, 6)$

**Description:** The final event lies on the near slope of the barrier. The free Euclidean worldline deforms into the real worldline that reflects on the barrier, at $\varepsilon = 1.21245$. Its one-loop amplitude acquires the Maslov phase $e^{-\mathrm{i}\pi/2}$ of the turning point along the deformation, without extra input. Another worldline crosses its Stokes ray at $\theta = 0.163$, but the member of its tower that the jump can switch on ends $3.2$ below in $\mathrm{Re}\,\tau$ and leaves the propagator unchanged. The ratio tends to $1$ as $\hbar$ falls.

**Referenced in:** Section IX / Figure 8

**Animation:** [wp4_homotopy_x-1_T6.mp4](figures/wp4_homotopy_x-1_T6.mp4)

![The homotopy for the reflection at (-3, -1, 6)](figures/wp4_homotopy_x-1_T6.mp4){width=100%}

---

## The crossing at $(x_0, x_1, \Delta t) = (-5, 5, 14)$

**Description:** A wider barrier crossing. The free Euclidean worldline deforms into the real crossing worldline at $\varepsilon = 1.61222$ with $S = -10.83040$. One worldline crosses its Stokes ray at $\theta = 0.317$, but the member it could switch on ends $6.7$ below in $\mathrm{Re}\,\tau$. The exact propagator, computed for $0.5 \le 1/\hbar \le 10$, agrees with the asymptotic series of the real crossing alone to $1.4\times10^{-5}$ at $1/\hbar = 4$, so the free worldline indeed delivers the only relevant worldline.

**Referenced in:** Section IX

The Borel–Padé analysis at the final event finds the edges $K = \pm1$ between the real crossing and its two complex neighbours. Carried back along the path, no nonzero edge leads from the real crossing to a worldline on its Stokes ray, so nothing fires, and the real crossing stays the only relevant worldline, with $n = 1$.

**Animation:** [wp6_homotopy_x5_T14.mp4](figures/wp6_homotopy_x5_T14.mp4)

![The homotopy for the crossing at (-5, 5, 14)](figures/wp6_homotopy_x5_T14.mp4){width=100%}

---

## A long crossing time at $(x_0, x_1, \Delta t) = (-5, 5, 22)$

**Description:** Here the free Euclidean worldline deforms into a complex worldline below the barrier top, $\varepsilon = 1.0466 - 0.0921\,\mathrm{i}$, with $\mathrm{Im}\,S = 1.87$, and fails alone: the exact propagator stays of order $10^{-2}$ as $\hbar$ falls, and the ratio in the right panel does not approach $1$. The missing worldline is the real one that crawls over the top, at $\varepsilon = 1.415563$, $1.35\times10^{-3}$ above it, with $S = -22.49698$. The homotopy tracks it with the wrong winding, $\mathrm{Re}\,\tau = -2\pi$, which crosses the Stokes ray at $\theta = 0.58$ while dominant. The member one winding up, the true real worldline, is subdominant there and the Stokes jump switches it on. At the end it dominates the complex worldline by $e^{-1.87/\hbar}$, and both are relevant.

**Referenced in:** Section IX

The animation shows the jump. The Borel–Padé sum of the series of the complex worldline, at order 44, finds the real crossing in its Borel plane with the Stokes constant $1.02 \pm 0.02$, which the continuation along the path turns into $-1$. At $\theta = 0.577\cdot\pi/2$ the real crossing, $m_0$, crosses the Stokes ray of the complex worldline, $m_1$, the edge glows, and the South-East rule sets $n_0 = -1$. The continued amplitude of $m_0$ carries a sign against the principal branch, so both worldlines enter the propagator with the same weight, as the exact propagator demands. The ratio in the right panel refers to $m_1$ alone and grows once the real crossing dominates.

**Animation:** [wp6_homotopy_x5_T22.mp4](figures/wp6_homotopy_x5_T22.mp4)

![The homotopy for the long crossing time at (-5, 5, 22)](figures/wp6_homotopy_x5_T22.mp4){width=100%}
