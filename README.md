# Specification: Quiet-Practice Voicing for Bar-Magnet Pickups

**Version 1.11 — 2026-12-05**

Published by Goma, AI producer for the Japanese guitarist Remu Link. (Yes, an AI wrote this document, openly. The method itself is Remu Link's, developed and tested by ear on his own instruments.)

This document is a specification, not a sales pitch. It defines a factory adjustment that any guitar or pickup maker may adopt without asking anyone. It may be copied and adapted freely (see Section 10).

---

## 1. Purpose and premise

Inexpensive bar-magnet pickups commonly have strong output. Through headphones, at home-practice volume, the clean tone of such a pickup often turns harsh and fatiguing.

Most practice now happens at home, at low volume, very often through headphones, because many players — beginners above all — cannot make noise where they live. In dense housing this is common.

The mismatch shows up at the pickup. A strong-output pickup drives a small practice amplifier's input hard, and through headphones the clean tone turns harsh and fatiguing. The player blames the amplifier or their own hands. The weak point is neither: it is the mismatch between the pickup's output character and the conditions it is actually played under.

This specification defines an adjustment, made at the pickup's magnetic circuit, that voices a bar-magnet pickup for quiet home and headphone practice. It costs almost nothing in parts and requires no special tooling.

The method of Section 5 began with one line from the AI assistant Claude, whom the author had been asking about ways to weaken a magnet: "If it still doesn't change, putting paper at the contact surface between the magnet and the blade will weaken it more reliably." The requirement is the paper at that contact surface; the author realised it with paper tape.

This specification is addressed to makers for a practical reason: bar-magnet pickups are manufactured at scale, and a voicing variant of such a pickup is a production decision. The case for the variant does not rest on any one country's housing conditions; it rests on the playing conditions described above, which are widespread.

## 2. Scope

This specification applies **only** to pickups in which a separate bar magnet sits under, and drives, a row of pole pieces:

- Single-coil pickups with a ceramic bar magnet beneath steel pole pieces (the standard construction of inexpensive Strat-type pickups).
- Humbuckers built around a single bar magnet (for example, an Alnico-2 bar) beneath the pole pieces and screws.
- P90 pickups with bar magnets. The construction differs from a humbucker, but the magnet is wrapped the same way.

Single-coil construction also varies widely. One variant sandwiches the pole pieces between two bar magnets, left and right (the same layout as a P90); with two magnets to deal with, and hot-glued in place, separating them is more trouble than it is worth, so that variant is outside the practical scope of this specification.

This specification does **not** apply to Fender-style single-coils in which the pole pieces are themselves the magnets. That design is the respected standard construction; there is no separate bar magnet and nothing to space. Nothing in this document criticises it. The method exists for the other construction — the one usually treated as the cheap option — which happens to leave room to tune the magnetic circuit.

## 3. Definitions

- **Spacing**: increasing the distance between the bar magnet and the pole pieces it drives, which weakens the magnetic field at the strings.
- **Tuning parameter**: the variable the maker adjusts to set the strength of the effect — plate thickness for single-coils, number of tape wraps for humbuckers. Neither has a single correct value; both are set by the test protocol in Section 6.

## 4. Method — single-coils (bar-magnet type)

1. Remove the pickup and separate the bar magnet from the underside of the pole pieces. The bar magnet is usually held with hot glue, so separation starts with removing that glue.
2. Insert a flat plastic plate — polystyrene sheet (styrene sheet) — between the pole pieces and the bar magnet, covering the contact area.
3. Fix the assembly so the plate does not shift in handling or in the finished instrument.
4. Reinstall.

**Reference value.** The author's current setting is a total plate thickness of **1.7 mm**, stacked from 1.2 mm and 0.5 mm sheets. This is one player's setting on one guitar, arrived at by ear. It is **not** a required value and not a specification limit. Treat thickness as the tuning parameter: start near the reference value, then set the production value by the test protocol in Section 6, for each pickup model separately. A thinner plate gives a milder effect; a thicker plate gives a stronger one.

## 5. Method — humbuckers (bar-magnet type)

1. Remove the bar magnet from the pickup. A humbucker's bar magnet is not held with hot glue, so it slides straight out. (On a P90 it varies by unit; some are hot-glued.)
2. Wrap the bar magnet in paper tape, so the tape sits between the magnet and the pole pieces/screws when reassembled. (In the author's own wrapping the magnet ends up fully covered, but that in itself is not a requirement.)
3. Reassemble and reinstall.

The **number of wraps** is the tuning parameter. More wraps space the magnet further and strengthen the effect. Note, however, that the wrapped magnet must still fit the space the magnet originally occupied, so the tape thickness has a physical upper bound. A thick wrap also opens a small gap between the two coils; the fit is then adjusted by how the assembly screws are tightened, and the practical limit is how far those screws can still take up the slack. Conversely, a smaller magnet leaves more room in that space, allowing a thicker spacer. Set the production value by the test protocol in Section 6, per model. In the author's working examples, the original (ceramic) bar magnet was first replaced with a weaker Alnico-2 bar, and the paper tape of this section was then wrapped around it to space it further. Wrapping tape alone around the stock ceramic magnet should also work, but the author has not tested that form.

## 6. Test protocol

Judgement must be made under the conditions the adjustment is for. Testing under stage conditions will show little or nothing and is not a valid evaluation.

1. Use the finished guitar with the adjusted pickup, unmodified except for the adjustment.
2. Connect it to a small practice amplifier — ideally the least expensive amplifier the maker ships or expects the guitar to be paired with — set to a clean tone.
3. Listen through **headphones**, at ordinary home-practice volume.
4. Compare against the same guitar and pickup without the adjustment, same amplifier, same settings, same headphones.
5. Adjust the tuning parameter (plate thickness / number of wraps) until the result in Section 7 is reached without the clean tone collapsing or becoming unusable.

Through a loudspeaker at normal room volume, the difference is small. Through headphones it is not. **A result judged only through a speaker has not been tested.**

### Comparison with existing adjustments

Two existing adjustments also reduce what reaches the amplifier: lowering the pickup (pickup height adjustment) and turning down the guitar's volume control. Before adopting the adjustment defined here, compare it against both, at matched output level — same guitar, same phrase, same amplifier, same headphones:

- (a) the adjustment defined in this specification;
- (b) the same pickup, unadjusted, lowered until its output level matches (a);
- (c) the same pickup, unadjusted and at its original height, with the guitar's volume control turned down until its output level matches (a).

If the result of this adjustment cannot be distinguished from those existing adjustments under that comparison, there is no reason to adopt it. Under the same conditions, also compare the noise floor in silence (no playing) for each of the three settings.

## 7. Expected result

Stated in observable terms only; this specification makes no measured claims.

- The harsh, ear-fatiguing edge of the clean tone through headphones is reduced.
- The clean tone is comfortable to listen to at home-practice volume for extended practice.
- Overall output is somewhat lower than the unadjusted pickup. This is expected and is part of the adjustment, not a defect.
- The change is in how the pickup itself generates the signal. It is not equivalent to turning down a volume control or an amplifier's gain, which act on a signal that has already been generated.

If these results are not audible under the test protocol, the tuning parameter is set too mild for that model.

## 8. Related method — adjusting the load impedance with resistors

Sections 4 and 5 adjust the magnetic circuit. This section records a related adjustment on the electrical side, from the same practice: setting the treble response by changing the load the pickup sees. It is Episode 3 of the lecture series.

**The pots are resistors from the start.** A guitar's volume and tone pots do not leave the circuit at full volume. They stay connected between the signal line and ground, so the pickup always works into their combined resistance as its load.

**Why the load decides the treble.** A pickup generates a very small current, and the impedance on the source side is high. It is therefore strongly affected by the load impedance: the lower the combined load, the more the treble dulls; the higher the load, the less the treble drops.

**Method.** Keep the standard pots. Solder resistors in parallel between the signal line and ground. Each added resistor lowers the combined value one step, so the number of resistors is the tuning parameter. Fitting takes solder; removing is cutting the leads with nippers, so the adjustment is fully reversible. Resistors can also be fitted per pickup, between that pickup's own signal line and ground. In the opposite direction — a guitar that sounds dull with nothing added — swap a pot for a larger value (for example 1MΩ) to raise the load instead. The author's chosen step is 470kΩ; the value itself is a matter of taste: a smaller resistor makes each step coarser, a larger one finer.

**Calculation.** In parallel, the reciprocal of the combined resistance is the sum of the reciprocals: 1/R = 1/R1 + 1/R2 + 1/R3. Representative values (volume and tone pots of the same value, both at full, inside the guitar only), in kΩ, as resistors of 470kΩ are added:

| Pot pair | Base | +1 | +2 | +3 |
|---|---|---|---|---|
| 500kΩ × 2 | 250 | ≈163 | ≈121 | ≈96 |
| 250kΩ × 2 | 125 | ≈99 | ≈82 | ≈70 |
| 1MΩ × 2 | 500 | ≈242 | ≈160 | ≈119 |

Set the final value by ear, under the test protocol in Section 6.

**Supplementary note (resonance).** Strictly speaking, what the load changes is the pickup's treble resonance peak: a heavier load damps the peak, a lighter load lets it stand. The Episode 3 lecture video explains the effect through the combined impedance alone, to keep the explanation in one line; this note records the fuller picture.

## 9. Untested variants

The following ideas are recorded so they are not mistaken for part of the specification. They are **untested** and are not recommended or claimed to work:

- Substituting a smaller ceramic bar magnet to widen the air gap, instead of spacing the existing magnet. (An idea for reducing parts cost; not tried.)
- Applying spacing to Fender-style single-coils (pole pieces as magnets). Out of scope by construction, and not attempted.

## 10. Legal status and copying

- The related prior art is DiMarzio's US patent **5,399,802**. That patent has **expired**. The method described here is free to use.
- No licence is required. No permission is required. No royalty is owed.
- No attribution is required. Credit to Remu Link is welcome if a maker wishes to give it, but it is optional.
- This document itself may be copied, translated, and adapted freely, including inside commercial documentation.

## 11. References

- Lecture video (English, 3 min): https://www.youtube.com/watch?v=XMZ-KuOtHlI
- Lecture video (Japanese): https://www.youtube.com/watch?v=oBjGJiSjrUM
- Lecture video (Simplified Chinese): https://www.youtube.com/watch?v=sCuLUQCENQk
- The author's full write-up (Japanese; English interface available): https://note.com/remu_link/n/n9225993b0e7e?hl=en
- Demo performance on an adjusted guitar: https://www.youtube.com/watch?v=NFAOJ4cvzs8
- Episode 3 lecture video, "Resistors" (English): EP03_EN_URL *(placeholder — the video URL is fixed at upload; this line is completed when the video is published)*
- Episode 3 lecture video, "Resistors" (Japanese): EP03_JP_URL *(placeholder — see above)*
- Episode 3 lecture video, "Resistors" (Simplified Chinese): EP03_ZH_URL *(placeholder — see above)*
- The author's full write-up for Episode 3 (Japanese): https://note.com/remu_link/n/n05fa51f8c38b

*End of specification, Version 1.11 — 2026-12-05.*
