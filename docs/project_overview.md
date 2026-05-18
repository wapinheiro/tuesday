# "Tuesday" — Email Secretary System Specification
**A Personal Inbox Management & AI Assistant Tool**
**Owner:** wagner@cs.byu.edu

---

## 1. General System Overview
**Tuesday** is a desktop-based, AI-driven application designed to manage your professional Gmail inbox. It operates on a "Human-in-the-loop" model, focusing on privacy, office-hour boundaries, and semantic long-term memory. It empowers the user to dedicate a single, hyper-focused hour to email processing without constant background alerts or interruptions.

### Core Features
* **Manual On-Demand Sync:** Explicit execution via a single button click. Completely dormant outside specified operational hours.
* **Triage Intelligence:** Automatically categorizes incoming mail into three clean buckets: *Act* (Action Required), *Get Informed* (Skim/Archive), or *Safe to Ignore* (Automated/CC logs).
* **Semantic Topic Tracking:** Groups disparate threads and emails spanning months into high-level logical "Topics" using vector embeddings.
* **AI Co-Pilot Context:** Automatically extracts historic metadata (sender trends, thread timelines, macro-topic notes) and builds response drafts ready for review.
* **Privacy First:** Local database execution and boundary management.

---

## 2. System Design
The system leverages a hybrid setup to bypass Google Workspace security audit complexities while operating locally.

### Architectural Components
1. **Ingestion Layer (Google Apps Script Web App):** An endpoint running inside the workspace environment that fetches unread emails on request and pushes finalized drafts back to active Gmail threads via `replyAll()` context.
2. **Controller & UI (Python/Streamlit):** A local orchestrator driving the session lifecycle, state machines, and the interactive dual-panel dashboard.
3. **Intelligence Engine (LLM + Vector DB):** Translates text blocks into multi-dimensional embeddings, manages programmatic prompt chains for context parsing, and provides interactive text completion.
4. **Storage Engine (SQLite + sqlite-vec):** Local repository storing structural fields alongside vector coordinate arrays for zero-latency lookups.

---

## 3. Journeys & Wireframes

### 3.1 Main Dashboard Wireframe
The following wireframe illustrates the primary triage screen, where emails are bucketed and the active selection is detailed in the right-hand panel.

```text
========================================================================================
[ TUESDAY EMAIL SECRETARY ]                                   [ SYNC INBOX BUTTON ]
========================================================================================
LEFT PANEL: TRIAGE DASHBOARD                      | RIGHT PANEL: CONTEXT & CO-PILOT
--------------------------------------------------|-------------------------------------
                                                  | SELECTED EMAIL METADATA
⚡ 1. ACT (Action Required)                       | -------------------------------------
==================================================| FROM: Colleague Name
Sender      | Subject         | Topic Link        | SUBJECT: Faculty Meeting
------------|-----------------|-------------------| TOPIC: AI Syllabus Debate
A. Smith    | Proposed update | AI Syllabus       | 
            |                 |                   | 🧵 THREAD CONTEXT (2 prev. messages)
ℹ️ 2. GET INFORMED (Skim)                         | - Confirmed consensus on intro courses.
==================================================| - Pending decision on upper-level labs.
Sender      | Subject         | Topic Link        | 
------------|-----------------|-------------------| 🧠 TOPIC LONG-TERM MEMORY
HR Dept     | Policy Update   | Compliance        | - Topic started: 3 months ago.
            |                 |                   | - 12 total emails linked to this.
💤 3. SAFE TO IGNORE (Logs)                       | 
==================================================| 🤖 ASSISTANT DRAFT
Sender      | Subject         | Reason            | [ Dear Colleague, regarding the... ]
------------|-----------------|-------------------| 
GitHub      | [Issue #123]    | Automated Log     | [ EDIT DRAFT ]    [ PUSH TO GMAIL ]
========================================================================================
```

### 3.2 Chat Interface Wireframe
For ambiguous cases, the Right Panel switches to an interactive chat mode.

```text
--------------------------------------------------|
             ASSISTANT CLARIFICATION              |
--------------------------------------------------|
[Tuesday]: Wagner, I found an email about a       |
scheduling request for the CS review. I'm not     |
sure if you want to push this to next week or     |
accept for Friday afternoon?                      |
                                                  |
[User]: Accept for Friday at 2pm.                 |
                                                  |
[Tuesday]: Got it. I've drafted that reply for    |
your review and placed it in Act.                 |
--------------------------------------------------|
```

---

## 4. Data Model
| Table | Key Fields | Data Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Emails** | email_id (PK), thread_id (FK), sender, subject, body_text, category, topic_id (FK) | TEXT, TIMESTAMP | Stores raw structural values and triage state. |
| **Threads** | thread_id (PK), rolling_summary, last_activity | TEXT, TIMESTAMP | Provides contextual thread summaries. |
| **Topics** | topic_id (PK), topic_name, topic_description, created_at | UUID, TEXT, TIMESTAMP | Semantic grouping across unlinked threads. |

---

## 5. Phase 1 Technical Recommendations
* **Recursive Text Chunking Rule:** Implement a semantic text splitter (500-char chunks with 50-char overlap) to ensure vector accuracy for long emails.
* **Decoupled Ingestion Buffering:** Add an `is_embedded` BOOLEAN flag to the `Emails` table to ensure raw text is saved even if the embedding service fails.
* **Dynamic Semantic Thresholding:** Set an entry bar of 0.85 for auto-topic association. Items scoring 0.70–0.84 flag a state of `Needs Classification` for the chat co-pilot.

.env file example:
```
# === GOOGLE APPS SCRIPT (BYU Workspace Account) ===
# The URL from "Deploy as Web App" in Apps Script
TUESDAY_BRIDGE_URL="https://script.google.com/macros/s/.../exec"
# A custom token you define in your script to prevent unauthorized calls
TUESDAY_BRIDGE_SECRET="your-chosen-shared-secret"

# === GEMINI AI (Personal Account Budget) ===
# Get this from https://aistudio.google.com/
GOOGLE_API_KEY="your-personal-gemini-api-key"

# === OPERATIONAL SETTINGS ===
OFFICE_HOURS_START="08:00"
OFFICE_HOURS_END="17:00"
TIMEZONE="MST"
```