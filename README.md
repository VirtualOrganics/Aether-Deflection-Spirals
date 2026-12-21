# Aether-Deflection-Spirals

Interactive 3D and 2D geometric/kinematic visualizers exploring **self-compressing 45° deflection cascades** — how a straight push into a dense, stiff medium builds cascading blockage until reaching a 45° glancing deflection threshold, closing into self-sustaining 2D loops, 3D helices, closed toroidal rings, `(2, 3)` trefoil knots, dual hard-core rings, and 4-bend sinusoidal ring waves.

**Live in-browser apps (GitHub Pages) & Demo Video:**
- **3D Deflection Spirals (`index.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/
- **2D Deflection Cascade Foundation (`2d.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/2d.html
- **Compression Pyramid DEM Side Lab (`pyramid-dem.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html
- **YouTube Demo Video:** https://youtu.be/h6geC_I2i14

<p>
  <a href="https://youtu.be/h6geC_I2i14" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/h6geC_I2i14/maxresdefault.jpg" alt="Watch Aether-Deflection-Spirals demo on YouTube" width="440" />
  </a>
</p>

> **Scope note:** These apps visualize the exact **geometry, cascade timing, absorption vs. ricochet kinematics, chirality, and computed impulse/torque (`F, τ`)** of the designs before testing whether an emergent continuous-medium / Shadertoy directional-jamming rule reproduces the same cascades without pre-placed walls.

---

## Visual Language & Mechanics

Both the 3D and 2D visualizers share one consistent color & impact grammar:

| Element | Color | Meaning |
| :--- | :--- | :--- |
| **Twin compression stripes / 3D square plates** | Rose-red (`#F43B59`) | Medium locally jammed/compressed by a blocked `<45°` hit (soft backward absorption recoil + bar pinching) |
| **Blocked `<45°` arrows** | Dark slate-grey (`#5A687C`) | Flow hits below the deflection angle; absorbed into local compression |
| **Deflecting `45°` flow + single inner plate** | Sky-blue (`#38BDF8`) | Glancing deflection at `45°` — lighter normal impact (2nd outer plate omitted), rigid bounce + clean outgoing ricochet streak |
| **Deflection reference arcs** | Neutral white | Exact `45°` in / `45°` out angle & normal reference |
| **Startup transient (`t₀, t₁`)** | Amber (`#F59E0B`) | Initial straight push that seeds the cascade and fades to ghost once the closed loop sustains itself |

---

## 3D Deflection Spirals (`index.html`)

Five interactive 3D geometries with drag-to-orbit camera, scroll zoom, **`Walls: Lines / Plates`** (with camera-facing 3D facet shading), **`Hand: R / L`** exact 3D mirror chirality, **`Spiral: OFF / ON`** (`S` key), **`⚡1× / ⚡5× / ⚡10×`** Power Mode, **`⏸ Pause`** (`Space`), and **`HUD: ON / OFF`** (`H` key):

| Model | Geometry & Bends | Computed Lateral Push (`R` chirality) | **`Spiral: ON` (`S`)** Behavior |
| :--- | :--- | :--- | :--- |
| **`Rising Spiral`** | 3-turn open 3D helix (`36` beats, adjustable `Pitch`) | `Fy = +4.62`, `τy = +20.2` | Spins around `Y` and climbs along `+Y` |
| **`Closed 3D Ring`** | `(1, 5)` toroidal coil (`5` coils = `60` beats, `360°` closed) | `Fy = +2.00`, `τy = +22.7` | Inner-funnel (`R−r`) vs. outer-barrel (`R+r`) asymmetry produces both spin and `+Y` spiral advance automatically |
| **`Trefoil (2,3)`** | `(2, 3)` torus knot on elliptical torus `(a, b, c)` (`9` specular bends at `34°–46°`, `27` beats) | `Fy = +0.62`, `τy = +10.5` at `c = 0.68` (writhe `+3` R ↔ `−3` L) | Automatic spin + axial thrust with zero taper; sliding **`Height c`** reverses thrust across `c ≈ 0.86` (`c < 0.85` climbs `+Y`, `c ≈ 0.86` hovers spinning, `c > 0.88` reverses `−Y`) |
| **`Dual 3D Circle`** | Symmetric twin rings colliding along a shared spine; each collision imparts a `Δθ` pitch nudge (`30°/36°/45°/60°` → closed `360°` circle) | Per wing: `F_wall = ∓1.22` (inward), `τx = +34.7` | **`Hard Core: ON`** (default): central `↔` spine repulsion + medium reaction launches both wings **outward** along `+X` / `−X` with mirror screw handedness. **`Hard Core: OFF`**: inward funnel jets lock them together rolling in place (`F = 0, τx = +69.4`) |
| **`Sine Ring (8)`** | 4-bend 3D sinusoidal saddle `C(φ) = (r(φ)cos φ, r(φ)sin φ, A sin 2φ)` — projects as **`○`** (Front), **`∞`** (Top), **`8`** (Side) | `τz = +6.4` at `0%` taper (`Fz = 0`); `Fz = +0.15, τz = +6.1` at `18%` taper | At `Taper = 0%`, exact $S_4$ symmetry spins purely in place; with `Taper > 0%`, screws edge-to-edge (`6–10` ring diameters) across the viewport |

### Why Lateral Shift &amp; Push Emerge from Blocked Hits

In every ring geometry, the `45°` specular deflections (`i = 2`) bounce symmetrically (`Δv_tan = 0`), imparting only a lighter normal kick and **zero axial spin torque**. Instead, it is the **sideways-offset blocked hits (`i = 0, 1`, below `45°`, e.g. `27°` and `38°`)** stepping sideways up to each deflection corner that jam into the medium and transfer tangential momentum (`F_tan`) — producing a net **lateral shift / twist (`τ = r × F_tan`)** on every ring, and net **axial spiral thrust (`F`)** wherever inner-funnel and outer-rim geometry breaks up/down symmetry:

<p>
  <img src="assets/lateral-push-mechanism.svg" alt="Lateral Push Mechanism Diagram: Blocked Hit Impulse Decomposition, Inner Funnel Pitch Asymmetry, and Dual 3D Hard Core Outward vs Inward Spiral" width="880" />
</p>

1. **Single-bend lateral shear (`27°`, `38°` vs. `45°`):** Blocked hits jam obliquely into the medium and deliver sideways tangential impulse `F_tan`; the `45°` glancing ricochet delivers normal impulse `F⊥` only (`τ = 0`).
2. **Axial thrust from inner-funnel pitch asymmetry (`Closed 3D Ring` & `Trefoil (2,3)`):** Because the inner funnel (`R − r`) has a tighter circumference than the outer barrel (`R + r`), its helical path climbs more steeply along `+Y`, automatically producing net `Fy > 0` without any extra taper. On **`Trefoil (2,3)`**, adjusting the elliptical torus height **`Height c`** shifts the balance between inner and outer leg lengths — climbing `+Y` for `c < 0.85`, hovering at `c ≈ 0.86`, and reversing `−Y` for `c > 0.88`. On **`Sine Ring (8)`**, exact $S_4$ symmetry keeps `Fz = 0` until nose-vs-skirt **`Taper > 0%`** breaks front/rear symmetry.
3. **Dual 3D Circle — Inward Jet vs. Hard-Core Outward Spiral:** Each wing's inner funnel pumps inward (`+F_wall = ∓1.22`) into the shared central spine (`x = 0`). With **`Hard Core: OFF`**, those inward jets collide head-on (`F_net = 0`) and lock the pair rolling in place (`τx = +69.4`). With **`Hard Core: ON`**, the double-compressed `↔` spine + equal-and-opposite medium reaction (`−F_wall = ±1.22`) pushes the two wings outward along `+X` / `−X` with opposite mirror screw handedness.

### Reference 3D Geometries

- **`(2, 3)` Trefoil Torus Knot on elliptical torus `(a, b, c)`** (`Cam: Top ∞` matches `(c)`, `Cam: Free` matches `(f)`) — reference: [Kumar &amp; Harish, IMaRC (Semantic Scholar)](https://www.semanticscholar.org/paper/International-Microwave-and-RF-Conference-(-IMaRC-)-Kumar-Harish/dd7ecc11df6df94dd2e3689508eb7466d3f109cf):  
  <img src="assets/trefoil-torus-knot.jpg" alt="Trefoil Torus Knot" width="440" />
- **Sinusoidal Ring Wave (`Sine Ring (8)`) orthogonal projections (`Front ○`, `Top ∞`, `Side 8`, `Free`)** — reference: [Shadertoy `tccczB`](https://www.shadertoy.com/view/tccczB):  
  <img src="assets/sine-ring-views.jpg" alt="Sinusoidal Ring Wave Views" width="440" />

---

## 2D Deflection Cascade — Foundation (`2d.html`)

**Live 2D app:** https://virtualorganics.github.io/Aether-Deflection-Spirals/2d.html

Before lifting the cascade into 3D spirals and torus knots, the 2D foundation establishes the exact 3-phase mechanism and dual-symmetry breaking:

1. **`Phase I · II · III` (side-by-side):**
   - **Phase I — Starting Cascade (`t₀ → t₄`):** A straight `0°` push jams the medium directly ahead; successive blocked hits (`15° → 27° → 38°`) deflect slightly sideways until reaching `45°` at `t₄`.
   - **Phase II — Deflection Angle Reached (`t₄ → t₇`):** At `45°` in / `45°` out, flow ricochets cleanly onto the next orthogonal wall (`t₅, t₆, t₇`).
   - **Phase III — Deflecting Full Circle:** Repeating the 3-step cascade across 4 orthogonal walls closes a self-sustaining `12`-beat loop while the `t₀, t₁` startup transient fades away.
2. **`Single Loop`:** Full animated single-loop cascade with wall decay, absorption recoil on `<45°` hits, and clean blue ricochet streaks on `45°` corners.
3. **`Dual Symmetric`:** Left/right mirrored cascade resolving the `t₀` symmetry-breaking fork cleanly into two counter-circulating loops meeting along a central spine.
4. **`Dual + Hard Core`:** Models the double-compressed central spine between the twin loops as stiffer, less absorbent medium — shown with 3 rose-red `↔` repulsion arrows, reduced central-spine absorption recoil (`~22%`), and an initial lateral push-apart that settles smoothly into a wider equilibrium spacing.

### Why a Narrow Push Forms a Compression Pyramid (Not a Concave Dent)

A common misconception is picturing a wide, blunt push into a soft fluid — which would carve a **concave bowl/dent (`∪`)** that traps incoming flow at the bottom instead of deflecting it sideways. The mechanism proposed here relies on the opposite geometry:

<p>
  <img src="assets/compression-pyramid.png" alt="Compression Pyramid and Slope Formation: I. Initial push, II. Compression Pyramid, III. Slope Formation" width="460" />
</p>

1. **I. Initial Push (Narrow Load Spreading):** Because the incoming push is narrow relative to the medium's packing scale and the medium consists of **finite-scale vibrations/elements** (not mathematical point particles), stress transmits forward through braced neighbors in a forward-widening cone rather than caving inward.
2. **II. Compression Pyramid (Jammed Wedge):** Continued stacking locks the densest core right ahead of the push into a **convex jammed wedge / Compression Pyramid (`▼`, apex pointing back at the incoming arrow)** — directly analogous to a **stagnation / Prandtl wedge** and oblique force chains in densely packed granular or shear-jamming media.
3. **III. Slope Formation (Cascading Tilt):** Subsequent flow strikes the pyramid's apex and splits along its angled flanks, compressing fresh flanking pyramids at progressively steeper slopes until the deflection angle reaches **`45°`** — naturally seeding both the **`Dual Symmetric`** split and the single-sided `t₀ → t₄` cascade.

#### Illustrative Toy Analogy — 2D Hertzian Contact Stacking ([`pyramid-dem.html`](https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html))

As a **rough visual analogy only** (not the target medium model or a method to build upon — our target medium is a smooth, super-dense continuum of microscopic vibrations, not macroscopic sand grains), [`pyramid-dem.html`](https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html) demonstrates in a ~3,100-disk Newtonian toy (`Hex Rack`, `Push Width = 1.2d`, `Friction μ = 0.60`, `Loss η = 0.80`, `Bg Vib = 0.00`) that finite-scale contact bracing fans a narrow push outward into a `▼` cone instead of punching a concave fluid dent:

<p>
  <a href="https://virtualorganics.github.io/Aether-Deflection-Spirals/pyramid-dem.html" target="_blank" rel="noopener">
    <img src="assets/pyramid-dem-hex-wedge.jpg" alt="2D Hertzian DEM toy analogy showing cone-like contact bracing" width="460" />
  </a>
</p>

> **Important caveat (why this toy is *not* the real mechanism):** The sharp hollow golden `V` in `Hex Rack` is largely a **1D Newton's-cradle billiard-ball artifact** channeling momentum down pre-existing `±30°` crystal rows — *not* the real Panel II mechanism. Even on an ordered triangular lattice (like a Galton board), overlapping branches add up into a **filled central bell-curve peak** (densest in the middle, tapering smoothly to the flanks). In the actual continuum problem, **Panel II** is that filled central bell-curve compression peak, and the open physics challenge for **Panel II → Panel III** is how the compressed center **stiffens/arrests hard enough** (instead of radiating away as a soft acoustic wave) to force trailing push to deflect down its sloping flanks (`↖ / ↗`) — without relying on macroscopic DEM grains or pre-aligned crystal lattices.

### Reference 2D Diagrams

- **Phase I → II → III Self-Compressing Deflection Cascade:**  
  <img src="assets/phase-cascade-2d.jpg" alt="2D Deflection Cascade Phases" width="460" />
- **Dual Symmetric Loop &amp; Central-Spine Hard-Core Repulsion (`↔`):**  
  <img src="assets/dual-symmetric-2d.png" alt="Dual Symmetric Cascade" width="420" />
  <img src="assets/dual-hard-core-arrows.png" alt="Dual Hard Core Arrows" width="130" />

---

## Next Phase — Emergent Physics Simulation Recipe (Directional Jamming Medium)

Moving from kinematic geometry to a **first-principles GPU / continuum physics simulation** (with zero pre-drawn walls) requires replacing standard isotropic fluid pressure — which pushes back equally in all directions and washes out into radial waves — with a **stiff medium carrying short-lived directional jamming memory**:

<p>
  <img src="assets/directional-jamming-physics.svg" alt="Directional Jamming Medium Physics: Symmetric Tensor Q vs Raw Vector Normal and Energy-Returning Corner Cycle" width="760" />
</p>

1. **Store Oriented Jamming as a Symmetric Tensor $\mathbf{Q} = \sigma(\hat{\mathbf{n}}\otimes\hat{\mathbf{n}})$ (Not a Raw Vector $\hat{\mathbf{n}}$):**
   - A compressed facet has head-tail symmetry (`+n̂` and `−n̂` describe the exact same wall). Storing a raw vector normal breaks down under neighbor averaging or interpolation wherever `+n̂` meets `−n̂` (`(+n̂) + (−n̂) = 0`, erasing the wall).
   - Storing the rank-1 symmetric tensor $\mathbf{Q} = \sigma(\hat{\mathbf{n}}\otimes\hat{\mathbf{n}})$ satisfies $\mathbf{Q}(-\hat{\mathbf{n}}) = \mathbf{Q}(+\hat{\mathbf{n}})$, averages cleanly with zero sign-flip seams, fits in 3 floats `(Q_xx, Q_xy, Q_yy)` of a single `RGBA32F` GPU pixel in 2D, and recovers both jamming strength $\sigma = \operatorname{tr}(\mathbf{Q})$ and wall axis $\hat{\mathbf{n}}$ (top eigenvector).
2. **Angle-Gated Constitutive Law (`<45°` Jamming vs. `≥45°` Shear-Slip):**
   - Incoming flow $\mathbf{v}$ hitting a jammed cell at incidence angle $\theta = \arccos(|\hat{\mathbf{v}}\cdot\hat{\mathbf{n}}|)$:
     - **$\theta < 45^\circ$ (blunt / oblique blockage):** reinforces directional jamming $\mathbf{Q} \mathrel{+}= \Delta\sigma(\hat{\mathbf{v}}\otimes\hat{\mathbf{v}})$, stores elastic compression energy $E_{\text{jam}}(\mathbf{Q})$, and transfers both normal and **sideways tangential impulse $F_{\text{tan}}$** into the substrate.
     - **$\theta \ge 45^\circ$ (glancing shear-slip):** crosses the slip threshold and reflects elastically across the stiffened face (`Δv_tan = 0`), launching flow cleanly toward the next bend.
3. **Elastic Energy Return (No Naive Decay, No Fake Energy Pump):**
   - If `<45°` hits dump kinetic energy into $\sigma$ and jammed cells simply fade away (`σ → 0`), the pulse bleeds out at each corner within 1–2 turns.
   - To test whether a closed loop can **self-sustain passively** ($E_{\text{tot}} = E_{\text{flow}} + E_{\text{jam}}(\mathbf{Q}) \le E_0$), relaxing $\mathbf{Q}$ must **spring its stored compression elastically back** into the adjacent flow (`−∇·Q` recoil) as the wave clears the wall.

---

## Keyboard Shortcuts (3D Lab)

| Key | Action |
| :--- | :--- |
| **`S`** | Toggle **`Spiral: OFF / ON`** (switches to fixed camera and drives spin + translation from computed `F, τ`) |
| **`C`** | Toggle **`Hand: R / L`** exact 3D mirror chirality |
| **`Space`** | Pause / resume cascade & auto-orbit (manual drag-orbit still works while paused) |
| **`H`** | Show / hide canvas HUD pills for clean viewing or capture |

---

## License

MIT License — see [LICENSE](LICENSE).
