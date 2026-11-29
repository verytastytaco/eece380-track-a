
# Track A verification

The expected values below were derived from the lossless-line equations. The file contained no student hand calculations when these checks were added.

## Required load cases

The Open, Short, Matched, and Reactive buttons reproduce these inputs. All use Z₀ = 50 Ω, f = 100 MHz, vₚ = 2 × 10⁸ m/s, and line length ℓ = 0.25 m. Thus λ = 2 m and ℓ = λ/8. Distances increase from the load toward the generator. In the table, dₘₐₓ and dₘᵢₙ are in meters, and Zᵢₙ is in ohms.

| Load Zₗ | Expected \|Γₗ\|, phase, VSWR | Actual \|Γₗ\|, phase, VSWR | Expected Zᵢₙ | Actual Zᵢₙ | Expected dₘₐₓ, dₘᵢₙ | Actual dₘₐₓ, dₘᵢₙ | Discrepancy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Open (∞ Ω) | 1, 0°, ∞ | 1, 0°, ∞ | −j50 | −j50 | 0, 0.50 | 0, 0.50 | None |
| Short (0 Ω) | 1, +180°, ∞ | 1, +180°, ∞ | +j50 | +j50 | 0.50, 0 | 0.50, 0 | None |
| Matched (50 Ω) | 0, undefined, 1 | 0, undefined, 1 | 50 | 50 | No distinct extrema | No distinct extrema | None |
| Purely reactive (+j50 Ω) | 1, +90°, ∞ | 1, +90°, ∞ | ∞ (open) | ∞ (open) | 0.25, 0.75 | 0.25, 0.75 | None |

At λ/8, tan(βℓ) = 1. The short gives jZ₀tan(βℓ) = +j50 Ω and the open gives −jZ₀cot(βℓ) = −j50 Ω. For Zₗ = j50 Ω, the input-impedance denominator is Z₀ + jZₗtan(βℓ) = 0. For all three fully reflecting loads, the expected and actual normalized maximum and minimum voltages on a full cycle were 2 and 0. The matched line stayed at 1. The interface marked extrema beyond ℓ.

The open, short, and purely reactive loads have zero real power absorption. Both matching methods correctly reported that a match was impossible. For the matched load, the expected and actual input was 50 + j0 Ω for both the Z₀ quarter-wave section and the λ/4 shorted stub at d = 0. The stub presents zero shunt admittance and can be placed anywhere on a matched line.

## Complex-load matching check

Use the Complex preset. The line settings above are unchanged and Zₗ = 30 + j40 Ω. Dividing (Zₗ − Z₀) by (Zₗ + Z₀) gives Γₗ = j/2, so the expected magnitude, phase, and VSWR are 0.5, +90°, and 3. The first maximum and minimum are expected at 0.25 m and 0.75 m. The tool returned those values, with internal VSWR 3.000000000000001. Expected bare-line input was 150 + j0 Ω. The unrounded result was approximately 150.00000000000006 − j1.18 × 10⁻¹⁴ Ω.

The shortest series move rotates Γₗ to +0.5 at d = λ/8, where the resistance is 150 Ω. The quarter-wave section therefore needs Zₜ = √(50 × 150) Ω. For the stub solutions, Re(y) = 1 occurs at Γ angles −120° and +120°. At those junctions, y = 1 ± j2/√3. The stub lengths are s₁/λ = atan(√3/2)/(2π) and s₂/λ = 1/2 − s₁/λ.

| Network | Expected design | Actual design | Expected input (Ω) | Actual input (Ω, before display rounding) |
| --- | --- | --- | --- | --- |
| Quarter-wave | Series d/λ = 1/8, transformer length/λ = 1/4, Zₜ ≈ 86.602540378 Ω | 0.125, 0.25, 86.602540378 Ω | 50 + j0 | 49.99999999999999 + j3.93 × 10⁻¹⁵ |
| Shorted stub 1 | d/λ = 7/24 ≈ 0.2916666667, s/λ ≈ 0.1135927629 | 0.2916666667, 0.1135927629 | 50 + j0 | 49.99999999999998 + j0 |
| Shorted stub 2 | d/λ = 11/24 ≈ 0.4583333333, s/λ ≈ 0.3864072371 | 0.4583333333, 0.3864072371 | 50 + j0 | 49.999999999999986 + j0 |

The discrepancies were floating-point roundoff. All three Smith-chart paths ended within 2.23 × 10⁻¹⁶ of Γ = 0. A separate sweep of 576 passive-load and line-length combinations checked the line input against the tangent formula, the matching junctions, and the three evaluated network inputs per run. The largest matching input error in that sweep was 1.13 × 10⁻¹¹ Ω when rounded up.

## Browser and Chapter 2 checks

- Chromium rendered the exact HTML with network access disabled and made no external requests. Presets, input edits, invalid-input handling, zero length, the dense-wave envelope, chart rendering, and a 360 px mobile viewport passed. Managed Chromium blocked direct navigation to `file://`, so direct opening remains a check for a local browser.

### Chapter 2, Example 2-14

