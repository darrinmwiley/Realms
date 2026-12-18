# Pitaya bud → flower → fruit: the maths, as currently built

This is a handover reference for `pitaya-lsystem.html`, the version published at https://claude.ai/artifact/AC4UZ8p9S57XPwMirjoCnm.
Everything below is read from the code. The concrete numbers were evaluated from it at the default
settings (φ = 137.508°, bracteole density 1). Where the page's own prose disagrees with the code, the code
wins; §17 lists those disagreements.

Units: centimetres, radians, and model **days** D. The plant axis is +y. A point on the outline is (r, z),
and in 3D that is (r cos θ, z, r sin θ).

---

## 0. Pipeline in one paragraph

A timed L-system lays out the organs. Its apex emits one organ per index n at angle θₙ = n·φ on a single
spiral. Each organ gets a fixed position wₙ ∈ [0,1] along a *material* coordinate of the mature (day-19)
bud. Every frame:

1. Build the bud **envelope** for day D:
   - D < 19: a logistic-growing egg that morphs into the day-19 bud shape.
   - D ≥ 19: keyframed outlines.
2. Map material w to current arc length through the **emergence map** γ. Organs that have not emerged yet
   are compressed into an apical cap.
3. Draw every organ as a **shingle**, a patch of the envelope lifted by a height that grows with distance
   from its own base, so older organs always lie over younger ones.
4. At anthesis, **unfurl** each shingle about its base.
5. After fruit set, morph the bracts into free **fruit scales**.

---

## 1. Time and phases

Timeline slider t ∈ [0,1] maps to days piecewise linearly. Night and anthesis get 46% of the bar:

$$D(t)=\begin{cases}19.5\,t/0.27 & t<0.27\\ 19.5+2\,(t-0.27)/0.46 & t<0.73\\ 21.5+33.5\,(t-0.73)/0.27 & \text{else}\end{cases}$$

Playback advances t by dt·speed/48 per second, so one cycle is 48 s at 1×, followed by a 1.6 s hold.

All phase switches are smoothsteps, sstep(a,b,x) = τ²(3−2τ) with τ = clamp((x−a)/(b−a), 0, 1):

| Scalar | Definition | Meaning |
|---|---|---|
| `E.o` | sstep(19.55, 20.30, D) | opening (anthesis) |
| `E.w` | sstep(20.30, 20.90, D) | wilting |
| `E.ab` | sstep(21.50, 27, D) | perianth abscission, browning |
| `E.fr` | sstep(22, 40, D) | bracts become fruit scales |
| `E.rip` | sstep(42, 52, D) | skin turns magenta |
| `E.core` | sstep(21.5, 30, D) | body core shrink-wrap released |
| night | sstep(19.6,19.8,D)·(1−sstep(20.25,20.4,D)) | background and light dimming |

---

## 2. The outline (surface of revolution)

### 2.1 Keyframes

There are nine keyframes, D = 0, 6, 12, 19, 20, 21.5, 27, 40, 55. Each holds 10 control points (zₖ, rₖ):

| Index | Region |
|---|---|
| 0 | base |
| 1–3 | pericarpel (the future fruit) |
| 4 | neck |
| 5–6 | floral tube |
| 7 | rim |
| 8–9 | throat |

The day-19 bud is z = [0, 2, 3.8, 5.8, 7.8, 11.2, 14.9, 17.9, 17.3, 16.5] and
r = [.9, 2.2, 2.5, 2.2, 1.45, 1.6, 1.9, 2.3, .9, .15]. The ripe fruit (D = 55) has rim height 11.9 and
maximum radius 4.8.

### 2.2 Along the outline

The outline is sampled at a continuous index x ∈ [0, 9) by **uniform Catmull–Rom** through the control
points, with end points repeated:

$$p(x)=\tfrac12\big[2P_i+(-P_{i-1}+P_{i+1})t+(2P_{i-1}-5P_i+4P_{i+1}-P_{i+2})t^2+(-P_{i-1}+3P_i-3P_{i+1}+P_{i+2})t^3\big]$$

Here i = ⌊x⌋ and t = x − i, applied to z and r separately. r is floored at 0.02.

### 2.3 Between days

