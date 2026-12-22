# Aether-Deflection-Spirals

Interactive non-fluid continuum prototypes and 3D/2D kinematic visualizers exploring **self-compressing deflection cascades** — how a narrow straight push into a dense, stiff medium builds a forward compression barrier ahead of itself, splits `1 → 2` off its own compressed core, and curls into self-sustaining counter-rotating arcs, 3D helices, toroidal rings, `(2, 3)` trefoil knots, dual hard-core rings, and 4-bend sinusoidal ring waves.

**Live in-browser apps (GitHub Pages) & Demo Video:**
- **2D Forward-Chilling Momentum Medium (`forward-chill.html` — Main Emergent Prototype):** https://virtualorganics.github.io/Aether-Deflection-Spirals/forward-chill.html
- **3D Deflection Spirals (`index.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/
- **2D Deflection Cascade Foundation (`2d.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/2d.html
- **Compression Pyramid DEM Toy Analogy (`pyramid-dem.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html
- **YouTube Demo Video (3D Kinematic Lab):** https://youtu.be/h6geC_I2i14

---

## Table of Contents

1. [The Governing Equations](#1-the-governing-equations)
   - [Coupled Complex-Wave Form](#coupled-complex-wave-form)
   - [Equivalent Vector Form](#equivalent-vector-form)
2. [2D Forward-Chilling Momentum Medium](#2-2d-forward-chilling-momentum-medium)
3. [Relation to Known Physics](#3-relation-to-known-physics)
4. [Conceptual Origin: Compression Pyramid vs. Fluid Dent](#4-conceptual-origin-compression-pyramid-vs-fluid-dent)
5. [3D and 2D Kinematic Deflection Visualizers](#5-3d-and-2d-kinematic-deflection-visualizers)
   - [3D Deflection Spirals](#3d-deflection-spirals)
   - [2D Deflection Cascade Foundation](#2d-deflection-cascade-foundation)
6. [Next Phase: Open Physics Questions](#6-next-phase-open-physics-questions)
7. [Addendum: Development Process and Attribution](#7-addendum-development-process-and-attribution)

---

## 1. The Governing Equations

At the center of the emergent 2D continuum model (`forward-chill.html`) is a **coupled non-fluid 2-field PDE system** — pairing a complex directed-momentum field $\psi = p_x + i p_y$ with a cumulative forward-projected chilling/freezing barrier field $C \ge 0$, with **zero isotropic fluid pressure (`−∇P`)** and **zero hardcoded deflection angles**:

<p align="center">
  <img src="assets/forward-chill-equations.png" alt="Governing Continuum Equations of the 2D Forward-Chilling Momentum Medium: Field A Complex Momentum Wave and Field B Cumulative Forward Chill Cone" width="880" />
</p>

### Coupled Complex-Wave Form

$$
\frac{\partial \psi}{\partial t} = -\nabla \cdot \big(v(C)\,\hat{\mathbf{u}}\,\psi\big) - i\,\kappa(C)\,\big(\hat{\mathbf{u}}_\perp \cdot \nabla C\big)\,\psi
$$

$$
\frac{\partial C}{\partial t} = k_{\text{chill}}\,K_{\text{fwd}}[\psi] - \frac{C}{\tau_{\text{thaw}}} + D_C \nabla^2 C
$$

where the complex momentum field $\psi = p_x + i p_y = |\psi| e^{i\theta}$ encodes both local momentum strength $|\psi|$ and heading $\theta$, linked to 2D space through:

$$
\hat{\mathbf{u}} = \frac{(\mathrm{Re}\,\psi,\;\mathrm{Im}\,\psi)}{|\psi|}, \qquad \hat{\mathbf{u}}_\perp = \frac{(-\mathrm{Im}\,\psi,\;\mathrm{Re}\,\psi)}{|\psi|}
$$

$$
v(C) = v_0\!\left(1 - 0.88\,\frac{r^4}{1 + r^4}\right), \qquad \kappa(C) = k_{\text{defl}}\,\frac{r^2}{0.25 + r^2}, \qquad r = \frac{C}{C_f}
$$

- **Why $\hat{\mathbf{u}}$ sits inside the divergence:** Although $\psi$ stores direction inside its complex phase $e^{i\theta}$, $\psi$ itself is a scalar complex number at each grid cell. Including $\hat{\mathbf{u}} = (\cos\theta, \sin\theta)$ inside $-\nabla\cdot(v(C)\,\hat{\mathbf{u}}\,\psi)$ couples the complex phase to physical transport across the 2D $(x,y)$ grid.
- **Why $\kappa(C)$ scales with local chill:** Letting steering sensitivity $\kappa(C)$ ramp up smoothly as $r = C/C_f$ grows prevents unfrozen flow from jittering on tiny noise while engaging crisp norm-preserving downhill refraction ($-i$ rotates $\psi$ by $90^\circ$ without changing $|\psi|$) as the flow approaches its own frozen core.
- **Why $K_{\text{fwd}}[\psi]$ takes $\psi$ (not just $|\psi|$):** The forward cone kernel uses **both** amplitude $|\psi|$ and heading $\hat{\mathbf{u}} = \psi/|\psi|$ to cast a widening bell-curve barrier strictly ahead of the moving wave ($s \in [3.2, 17.5]$).

### Equivalent Vector Form

Written directly in terms of the 2D momentum vector $\mathbf{p} = (p_x, p_y)$ and unit heading $\hat{\mathbf{u}} = \mathbf{p}/|\mathbf{p}|$:

$$
\frac{d\hat{\mathbf{u}}}{dt}\bigg|_{\text{refract}} = -\kappa(C)\,\big(\mathbf{I} - \hat{\mathbf{u}}\otimes\hat{\mathbf{u}}\big)\nabla C, \qquad \frac{\partial C}{\partial t} = k_{\text{chill}}\,K_{\text{fwd}}[\mathbf{p}] - \frac{C}{\tau_{\text{thaw}}} + D_C \nabla^2 C
$$

<details>
<summary><strong>Full Implemented Simulation PDE &amp; Plain-Text Unicode Equations (Copy-Paste for Email)</strong></summary>

<br/>

#### Full Implemented Momentum Equation (including dissipation &amp; optional Purwins amplitude hold)

In `forward-chill.html` (and the Shadertoy GPU edition), the full momentum step augments the 2-term transport-refraction core with small isotropic smoothing ($D_p = 0.05$), head-on absorption drag into the frozen wall ($\gamma_{\text{abs}}$), and an optional Purwins-style cubic bistable hold term ($R(|\psi|, C)$, identically $0$ in `1-Push Passive` when **`Self-Hold = 0`**):

$$
\frac{\partial \psi}{\partial t} = -\nabla \cdot \big(v(C)\,\hat{\mathbf{u}}\,\psi\big) - i\,\kappa(C)\,\big(\hat{\mathbf{u}}_\perp \cdot \nabla C\big)\,\psi + D_p \nabla^2 \psi + \Big(R(|\psi|, C) - \gamma_{\text{abs}}(\hat{\mathbf{u}}, C)\Big)\psi
$$

where $\mathrm{lock}(r) = r^4 / (1 + r^4)$, $R(|\psi|, C) = h\,\big[(|\psi| - 0.08)(0.95 - |\psi|) - f_k\,\mathrm{lock}(r)\big]$, and $\gamma_{\text{abs}} = k_{\text{abs}}\,\big[0.04 + 0.96\,\mathrm{lock}(r)\,(0.35 + 0.65\,\max(0,\;\hat{\mathbf{u}}\cdot\nabla C/|\nabla C|))\big]$.

#### Plain-Text Unicode Equations (Email-Safe Copy-Paste)

```text
1. Coupled Complex-Wave Form (2D Forward-Chilling Momentum Medium)

Wave Evolution (Advection, Braking & Downhill Refraction):
∂ψ/∂t = -∇ · (v(C) û ψ) - i κ(C) (û⊥ · ∇C) ψ

Chill Field Evolution (Forward Cone & Thaw):
∂C/∂t = k_chill · K_fwd[ψ] - C / τ_thaw + D_C ∇²C

Definitions:
• Complex momentum:       ψ = p_x + i p_y
• Unit direction vector:  û = (Re(ψ), Im(ψ)) / |ψ|
• Perpendicular vector:   û⊥ = (-Im(ψ), Re(ψ)) / |ψ|
• Braking speed curve:    v(C) = v₀ · (1 - 0.88 · r⁴ / (1 + r⁴)),  r = C / C_f
• Refraction gain:        κ(C) = k_defl · r² / (0.25 + r²)

2. Equivalent Vector Form

Norm-Preserving Steering (Refraction):
(dû/dt)_refract = -κ(C) · (I - û ⊗ û) ∇C

Chill Field Evolution:
∂C/∂t = k_chill · K_fwd[p] - C / τ_thaw + D_C ∇²C
```

</details>

---

## 2. 2D Forward-Chilling Momentum Medium

**Live interactive app:** https://virtualorganics.github.io/Aether-Deflection-Spirals/forward-chill.html

<p>
  <a href="https://virtualorganics.github.io/Aether-Deflection-Spirals/forward-chill.html" target="_blank" rel="noopener">
    <img src="assets/forward-chill-arches.jpg" alt="2D Forward-Chilling Momentum Medium showing curved golden arch gliders projecting icy-blue forward cooling cones at t=3145" width="560" />
  </a>
</p>

An emergent **non-fluid 2-field continuum prototype** (zero Navier–Stokes `−∇P`, zero cavitation, zero circular acoustic rings, zero DEM marbles, zero hardcoded `45°` split angles) inspired by the nonlocal long-range inhibitor in Purwins' glider model:

- **How the cascade unfolds:** Because $C$ builds cumulatively over time with absorption, a single narrow straight push penetrates freely forward first (**Panel I**), locks a filled central bell-curve freeze peak ahead of itself (**Panel II**), splits **`1 → 2`** symmetrically down the $-\nabla C$ flanks (**Panel III**), and curls into long-lived **curved golden arch gliders** projecting visible icy-blue forward cooling cones past `t = 3,000+` steps.
- **Default Sweet-Spot Settings (captured above at `t = 3145`):** `1-Push Hold` (`192 × 136` periodic torus), **`Chill Rate = 1.15`**, **`Freeze C_f = 1.10`**, **`Thaw τ = 9.5`**, **`Self-Hold = 1.25`**. At this sub-critical ratio ($\max C / C_f \approx 0.80$), each crescent's inner edge slows and refracts while its outer edge glides faster, locking steady closed orbits around hollow dark eyes.
- **Interactive Modes &amp; Grid-Cell Microscope:** Includes **`Head-On`** (opposing forward cooling cones deflecting at arm's length), **`1-Push Passive`** (`Self-Hold = 0`), **`Sustained`**, click-and-drag launch at any angle, and **Grid-Cell Microscope Zoom** (`Z` = `4.5×`, `X` = `8×`, `Arrow keys` to pan, `G` to toggle rose `−∇C` downhill refraction slope arrows, `V` to cycle views, `R` to reset, `Space` to pause, `H` to hide HUD).

<p>
  <img src="assets/forward-chill-2field-action.png" alt="2-Field Forward-Chilling Momentum Action Diagram: I. Advance and Cone Casting, II. Freeze Peak and 1-to-2 Split off -grad C, III. Curved Arches and Closed Loops" width="880" />
</p>

> **Honest scope caveats:** The widening forward cone ($s \in [3.2, 17.5]$) is a phenomenological Purwins-style nonlocal kernel rather than derived from microscopic local contacts, $C$ is stationary (no substrate recoil $F_{\text{tan}}$ yet), each grid cell stores a single momentum vector slot (so beams only stay separate when their forward freeze cones deflect them at arm's length before cores overlap), and **`1-Push Hold` / `Head-On`** use a Purwins-style cubic amplitude hold to keep split branches from fading (slide **`Self-Hold`** to `0.00` anytime to test the strictly passive limit).

---

## 3. Relation to Known Physics

The Forward-Chilling Momentum equations sit inside the broader family of **driven-dissipative active field theories** — sharing clear mathematical structure with three established areas while differing in one decisive way from quantum/superfluid wave equations:

| Physics Framework | What Is Shared | Key Difference Here |
| :--- | :--- | :--- |
| **Polar Active Field Theories** *(Toner–Tu, Active Polar Gels &amp; Viscotaxis)* | Closest mathematical cousin: a polar momentum/orientation field $\mathbf{p} = \lvert\mathbf{p}\rvert\hat{\mathbf{u}}$ self-advects along its own heading, rotates down local mobility/stiffness gradients (viscotaxis), and stabilizes amplitude via a bistable Landau–Ginzburg term. | Instead of responding to an external viscosity gradient or fluid pressure, the wave **projects its own forward stiffening cone** $C$ strictly ahead of its motion. |
| **Purwins Dissipative Solitons** *(Nonlocal Activator–Inhibitor)* | Direct structural ancestor of Field B: localized self-sustained pulses stabilized by a fast, longer-range inhibitory field with relaxation $-C/\tau_{\text{thaw}}$. | Replaces an isotropic scalar inhibitor with a **velocity-directed forward cone** coupled to a complex/vector momentum field $\psi$. |
| **Nonlinear Eikonal Self-Refraction** *(Thermal Blooming / Self-Defocusing Optics)* | The steering law $d\hat{\mathbf{u}}/dt \propto -(\mathbf{I}-\hat{\mathbf{u}}\otimes\hat{\mathbf{u}})\nabla C$ is literally eikonal ray-bending in a medium whose wave speed $v(C)$ drops where the beam loads it. | Rather than simply diverging into a broad fan, the split rays continuously cast fresh forward cones and curl into **self-trapped closed loops**. |
| **TDGL &amp; Driven-Dissipative Gross–Pitaevskii** *(Superconductors / Polariton Condensates)* | Qualitative visual cousin: complex order parameter $\psi$, driven-dissipative balance, and self-induced dark eyes ($\lvert\psi\rvert \to 0$) orbiting at arm's length. Around each dark eye, our vector field carries a **Poincaré–Hopf winding index of $+1$**. | **Crucial distinction:** In TDGL and Gross–Pitaevskii, $\theta$ is a *quantum scalar phase* whose **spatial gradient** sets velocity ($\mathbf{v} \propto \nabla\theta$) under dispersive Schrödinger dynamics ($i\partial_t\psi = -\frac{1}{2}\nabla^2\psi + \dots$). Here, $\theta$ **is the flow direction itself** ($\hat{\mathbf{u}} = (\cos\theta, \sin\theta)$) under first-order self-advection — which is precisely how this model avoids the Gross–Pitaevskii dispersion and forced $90^\circ$ vortex-dipole swaps ruled out earlier. |

---

## 4. Conceptual Origin: Compression Pyramid vs. Fluid Dent

A common misconception is picturing a wide, blunt push into a soft fluid — which carves a **concave bowl/dent (`∪`)** that traps incoming flow at the bottom instead of deflecting it sideways. Both the continuum model above and the kinematic visualizers below grew from the opposite geometry:

<p>
  <img src="assets/compression-pyramid.png" alt="Compression Pyramid and Slope Formation: I. Initial push, II. Compression Pyramid, III. Slope Formation" width="460" />
</p>

1. **I. Initial Push (Narrow Load Spreading):** Because the incoming push is narrow relative to the medium's packing/interaction scale and the medium consists of **finite-scale vibrations/elements** (not mathematical point particles), stress transmits forward through braced neighbors in a forward-widening cone rather than caving inward.
2. **II. Compression Pyramid (Filled Bell-Curve Core):** Continued stacking locks the densest core right ahead of the push into a **convex jammed wedge / Compression Pyramid (`▼`, apex pointing back at the incoming arrow)** — densest on-axis and tapering smoothly to its flanks like a Galton-board bell curve.
3. **III. Slope Formation (Cascading Tilt):** Subsequent flow strikes the hardened central core and splits down its angled flanks, compressing fresh flanking pyramids at progressively steeper slopes until the deflection angle reaches **`45°`** — naturally seeding both the **`Dual Symmetric`** split and the single-sided `t₀ → t₄` cascade.

### Illustrative Toy Analogy: 2D Hertzian Contact Stacking

As a **rough visual analogy only** (not a committed medium model or method to follow), [`pyramid-dem.html`](https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html) demonstrates in a ~3,100-disk Newtonian toy (`Hex Rack`, `Push Width = 1.2d`, `Friction μ = 0.60`, `Loss η = 0.80`, `Bg Vib = 0.00`) that finite-scale contact bracing fans a narrow push outward into a `▼` cone instead of punching a concave fluid dent:

<p>
  <a href="https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html" target="_blank" rel="noopener">
    <img src="assets/pyramid-dem-hex-wedge.jpg" alt="2D Hertzian DEM toy analogy showing cone-like contact bracing" width="460" />
  </a>
</p>

> **Important caveat:** The sharp hollow golden `V` in `Hex Rack` is largely a **1D Newton's-cradle billiard-ball artifact** channeling momentum down pre-existing `±30°` crystal rows — *not* the real Panel II mechanism. Even on an ordered triangular lattice (like a Galton board), overlapping branches add up into a **filled central bell-curve peak** (densest in the middle, tapering smoothly to the flanks). That realization is what motivated the filled forward bell-curve chilling peak in `forward-chill.html`, while deriving that arrest from purely local microscopic dynamics remains an open research question.

---

## 5. 3D and 2D Kinematic Deflection Visualizers

<p>
  <a href="https://youtu.be/h6geC_I2i14" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/h6geC_I2i14/maxresdefault.jpg" alt="Watch Aether-Deflection-Spirals demo on YouTube" width="440" />
  </a>
</p>

> **Scope note:** The 3D (`index.html`) and 2D (`2d.html`) visualizers animate the target **geometry, cascade timing, absorption vs. ricochet kinematics, chirality, and computed impulse/torque (`F, τ`)** of closed deflection loops independently of the continuum PDE above.

### Shared Visual Language &amp; Mechanics

| Element | Color | Meaning |
| :--- | :--- | :--- |
| **Twin compression stripes / 3D square plates** | Rose-red (`#F43B59`) | Medium locally jammed/compressed by a blocked `<45°` hit (soft backward absorption recoil + bar pinching) |
| **Blocked `<45°` arrows** | Dark slate-grey (`#5A687C`) | Flow hits below the deflection angle; absorbed into local compression |
| **Deflecting `45°` flow + single inner plate** | Sky-blue (`#38BDF8`) | Glancing deflection at `45°` — lighter normal impact (2nd outer plate omitted), rigid bounce + clean outgoing ricochet streak |
| **Deflection reference arcs** | Neutral white | Exact `45°` in / `45°` out angle &amp; normal reference |
| **Startup transient (`t₀, t₁`)** | Amber (`#F59E0B`) | Initial straight push that seeds the cascade and fades to ghost once the closed loop sustains itself |

### 3D Deflection Spirals

**Live 3D app:** https://virtualorganics.github.io/Aether-Deflection-Spirals/

Five interactive 3D geometries with drag-to-orbit camera, scroll zoom, **`Walls: Lines / Plates`** (with camera-facing 3D facet shading), **`Hand: R / L`** exact 3D mirror chirality, **`Spiral: OFF / ON`** (`S` key), **`⚡1× / ⚡5× / ⚡10×`** Power Mode, **`⏸ Pause`** (`Space`), and **`HUD: ON / OFF`** (`H` key):

| Model | Geometry &amp; Bends | Computed Lateral Push (`R` chirality) | **`Spiral: ON` (`S`)** Behavior |
| :--- | :--- | :--- | :--- |
| **`Rising Spiral`** | 3-turn open 3D helix (`36` beats, adjustable `Pitch`) | `Fy = +4.62`, `τy = +20.2` | Spins around `Y` and climbs along `+Y` |
| **`Closed 3D Ring`** | `(1, 5)` toroidal coil (`5` coils = `60` beats, `360°` closed) | `Fy = +2.00`, `τy = +22.7` | Inner-funnel (`R−r`) vs. outer-barrel (`R+r`) asymmetry produces both spin and `+Y` spiral advance automatically |
| **`Trefoil (2,3)`** | `(2, 3)` torus knot on elliptical torus `(a, b, c)` (`9` specular bends at `34°–46°`, `27` beats) | `Fy = +0.62`, `τy = +10.5` at `c = 0.68` (writhe `+3` R ↔ `−3` L) | Automatic spin + axial thrust with zero taper; sliding **`Height c`** reverses thrust across `c ≈ 0.86` (`c < 0.85` climbs `+Y`, `c ≈ 0.86` hovers spinning, `c > 0.88` reverses `−Y`) |
| **`Dual 3D Circle`** | Symmetric twin rings colliding along a shared spine; each collision imparts a `Δθ` pitch nudge (`30°/36°/45°/60°` → closed `360°` circle) | Per wing: `F_wall = ∓1.22` (inward), `τx = +34.7` | **`Hard Core: ON`** (default): central `↔` spine repulsion + medium reaction launches both wings **outward** along `+X` / `−X` with mirror screw handedness. **`Hard Core: OFF`**: inward funnel jets lock them together rolling in place (`F = 0, τx = +69.4`) |
| **`Sine Ring (8)`** | 4-bend 3D sinusoidal saddle `C(φ) = (r(φ)cos φ, r(φ)sin φ, A sin 2φ)` — projects as **`○`** (Front), **`∞`** (Top), **`8`** (Side) | `τz = +6.4` at `0%` taper (`Fz = 0`); `Fz = +0.15, τz = +6.1` at `18%` taper | At `Taper = 0%`, exact $S_4$ symmetry spins purely in place; with `Taper > 0%`, screws edge-to-edge (`6–10` ring diameters) across the viewport |

#### Why Lateral Shift &amp; Push Emerge from Blocked Hits

In every ring geometry, the `45°` specular deflections (`i = 2`) bounce symmetrically (`Δv_tan = 0`), imparting only a lighter normal kick and **zero axial spin torque**. Instead, it is the **sideways-offset blocked hits (`i = 0, 1`, below `45°`, e.g. `27°` and `38°`)** stepping sideways up to each deflection corner that jam into the medium and transfer tangential momentum (`F_tan`) — producing a net **lateral shift / twist (`τ = r × F_tan`)** on every ring, and net **axial spiral thrust (`F`)** wherever inner-funnel and outer-rim geometry breaks up/down symmetry:

<p>
  <img src="assets/lateral-push-mechanism.png" alt="Lateral Push Mechanism Diagram: Blocked Hit Impulse Decomposition, Inner Funnel Pitch Asymmetry, and Dual 3D Hard Core Outward vs Inward Spiral" width="880" />
</p>

1. **Single-bend lateral shear (`27°`, `38°` vs. `45°`):** Blocked hits jam obliquely into the medium and deliver sideways tangential impulse `F_tan`; the `45°` glancing ricochet delivers normal impulse `F⊥` only (`τ = 0`).
2. **Axial thrust from inner-funnel pitch asymmetry (`Closed 3D Ring` &amp; `Trefoil (2,3)`):** Because the inner funnel (`R − r`) has a tighter circumference than the outer barrel (`R + r`), its helical path climbs more steeply along `+Y`, automatically producing net `Fy > 0` without any extra taper. On **`Trefoil (2,3)`**, adjusting the elliptical torus height **`Height c`** shifts the balance between inner and outer leg lengths — climbing `+Y` for `c < 0.85`, hovering at `c ≈ 0.86`, and reversing `−Y` for `c > 0.88`. On **`Sine Ring (8)`**, exact $S_4$ symmetry keeps `Fz = 0` until nose-vs-skirt **`Taper > 0%`** breaks front/rear symmetry.
3. **Dual 3D Circle — Inward Jet vs. Hard-Core Outward Spiral:** Each wing's inner funnel pumps inward (`+F_wall = ∓1.22`) into the shared central spine (`x = 0`). With **`Hard Core: OFF`**, those inward jets collide head-on (`F_net = 0`) and lock the pair rolling in place (`τx = +69.4`). With **`Hard Core: ON`**, the double-compressed `↔` spine + equal-and-opposite medium reaction (`−F_wall = ±1.22`) pushes the two wings outward along `+X` / `−X` with opposite mirror screw handedness.

#### Reference 3D Geometries

- **`(2, 3)` Trefoil Torus Knot on elliptical torus `(a, b, c)`** (`Cam: Top ∞` matches `(c)`, `Cam: Free` matches `(f)`) — reference: [Kumar &amp; Harish, IMaRC (Semantic Scholar)](https://www.semanticscholar.org/paper/International-Microwave-and-RF-Conference-(-IMaRC-)-Kumar-Harish/dd7ecc11df6df94dd2e3689508eb7466d3f109cf):  
  <img src="assets/trefoil-torus-knot.jpg" alt="Trefoil Torus Knot" width="440" />
- **Sinusoidal Ring Wave (`Sine Ring (8)`) orthogonal projections (`Front ○`, `Top ∞`, `Side 8`, `Free`)** — reference: [Shadertoy `tccczB`](https://www.shadertoy.com/view/tccczB):  
  <img src="assets/sine-ring-views.jpg" alt="Sinusoidal Ring Wave Views" width="440" />

#### Keyboard Shortcuts (3D Lab)

| Key | Action |
| :--- | :--- |
| **`S`** | Toggle **`Spiral: OFF / ON`** (switches to fixed camera and drives spin + translation from computed `F, τ`) |
| **`C`** | Toggle **`Hand: R / L`** exact 3D mirror chirality |
| **`Space`** | Pause / resume cascade &amp; auto-orbit (manual drag-orbit still works while paused) |
| **`H`** | Show / hide canvas HUD pills for clean viewing or capture |

### 2D Deflection Cascade Foundation

**Live 2D app:** https://virtualorganics.github.io/Aether-Deflection-Spirals/2d.html

Before lifting the cascade into 3D spirals and torus knots, the 2D foundation establishes the 3-phase mechanism and dual-symmetry breaking:

1. **`Phase I · II · III` (side-by-side):**
   - **Phase I — Starting Cascade (`t₀ → t₄`):** A straight `0°` push jams the medium directly ahead; successive blocked hits (`15° → 27° → 38°`) deflect slightly sideways until reaching `45°` at `t₄`.
   - **Phase II — Deflection Angle Reached (`t₄ → t₇`):** At `45°` in / `45°` out, flow ricochets cleanly onto the next orthogonal wall (`t₅, t₆, t₇`).
   - **Phase III — Deflecting Full Circle:** Repeating the 3-step cascade across 4 orthogonal walls closes a self-sustaining `12`-beat loop while the `t₀, t₁` startup transient fades away.
2. **`Single Loop`:** Full animated single-loop cascade with wall decay, absorption recoil on `<45°` hits, and clean blue ricochet streaks on `45°` corners.
3. **`Dual Symmetric`:** Left/right mirrored cascade resolving the `t₀` symmetry-breaking fork cleanly into two counter-circulating loops meeting along a central spine.
4. **`Dual + Hard Core`:** Models the double-compressed central spine between the twin loops as stiffer, less absorbent medium — shown with 3 rose-red `↔` repulsion arrows, reduced central-spine absorption recoil (`~22%`), and an initial lateral push-apart that settles smoothly into a wider equilibrium spacing.

#### Reference 2D Diagrams

- **Phase I → II → III Self-Compressing Deflection Cascade:**  
  <img src="assets/phase-cascade-2d.jpg" alt="2D Deflection Cascade Phases" width="460" />
- **Dual Symmetric Loop &amp; Central-Spine Hard-Core Repulsion (`↔`):**  
  <img src="assets/dual-symmetric-2d.png" alt="Dual Symmetric Cascade" width="420" />
  <img src="assets/dual-hard-core-arrows.png" alt="Dual Hard Core Arrows" width="130" />

---

## 6. Next Phase: Open Physics Questions

Moving from the current 2D Forward-Chilling prototype to a **purely local, momentum-conserving, 3D emergent continuum simulation** remains an **open research question**. Standard isotropic fluids fail because scalar pressure (`−∇P`) pushes equally in all directions and washes out into radial waves or concave dents. Three leading directions are under investigation:

<p>
  <img src="assets/directional-jamming-physics.png" alt="Directional Jamming Medium Physics: Symmetric Tensor Q vs Raw Vector Normal and Energy-Returning Corner Cycle" width="760" />
</p>

1. **Localizing the Forward Cone into a Fast Precursor PDE (Path to 3D):**
   - Replace the nonlocal $s \in [3.2, 17.5]$ cone kernel $K_{\text{fwd}}[\psi]$ with a purely local fast advected-diffusive precursor wave ($\partial_t C = -v_c\,\hat{\mathbf{u}}\cdot\nabla C + D_C \nabla^2 C + k_{\text{chill}}|\psi| - C/\tau_{\text{thaw}}$), whose steady Green's function is itself a widening bell-curve cone ahead of the source — making direct **3D GPU simulation** tractable.
2. **Directional Jamming Tensor $\mathbf{Q} = \sigma(\hat{\mathbf{n}}\otimes\hat{\mathbf{n}})$ with Elastic Energy Return:**
   - A compressed facet has head-tail symmetry (`+n̂` and `−n̂` describe the same barrier). Storing it as a rank-1 symmetric tensor $\mathbf{Q} = \sigma(\hat{\mathbf{n}}\otimes\hat{\mathbf{n}})$ avoids sign-flip cancellation when neighbors average together, fits in 3 floats `(Q_xx, Q_xy, Q_yy)` per 2D GPU pixel, and recovers both strength $\sigma = \mathrm{tr}(\mathbf{Q})$ and barrier orientation $\hat{\mathbf{n}}$.
   - To avoid losing energy at every bend (or injecting fake energy), relaxing $\mathbf{Q}$ must return stored compression elastically (`−∇·Q` recoil) rather than decaying away naively.
3. **Compression-Triggered Inertial Twist-Bend / Splay-Bend Nematics (Dozov 2001 / Bent-Core Continuum):**
   - If the medium's microscopic active elements behave like **curved / bent-core ("banana-shaped") vibrations**, an isotropic resting medium (`Q = 0, p = 0`) locally aligns under hard compression inside the **filled bell-curve core (Panel II)** (`ρ > ρ_c`) and relaxes back to isotropic rest once pressure passes.
   - Because curved elements cannot pack straight, effective bend elasticity turns negative ($K_{33,\text{eff}} < 0$), spontaneously creating **curved splay-bend arches in 2D** and **mirror-broken L/R twist-bend helices in 3D** without hardcoded deflection walls. The key open question is coupling this **inertial / wave-speed** elastodynamics (rather than slow overdamped colloidal liquid crystals) so alignment happens fast enough to arrest and split the incoming push.

---

## 7. Addendum: Development Process and Attribution

Because the interactive web apps, C test harnesses, and Shadertoy ports in this repository were built with AI coding assistance, this note records how the underlying model actually took shape:

- **Concept, physical direction &amp; discoveries — authored by Michel Van de gaer (aka Chimel / `VirtualOrganics`):**
  1. **Pyramid heap vs. fluid dent:** Reframing a narrow push into a dense medium as building a forward-widening **Compression Pyramid (`I → II → III`)** rather than carving a concave fluid bowl (`∪`).
  2. **Galton board / bell-curve core:** Identifying that the hollow golden `V` in the `Hex Rack` DEM toy was a 1D billiard-rail artifact, and grounding Panel II as a **filled central bell-curve compression peak** sloping down to the flanks.
  3. **Non-fluid discipline &amp; single-push symmetry breaking:** Iteratively falsifying and rejecting disguised Navier–Stokes (`−∇P`) plumes, Gross–Pitaevskii vortex dipoles, hardcoded `45°` split rules, and two-nozzle `Dual` cheats so twin counter-rotating arcs emerge from **one straight push**.
  4. **Purwins-inspired forward chilling + cumulative absorption:** Proposing the 2-field combination of **directed forward momentum (`Field A`)** and a **forward-projected chilling/freezing kernel (`Field B`)** that requires **cumulative absorption** before locking (so the push advances first before freezing and splitting).
  5. **Empirical debugging &amp; sweet-spot discovery:** Catching by eye that v1 running flows were outrunning their cooling cone (prompting the `C_ahead` vs. `C_behind` fix), discovering the **`1.15 / 1.10 / 9.5 / 1.25`** sub-critical closed-loop curved-arch regime holding past `t = 3,145`, and directing the 2D/3D visual grammar and grid-cell microscope zoom (`Z`/`X`/`G`).
- **Implementation &amp; verification — AI assistance:** Translating the physical mechanisms into explicit PDE/GLSL equations, isotropic 9-point stencils, GPU gather / `3×3` transpose-bilinear transport, headless C falsification tests, SVG diagrams, and browser/Shadertoy packaging.

---

## License

MIT License — see [LICENSE](LICENSE).
