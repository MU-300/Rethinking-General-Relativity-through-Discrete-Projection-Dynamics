**[日本語版 (Japanese) README_jp.md](./README_jp.md)**
# Rethinking General Relativity through Discrete Projection Dynamics

* **Author:** Moriaki Mizuno (`MU-300`)
* **Framework:** Principal Ideal Cosmology
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
* **Disclaimer (No Warranty):**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.

## Scope & Axiomatic Boundaries

> **Axiomatic Foundation:**  
> This repository operates strictly within the metric-free framework of **Principal Ideal Cosmology**, anchored by the dual Zero Seat ($P_1 + P_2 + 0 = 1 + 0$, $P_1 P_2 = 0$) and discrete cyclic frame rates $C_n$. See [Scope & Axiomatic Boundaries (0. Axiom of the Zero Seat)](https://github.com/MU-300/MU-300/blob/main/README.md) for full definitions.

### 1. Axiom of Dimensionlessness & Metric-Free Formulation
All algebraic operations in this framework—specifically cyclic frame-rate rotation ($C_n$) and orthogonal projection ($P_1 + P_2 = 1, \; P_1 P_2 = 0$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.

### 2. Post-Hoc Nature of Physical Scales
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.

### 3. Criteria for Structural & Topological Evaluation
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ($P_1$) condensation ratios, and root-system partitions.
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $P_2$ and discrete interference/cancellation patterns under $C_n$ sampling.
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.

---

## Introduction: Why Start with "Rethinking the Equivalence Principle," "Discreteness," and "No Origin"?

High school and introductory physics education teaches a deterministic elegance, yet it contains two major sleights of hand right at the starting line:

1. **The contradiction of ignoring mass at first, then installing "gravity" as the cause**
   In falling-body experiments, heavy and light objects fall identically (the equivalence principle). Although we start by ignoring mass with $y = vt$ or $y = \frac{1}{2}gt^2$, we later write the equation of motion $m\ddot{y} = -mg$—**deliberately introducing mass $m$ on both sides only to cancel it out**—and return to the story that "masses pull on each other."
2. **The illusion that "integration (continuity)" is fundamental, even though every observation is discrete ($t_1, t_2, \dots$)**
   From Galileo's inclined plane to modern instrumentation, what we actually obtain is always a **discrete sequence of frames ($t_1, t_2, \dots$)**. Nevertheless, physics education presents the smooth continuous limit (the integral $\int$)—a computational convenience—as if it were nature itself.
3. **Leaving the coordinate origin undecided before measuring the "distance from past $t_1$ to present $t_2$"**
   Whether you place the origin at the Earth, the Sun, or the galactic center yields completely different values for the same $t_1 \to t_2$ displacement. Continuous physics implicitly assumes an absolute, immovable origin, yet choosing an origin is merely assigning a label to the observation window $P_1$.

From the perspective of discrete $C_n$ frames, we can cleanly let go of the ingrained habit of thinking in terms of **"accumulation from $t = 0$."**

* **Accumulation from $t = 0$ (the habit of integration):**
  The system remembers the initial starting point and determines "now" as the sum of its entire past history.
* **Discrete frame handover ($\theta_{k+1} = \theta_k + \delta_k$):**
  There is no need for an absolute origin $t = 0$ or a tank storing past history. **All that exists is the current frame ($\theta_k$) and the differential step to the next frame ($\delta_k$).**

Returning to this starting point, this framework does not assume the introduction of mass $m$ or continuous integration $\int$. Instead, it re-examines phenomena from a simple structure in which **all matter and light are handed over to the next frame according to the same observation window $P_1$ and transition operator $\mathcal{M}n = P_1 U_n P_1$.**

---

## 1. Framework Architecture (3 Core Concepts & Definitions)

Instead of presupposing differential geometry (Christoffel symbols and the Riemann curvature tensor), continuous time $t \in \mathbb{R}$, or the metric $g_{00}$, you can follow the overall theory and simulation mechanics with just these **3 discrete-algebraic foundations**:

### 1.1 Quaternions & Unitary Rotation ($SU(2)$ / $\mathcal{M}_n$)
* **Role:** The core language for describing spatial rotations and state updates not as coordinate distortions, but as phase rotations.
* **Transition Operator $\mathcal{M}n = P_1 U_n P_1$:** Applies a one-step unitary rotation $U_n$ to the overall state and sandwiches it with the observation window $P_1$. Read right to left, it represents one cycle: start in $P_1$ → rotate one frame via $U_n$ → project back onto $P_1$ to read out.
* **Reference State (Vacuum):** The completely symmetric baseline where there is no differential entrainment, orthogonal projection holds as $P_1 + P_2 = 1$, and the projected Gram matrix remains the identity ($G_{ij} = I$, $F_{ij} = 0$).

### 1.2 Symmetry & Group Theory (Cyclic Group $C_n$, Coxeter Groups, Principal Ideals)
* **Role:** Defines the discrete structure and order (the geometric skeleton) of space and interactions.
* **Cyclic Group $C_n$ (Discrete Frame Rate):** A cyclic group of order $n$ ($g^n = 1$) derived from the norm-preserving structure of quaternions $\mathbb{H}$ and octonions $\mathbb{O}$. In place of continuous time $t$, this framework adopts the **discrete update step (frame rate) of $C_n$ dividing one cycle into $n$ frames** as its fundamental unit.
* **Coxeter Groups ($H_4, D_4$, etc.):** Determine the reflection symmetries and root-system skeletons (such as the 600-cell and 12 Clifford parallel circles) in higher dimensions. In particular, iteration of the **Coxeter element** (a composition of non-commuting reflections) drives the discrete update sequence of $C_n$.
* **Principal Ideal:** The algebraic framework that uniformly generates the entire system's behavior and hierarchy (from vacuum to black hole) from a single generator (the coupling strength $\kappa$).

### 1.3 Discrete Step Handover Rule (Phase Sink $\kappa$ & Conservation)
* **Role:** The law of motion that computes trajectories of light/particles and frame-rate shifts one step at a time, replacing differential (geodesic) equations.
* **Key Point:** At each discrete step, applying the handover rule $\theta_{k+1} = \theta_k + \delta_k$ (adding the entrainment angle $\delta_k$ toward a Phase Sink $\kappa$ to the previous direction) together with the orthogonal projection conservation law ($P_1 + P_2 = 1$) directly produces gravitational light deflection, photon-sphere capture, and GPS clock-rate shifts.

> **Why call it "frame rate" instead of "time"?**  
> If you assume continuous time $t$ first, you are forced to introduce a metric $g_{00}$ just to measure the length of $t$. By taking frame-by-frame switching—one unitary rotation $U_n$ and projection $P_1$, like a flipbook—as the fundamental unit, you can **directly describe relative differences in progression rate (GPS shifts and light deflection) without invoking a metric.**

---

## 2. Correspondence Table: General Relativity (GR) vs. Non-Metric Discrete Projection

| Layer | General Relativity (GR) | This Framework (Non-Metric Discrete Projection) |
| :--- | :--- | :--- |
| **Fundamental Object** | Spacetime metric $g_{\mu\nu}$ and gravitational field | Orthogonal projection $P_1 + P_2 = 1$ and Gram matrix $G_{ij}$ |
| **Time** | Continuous proper time $d\tau = \sqrt{-g_{00}}\,dt$ | **Discrete frame rate** of cyclic group $C_n$ (frame-by-frame update) |
| **Constant Speed of Light ($c$)** | Light speed is invariant for all observers | **Maximum update magnitude per step** during frame handover |
| **Mass** | Source curving spacetime; gravitational/inertial mass ($m$ / $T_{\mu\nu}$) | **Not required** (all objects follow the same window $P_1$ and $\mathcal{M}_n$) |
| **Integration / Accumulation** | Continuous integral $\int_0^t$ and accumulated history | **Not required** (only discrete per-frame handover $\theta_{k+1} = \theta_k + \delta_k$) |
| **Cause (Sun / Stars)** | Mass-energy source $T_{\mu\nu}$ curving spacetime | Local difference in phase entrainment (absorption) via $\mathcal{M}_n = P_1 U_n P_1$ |
| **Null Geodesic** | $ds^2 = 0$ trajectory on curved continuous spacetime | Direction handover in discrete $C_n$ frame updates (polygonal path) |
| **Gravity & Electromagnetism** | Separate equations ($G_{\mu\nu}$ and $F_{\mu\nu}$) | Hermitian decomposition of a single operator $\mathcal{M}n$ (symmetric $G_{ij}$ / antisymmetric $F_{ij}$) |
| **Observables** | Deflection $\frac{4GM}{c^2b}$ / perihelion shift / GPS shift | Open orbit $\frac{2\kappa}{b}$ / closed orbit $\frac{3\pi\kappa}{a(1-e^2)}$ / GPS $\kappa\left(\frac{1}{r_e} - \frac{3}{2r_s}\right)$ |

---

## 3. Three Core Conceptual Shifts

### 3.1 Stepping Away from Gravity (The Metric Is a "Shadow," Not the Cause)
GR starts with a metric $g_{\mu\nu}$ that curves in response to mass. This framework assumes neither a background metric nor an attractive "force." What we call "gravity" or "distance" is **the eigenvalue bias and off-diagonal deviation of the projected Gram matrix $G_{ij}$**, which measures the overlap of basis vectors projected onto the observation window $P_1$. The conventional metric $g_{\mu\nu}$ corresponds to an effective metric obtained by re-reading this algebraic bias as a continuous coordinate yardstick.

### 3.2 Null Geodesics ("Per-Frame Re-Orientation," Not Accumulation)
The bending of light is not a physical quantity piling up along a path. Viewing discrete $C_n$ frames like pages of a flipbook yields the update rule:

$$\theta_{k+1} = \theta_k + \delta_k$$

At each step when $\mathcal{M}_n = P_1 U_n P_1$ acts, the difference in phase entrainment between the side nearer the Sun and the side farther away slightly tilts the slicing angle on the observation window $P_1$. The next frame inherits that already-tilted direction as its new starting point. As the ray recedes from the Sun, $\delta_k \to 0$, and it continues straight along the final accumulated angle $\Delta\theta = \sum \delta_k = \frac{2\kappa}{b}$.

### 3.3 Deriving Gravity and Electromagnetism (Hermitian Decomposition of a Single Operator)
Without adding extra spacetime dimensions or solving the Einstein and Maxwell equations separately, simply applying **Hermitian decomposition** to $\mathcal{M}_n = P_1 U_n P_1$ separates both structures simultaneously:

* **Symmetric (Hermitian) part:** $\frac{1}{2}(\mathcal{M}n + \mathcal{M}n^\dagger) \longrightarrow$ **Gravity-like structure ($G_{ij}$)** (apparent scale and distance bias)
* **Antisymmetric (anti-Hermitian) part:** $\frac{1}{2}(\mathcal{M}n - \mathcal{M}n^\dagger) \longrightarrow$ **Electromagnetism-like structure ($F_{ij}$)** (phase rotation, twist, and circulation)

---

## 4. Sorting GR Equations: Metric-Free Skeleton vs. Replaced Elements

Rather than discarding all mathematical structure of GR, this framework clearly separates the **metric-independent topological/algebraic skeleton** from the **metric-dependent continuous representations**:

### Independent of the Metric $g_{\mu\nu}$ (Retained as Structural Skeleton)
* **Bianchi Identity (contracted $\nabla^\mu G_{\mu\nu} = 0$):** A closure/conservation identity independent of matter details or metric specifics; corresponds to the closure of orthogonal projection $P_1 + P_2 = 1$.
* **Maxwell's $dF = 0$:** A purely topological closure using only the exterior derivative and antisymmetry, with no metric $g_{\mu\nu}$; corresponds to the circulation of the antisymmetric part $F_{ij}$.
* **Causal Ordering (light-cone orientation):** The sequential ordering rule that survives even when all lengths and durations are erased; corresponds to discrete $C_n$ frame handover.

### Dependent on the Metric $g_{\mu\nu}$ (Replaced in This Framework)
* **Line element $ds^2 = g_{\mu\nu} dx^\mu dx^\nu$** $\longrightarrow$ Replaced by the projected Gram matrix **$G_{ij}$**.
* **Einstein field equations $G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}$** $\longrightarrow$ **Not required.** Replaced by the Hermitian decomposition of $\mathcal{M}_n = P_1 U_n P_1$.
* **Einstein space condition $R_{\mu\nu} = \lambda g_{\mu\nu}$** $\longrightarrow$ Corresponds to uniform phase entrainment where the **eigenvalue distribution of $G_{ij}$ is isotropic**.
* **Geodesic equation** $\longrightarrow$ Replaced by **discrete direction handover in the cyclic group $C_n$**.

---

## 5. Light Deflection: Discrete Frame Handover Equations & Simulations

Applying the replacement established in Section 4 (*geodesic equation → discrete direction handover in $C_n$*) to light passing near the Sun (a null trajectory), we verify it with equations and interactive simulations.

### 5.1 Discrete Frame Handover Equation

Rather than sliding across curved continuous space, light inherits the previous direction $\theta_k$ at each step (frame) of $C_n$ and adds a small local phase entrainment angle $\delta_k$:

$$\theta_{k+1} = \theta_k + \delta_k$$

At distance $r_k = \sqrt{x_k^2 + b^2}$ from the Sun (a phase sink) with closest approach $b$, the per-step entrainment angle $\delta_k$ under the symmetric response $P_1 + P_2 = 1$ (shifts on both the observation-window side and the complement side) is given by:

$$\delta_k \approx -\frac{\kappa b}{r_k^3} \, \Delta x_k$$

(A one-sided response alone carries a factor of $\frac{1}{2}$, whereas the symmetric response doubles it, yielding total deflection angles of $-\frac{\kappa}{b}$ and $-\frac{2\kappa}{b}$, respectively.)

> For the step-by-step derivation of $\delta_k$, see [Appendix A (Derivation of the Phase Entrainment Angle)](./Appendix.md).*

### 5.2 Interactive Simulations (Run in Browser)

* ▶ **Weak-field simulation ($\kappa/b \ll 1$, 1x vs. 2x ratio):** [cn_en.html](https://mu-300.github.io/Rethinking-General-Relativity-through-Discrete-Projection-Dynamics/cn_weak.html)  
  Weak-field model under the straight-line approximation. Lower the discrete frame count $C_n$ and click `+1 Step` to see how the polygonal handover converges to a smooth curve and exhibits the $1:2$ deflection ratio.
* ▶ **Strong-field & Phase Sink Profile (Vacuum → Black Hole, $\kappa \lessgtr 0$):** [cn_phase_sink_en.html](https://mu-300.github.io/Rethinking-General-Relativity-through-Discrete-Projection-Dynamics/cn_strong_field_en.html)  
  General-direction model without the straight-line approximation. Compare Vacuum ($\kappa = 0$) → Sun ($C_{720}$) → Massive Star ($C_{2160}$) → Black Hole (photon sphere $r = 3\kappa$ and $P_1 \to P_2$ capture), as well as sign-reversed Source ($\kappa < 0$), in one view.

### 5.3 Weak-Field Comparison Plot & Animation

![Light deflection via discrete C_n frames (300 DPI)](light_bending_weak_field_300dpi.png)

* **1× One-sided response (green dashed line: $\Delta\theta = -3.68^\circ$):** Path accounting for only one-sided phase change (corresponding to Newtonian $\kappa/b$).
* **2× Symmetric response (blue solid line: $\Delta\theta = -8.01^\circ$):** Path accounting for the $P_1 + P_2 = 1$ symmetric response. Corresponds to the GR deflection $2\kappa/b$, yielding a clean **$1:2$ ratio** in the weak-field limit.
* **Red arrows ($\delta_k$):** The entrainment angle $\delta_k$ grows largest at frames closest to the Sun and approaches $\delta_k \to 0$ as the ray recedes, leaving it traveling straight at its final angle.

![Discrete frame handover animation](light_bending_weak_field.gif)

---

## 6. Non-Metric Calculation of the GPS Clock Shift (~ +38.7 µs/day)

The GPS satellite clock correction combines the gravitational speedup (**~+45.9 µs/day**) and the orbital-velocity slowdown (**~−7.2 µs/day**). Without using the metric $g_{00}$, it can be expressed purely via the dimensionless coupling ratio $\kappa$ (corresponding to $GM/c^2$) as the relative frame-rate difference between the ground ($r_e$) and satellite orbit ($r_s$):

$$\Delta f_{\text{total}} = \underbrace{\kappa \left( \frac{1}{r_e} - \frac{1}{r_s} \right)}_{\text{Frame-rate speedup from differential entrainment: ~}+45.9\text{ }\mu\text{s/day}} - \underbrace{\frac{1}{2}\frac{\kappa}{r_s}}_{\text{Phase allocation loss from motion: ~}-7.2\text{ }\mu\text{s/day}} = \kappa \left( \frac{1}{r_e} - \frac{3}{2r_s} \right) \approx +38.7\text{ }\mu\text{s/day}$$

1. **Differential Entrainment (Gravitational Term):** On the ground, closer to Earth's phase sink, per-step entrainment is stronger, lowering the effective frame rate on $P_1$ relative to the satellite overhead.
2. **Orbital Motion (Velocity Term):** Transverse motion consumes a portion of the unitary update $U_n$, reducing the component allocated to the internal clock on $P_1$ by $\approx \frac{1}{2}\beta^2 = \frac{\kappa}{2r_s}$ in a circular orbit.
3. **Engineering Meaning:** Slightly detuning the satellite's atomic clock frequency below $10.23\text{ MHz}$ before launch corresponds to adjusting the frequency-division ratio to synchronize the extra discrete frame steps in orbit with the ground reference.

---

## 7. Anticipated FAQ for GR Readers

### Q1. Without background spacetime, how are gravitational waves ($+$, $\times$ polarizations) explained?
Rather than spacetime itself rippling, they are viewed as **anisotropic biases in the projected Gram matrix $G_{ij}$ on $P_1$ (two orthogonal transverse modes, $+$ and $\times$)** generated by the periodic motion of phase sources such as binary systems, propagating through discrete $C_n$ frame handovers.

### Q2. Without gravity, why does the equivalence principle (mass-independent free-fall trajectories) hold?
Regardless of a falling body's mass, **every trajectory is handed over to the next frame under the exact same slicing rule on the observation window $P_1$ (the same $\mathcal{M}_n$ and $G_{ij}$ bias)**, so the resulting paths coincide. Tidal forces correspond to second- and higher-order differences in the entrainment gradient across an extended body.

### Q3. What replaces the event horizon and the $r = 0$ singularity?
In the discrete projection framework, the infinite $r = 0$ singularity of continuous space does not appear. The event horizon corresponds to the critical boundary where phase absorption into $P_2$ (the complement) dominates completely and **the component returning to the observation window $P_1$ closes to zero (one-way $P_1 \to P_2$ transition).**

### Q4. Isn't $\kappa$ simply a relabeling (post-hoc fitting) of $GM/c^2$?
Two points indicate it is not merely a relabeling:
1. **Shared coefficients:** Both the open-orbit factor $2$ (light deflection) and the closed-orbit factor $3\pi$ (Mercury's perihelion precession) emerge simultaneously from the same $P_1 + P_2 = 1$ symmetric response ($-\Delta$ and $+\Delta$) and Gram matrix $G_{ij}$, without separate tuning.
2. **Unified origin:** Rather than posing two independent field equations, both gravity ($G_{ij}$) and electromagnetism ($F_{ij}$) emerge together from the Hermitian decomposition of the single transition operator $\mathcal{M}_n = P_1 U_n P_1$.

### Q5. How are stars like the Sun, mass differences, and the HR diagram main sequence represented?
* **The Sun as a phase sink/source:** Not as a mass source $T_{\mu\nu}$ harboring a continuous $r = 0$ singularity, but as a center producing an asymmetric balance of phase entrainment (absorption vs. supply) on $P_1$.
* **Mass differences in $G_{ij}$:** Lighter stars induce weaker differential entrainment, keeping $G_{ij}$ close to the identity $I$. Heavier stars induce stronger entrainment, increasing the anisotropy of $G_{ij}$ and $\kappa$.
* **Why the main sequence appears linear:** Stellar internal structure natively falls onto discrete phase-locked tiers of the cyclic group $C_n$ ($24 \to 120 \to 720 \to 1440 \to 2160$). The main sequence appears smooth on the Hertzsprung–Russell (HR) diagram because the residual slack left after projection forms an envelope bridging those discrete nodes.

### Q6. How is the cosmological constant $\Lambda$ (dark energy / accelerating expansion) treated?
In General Relativity, the Einstein equation with a cosmological constant,
$$G_{\mu\nu} + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu},$$
treats $\Lambda$ as a background offset (uniform curvature) yielding $R_{\mu\nu} = \Lambda g_{\mu\nu}$ even in vacuum ($T_{\mu\nu} = 0$).

* **The equation itself is replaced:** Because the metric $g_{\mu\nu}$ appears explicitly on the left-hand side, this framework does not retain the equation as written; instead, it reinterprets it as an extension of the Einstein-space condition ($R_{\mu\nu} = \lambda g_{\mu\nu}$) sorted in Section 4.
* **Interpretation in this framework:** Rather than introducing a separate repulsive energy source ("dark energy") embedded in empty space, it is absorbed as either (or an isotropic combination of):
  1. A **reference-state offset** where phase entrainment by $\mathcal{M}_n = P_1 U_n P_1$ is uniform (isotropic) everywhere, producing no directional bias in the eigenvalues of $G_{ij}$.
  2. A tiny **constant attenuation/scale shift (baseline frame-rate offset)** applied uniformly on the $P_1$ side at every discrete $C_n$ frame update.
