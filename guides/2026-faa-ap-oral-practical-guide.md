# How the 2026 FAA A&P Oral & Practical (FAA-S-ACS-1) Actually Works: Exact Question Count Formula & 12 Bench Verbal Traps

If you just walked out of PSI with passing scores on your AMG, AMA, and AMP written exams, you probably heard ten different rumors in the hangar about how your DME Oral & Practical (O&P) will go.

One guy swears his Airframe oral was 40 questions long. Another swears his DME only asked six questions and shook his hand. Both can actually be true — because under **`FAA-S-ACS-1`**, your oral exam length is no longer a mystery. It is generated deterministically from your written Airman Knowledge Test Report (**AKTR**).

Here is the exact math behind your 2026 A&P oral exam, plus the 12 verbal traps that trip up candidates who passed Prepware with 90%+.

---

## 1. The Official `FAA-S-ACS-1` Oral Question Count Formula

When your Designated Mechanic Examiner enters your PSI exam ID into the FAA Mechanic Test Generator (**MTG**), the system builds one closed-book oral test per section (**General**, **Airframe**, **Powerplant**) using a straightforward rule:

> **Oral Questions per Section = 4 Baseline Questions + 1 Mandatory Question per Distinct Missed AKTR Code**

That explains why two mechanics testing with the same DME on the same afternoon get totally different oral exams:
- **Scored 100% on General written (0 missed codes):** You still get **4 baseline oral questions** and must answer **3 of 4** correctly (70% bar).
- **Scored 80% on Airframe written (~14 distinct missed codes):** Expect **18 oral questions** (`4 + 14`) and you must get at least **13 right** (max 5 misses).
- **Missed the same ACS code twice on the written?** The MTG deduplicates repeated codes — you get **one** oral question per *distinct* code.