The two bracketing keyframes are blended linearly with a half-eased parameter:
t′ = lerp(t, sstep(t), 0.5), where t = (D − Dₐ)/(D_b − Dₐ).

### 2.4 Reference metric (day-19 bud)

The day-19 bud is sampled at 901 points on x ∈ [0, 7]. That gives tables for arc length S(x), lateral
area A(x) and radius r(x):

$$S(x)=\int_0^x \lVert p'\rVert\,dx,\qquad A(x)=\int \pi\,(r_{i-1}+r_i)\,\Delta s$$

The inverses S⁻¹ and A⁻¹ are found by linear search. The local stretch is |dp/dx| = dlen(P, x), using a
forward difference with h = 0.01.

Surface distance between organs a and b is approximated by:

$$d(a,b)=\sqrt{\big(\Delta\theta\,\tfrac{r_a+r_b}{2}\big)^2+(s_a-s_b)^2},\quad \Delta\theta\ \text{wrapped to}\ [0,\pi]$$

---

## 3. The L-system

Organs appear in acropetal order on one spiral:

```
ω : A(0)
A(n) : n < N_B          → [ & B(n,0) ] /(φ) A(n+1)     bracteoles (zones P, then T)
A(n) : n < N_B + N_I    → [ & I(n,0) ] /(φ) A(n+1)     inner (white) tepals
A(n) : otherwise        → [ S(j,0) ]^89  G(0)          stamens, gynoecium
X(n,a)                  → X(n, a+Δt)                   every organ ages
```

- **Angle:** θₙ = n·φ. The golden angle is φ = 360°/τ² ≈ 137.508°. The slider runs 95–160°, and the
  "Lucas" button sets 99.502°.
- **Counts:** N_O = 0 (no separate outer-tepal series; see §17). N_I = 21. There are 89 stamens and 21
  stigma lobes.
- **Display only:** the panel's derived string is generated from the layout (B and I modules with their
  ages, then `A(k)`, and finally `[S]⁸⁹ G`). Geometry is computed directly, not by re-deriving a string.

---

## 4. Placing the bracteoles (models A, B, C)

There are two zones on the reference outline:

- **P** (pericarpel): x ∈ [0.35, 3.85], arc length s from 0.69 to 8.02 cm.
- **T** (tube): x ∈ [4.15, 6.85], arc length s from 8.84 to 18.31 cm.

The rim is at s = 18.56.

### A — cylindrical lattice (equal arc steps)

N = max(3, round(34·den)) for P and max(3, round(25·den)) for T. With f = (k + ½)/N:

$$x_n=S^{-1}\big(\mathrm{lerp}(S(x_0),S(x_1),f)\big)$$

### B — equal-area lattice (Vogel on a surface)

$$x_n=A^{-1}\big(\mathrm{lerp}(A(x_0),A(x_1),f)\big)$$

so every organ claims the same surface area.

### C — collision-based (Fowler et al. 1992)

Organ diameter tracks girth: dₙ = k·r(sₙ), with k = 0.85/√den on P and 2.1/√den on T.

1. Start at s = s₀ + k·r(s₀)/2. After the first organ, start at max(that, s_prev − ½·k·r(s_prev)).
2. Step s upward by 0.012·dₙ until no placed organ j has d(n, j) < 0.98·(dₙ + dⱼ)/2.
3. Stop the zone when s + 0.35·d > s₁.

At most 260 organs are placed, with 400 attempts per zone.

### Resulting counts (den = 1)

| Model | P | T | N_B | Total organs (with 21 tepals) | Mean nearest-neighbour P / T (cm) |
|---|---|---|---|---|---|
| A | 34 | 25 | 59 | 80 | 1.60 / 1.95 |
| B | 34 | 25 | 59 | 80 | 1.63 / 1.96 |
| C | 25 | 6 | 31 | 52 | 1.75 / 3.45 |

---

## 5. Organ attributes

For each bracteole:

- **nn:** nearest-neighbour surface distance d.
- **Reference size**, used only for the free fruit scale (§11):

| Zone | Width | Length |
|---|---|---|
| P | W_ref = min(nn, 2πr/3) | L_ref = 1.35·nn |
| T | W_ref = min(0.55·nn, 2πr/4) | L_ref = min(1.9·nn, 5.5) |

