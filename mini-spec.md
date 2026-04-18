# CQ Flashcard — Mini-Spec (Product Requirement Document)

**Feature:** CQ Flashcard Practice Mode
**Author:** [Md Mahin]
**Date:** April 2026
**Version:** v1.0

---

## Overview

A flashcard-based interface that allows students to practice Bangladeshi curriculum
Creative Questions (সৃজনশীল প্রশ্ন) using active recall. The student reads the
passage and 4 sub-questions (ক, খ, গ, ঘ), attempts to answer mentally, then flips
the card to compare against the model answer and self-grades.

---

## 1. Core Grading / Feedback Loop

**Method:** Self-grading (v1). AI-assisted grading is deferred to v2.

**Flow:**
1. Student reads the CQ passage and 4 sub-questions on the card front.
2. Student mentally formulates their answer (no typing required in v1).
3. Student flips the card to reveal the model answer, broken into 4 parts.
4. Student self-evaluates and taps one of two buttons:
   - ✓ **সঠিক হয়েছে** → card marked as "mastered", moves to next card.
   - ↺ **আবার দেখব** → card flagged for re-review, added back to the deck queue.
5. At session end, a summary screen shows: Mastered / Review Again / Skipped counts.

**v2 Note:** Replace self-grading with an AI grading flow — student types their
answer, the system compares it against the rubric using an LLM and returns a
score with feedback per sub-question.

---

## 2. Content Requirements (for the Content Team)

For every CQ card, the content team must provide the following:

| Field              | Description                                              | Required? |
|--------------------|----------------------------------------------------------|-----------|
| Subject            | e.g. পদার্থবিজ্ঞান, জীববিজ্ঞান                                | Yes       |
| Chapter            | Chapter name and number                                  | Yes       |
| Passage            | The উদ্দীপক (stimulus text), max 5–6 lines                | Yes       |
| Question ক         | Knowledge-level question (১ mark)                        | Yes       |
| Question খ         | Comprehension-level question (২ marks)                   | Yes       |
| Question গ         | Application-level question (৩ marks)                     | Yes       |
| Question ঘ         | Higher Ability question (৪ marks)                        | Yes       |
| Answer ক           | Model answer for ক, 1–2 sentences                        | Yes       |
| Answer খ           | Model answer for খ, 2–3 sentences                        | Yes       |
| Answer গ           | Model answer for গ, 3–4 sentences with workings if math  | Yes       |
| Answer ঘ           | Model answer for ঘ, full analytical paragraph            | Yes       |
| Rubric hints       | 2–3 bullet keywords per sub-question for self-checking   | Yes       |
| Difficulty tag     | Easy / Medium / Hard                                     | Yes       |
| Board alignment    | Dhaka / Chittagong / All Boards                          | Optional  |

**Important:** Answers must NOT be full-essay reproductions. They should be
concise model answers with key points clearly visible, so a student can
self-check in under 30 seconds.

---

## 3. Edge Cases

### 3a. Student skips a question
- A **"এড়িয়ে যাই →"** link is shown below the card at all times.
- Skipped cards are counted separately in the session summary.
- Skipped cards are NOT added back to the review queue automatically.
- If the student skips more than 50% of a session, show a soft nudge:
  *"তুমি অনেক প্রশ্ন এড়িয়ে গেছ — একটু চেষ্টা করে দেখো!"*

### 3b. Student wants to save a card for exam review
- A **🔖 bookmark icon** is visible on the top-right of every card front.
- Tapping it saves the card to a personal **"আমার তালিকা"** (My List) deck.
- The icon changes to ⭐ to confirm the save. A toast notification appears.
- Saved cards are accessible from the home screen under "আমার সেভ করা প্রশ্ন".
- Bookmarks persist across sessions (stored in user profile).

### 3c. Student closes the app mid-session
- Session progress is auto-saved after every card action (grade or skip).
- On re-opening, show a prompt: *"তোমার আগের সেশন শেষ হয়নি। চালিয়ে যাবে?"*
- Student can choose to Resume or Start Fresh.

### 3d. Card has no model answer loaded (content error)
- Show a fallback message: *"এই প্রশ্নের উত্তর এখনো যোগ করা হয়নি।"*
- Card is automatically skipped and flagged in the CMS for the content team.

### 3e. Student marks everything as "সঠিক" without really trying
- No enforcement in v1 (trust-based self-grading).
- In v2, AI grading removes this risk entirely.

---

## 4. Out of Scope (v1)

- Typed answer input and AI grading → **v2**
- Spaced repetition algorithm (SM-2) → **v2**
- Peer comparison / leaderboard → **v3**
- Teacher dashboard to track student card performance → **v3**
