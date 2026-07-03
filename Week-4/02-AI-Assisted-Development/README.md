# AI-Assisted Development

[Home](../../README.md) > [Week 4](../README.md) > AI-Assisted Development

> Week 4 · Topic 2 of 2 · Prerequisites: [Week 2 - Figma Make](../../Week-2/02-Figma-Make/README.md), [Week 3 Overview](../../Week-3/README.md)

---

## Why This Topic

This very website — you use to submit your assignments — was made mostly using AI. But the first thing you need to understand is the *process* before dumping a problem statement into an AI and expecting something usable to come out the other end. AI is a genuinely powerful collaborator for a solo developer, but only if you bring structure to the conversation. This topic walks through the actual workflow used to plan, build, and debug a real full-stack project, so you can reuse it for your own assignment (and every project after this).

---

## The Workflow

While making a webpage, the most important thing is the end-user experience — because nobody cares about the code or the implementation details, but a polished, not-overdone experience is always appreciated. Here's the order of thinking that produced this project, before any AI was involved:

```
1. Overall structure
   (What pages does this even need? For this site: Resources, Setups, Assignments)
        |
        v
2. Smaller details
   (Functionality that helps but isn't strictly necessary)
        |
        v
3. Crucial features
   (What the site cannot work without)
```

Once that's roughly sorted, only then do you go to an AI — and even then, in stages:

1. **First AI (idea validation)** — used to sanity-check the plan itself. If unsure about a detail, leave it blank and let the AI suggest something; you can always change it later.
2. **Second AI (technical planning)** — once the idea is solid, hand it to a second AI to interpret the prompt and produce a stepwise backend plan.
3. **UI design** — build the interface (with or without AI — if you do use AI here, just tell it the plan from step 2 so it stays consistent).
4. **Frontend execution** — take a screenshot/image of the UI design and hand it to an AI to produce a frontend plan, then execute it.
5. **Debugging** — the result will probably not work first try. This is where you use whatever you've learned so far to track down and fix the bugs. There will be a lot of them.
6. **Deployment** — take the [deployment guide](../01-Deployment/README.md) from Topic 1, adapt it to your own project, and ship it.

Plans also change mid-project — on this site, a coworker ended up building the assignment-submission system independently, which wasn't in the original plan at all. That's normal. Plan enough to move, not so much that you can't adapt.

---

## Case Study: Planning This Site

Below is the actual initial prompt used to kick off this project, and the technical plan an AI produced from it. Reading through it is a useful reference for how much detail a first prompt needs — not exhaustive, just enough for the AI to reason about.

### The Initial Prompt

> "I want to make a website using a react django (python) framework, this website is meant to share some content with students. Pages in the website planned till now will be a home page containing the point they were last on along with the current status of the course (what week and topics etc), second tab would be for resources, third page will be for setups and every page would link to the next in a predefined sequence and have the logic for linking, adding a document and adding a youtube video, there will be a fourth tab which will be for assignments — this will also be just a text page and currently we take the submissions from elsewhere. So this is the current plan."

### The Resulting Technical Plan

**1. Conceptualization & System Architecture**
The high-level feature list — tracking a student's last-visited location, rendering sequential content — was translated into a concrete stack: a decoupled architecture using React on the frontend and Django REST Framework on the backend.

**2. Database Modeling & Schema Design**
- **Decoupling content from tracking** — a global `CourseState` (what week/topic the class is on) separate from individual `StudentProfile` states (where a specific user left off).
- **Relational sequence logic** — instead of hardcoding a navigation array, a unified `ContentNode` model with an `order_index` integer field, so the backend can dynamically calculate the "Next Page" link even if weeks or topics get reordered later.

**3. Middleware & Security Guardrails**
- **Authentication** — `SimpleJWT` (JSON Web Tokens), to securely pass a student's identity between React and Django without session-based vulnerabilities.
- **CORS** — running React on `localhost:3000` and Django on `localhost:8000` means the browser will block cross-origin requests by default. `django-cors-headers` handles this.

**4. Asset Management**
- **Video delivery** — don't self-host video files. Store clean YouTube URL strings in Django and parse/embed them on the frontend with a package like `react-player`.
- **Cloud storage** — Django's local media handling doesn't hold up in production, so document/file storage was planned around a cloud pipeline (AWS S3 or Cloudinary) from the start rather than retrofitted later.

---

## Key Benefits of Working This Way

- **No blank-page syndrome** — AI generates the initial database tables and folder structure fast, so you spend your time on logic instead of boilerplate.
- **Risk mitigation happens during planning, not during debugging** — catching CORS issues, media-hosting limits, and state-tracking complexity *before* writing code saves hours later.
- **AI as an on-demand mentor** — for a solo developer, a good AI conversation explains the *why* behind a choice (why a serializer, why this state pattern) instead of just handing you code to paste.

---

[Previous: Deployment](../01-Deployment/README.md) | [Week 4 Overview](../README.md) | [Next: Assignment](../03-Assignment-4/README.md)
