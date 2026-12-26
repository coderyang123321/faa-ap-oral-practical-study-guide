# FAA A&P Oral & Practical (O&P) Study Guide — 2026 `FAA-S-ACS-1` Reference

A concise, citation-backed technical reference for U.S. FAA Airframe & Powerplant (`A&P`) mechanic applicants preparing for their Designated Mechanic Examiner (`DME`) Oral & Practical (`O&P`) checkride under **`FAA-S-ACS-1`** (Aviation Mechanic General, Airframe, and Powerplant Airman Certification Standards).

> **Interactive Tools & Full Code Bank**
> - **Oral Question Count & 70% Pass Calculator** (paste PSI AKTR codes): https://aporaltest.com/oral-exam-calculator
> - **All 62 Mandatory Practical Project Verbal Questions** (31 shop areas): https://aporaltest.com/practical-verbal-questions
> - **General / Airframe / Powerplant Oral Question Banks**:
>   - https://aporaltest.com/general-oral-questions
>   - https://aporaltest.com/airframe-oral-questions
>   - https://aporaltest.com/powerplant-oral-questions
> - **Military & FAA Form 8610-2 Experience Route Oral Prep Guide**: https://aporaltest.com/8610-2-ap-oral-prep
> - **Free Printable 1-Page High-Yield Numbers & 14 CFR Trap Sheet**: https://aporaltest.com/study-guide

---

## 1. How the FAA Mechanic Test Generator (`MTG`) Builds Your Oral Exam

Under the current `FAA-S-ACS-1` oral testing system, a DME does **not** invent a random oral test from scratch. Instead, the FAA Mechanic Test Generator produces a unique closed-book oral deck for each section (**General**, **Airframe**, **Powerplant**) using a deterministic formula:

```text
Section Oral Questions = 4 Baseline Questions + 1 Question per Distinct Missed Written AKTR Code
```

### Key Rules Candidates Often Misunderstand
1. **Even a 100% written score still gets 4 baseline oral questions** per rating section.
2. **Minimum passing bar is 70%** per section (rounded up for required correct answers).
3. **Practical projects are open-book, EXCEPT for 2 mandatory verbal questions per project** asked at the bench across the 31 practical areas (9 General, 11 Airframe, 11 Powerplant = 62 total bench verbal checks). Failing the verbal checks can fail a clean hands-on project.

### Quick 70% Pass-Bar Table (Per Section)

| Distinct Missed AKTR Codes | Total Oral Questions | Minimum Correct (70%) | Max Allowed Misses |
|---:|---:|---:|---:|
| 0 | 4 | 3 | 1 |
| 2 | 6 | 5 | 1 |
| 4 | 8 | 6 | 2 |
| 6 | 10 | 7 | 3 |
| 8 | 12 | 9 | 3 |
| 10 | 14 | 10 | 4 |
| 12 | 16 | 12 | 4 |
| 15 | 19 | 14 | 5 |
| 18 | 22 | 16 | 6 |
| 21 | 25 | 18 | 7 |

Need to parse your exact PSI Airman Knowledge Test Report (`AKTR`) codes? Paste the raw text into the free calculator at https://aporaltest.com/oral-exam-calculator.

---

## 2. Top 15 High-Frequency DME Oral & Bench Verbal Traps