If you still have your PSI report handy, you can paste the raw AKTR codes directly into the free [FAA A&P Oral Exam Calculator](https://aporaltest.com/oral-exam-calculator) to see your exact question count, 70% pass bar, and linked ACS topics in seconds.

---

## 2. The Quiet Killer: 62 Mandatory Practical Bench Verbal Questions

Here is the rule that blindsides more first-time applicants than anything else:

Yes, **practical projects are open-book**. Your DME *wants* to watch you look up torque specs, rivet layouts, and inspection limits in `AC 43.13-1B`, maintenance manuals, and TCDS rather than guessing from memory.

**However**, every assigned shop practical project includes **2 mandatory accompanying verbal questions** asked by the DME right at the bench. Across all 31 practical areas (9 General, 11 Airframe, 11 Powerplant), that equals **62 core bench verbal checks**. You can buck an immaculate flush sheet-metal patch or bleed brakes cleanly — and still fail that practical project if you blank on the DME's two bench questions.

You can browse all 62 bench checks organized by rating on the [62 FAA Practical Project Verbal Questions Guide](https://aporaltest.com/practical-verbal-questions).

---

## 3. Twelve Real DME Oral & Bench Traps (And What Examiners Want to Hear)

### General Traps (`FAA-H-8083-30B` & `14 CFR`)
1. **Who keeps aircraft maintenance records (`14 CFR § 91.417`)?**
   - *Trap:* Saying "the A&P mechanic."
   - *Standard:* The **aircraft owner or operator** retains maintenance records; the mechanic signs the entry under `§ 43.9`.
2. **When does a Standard Airworthiness Certificate (`FAA Form 8100-2`) expire?**
   - *Trap:* Saying "annually" or "every 12 calendar months."
   - *Standard:* It does **not** expire (`14 CFR § 21.181`) as long as the aircraft conforms to its type design, is maintained per Parts 43 and 91, and remains U.S.-registered.
3. **100-hour vs. Annual inspection privileges (`14 CFR § 65.81` / `§ 65.95`)**
   - *Standard:* An A&P can perform and approve a **100-hour** inspection. An **annual** inspection (and approving major repairs/alterations on Form 337) requires an **IA** (Inspection Authorization).
4. **Dye penetrant dwell time (`AM.I.K.S5`)**
   - *Standard:* Dwell time lets capillary action pull penetrant into surface-opening discontinuities. Remember: dye penetrant **cannot** detect subsurface cracks.

*(See full General subject breakdown at [FAA General Oral Questions](https://aporaltest.com/general-oral-questions).)*

### Airframe Traps (`FAA-H-8083-31B` & `AC 43.13-1B`)
5. **Decoding `AN470AD5-6` out loud**
   - *Standard:* `AN470` = universal head; `AD` = 2117-T4 alloy (dimple); `5` = `5/32"` shank diameter; `-6` = `6/16"` (`3/8"`) length measured *under the head*. (On flush `AN426` rivets, length includes the head!)
6. **Minimum rivet edge distance & pitch**
   - *Standard:* **`2D` minimum edge distance**, **`3D` minimum pitch** (4D–6D typical), **`75%` transverse pitch**, and a bucked shop head of **`1.5D` width × `0.5D` height**.
7. **Spongy hydraulic brakes (`AM.II.E.S10`)**
   - *Standard:* Indicates **air in the system**. Pressure-bleed **from the bottom up** (caliper bleed port to reservoir). Watch for the follow-up on seal compatibility: red `MIL-PRF-5606` uses Buna-N/Neoprene seals, whereas purple `Skydrol` phosphate-ester fluid uses EPR/Butyl seals — mixing fluids ruins every seal in the system.
8. **Rigid tubing vs. flexible hose sizing & flare angle**
   - *Standard:* AN aviation flares are **`37°`** (never `45°` automotive). Rigid tubing is measured by **Outside Diameter (OD)** in `1/16"` increments; flexible hose is measured by **Inside Diameter (ID)** in `1/16"` increments.

*(See full Airframe subject breakdown at [FAA Airframe Oral Questions](https://aporaltest.com/airframe-oral-questions).)*

### Powerplant Traps (`FAA-H-8083-32B`)
9. **Broken magneto P-lead (`AM.III.F.K10`)**
   - *Trap:* Automotive habits make candidates say "the engine won't start."
   - *Standard:* An open or disconnected P-lead leaves the magneto **HOT (live)** even with the key OFF — treat the prop as live at all times.
10. **Zero RPM drop on run-up (BOTH → LEFT)**
    - *Standard:* The **RIGHT** magneto failed to ground (open P-lead). Shut the engine down strictly via **mixture idle cutoff**, never relying on the ignition switch.
11. **Fouled axial-flow turbine compressor symptoms**
    - *Standard:* Airflow drops, **EPR drops**, **RPM drops**, and **EGT rises** as the fuel control tries to compensate — risking turbine over-temp.
12. **Constant-speed propeller blade angle on takeoff**
    - *Standard:* **Low pitch / High RPM** to develop maximum rated horsepower for takeoff.

*(See full Powerplant subject breakdown at [FAA Powerplant Oral Questions](https://aporaltest.com/powerplant-oral-questions).)*

---

## 4. Why Silent Flashcards Fail Under DME Pressure

Reading Jeppesen flashcards silently in bed trains **recognition**. Sitting across from a DME trains **cold spoken recall without multiple-choice crutches**.

Two simple habits eliminate 80% of avoidable retest fees ($500–$1,200 plus a 30-day wait):
1. **Drop "I think..." and "maybe..."** — veteran examiners treat hedging as uncertainty and immediately stack follow-up probes.
2. **Practice speaking every missed AKTR code out loud** until a concise, regulation-backed sentence comes out smoothly on the first try.

For a quick printable review the night before checkride day, grab the free [1-Page FAA A&P Numbers & 14 CFR Trap Sheet](https://aporaltest.com/study-guide), review the [Military & FAA Form 8610-2 Oral Prep Guide](https://aporaltest.com/8610-2-ap-oral-prep) if you are transitioning from military aviation maintenance, or rehearse your missed AKTR codes aloud at [APOralTest](https://aporaltest.com).
