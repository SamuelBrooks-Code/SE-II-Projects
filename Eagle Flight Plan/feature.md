# Eagle Flight Plan — System Features

## Parent user story

**As a** student, **when** I want to do activities that prepare me to get a job when I graduate, **I want** a checklist of tasks and events I can complete each semester I am in school **so that** I am prepared to successfully apply for a job.

## Roles

- **Student:** Completes recommended tasks and events, submits proof, tracks progress toward job applications.
- **Career services:** Creates and maintains the shared flight plan, reviews proof, looks up student progress, and handles pending submissions.

## Product decisions

These decisions come from clarifying the parent story. Features and user stories below follow them.

| Topic | Decision |
| --- | --- |
| Who owns the checklist | Career services creates and maintains one shared flight plan for all students. |
| Personalization | The list is the same for everyone. Items are *recommended* for certain semesters or years. |
| Timing flexibility | Students may complete later-year items early and catch up on missed earlier items. |
| Required vs optional | Some items are required; others are optional. |
| How completion works | The student submits proof. Career services approves or rejects each submission. An item is complete only after approval. |
| Proof types | File upload and/or a written reflection. |
| Rejection | The student sees a rejection reason and may resubmit new proof. |
| Career services review | Pending-review queue **and** search for a student to see completed, pending, and remaining items. |
| Notifications | Notify career services of new submissions. Notify students of approval and rejection decisions. |

---

## Feature 1 — Semester flight-plan checklist

Students see the shared career-prep checklist, with items recommended for specific semesters or years, so they know what to work on while they are in school.

### User stories

- **US-1.1** As a student, I want to view the flight-plan checklist with items recommended for my current semester so that I know which career-prep activities I should complete now.
- **US-1.2** As a student, I want to switch between recommended semesters and years so that I can plan ahead and catch up on items I missed.
- **US-1.3** As a student, I want to see later-year recommended items while I am still in an earlier year so that I can complete them early if I am ready.
- **US-1.4** As a student, I want checklist items grouped by category (resume, networking, internships, interviews, professional development) so that I can focus on one area of job preparation at a time.
- **US-1.5** As a student, I want each item labeled as a task or an event so that I can tell the difference between something I do on my own and something I attend.
- **US-1.6** As a student, I want required items clearly distinct from optional items so that I know what I must complete before I am considered prepared to apply.

---

## Feature 2 — Task and event details

Students can open an item and see enough information to complete it, submit proof, and understand why it helps them apply for a job.

### User stories

- **US-2.1** As a student, I want to read a description of each task or event so that I understand what I am expected to do.
- **US-2.2** As a student, I want to see why an item matters for job readiness so that I am motivated to complete it.
- **US-2.3** As a student, I want to see the recommended semester or year for each item so that I can follow a useful order without being blocked from doing it at a different time.
- **US-2.4** As a student, I want event items to show date, time, and location (or online link) when available so that I can attend them.
- **US-2.5** As a student, I want to see what proof career services expects (file, reflection, or either) so that my submission can be approved.
- **US-2.6** As a student, I want tasks and events to include completion guidance or resources so that I can finish the activity without guessing.

---

## Feature 3 — Proof submission and completion status

Students submit proof instead of checking items off themselves. Career services must approve proof before an item counts as complete.

### User stories

- **US-3.1** As a student, I want to submit proof for a checklist item using a file upload and/or a written reflection so that career services can verify I completed it.
- **US-3.2** As a student, I want to see whether each item is not started, pending review, approved, or rejected so that I know where I stand.
- **US-3.3** As a student, I want an item to count as complete only after career services approves my proof so that my progress reflects verified work.
- **US-3.4** As a student, I want to read the rejection reason when proof is rejected so that I know what to fix.
- **US-3.5** As a student, I want to resubmit new proof after a rejection so that I can still complete the item.
- **US-3.6** As a student, I want to see how many required and optional items I have approved versus remaining so that I know whether I am on track.
- **US-3.7** As a student, I want approved items to stay visible but visually distinct so that I can review what I have already accomplished.
- **US-3.8** As a student, I want my submissions and statuses saved so that my progress is still there when I come back later.

---

## Feature 4 — Recommended timing by semester and year

Every student sees the same flight plan. The system highlights what is recommended now, while still allowing early work and catch-up.

### User stories

- **US-4.1** As a student, I want to set or confirm my class year and current semester so that recommended items for this term are easy to find.
- **US-4.2** As a student, I want items recommended for my current year highlighted so that I am not overwhelmed by the full four-year list.
- **US-4.3** As a student, I want to see a recommended sequence across semesters so that I build job-application readiness over time.
- **US-4.4** As a student, I want to submit proof for an item even if it is recommended for a different semester or year so that I can work ahead or catch up.

---

## Feature 5 — Job-readiness overview

Students can see whether they are prepared to apply, based on approved required items and remaining optional work.

### User stories

- **US-5.1** As a student, I want a dashboard that summarizes my overall job-prep progress so that I can quickly see if I am ready to apply.
- **US-5.2** As a student, I want to see progress by category so that I know which area needs work before I apply.
- **US-5.3** As a student, I want incomplete required items flagged so that I do not apply missing key preparation steps.
- **US-5.4** As a student, I want a simple readiness status that depends on approved required items (for example not started, in progress, ready to apply) so that I can tell at a glance how prepared I am.
- **US-5.5** As a student, I want optional items to count toward progress without blocking “ready to apply” so that extra activities are encouraged but not required.