The mature envelope MAT is the day-19 outline plus its dome (§6.3). From it:

- **Height:** MH = 26.9 cm. The arc length to the apex is s_apex = 28.86, and to the rim s_rim = 18.56.
- **Material coordinate:** w = s/s_apex.
- **Bract positions:** W_n = w(xₙ).
- **Tepal positions:** tepal q sits at W = lerp(w_top, 0.97, (q+1)/22), where w_top is the highest bract.

### Fruit-form ↔ flower-form blend σ

$$\sigma(w)=\mathrm{sstep}(w_A,w_B,w),\quad w_A=w(x{=}1.5)=0.115,\ w_B=w(x{=}5.4)=0.461$$

σ = 0 means a fruit scale and σ = 1 means a petal-like tube bract. The neck sits at w = 0.296 and the rim at
w = 0.643.

### Angular half-width ψₙ and material length ℓₙ

nn is first smoothed over ±3 spiral neighbours, giving nn̄.

$$\psi_n=\mathrm{lerp}\big(\min(1.4,\ 0.85\,\overline{nn}/r),\ 0.245,\ \sigma\big)\quad(\text{tepals: }0.42)$$

$$\ell_n=\min\Big(\ell^{fl},\ \mathrm{lerp}\big(2.6\,\overline{nn}/s_{apex},\ \ell^{fl},\ \sigma^{1.2}\big)\Big),\qquad \ell^{fl}=\max(0.01,\ 1-W_n-0.004)$$

Flower-form organs therefore run all the way to the tip.

### Coverage guarantees

- **Up the spiral** (only where σ ≤ 0.6): let j be the nearest organ above n whose angle lies within
  0.7·ψₙ. Then ℓₙ ≥ 1.4·(W_j − W_n), capped by ℓ^fl.
- **Sideways:** let δ⁺ and δ⁻ be the angular gaps to the nearest neighbours on each side whose w-ranges
  overlap n's by at least 25% of the shorter organ. Then:

$$\psi_n\leftarrow\min\big(\mathrm{lerp}(1.5,\ 0.245\cdot1.35,\ \sigma),\ \max(\psi_n,\ 0.7\max(\delta^+,\delta^-))\big)$$

**Ranges at den = 1, model A:** ψ ∈ [0.245, 0.934] rad and ℓ ∈ [0.042, 0.557].

### Layer rank

Sort all organs by W ascending. Rank(n) = N_tot − position, so the lowest base gets the highest rank and is
lifted most (§8).

---

## 6. Growth of the envelope

### 6.1 Height, days 0–19

$$H(D)=MH\cdot\frac{HL(D)}{HL(19)},\qquad HL(D)=\frac{1}{1+57.4\,e^{-0.33D}}$$

| D | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 19 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| H (cm) | 0.51 | 0.97 | 1.83 | 3.34 | 5.85 | 9.57 | 14.24 | 19.05 | 23.08 | 25.91 | 26.90 |

(H is the bud height including the dome.)

### 6.2 Egg → bud morph (D < 19), with organs fixed in w

$$egg_r(w)=0.66\sqrt{0.15+0.85w}\,(1-w)^{0.9},\qquad egg_z(w)=w$$

$$r_0(w)=\mathrm{lerp}\big(egg_r,\ MAT_r/MH,\ \mu_r\big),\qquad z(w)=H\cdot\mathrm{lerp}\big(egg_z,\ MAT_z/MH,\ \mu_z\big)$$

μ_z = sstep(1, 18, D) and μ_r = sstep(3, 18.5, D). Length deforms slightly ahead of girth.

**Neck pinch.** The waist sits at w_c = γ(w_neck): it rides with the neck tissue (§7). Define:

- r_b = max r₀ below w_c
- r_n = r₀(w_c)
- p = clamp(1 − 0.58·r_b/r_n, 0, 0.6)·sstep(3, 11, D)

Then:

$$r(w)=H\,r_0(w)\,\big(1-p\,e^{-d^2}\big),\quad d=\frac{w-w_c}{0.26\ (w>w_c)\ \text{or}\ 0.12}$$

This gives a gentle shoulder on the fruit side and a long taper up into the plume.