[Chapter 2 Part 8, slides 17–19](references/Chapter%202_Part%208.pdf#page=9) gives a 50 Ω line with Zₗ = 25 − j50 Ω at 100 MHz. The example works in wavelengths, so the tool used vₚ = 2 × 10⁸ m/s and ℓ = 0.25 m for the bare-line plot. Neither choice changes the normalized matching lengths.

| Junction | Slides (normalized) | Tool (normalized) | Actual matched input |
| --- | --- | --- | --- |
| First | d/λ = 0.063, shorted stub length/λ = 0.09, stub admittance −j1.58 | d/λ = 0.06313033, shorted stub length/λ = 0.08975426, stub admittance −j1.58113883 | 49.999999999999964 − j4.44 × 10⁻¹⁴ Ω |
| Second | d/λ = 0.207, **open** stub length/λ = 0.16, stub admittance +j1.58 | d/λ = 0.20666139, **shorted** stub length/λ = 0.41024574, stub admittance +j1.58113883 | 50 + j4.44 × 10⁻¹⁴ Ω |

The matching target was 50 + j0 Ω at both junctions. The two stub positions and susceptances agree with the slides to their displayed precision. The slide uses an open stub at the second junction to get the shortest length. The equivalent open length for the tool’s second solution is 0.41024574λ − 0.25λ = 0.16024574λ, which rounds to the slide value.

An independent calculation gives tan(βd) = 2 ± √(5/2) from Re(y) = 1 and stub susceptances of ∓√(5/2). The two shorted-stub results agree with those values within 10⁻¹². The tool’s quarter-wave design for the same load also returned 50 Ω within floating-point roundoff.

## Instantaneous voltage

These checks used Z₀ = 50 Ω, f = 100 MHz, vₚ = 2 × 10⁸ m/s and ℓ = 2 m = λ. The incident amplitude was 1. Distance d runs from the load at the right toward the source at the left. The following frames use θ = 0°, 90°, 180°, 270° and 360°, in that order.

| Load | Expected | Observed |
| --- | --- | --- |
| Matched, 50 Ω | Zero reflection, flat envelopes at ±1, crest moves one wavelength toward the load per cycle | Reflected voltage was exactly 0. A +1 crest passed d/λ = 1, 0.75, 0.5, 0.25 and 0 in sequence. |
| Short, 0 Ω | Fixed nodes at d/λ = 0, 0.5 and 1, with antinodes halfway between them | Voltage at all three nodes was exactly 0 at every sampled phase. The plot marked antinodes at 0.25λ and 0.75λ. |
| Open, ∞ Ω | Fixed antinode at the load with v(0,t) = 2 cos θ | Load voltage was +2, 0, −2, 0 and +2. The two interior nodes stayed at 0.25λ and 0.75λ. |
| Partial, 100 Ω | Γₗ = 1/3. Envelope magnitude peaks at 4/3 and bottoms out at 2/3. | Peaks were 1.3333333333333333 at d/λ = 0, 0.5 and 1. Minima were 0.6666666666666667 at 0.25 and 0.75. The moving trace stayed inside both envelopes. |

The numerical sweep compared incident, reflected and total voltage against the cosine equations every 0.1° at 17 positions along the line. It included the four loads above, 30 + j40 Ω and +j50 Ω. The largest discrepancy across 367,302 combinations was 3.25 × 10⁻¹⁵ in normalized voltage.

In offline Chromium, the canvas traces agreed with the equations at the quarter-cycle frames, at 37°, and during full cycles of native animation. The Matched/Short and Open/100 Ω pairs shared phase and fixed axes through playback. Scrubbing to 360°, pausing, restarting from both states and switching among all four speeds produced the expected phases. Changing comparison loads preserved the calculator inputs. Each overlay toggled independently, and both plots stacked at 320 and 360 px. The page made zero network requests. The local double-click check described above remains open.

## Where the AI Went Wrong

I reported that the Smith chart animation was stuck on step 1. That mattered because step 1 just locates the load. For the Complex preset, a 50 Ω line with a 30 + j40 Ω load starts at Γ = j/2. The next six steps should show how the quarter-wave transformer and each of the two shorted stubs reach the center of the chart, where the input is 50 Ω. With playback frozen, I couldn’t follow any of those paths.

The AI had started the animation clock when the button was clicked. A browser can give the first animation frame a timestamp slightly earlier than the click. To reproduce the freeze, the AI simulated a click at 1000 ms and a first frame stamped 992 ms. The code calculated −8 ms of elapsed time and looked for a step that had already started. Step 1 started at zero, so the lookup failed before the next frame could be drawn.

The AI fixed the timing by starting the clock on the first animation frame. With the same timestamps, that frame counted as 0 ms. All seven steps played in order, and the finished chart matched the original static chart pixel for pixel.

### Timing check and evidence

The browser replay used the **Complex** preset at 100 MHz, with phase velocity 2 × 10⁸ m/s and line length 0.25 m. In the saved draft, the click handler called `drawFrame(performance.now())`. With the click clock set to 1000 ms and the first animation callback invoked at 992 ms, the search for a step with `step.start <= -8` returned index −1. Reading `steps[-1]` raised a `TypeError`. The label stayed on **Step 1 of 7** and no new frame was queued. The timestamps were controlled test inputs.

The fixed version calls `drawFrame()` on the click to display step 1, then sets its start time from the first callback. After the callback at 992 ms, the replay advanced to each remaining step and compared the final canvas with the complete chart drawn before playback. The current controller also passed a separate browser run in **Auto** at **2×**, with a pause and resume. [Timing fix in commit 4f991e1](https://github.com/verytastytaco/eece380-track-a/blob/4f991e1c3b36a82376e894a469fd5dc5c511ec8f/index.html#L1119)
