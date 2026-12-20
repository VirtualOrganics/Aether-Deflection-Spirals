# Aether-Deflection-Spirals

Interactive 3D and 2D geometric/kinematic visualizers exploring **self-compressing 45° deflection cascades** — how a straight push into a dense, stiff medium builds cascading blockage until reaching a 45° glancing deflection threshold, closing into self-sustaining 2D loops, 3D helices, closed toroidal rings, `(2, 3)` trefoil knots, dual hard-core rings, and 4-bend sinusoidal ring waves.

**Live in-browser apps (GitHub Pages):**
- **3D Deflection Spirals (`index.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/
- **2D Deflection Cascade Foundation (`2d.html`):** https://virtualorganics.github.io/Aether-Deflection-Spirals/2d.html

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

### Why Lateral Push Emerges from Blocked Hits

In every ring geometry, the `45°` specular deflections (`i = 2`) deliver zero axial spin torque on their own — it is the **sideways-offset blocked hits (`i = 0, 1`, below `45°`)** stepping up to each deflection corner that carry the axial spin torque `τ` and most of the net axial push `F`.

### Reference 3D Geometries

- **`(2, 3)` Trefoil Torus Knot on elliptical torus `(a, b, c)`** (`Cam: Top ∞` matches `(c)`, `Cam: Free` matches `(f)`):  
  ![Trefoil Torus Knot](assets/trefoil-torus-knot.jpg)
- **Sinusoidal Ring Wave (`Sine Ring (8)`) orthogonal projections (`Front ○`, `Top ∞`, `Side 8`, `Free`):**  
  ![Sinusoidal Ring Wave Views](assets/sine-ring-views.jpg)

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

### Reference 2D Diagrams

- **Phase I → II → III Self-Compressing Deflection Cascade:**  
  ![2D Deflection Cascade Phases](assets/phase-cascade-2d.jpg)
- **Dual Symmetric Loop & Central-Spine Hard-Core Repulsion (`↔`):**  
  ![Dual Symmetric Cascade](assets/dual-symmetric-2d.png)  
  ![Dual Hard Core Arrows](assets/dual-hard-core-arrows.png)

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