### 6.3 Keyframed envelope (D ≥ 19) and the dome

The body is 141 samples of p(x) on x ∈ [0, 7]. On top of it sits an ogive dome sampled 70 times at
t ∈ (0, 1]:

$$r=r_R\,\big(1+b\sin(\pi\min(1,1.1t))\big)(1-t)^{p},\qquad z=z_R+H_d\,t$$

| D | 0 | 6 | 12 | 19 | 20 |
|---|---|---|---|---|---|
| H_d | 0.9 | 2.4 | 4.6 | 9.0 | 9.0 |
| b | .12 | .25 | .50 | .95 | .95 |
| p | 1 | .95 | .80 | .55 | .55 |

- **Dome height:** H_d is scaled by (1 − E.o), so the dome flattens away as the flower opens.
- **Spire:** lowering the exponent p fattens the dome's upper half and leaves a sharp tip, so the head reads
  as a pointed spire.

Arc length s is accumulated along the 211-point polyline. envAt(s) interpolates linearly and returns
(r, z, dr/ds, dz/ds).

---

## 7. Emergence: organs grow out of an apical cap

### Front

$$w_k(D)=\min\Big(1,\ 0.147\sqrt{H(D)/H(0)}\Big)\qquad(=1\ \text{for}\ D\ge19)$$

| D | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 15 | 16 | 17+ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| w_k | .147 | .203 | .278 | .376 | .498 | .636 | .776 | .898 | .947 | .988 | 1 |

### Emergence day per organ

T_n = −0.6·(W₀ − W_n)/W₀ if W_n ≤ W₀ = 0.147. Otherwise T_n is the D with w_k(D) = W_n, found by
32-step bisection on [0, 19]. With model A, the first organ emerges at −0.49 and the last at 15.16.

Organs emerged by day (model A): D0 16 → D5 35 → D10 59 → D15 79 → D19 80. Model C: 15 → 25 → 35 → 51 → 52.

### Cap parameters

- **Cap width:** δ = min(clamp(0.7·ℓ̄, 0.02, 0.1), 1 − w_k), where ℓ̄ is the ±3-window mean of ℓ at
  the front.
- **Cap mass:** c = min(0.14, 0.9·δ/(w_k + δ)).
- **Unformed tissue:** ε = 0.002 if any remains above the cap (1 − w_k − δ > 10⁻³), else 0.

### Material → current map γ

γ is a normalised cumulative density:

$$\rho(w)=s_1\frac{1-c-\varepsilon}{w_k}+(1-s_1)s_2\frac{c}{\delta}+(1-s_2)\frac{\varepsilon}{1-w_k-\delta},\qquad \gamma(w)=\frac{\int_0^w\rho}{\int_0^1\rho}$$

Here s₁ = σ((w_k − w)/0.006) and s₂ = σ((w_k + δ − w)/0.006), with σ the logistic function.

This divides the bud into three zones:

- Emerged tissue fills 1 − c − ε of the bud.
- The apical cap packs the newest primordia into c.
- Unformed tissue collapses to the apex.

Because c is chosen so cap density stays below body density, tissue only *stretches* as it leaves the cap.
Tips never retract, organs never slide past each other, and organ size ∝ H/w_k ∝ √H only grows.

Visibility of organ n as it emerges: e_n = clamp((w_k + δ − W_n)/δ, 0, 1). An organ is skipped while
e_n ≤ 0.

---

## 8. Shingle geometry (bud surface): why nothing pokes through

Each organ is a 17 × 9 grid (SU = 16 along, SV = 8 across) on the envelope. For u, v ∈ [0,1] × [−1,1]:

- Arc length: s(u) = s_env(γ(W_n + u·ℓ_n)), clamped below the apex. Then (r, z, r′, z′) = envAt(s).
- Angular half-width: ω(u) = ψ_n·f(u). The bud-petal outline is
  f(u) = min(1, 0.8 + 0.9u)·min(1, ((1−u)/τ_f)^0.85), with τ_f = lerp(0.32, 0.07, σ²).
- Lift, measured along the outward meridian normal (z′, −r′):

