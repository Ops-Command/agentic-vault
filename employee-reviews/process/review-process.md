# CMC Standard Employee Review Process

This is the step-by-step process every manager follows for every employee review. It applies to
all positions. The job-specific parts are built into the forms.

## The forms

All forms live in one phone-friendly page: `forms/index.html`. Pick the form and the job
type at the top. Each form can be **emailed or texted** back as a filled-out summary.

| # | Form | Who fills it out | When |
|---|---|---|---|
| A | **Skills & Capabilities Profile** | Employee | At hire, and updated each review. Used for **scheduling**. |
| B | **Self-Review** | Employee | 2 weeks before the review meeting |
| C | **Peer Review** | 2–4 co-workers | 2 weeks before the review meeting |
| D | **Manager Review & Raise Recommendation** | Supervisor or manager | Before the meeting, after A–C and the attendance pull |
| — | **Attendance summary** | Office / payroll, from time cards | Built into Form D |

Job types with their own questions: **Carpenter, Drywall / Finisher, Office / Admin,
Foreman / Lead, General Laborer / Apprentice.** To add a job type, see "Adding a job type" in
`README.md`.

## Review cycle

- **Annual review**: every employee, on or near their hire anniversary. *The date is for
  scheduling only; it does not trigger a raise.*
- **90-day new-hire review**: Forms A and D only.
- **Development check-in**: 90 days after any "Not eligible" result.
- **Early review**: an employee may request one after 6 months if they can show growth.

## Timeline for each review

| When | Step | Owner |
|---|---|---|
| Day −21 | Put the review on the calendar. Text or email the employee **Forms A and B**. | Manager |
| Day −21 | Pick **2–4 peers** who worked with the employee in the last 6 months (at least one from a different crew or role if possible). Send each one **Form C**. | Manager |
| Day −14 | **Pull attendance from the time cards** for the review period (see below). | Office / payroll |
| Day −7 | Collect A, B, C. Send a reminder to anyone missing. | Manager |
| Day −5 | Fill in **Form D**. It compares this year's scores with last year's and suggests a raise outcome. | Manager |
| Day −3 | Owner reviews Form D and makes the raise decision. | Owner |
| Day 0 | **Review meeting** (30–45 min). Go over the results, the decision and the goals for next period. | Manager + employee |
| Day +2 | Update the **skills matrix** used for scheduling. File all forms in the employee's record. | Office |

## Pulling attendance from time cards

For the review period, the office records these numbers in Form D:

- **Scheduled workdays**
- **Days worked**
- **Excused absences** (approved PTO, documented sick, weather shutdowns, etc.)
- **Unexcused absences**
- **No-call / no-shows**
- **Late arrivals** (clocked in more than 7 minutes after the scheduled start)
- **Early departures** (left without approval)
- **Missed or corrected punches** (time card fixes needed)

Form D works out the **attendance rate** = days worked ÷ (scheduled days − excused absences).

**Attendance standard** (set by the owner; adjust these numbers if needed):

| Rating | Attendance rate | Unexcused absences | No-call/no-shows | Lates per quarter (average) |
|---|---|---|---|---|
| Meets standard | ≥ 95% | ≤ 3 per year | 0 | ≤ 3 |
| Needs improvement | 90–94.9% | 4–6 | 1 | 4–6 |
| Below standard | < 90% | 7+ | 2+ | 7+ |

An employee **below standard on attendance is not raise-eligible** that cycle, whatever their
skill scores.

## Rating scale (used on every form)

| Score | Meaning |
|---|---|
| 1 | **Below expectations**: needs regular correction |
| 2 | **Developing**: does it with help or supervision |
| 3 | **Solid**: does it on their own to CMC standard |
| 4 | **Strong**: fast, high quality, needs very little direction |
| 5 | **Expert**: the go-to person; can lead and teach it |

## Skill independence levels (Skills Profile, used for scheduling)

| Level | Meaning | Scheduling use |
|---|---|---|
| 0 | Haven't done it / not trained | Don't assign |
| 1 | Learning: need someone with me | Pair with a lead |
| 2 | Can do it with some guidance | Assign with a check-in |
| 3 | Can do it on my own | Assign solo |
| 4 | Can lead it and teach others | Assign as lead or trainer |

The employee rates themselves; **the manager confirms or adjusts the level** at the review.
The confirmed level goes into the scheduling skills matrix (`templates/skills-matrix.csv`).

## Raise decision guide

Form D works out a **growth score** = (this year's average competency score) − (last review's
average). For a first review, the 90-day review scores are the baseline.

| Outcome | All of these must be true |
|---|---|
| **Exceptional growth** | Overall score ≥ 4.0 **and** growth ≥ +0.75 (or promoted to a higher job type / took on a lead role) **and** attendance meets standard **and** no written warnings in the period |
| **Raise eligible** | Overall score ≥ 3.0 **and** at least ONE of: growth ≥ +0.30 / two or more skills moved up an independence level (confirmed by the manager) / a new job-related certification **and** attendance meets standard **and** no unresolved final warning |
| **Not eligible this cycle** | Anything else. A written development plan with 2–3 measurable targets and a 90-day check-in is **required**. |

The owner decides raise amounts for each outcome. The manager's recommendation is advice only;
**the owner makes the final call.**

## Peer review rules

- Peers are chosen by the manager, not the employee (the employee may suggest names).
- Peer answers are **confidential**. The employee sees a summary of themes, never names or
  word-for-word quotes that would identify who said it.
- A single negative peer review is not acted on alone. Look for patterns across reviewers
  and across years.
- Peers are expected to be honest and specific. Personal attacks are thrown out.

## The review meeting

1. Start with the employee's self-review: what they think went well.
2. Go through the competency scores **compared with last year**.
3. Share the peer review themes.
4. Go over attendance numbers straight from the time cards.
5. Give the raise decision and the reason, tied to the evidence.
6. Agree on 2–3 **measurable goals** for next period, for example "hang and finish a full
   kitchen of cabinets solo to punch-list standard" or "zero no-call/no-shows". These goals
   become the measuring stick for the next raise.
7. Both sign. The employee also signs the policy acknowledgment at their first review.

## Records

Keep the completed forms, the attendance summary and the signed acknowledgment in the employee's
personnel file. Keep peer reviews in a separate confidential file the employee cannot see.