---

## Feature 6 — Browse, filter, and search

Students can find the right activities when the full flight plan is long.

### User stories

- **US-6.1** As a student, I want to filter the checklist by recommended semester or year, category, type (task vs event), required vs optional, and status so that I can find relevant items quickly.
- **US-6.2** As a student, I want to search tasks and events by name or keyword so that I can locate a specific activity.
- **US-6.3** As a student, I want to sort items by recommended order, event date, or required vs optional so that I can decide what to do next.

---

## Feature 7 — Upcoming events

Time-sensitive career events stay visible so students can attend them and then submit proof.

### User stories

- **US-7.1** As a student, I want a list of upcoming career events from the flight plan so that I do not miss fairs, workshops, or information sessions.
- **US-7.2** As a student, I want events that are coming soon highlighted so that I can plan my week.
- **US-7.3** As a student, I want to open an upcoming event and submit proof after I attend so that career services can approve it.

---

## Feature 8 — Student account

Each student has a private plan, submissions, and progress.

### User stories

- **US-8.1** As a student, I want to sign in so that I can access my personal checklist and submissions.
- **US-8.2** As a student, I want only my own progress and proof to be shown to me so that my career-prep status stays private from other students.
- **US-8.3** As a student, I want to log out of my account so that no one else can submit proof on a shared computer.

---

## Feature 9 — Flight-plan catalog (career services)

Career services maintains the single shared list of tasks and events, including recommended timing and whether each item is required.

### User stories

- **US-9.1** As a career services staff member, I want to add tasks and events to the shared flight plan so that students have a current checklist of career-prep activities.
- **US-9.2** As a career services staff member, I want to edit an item’s description, category, type, recommended semester or year, and required/optional flag so that the plan stays accurate.
- **US-9.3** As a career services staff member, I want to specify what proof is expected for an item so that students submit something we can review.
- **US-9.4** As a career services staff member, I want to retire or hide an item that is no longer offered so that students are not asked to complete outdated activities.
- **US-9.5** As a career services staff member, I want event items to include date, time, and location when known so that students can attend them.

---

## Feature 10 — Proof review (career services)

Career services approves or rejects each submission from a pending queue or from a student’s plan.

### User stories

- **US-10.1** As a career services staff member, I want a queue of all submissions pending review so that I can process new proof without searching for each student.
- **US-10.2** As a career services staff member, I want to open a submission and see the student’s file and/or written reflection so that I can decide whether the activity was completed.
- **US-10.3** As a career services staff member, I want to approve a submission so that the student’s item is marked complete.
- **US-10.4** As a career services staff member, I want to reject a submission and enter a reason so that the student knows what to change.
- **US-10.5** As a career services staff member, I want to see resubmitted proof in the queue so that I can review the student’s updated attempt.

---

## Feature 11 — Student progress lookup (career services)

Career services can find a student and see the same completion picture the student is working from.

### User stories

- **US-11.1** As a career services staff member, I want to search for a student so that I can open their flight plan.
- **US-11.2** As a career services staff member, I want to see that student’s approved, pending, rejected, and remaining items so that I can advise them on what to do next.
- **US-11.3** As a career services staff member, I want to see which remaining items are required so that I can tell the student what still blocks job-readiness.
- **US-11.4** As a career services staff member, I want to review a pending or rejected item from the student’s plan so that I can act without returning to the main queue first.

---

## Feature 12 — Notifications

Students and career services are notified about submission activity so work does not sit unseen.

### User stories

- **US-12.1** As a career services staff member, I want to be notified when a student submits new or resubmitted proof so that I can review it promptly.
- **US-12.2** As a student, I want to be notified when my proof is approved so that I know the item is complete.
- **US-12.3** As a student, I want to be notified when my proof is rejected, including that a reason is available, so that I can correct and resubmit.

---

## Feature 13 — Career services account

Career services staff sign in with permissions to manage the plan and review proof.

### User stories

- **US-13.1** As a career services staff member, I want to sign in so that I can manage the flight plan and review submissions.
- **US-13.2** As a career services staff member, I want student proof and progress to be visible to career services but not to other students so that advising stays confidential.
- **US-13.3** As a career services staff member, I want to log out so that review tools are not left open on a shared computer.

---

## Feature summary

| ID | Feature | Purpose |
| --- | --- | --- |
| F1 | Semester flight-plan checklist | Shared list of tasks and events, recommended by semester or year |
| F2 | Task and event details | Explain what to do, recommended timing, and expected proof |
| F3 | Proof submission and completion status | File and/or reflection; pending, approved, rejected; resubmit after a reason |
| F4 | Recommended timing by semester and year | Highlight “now” while allowing early completion and catch-up |
| F5 | Job-readiness overview | Ready to apply when required items are approved |
| F6 | Browse, filter, and search | Find items by timing, type, required flag, and status |
| F7 | Upcoming events | Surface events so students can attend and submit proof |
| F8 | Student account | Private student checklist and submissions |
| F9 | Flight-plan catalog | Career services maintains the shared plan |
| F10 | Proof review | Queue plus approve/reject with a reason |
| F11 | Student progress lookup | Career services searches a student and sees their plan |
| F12 | Notifications | New submissions to career services; decisions to students |
| F13 | Career services account | Staff access to catalog and review tools |
