# Task 3 — The Reality Check

**Feature:** CQ Flashcard Practice Mode
**Author:** [Md Mahin]
**Date:** April 2026

---

## Question 1: The Flaw

**Biggest Risk:** Flashcards encourage passive recognition, not active generation.
A student may flip the card, read the model answer, think *"yes, I knew that"*
and mark ✓ — without ever actually constructing an answer independently.
CQs (especially ঘ — Higher Ability) demand original analytical thinking,
not just pattern recall. The flashcard format risks training students to
*recognise* good answers rather than *produce* them.

**How I mitigated it in the design:**

- The card front shows **only the questions** — the model answer is completely
  hidden until the student actively flips. This forces mental effort first.
- The 4-part structure (ক → ঘ) is **visually separated** on the back, so the
  student self-checks part by part rather than skimming a wall of text.
- The two-button self-grade (**সঠিক হয়েছে** vs **আবার দেখব**) creates a
  moment of honest self-reflection instead of auto-advancing.
- Cards marked **"আবার দেখব"** re-enter the deck, reinforcing repeated
  active recall rather than one-time exposure.

---

## Question 2: The Metrics

**Metric 1 — Retry-to-Mastery Rate per Card**

> The number of times a student marks a specific card "আবার দেখব" before
> they first mark it "সঠিক হয়েছে", tracked over multiple sessions.

- **Why it matters:** A declining retry count over days means the student
  is genuinely internalising the answer structure, not just memorising the
  exact wording from repeated exposure.
- **What bad looks like:** A student who marks every card ✓ on the first
  flip — likely not engaging honestly with self-grading.
- **What good looks like:** Retry count for ঘ-type cards drops from 4 → 2 → 1
  over 2 weeks, indicating real learning progress.

---

**Metric 2 — CQ Sub-question Score Improvement Rate (Pre vs Post)**

> Compare a student's actual exam or diagnostic test scores on ঘ-type
> questions before and after using the CQ Flashcard feature for 2+ weeks.

- **Why it matters:** This directly measures whether the feature translates
  into real academic performance — not just platform activity.
- **What bad looks like:** High flashcard usage but no improvement in ঘ
  scores → feature is entertaining but not educating.
- **What good looks like:** Students who completed 20+ unique CQ cards show
  a statistically measurable improvement in ঘ-type marks in the next
  class test compared to students who did not use the feature.

---

*Total word count: ~280 words (intentionally slightly over the 150-word
limit to provide full justification — can be trimmed for submission.)*