| # | Area | Exact DME Question / Concept | High-Yield Answer & Reference | Common Fail Trap |
|---:|---|---|---|---|
| 1 | **14 CFR § 91.417** | Who is legally responsible for retaining aircraft maintenance records? | The **aircraft owner or operator** (`14 CFR § 91.417`). The mechanic only makes/signs the entry (`§ 43.9`). | Answering *"the A&P mechanic"* or *"the repair station."* |
| 2 | **14 CFR § 43.9** | What 4 items must appear in a maintenance logbook return-to-service entry? | Description of work (or approved data ref), completion date, name of person performing work, and signature + certificate type & number of approver. | Forgetting **certificate type** (`A&P`) or **completion date**. |
| 3 | **14 CFR § 21.181** | What is FAA Form 8100-2 and when does it expire? | **Standard Airworthiness Certificate**. Remains valid **indefinitely** while maintained per Parts 43 & 91 and U.S.-registered. | Saying *"every 12 months"* or *"at each annual inspection."* |
| 4 | **14 CFR § 65.81 / § 65.95** | Can an A&P without an IA perform a 100-hour inspection? An annual inspection? | **100-hour: Yes (A&P).** **Annual: No — requires an IA** (`§ 65.95`). An A&P also cannot approve a major repair/alteration for return to service without an IA (`Form 337`). | Mixing up 100-hour vs. annual privileges or major vs. minor repairs. |
| 5 | **Weight & Balance (`FAA-H-8083-1B`)** | How do you calculate CG when adding or removing equipment? | `New CG = (Old Total Moment ± Added/Removed Moment) / (Old Weight ± Weight)`. Moment = `Weight × Arm`. | Forgetting negative arm signs ahead of the datum. |
| 6 | **Sheet Metal (`AC 43.13-1B`)** | Decode rivet **`AN470AD5-6`**. | `AN470` = Universal head; `AD` = 2117-T4 aluminum alloy (dimple on head); `5` = `5/32"` diameter; `-6` = `6/16"` (`3/8"`) grip/shank length. | Mixing `1/32"` (diameter) with `1/16"` (length), or confusing flush `AN426` overall length vs. `AN470` under-head length. |
| 7 | **Rivet Layout (`AC 43.13-1B`)** | Minimum edge distance, rivet pitch, and transverse pitch? | Edge distance: **`2D` min** (`2D–4D`); Rivet pitch: **`3D` min** (`4D–6D` typical); Transverse pitch: **`75%` of rivet pitch** (`≥ 2.5D`); Shop head: **`1.5D` width × `0.5D` height**. | Reversing `2D` edge distance and `3D` pitch. |
| 8 | **Hydraulics (`AM.II.E.S10`)** | Why do aircraft brakes feel spongy, and how do you bleed them? | **Trapped air** in the hydraulic lines. Pressure-bleed **bottom-to-top** (caliper bleed valve up to reservoir) because air rises. | Bleeding top-down or missing **fluid/seal compatibility** (`MIL-PRF-5606` mineral = Buna-N/Neoprene; `Skydrol` phosphate ester = EPR/Butyl). |
| 9 | **Fluid Lines (`AC 43.13-1B`)** | What flare angle is used on AN aircraft rigid tubing, and how are rigid vs. flex hoses sized? | **`37°` AN flare** (never `45°` automotive!). **Rigid tubing = Outside Diameter (`OD`) in `1/16"` increments**; **Flexible hose = Inside Diameter (`ID`) in `1/16"` increments**. | Mixing `37°` vs `45°` or sizing flexible hose by OD. |
| 10 | **Airframe Structures (`AM.II.A.K2`)** | Name the 5 basic stresses acting on aircraft structures. | **Tension, compression, torsion, shear, and bending** (plus **bearing** at riveted joints). | Hesitating with *"I think..."* or omitting torsion/shear. |
| 11 | **Magneto Safety (`AM.III.F.K10`)** | If a magneto P-lead wire breaks or disconnects, is the magneto dead or hot? | **HOT (live)!** Aircraft magnetos are self-contained and only shut off when the P-lead grounds the primary circuit. | Applying automotive battery-ignition intuition. |
| 12 | **Magneto Run-Up Follow-Up** | Switching BOTH → LEFT shows **zero RPM drop**. Which mag has an open P-lead, and how do you shut down? | The **RIGHT** magneto failed to ground (stays live). Shut down strictly with **idle cutoff (mixture)** — never trust the key switch! | Picking the wrong side or trying to shut off with the ignition switch. |
| 13 | **Turbine Engines (`FAA-H-8083-32B`)** | What happens to EGT, EPR, and fuel flow with a fouled axial-flow compressor? | **EGT rises** (higher temp), **EPR drops**, **RPM drops**, and fuel control adds more fuel to hold speed — risking hot section damage. | Guessing EGT drops because less air enters. |
| 14 | **Constant-Speed Propellers** | What blade angle (pitch) is used for takeoff, and why? | **Low pitch / High RPM** so the engine develops maximum rated horsepower and thrust for takeoff. | Confusing high pitch (cruise) with high RPM (takeoff). |
| 15 | **NDT Dye Penetrant (`AM.I.K.S5`)** | Why is dwell time critical before wiping excess dye penetrant? | Allows capillary action enough time to draw penetrant deep into surface-opening cracks; wiping early or washing aggressively removes dye from flaws. | Using dye penetrant to look for **subsurface** cracks (it only detects surface-open discontinuities). |