$$h=\Big(h_0+h_r\,\mathrm{sstep}(0,\,0.6\,\lambda+0.03,\,d)+0.07\,d+\phi_f\frac{d^2}{d+1.6\lambda+0.08}\Big)\frac{r}{r+0.12\,r_{max}}+r\,(1-\cos\tfrac{\psi}{8})$$

where:

- d = max(0, s − s_base): distance from the organ's own base
- λ = H/MH: envelope scale
- h₀ = 0.03λ + 0.002
- h_r = 0.0035·Rank(n)·λ

The vertex is then:

$$\mathbf x=\big((r+z'h)\cos(\theta_n+v\omega),\ z-r'h,\ (r+z'h)\sin(\theta_n+v\omega)\big)$$

**Ordering argument.** At any surface point covered by two organs, the one with the lower base has the
larger d and the higher rank, so its h is strictly larger. Older organs always lie on top: the shingling
is exact. The factor r/(r + 0.12·r_max) makes every lift vanish at the apex, so all tips meet at a point.

### Flare (lowest bracts only)

$$\phi_f=\big[0.3\,\mathrm{sstep}(5,19,D)\,(1-\mathrm{sstep}(0.8,3.2,x_n))+0.06\,\mathrm{sstep}(3,12,\text{age})\,(1-\sigma)\big](1-E.fr)(1-E.o)$$

---

## 9. Opening: unfurling a shingle about its base

**Per-organ opening.** Outer, older organs go first:

$$o_n=\mathrm{sstep}(19.55+0.22\rho_n,\ 20.05+0.22\rho_n,\ D),\quad \rho_n=1-\mathrm{Rank}_n/N_{tot}$$

**Unfurl operator** U(β₀, κ, g, flat, ws, str), applied to the bud grid:

1. Build a frame per row from the grid itself: centre C_i (the mid column), tangent t_i, lateral b_i, and
   outward normal n_i.
2. Optionally straighten: blend t and n toward the base frame by `str`.
3. Rotate each row's frame about b_i by β(u) = β₀ + κu:

$$t'=\cos\beta\,t+\sin\beta\,n,\qquad n'=-\sin\beta\,t+\cos\beta\,n$$

4. Re-emit each vertex. With Δ = vertex − C_i:

$$\mathbf x=c+(\Delta\cdot b)\,ws\;b+(\Delta\cdot n)(1-\mathit{flat})\,ws\;n'+(\Delta\cdot t)\,t'$$

5. Advance the centre: c ← c + seg_i·g·t′.

Segment lengths and lateral offsets are kept, so the petal that opens is the same one that was folded.
Nothing appears from nowhere.

**Parameters for bracteoles.** With f_l = σ², and with E.w = 1 relaxing and drooping everything:

| Symbol | Formula |
|---|---|
| o_I | sstep(0.06, 0.92, sstep(19.64, 20.17, D)) |
| cov | sstep(0.25, 0.6, f_l) |
| β₀ | max((0.12 + 0.55 f_l)·o_n, (1.08 o_I + 0.12·sstep(0, 0.1, o_I))·cov)·(1 − 0.7 E.w) |
| κ | max((0.15 + 0.85 f_l)·o_n, 0.35·o_I·cov)·(1 − 0.6 E.w) − 0.6·E.w·f_l |
| str | 0.75·f_l·sstep(0, 0.6, max(o_n, o_I)) |
| call | U(β₀ + 0.4·max(0,κ)·str, κ(1 − 0.7 str), (1 + 0.2 f_l o_n)·fade, 0.6 o_n, fade, str) |

The cov term makes any bract covering the head lean out at least as far as the white petals beneath it.
Tube organs fade with fade = (1 − E.ab)^1.5 and are dropped below 0.01.

---

## 10. White inner tepals (21)

Each has one tombstone outline for life:

$$f_{tomb}(u)=\begin{cases}\mathrm{lerp}(0.5,1,\mathrm{sstep}(0,0.55,u)) & u<0.8\\ \max\big(\sqrt{1-((u-0.8)/0.2)^2},\ 0.07\cdot[u>0.96]\big) & u\ge0.8\end{cases}$$

**In the bud.** Each tepal is attached at the rim and lies inside the head.

- Rank ρ = q/21. Inset ι = (0.18 + 0.22ρ)λ + 0.01. Half-width h_w = 3.1λ.
- It runs from s₀ = s_rim to the highest s₁ where r(s) − ι ≥ 1.15λ, which leaves a hole at the centre of the
  white globe. s₁ is at least s₀ + 2.2·h_w.
- Its path is R₀(u) = max(0.05λ, r − ι), Z₀(u) = z, sampled along [s₀, s₁].

**Opening.** o_I = sstep(0.06, 0.92, sstep(19.64, 20.17, D)). The tepal pivots about the rim and uncurls:

$$\beta_0=(1-0.3\rho)\,o_I\,(1-0.85E.w),\quad \kappa=0.45\,o_I(1-0.6E.w)-0.5E.w,\quad g=(1+0.35\,o_I)\,\ell_k$$

For each row:

- **Meridian angle:** φ = atan2(ΔZ₀, ΔR₀) − (β₀ + κu).
- **Width:** w = h_w·f_tomb(u)·w_k.
- **Curl radius:** R_c = lerp(R₀, max(R₀, w/2.8), sstep(0, 0.25, o_I))/max(0.03, 1 − o_I). It is wrapped
  around the bud at o_I = 0, opens to a flat petal (R_c → ∞) at o_I = 1, and never rolls past about one
  turn.
- **Vertex**, with a = x/R_c: lateral R_c·sin a and depth R_c(1 − cos a). Then
  (ρ − dep·sin φ, z + dep·cos φ), rotated by θ_n.
- **Centre advance:** (ρ, z) += seg·g·(cos φ, sin φ).

Arc lengths along and across the tepal are preserved, so its outline and size never change.

**Ageing.** w_k = (1 − 0.5 E.ab)·gone and ℓ_k = (1 − 0.55 E.ab)·gone, with gone = 1 − sstep(34, 40, D).

---

## 11. Bracts → fruit scales

For zone-P organs once E.fr > 0, the final geometry is lerp(shingle-or-unfurled, free blade, E.fr). The free
blade is:

- **Root:** at the current outline point, offset 0.02 along the surface normal.
- **Size:** length L_ref·√(rr·ss) and width W_ref·rr, where rr = r_now/r_ref (radial stretch) and
  ss = |p′|_now/|p′|_ref (meridional stretch).
- **Bend:** the centreline angle is a(u) = 0.42 + 0.85u in the (e_s, e_n) plane.
- **Profile:** cup −0.15; outline f_tri(u) = (1−u)^0.85·min(1, 0.25 + 5u).

Free-blade vertex: centre + e_t·(v·w) + n_b·(cup·v²·w), with w = (W/2)·f(u).

Because placement is stored in material coordinates, the pineapple-like lattice stretches with the swelling
fruit and is never re-laid.

---

## 12. Stamens, style, stigma

All scale with sex = sstep(18.6, 19.5, D)·(1 − E.ab)·g_L, where g_L = clamp(z_rim/22, 0.03, 1)^0.75
before day 19 and 1 after.

**89 stamens.** For stamen j:

- **Placement:** ring = (j mod 3)/2 and θ = jφ. The base is on the throat at x = 7.9 + 0.7·ring.
- **Length:** lerp(4.5, 7 + 1.2·ring, E.o)·(1 − 0.35 E.w)·sex.
- **Bend:** α = lerp(0.05, 0.22 + 0.3·ring, E.o) − 0.1 E.w, κ = 0.25 + 0.4 E.w.
- **Shape:** width 0.11, thread shape.

**Style.** A cylinder from x = 9, of height lerp(4.6, 14.5, E.o)·(1 − 0.3 E.w)·sex.

**21 stigma lobes** at the top of the style, evenly spaced:

- **Length:** (0.7 + 1.7 E.o)·sex.
- **Bend:** α = lerp(0.15, 1.15, E.o) − 0.3 E.w, κ = 0.45.
- **Shape:** width 0.22, lance shape.

---

## 13. Body mesh

The body is a 91 × 49 lathe. Row t ∈ [0, 1]:

1. Map t to an outline index: x = 7t/0.78 for t ≤ 0.78, else x = 7 + 2(t − 0.78)/0.22.
2. Point: lerp(p(x), envAt(t·s_apex), cl), with cl = 1 − E.o. Closed, the body is the envelope; open, it is
   the rim and throat.
3. Radius × (1 − 0.02(1 − E.core)), a slight shrink so the shingles hide it.

**Colour.**

- **Base mix:** pericarpel mix(green, magenta, E.rip); tube mix(tube, brown, max(0.6 E.w, E.ab)); throat
  mix(cream, brown, max(0.7 E.w, E.ab)).
- **Region blends:** pericarpel → tube across sstep(3.85, 4.25, x) (the neck at x = 4.05 ± 0.2); → throat
  across sstep(7.05, 7.4, x).
- **Bud darkening:** in the bud, the core is darkened toward [0.07, 0.11, 0.05] → [0.22, 0.4, 0.13] across
  sstep(3.7, 4.3, x).
- **Apex:** the apex row takes the tube-tip colour.

**Organ colour.** emit blends base colour → tip colour with te = max(sstep(0.3, 1, u), 0.55v⁴). Shading is
1 − 0.12v². The front face is the adaxial side: a shader tints it toward (0.87, 0.86, 0.46) by `aInner`, which
is 1 for tube organs and σ²(1 − E.fr) for pericarpel ones.

---

## 14. Measured contact parastichies (HUD)

Every 12 frames, for each pericarpel scale's base point, take its two nearest 3D neighbours and tally
|Δn|. The two most frequent differences are reported as "m & n". On a golden-angle lattice these are
consecutive Fibonacci numbers, and they climb as the fruit's girth grows (3,5 → 5,8 → 8,13).

---

## 15. Key numbers (defaults)

| Quantity | Value |
|---|---|
| Mature bud height (rim + dome), D = 19 | 26.9 cm |
| Bud at D = 0 | 0.51 cm |
| Max radius at D = 19 | 3.44 cm |
| Arc length to rim / apex at D = 19 | 18.56 / 28.86 cm |
| Organs (A/B) | 59 bracts + 21 white tepals = 80 |
| Organs (C) | 31 bracts + 21 white tepals = 52 |
| Last organ emerges | D ≈ 15.2 |
| Anthesis | D 19.55 → 20.30 (HUD clock: Day 20 13:12 → Day 21 07:12) |
| Fruit (D = 55) | rim height ≈ 11.9 cm, max radius ≈ 4.8 cm |
| Mesh budget | ≤ 380 blades × 153 vertices, plus a 91 × 49 body |

---

## 16. Rendering and frame budget (non-maths, for orientation)

- **Engine:** three.js r128 with OrbitControls.
- **Geometry:** one dynamic indexed mesh for all organs, uploading only the used range, plus one lathe mesh
  for the body.
- **Normals:** taken from each blade's own grid (central differences). Degenerate rows borrow from their
  neighbour.
- **Compare mode:** the three models are drawn into three scissored viewports with one camera.
- **Auto-frame:** fits max(1.05·height, 2.2·radius) into the 32° field of view.

---

## 17. Known discrepancies, dead code, and next steps

**Page prose vs code.** The panel text on the published page is out of date in several places:

| Page says | Code does |
|---|---|
| 97 organs | 80 (A/B) or 52 (C) |
| N_O outer tepals | N_O = 0 |
| Mature bud about 24 cm | 26.9 cm including the dome |
| ψ = 0.85·spacing/r | ψ is that only in fruit form; it blends to 0.245 rad as σ → 1 |

**Dead code.**

- The `NO > 0` outer-tepal branch and the `RING` constants are still there.
- The zone-T variables (Wf, Lf, alpha, kappa, cup, shape) are computed in `build()` but never used: those
  organs are drawn by shingle + unfurl only.
- `Above[]`, `apexW()` and `ramp` are computed but unused.

**Days 20–55 come from hand-set keyframes.** The fruit's swelling and the flower's collapse come from the
keyframe outlines (§2), not from a growth law. Days 0–19 use the logistic and morph described in §6.

**Next steps** (as listed in the page notes):

1. Count real contact parastichies on buds and ripe fruit in both directions. That one measurement
   separates models A, B and C.
2. Fit the keyframes to photographed silhouettes, then replace them with growth functions.
3. Measure bracteole length along the tube to replace the zone constants.
4. Bake chosen days into level-of-detail meshes for the game.
