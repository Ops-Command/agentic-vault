# CMC Employee Review System

A standard, evidence-based review process for every CMC position. **Raises are earned through
documented growth, not time on the job.**

## What's here

| Path | What it is |
|---|---|
| `policy/raise-and-performance-policy.md` | The pay increase policy, in plain language, with an employee sign-off. Every employee signs it at their next review. |
| `process/review-process.md` | The step-by-step review process: timeline, attendance from time cards, rating scales, raise decision guide, peer review rules, meeting agenda. |
| `forms/index.html` | **All the forms on one phone-friendly page.** Skills & Capabilities Profile, Self-Review, Peer Review and Manager Review (with time-card attendance and an automatic raise recommendation). |
| `templates/skills-matrix.csv` | Confirmed skill levels per employee, used for **scheduling** ("Jane can run cabinets solo"). |
| `templates/attendance-log.csv` | Time-card attendance numbers for each review period. |
| `templates/review-tracker.csv` | Tracks where each employee is in the review cycle. |

## Job types built into the forms

Carpenter · Drywall / Finisher · Office / Admin · Foreman / Lead · General Laborer / Apprentice

Each job type has its own skill list (for the Skills Profile) and its own extra competencies (for
self and manager reviews), added to 8 competencies everyone is scored on.

## How the forms work

1. A manager opens the page, expands **"Managers: send a form by text or email"**, picks the form,
   job type and employee, enters where the answers should come back to, and taps **Text link**
   or **Email link**.
2. The employee or peer opens the link on their phone and fills it out. Answers save on their
   device as they go, so they can stop and come back.
3. They tap **Finish & send**. The page builds a clean summary and opens their text or email app
   addressed to the manager. Copy and Save buttons are there as a backup.
4. The office enters the confirmed skill levels in `skills-matrix.csv` for scheduling.

### Hosting (needed before texting links to field staff)

The link must point to a public web address. `forms/index.html` is a single file with no server
or database, so any of these work:

- **Company website**: upload it as a page, e.g. `cmcalaska.com/reviews`.
- **Netlify Drop / Cloudflare Pages / GitHub Pages**: drag and drop the `forms` folder; free.
- **SharePoint / OneDrive**: these usually *download* HTML instead of showing it, so they are
  not recommended for phone users.

Answers are **not** stored on any server. They go only where the employee sends them (your
email or phone). A next step could be adding a shared database so submissions collect in
one place automatically.

## Adding or changing a job type

Open `forms/index.html` and find `const ROLES`. Copy an entry, give it a new key and name, and
list its `skills` (for scheduling) and `comps` (extra review competencies). Save and re-upload.
Painter, finish carpenter or project manager could be added this way.

## Changing the standards

- Attendance thresholds and raise rules are written in `process/review-process.md` and
  calculated in the `calc()` function in `forms/index.html`. If you change one, change the
  other to match.