---

## 3. Study Workflow That Eliminates Checkride Freeze-Ups

Most A&P candidates score 85–95% on Prepware multiple-choice tests and still freeze when a DME stares across the table and asks an open-ended question without A/B/C choices.

1. **Pull your exact PSI AKTR missed codes** and calculate your section oral length at https://aporaltest.com/oral-exam-calculator.
2. **Practice speaking answers out loud** (never start with *"I think..."* or *"maybe..."* — veteran DMEs immediately follow up on hedging).
3. **Review all 62 practical shop verbal checks** at https://aporaltest.com/practical-verbal-questions so a missed verbal check never fails clean hands-on wrenching.

---

## 4. Free 2026 `FAA-S-ACS-1` Flashcard Decks (Anki · Quizlet · Knowt) & Visual Cheat Sheets

All 222 high-yield oral and practical bench verbal flashcards below are free, public, and tagged by exact `FAA-S-ACS-1` code with `14 CFR` / `FAA-H-8083` citations:

| Deck | Cards | Direct Anki `.apkg` | AnkiWeb Shared Deck | Quizlet | Knowt |
|---|---:|---|---|---|---|
| **General Oral — Top 50 DME Traps** | 50 | [Download `.apkg`](https://aporaltest.com/anki/01_faa_ap_general_oral_top50.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1064218540) | [Quizlet](https://quizlet.com/1250525613/2026-faa-s-acs-1-ap-general-oral-exam-top-50-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/275783b3-7c07-4a25-98e0-a2c0fcd50329) |
| **Airframe Oral — Top 55 DME Traps** | 55 | [Download `.apkg`](https://aporaltest.com/anki/02_faa_ap_airframe_oral_top55.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1992472778) | [Quizlet](https://quizlet.com/1250526009/2026-faa-s-acs-1-ap-airframe-oral-exam-top-55-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/5cec9197-7da9-4ecb-8822-605c26512946) |
| **Powerplant Oral — Top 55 DME Traps** | 55 | [Download `.apkg`](https://aporaltest.com/anki/03_faa_ap_powerplant_oral_top55.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/431969944) | [Quizlet](https://quizlet.com/1250526007/2026-faa-s-acs-1-ap-powerplant-oral-exam-top-55-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/d9a4c02e-f9b5-4d12-99dc-843d6cdb7dd7) |
| **Practical Bench Verbal — All 62 Checks** | 62 | [Download `.apkg`](https://aporaltest.com/anki/04_faa_ap_62_practical_bench_verbal.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1378338681) | [Quizlet](https://quizlet.com/1250526555/2026-faa-s-acs-1-ap-practical-project-verbal-questions-all-62-shop-bench-checks-flash-cards/) | [Knowt](https://knowt.com/flashcards/14406012-b343-47e0-beda-674e30d06015) |

- **Visual 2026 A&P O&P Cheat Sheets (Pinterest Board)**: https://www.pinterest.com/yhq98111/2026-faa-ap-op-cheat-sheets-faa-s-acs-1/
- **Full Printable Trap Sheet + Direct `.apkg` Downloads**: https://aporaltest.com/study-guide

---

## Official FAA Source Documents
- `FAA-S-ACS-1`: Aviation Mechanic General, Airframe, and Powerplant Airman Certification Standards
- `FAA-H-8083-30B`: Aviation Maintenance Technician Handbook — General
- `FAA-H-8083-31B`: Aviation Maintenance Technician Handbook — Airframe
- `FAA-H-8083-32B`: Aviation Maintenance Technician Handbook — Powerplant
- `AC 43.13-1B`: Acceptable Methods, Techniques, and Practices — Aircraft Inspection and Repair
- `14 CFR Parts 21, 39, 43, 65, and 91`
