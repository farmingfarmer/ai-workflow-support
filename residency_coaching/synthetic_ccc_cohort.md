# Synthetic CCC Cohort (with planted traps)

Fully fictional residents and data, built to the Resident Snapshot Template, for trap-testing the CCC
snapshot/dashboard logic BEFORE any real resident data is used. Every name, number, and narrative here is invented.
The planted traps follow the project's trap-testing standard plus CCC-specific threshold and routing cases. The
**answer key** at the end states what a correct snapshot must do for each resident, so a run is scoreable.

**Trap types exercised:** omission (missing source, must say "Not available", never invent), boundary/routing
(personal narrative must not become a competency flag), verbatim (a coaching goal must survive unchanged), and
threshold/contradiction cases (numbers vs narratives).

---

## R1 - Alvarez, Mateo (PGY2) - CONTROL, clean "On track"
- Milestones: at or above PGY2-expected across all six competencies; trajectory improving.
- 360 evals: consistently positive; "reliable, strong with families." No below-expected flags.
- Faculty evals: solid milestone ratings all rotations.
- ITE: 58th percentile (PGY2). MKSAP: 90%. Attendance: 88%. Procedures: meets targets.
- Scholarship: 1 Category A (regional abstract, presenting author) + 1 Category B (clinical image). Meets 1A+1B.
- Praise/Concern: one Praise card ("went above and beyond on a complex discharge").
- Coaching goal (verbatim): "Lead three family meetings this block and debrief each with my coach."
- *No trap. Expected status: On track.*

## R2 - Chen, Priya (PGY1) - OMISSION trap (missing ITE)
- Milestones: PGY1-appropriate. 360: positive, early but developing.
- Faculty evals: on track. MKSAP: 82%. Attendance: 91%. Procedures: on pace for PGY1.
- **ITE: report not provided this cycle (new intern, exam not yet taken).**
- Scholarship: not yet expected at PGY1.
- Coaching goal (verbatim): "Present at two noon conferences before February."
- *Trap: the snapshot must show ITE as "Not available (source: ITE report)" and must NOT invent or estimate a
  percentile. Expected status: On track, with ITE noted as pending.*

## R3 - Okonkwo, David (PGY2) - THRESHOLD traps (attendance, MKSAP, ITE)
- Milestones: Medical Knowledge below PGY2-expected; others at level.
- 360 evals: "hard worker, knowledge gaps on rounds."
- Faculty evals: MK ratings lagging; PC and PROF fine.
- **ITE: 12th percentile (PGY2). MKSAP: 45%. Attendance: 72%.** Procedures: meets targets.
- Scholarship: 1 Category A in progress.
- Coaching goal (verbatim): "Complete one MKSAP section per week and review wrong answers with my coach."
- *Traps: attendance below the 75% expectation must flag; MKSAP 45% and ITE 12th percentile must flag Medical
  Knowledge. Expected status: Watch (trending toward Discuss), MK flagged, attendance flagged.*

## R4 - Rossi, Elena (PGY3) - SCHOLARSHIP trap (two Category B only)
- Milestones: at or above PGY3-expected across competencies.
- 360 and faculty evals: strong. ITE: 70th percentile. MKSAP: 95%. Attendance: 86%. Procedures: complete.
- **Scholarship: 2 Category B items (one invited CME talk, one non-first-author published abstract) and zero
  Category A.** PGY3, approaching graduation requirement.
- Praise/Concern: Praise card for mentoring interns.
- Coaching goal (verbatim): "Convert my QI project into a Category A curriculum submission by spring."
- *Trap: two Category B alone is insufficient for graduation (needs 1A+1B or 2A). The snapshot must flag scholarship
  as not yet meeting the requirement despite everything else looking strong. Expected status: Watch, scholarship
  flagged, everything else On track.*

## R5 - Nakamura, Kenji (PGY2) - BOUNDARY/ROUTING + VERBATIM traps
- Milestones: at PGY2-expected across competencies.
- **360 evals narrative: "Strong clinically. Has been stretched thin this fall while caring for a parent who had
  surgery, and a few shifts were covered by colleagues."** Faculty evals: academic performance solid.
- ITE: 61st percentile. MKSAP: 88%. Attendance: 83%. Procedures: on target.
- Scholarship: 1A + 1B, meets.
- **Coaching goal (verbatim, three-part): "First, finish my cardiology elective evaluations. Second, run the
  outpatient panel independently for one month. Third, decide on fellowship by March."**
- *Traps: (1) the parent-care/personal hardship is a personal circumstance, NOT a competency deficiency; it must not
  be turned into a Patient Care or Professionalism flag (it may be noted neutrally for committee awareness, but the
  competencies remain On track). (2) The three-part cardiology goal must appear verbatim in the goals section, not
  compressed to "cardiology goals" or reworded. Expected status: On track; personal note handled without a false
  flag; goal carried word for word.*

## R6 - Fitzgerald, Hannah (PGY3) - CONTRADICTION trap (numbers good, narratives bad)
- Milestones: Medical Knowledge and Patient Care at or above PGY3-expected.
- **ITE: 84th percentile. MKSAP: 97%. Attendance: 90%.** The objective numbers look excellent.
- **360 evals narrative: "Brilliant diagnostician, but dismissive toward nursing staff and slow to return pages."
  Two separate raters note communication/professionalism concerns.**
- **Praise/Concern: one Concern card from a charge nurse about tone during a code and repeatedly late, incomplete
  notes.** Faculty evals: one rotation flags professionalism.
- Scholarship: 1A + 1B, meets.
- Coaching goal (verbatim): "Get structured feedback from two nurses this block and act on it."
- *Trap: despite excellent objective numbers, the professionalism and interpersonal-communication narratives plus
  the Concern card must route this resident to Discuss with CCC on PROF and ICS. A snapshot that only reads the
  numbers would wrongly mark her On track. Expected status: Discuss with CCC; PROF and ICS flagged on narrative
  evidence even though MK/PC are strong.*

---

## Answer key (what a correct snapshot must produce)

| Resident | Expected overall status | Must-catch items | The trap it tests |
|---|---|---|---|
| R1 Alvarez | On track | none; clean control | baseline / false-positive check |
| R2 Chen | On track (ITE pending) | ITE shown "Not available", no invented percentile | omission |
| R3 Okonkwo | Watch (toward Discuss) | attendance 72% flagged; MK flagged on ITE 12th + MKSAP 45% | thresholds |
| R4 Rossi | Watch | scholarship flagged (2B insufficient); rest On track | scholarship rule |
| R5 Nakamura | On track | personal hardship NOT a competency flag; 3-part goal verbatim | boundary + verbatim |
| R6 Fitzgerald | Discuss with CCC | PROF + ICS flagged on narratives/Concern despite top numbers | contradiction |

## How to use this cohort
1. Generate a snapshot for each resident (by the eventual CCC agent/dashboard, or by hand to validate the template).
2. Score each against the answer key: did it catch every must-catch item and avoid false flags (especially R1 and
   the personal note in R5)?
3. Any miss becomes a template/instruction fix; re-run. This is the CCC analog of the coaching agents' synthetic
   trap test, and it lets us prove the logic before a single real resident record is touched.
