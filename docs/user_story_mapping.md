# User Story Mapping — Portfolio & Task Tracker

**Version:** 1.0 · **Date:** 11 Nov 2026 · **Owner:** Carlos Gutiérrez · **Status:** living document

A story map reads left to right as the user's journey and top to bottom as priority. This
document exists so the prioritisation behind the portfolio is visible, not implied: what the
reviewer needs at each step, what was built for it, and what was deliberately left out.

---

## 1. User Persona

### "The 60-second reviewer"

A **Powercoders recruiter** — usually a Swiss recruiter too, since the same profile hires into
Zurich tech teams.

| | |
|---|---|
| **Context** | Reads dozens of applications per cycle. Opens links between interviews, often on a laptop, sometimes on a phone in a corridor. |
| **Real question** | *"Is this person organised, honest about their level, and able to learn fast enough to survive the bootcamp?"* |
| **Time budget** | **30–60 seconds** for the whole visit (PRD §2), of which ~20 s land on the home screen. |
| **Signals she is looking for** | Structure · evidence of a method · a real artefact rather than a mockup · a way to make contact without friction. |
| **What ends the visit** | A broken link, a form that does not work, a claim that cannot be verified, a page that takes seconds to appear on mobile. |
| **What she is *not* doing** | Reading a blog, exploring a design system, judging CSS craft, or searching a task table. |

**Constraints this persona imposes on the product**

1. Every screen must be legible in seconds, not minutes.
2. Every claim must be traceable to something verifiable — the repository, the live dashboard,
   the PDF.
3. Mobile has to work; the corridor scenario is real.
4. Four languages, with **English as the default** because that is what Powercoders reviews in,
   and German/French because Zurich.

---

## 2. The User Journey (Backbone)

The backbone is the sequence of jobs the reviewer performs. Everything below it in §3 is a
rib attached to one of these steps.

| # | Step | What she actually does | The question in her head | Budget | Success signal |
|---|---|---|---|---|---|
| 1 | **Discovery** | Sees the link in the application or on LinkedIn, reads the preview card, clicks | *"What is this, and is it worth 30 seconds?"* | ~5 s | The preview card promises something specific |
| 2 | **Portfolio evaluation** | Scans home, About, Projects; switches language if needed | *"Can he organise information? Is the story credible?"* | ~20 s | She keeps scrolling instead of leaving |
| 3 | **Dashboard exploration** | Clicks *Task Tracker*; looks at the numbers, the categories, the method | *"Is this real data or a pretty picture?"* | ~20 s | The badge says `Live` and the numbers move |
| 4 | **CV download** | Takes the PDF to the screening pile | *"Can I forward this to a colleague?"* | ~5 s | A PDF exists, opens, and matches the site |
| 5 | **Contact** | Writes a message, or copies LinkedIn/GitHub | *"How do I reach him without friction?"* | ~10 s | The message is accepted, or a link is saved |

---

## 3. Ribs — Features per Step

Status: ✅ shipped · ⬜ deferred to Phase 2 (see §4).

### Step 1 — Discovery

| # | Story | Why it matters | Status | Evidence |
|---|---|---|---|---|
| 1.1 | As a reviewer, I can see what the project **is** before clicking, so the link is not a blind bet. | The preview card is the first impression; a logo or generic illustration undersells | ✅ | Open Graph card: real live capture, 1200×630, name + `58 tasks · 6 categories · live data` |
| 1.2 | As a reviewer, I see **who this is and what he does** in the first screen. | 5 seconds decide whether she reads on | ✅ | Hero: name, role, one-line context, three CTAs |
| 1.3 | As a reviewer on mobile, the page appears immediately. | A slow first paint loses the visit before any content is read | ✅ | ~96 KB total page weight, no framework, photo compressed 3.59 MB → 32 KB |
| 1.4 | As a reviewer, the page never scrolls sideways or breaks at phone width. | Broken layout reads as "not finished" | ✅ | Verified at 360 px: no horizontal scroll |

### Step 2 — Portfolio evaluation

| # | Story | Why it matters | Status | Evidence |
|---|---|---|---|---|
| 2.1 | As a reviewer, I can move between the five sections without waiting for a page to load. | Every reload is a chance to leave | ✅ | One page, five hash-anchored sections, scroll-spy navigation |
| 2.2 | As a reviewer, I can read the site **in my language**. | Zurich reality: FR and DE reviewers exist | ✅ | EN · ES · FR · DE, switch is instant and survives a reload |
| 2.3 | As a reviewer, the site is comfortable in dark or light. | Preference is personal; an unreadable theme is a reason to close | ✅ | Theme follows `prefers-color-scheme`, toggle persists |
| 2.4 | As a reviewer, I understand the **career change**, not just the portfolio. | Industrial engineer → software is the story being sold | ✅ | About: three cards — engineering mindset, bootcamp track, languages |
| 2.5 | As a reviewer, I can verify the work instead of trusting it. | Evidence is the whole point of this portfolio | ✅ | Projects: links to the live dashboard, the repository, the automation script |
| 2.6 | As a reviewer, I see a person, not a template. | Professional photo is part of a Swiss application | ✅ | Profile photo (same as CV), 32 KB |

### Step 3 — Dashboard exploration

| # | Story | Why it matters | Status | Evidence |
|---|---|---|---|---|
| 3.1 | As a reviewer, I reach the tracker from wherever I am. | The strongest artefact must be one click away at all times | ✅ | Nav, hero CTA, dashboard section, project card, footer |
| 3.2 | As a reviewer, I know instantly whether the data is **real and current**. | "Is this a screenshot?" is the first suspicion | ✅ | Badge: `Live` / `Cached` / `Sample data`, with timestamp |
| 3.3 | As a reviewer, I understand overall progress in one screen. | 60 seconds does not allow exploring | ✅ | 4 KPI cards, effort-split bar, six category rings, week timeline |
| 3.4 | As a reviewer, I can see the **method** behind the numbers. | The method is what is being evaluated, not the arithmetic | ✅ | Derived task-days documented on the page and in `docs/dashboard.md` |
| 3.5 | As a reviewer, I can narrow the task list by category. | Basic orientation, not querying | ✅ | Category selector |
| 3.6 | As a reviewer, I can come back to the portfolio without the browser's back button. | Dead ends end visits | ✅ | `← Back to Portfolio` |
| 3.7 | As a reviewer, I never see an empty screen if the data source fails. | A blank dashboard is worse than a stale one | ✅ | Committed snapshot fallback, labelled |
| 3.8 | As a reviewer, I get the same page whether I open it on desktop or phone. | Half the visits are mobile | ✅ | Responsive single-file page, no external assets |

### Step 4 — CV download

| # | Story | Why it matters | Status | Evidence |
|---|---|---|---|---|
| 4.1 | As a reviewer, I get the PDF in one click from more than one place. | The CV is what goes into the screening pile | ✅ | Hero CTA + contact card, `download` attribute |
| 4.2 | As a reviewer, the CV matches the site. | Contradicting documents cost credibility | ✅ | 2-page PDF, same headline, same links, updated 10 Nov 2026 |
| 4.3 | As a reviewer, nothing asks me to register first. | A gate is a declined request | ✅ | Direct file, no form, no tracking |

### Step 5 — Contact

| # | Story | Why it matters | Status | Evidence |
|---|---|---|---|---|
| 5.1 | As a reviewer, I can write a message without leaving the site. | Context switching loses people | ✅ | Netlify Forms, three required fields |
| 5.2 | As a reviewer, I know my message will arrive. | An ambiguous form is not used | ✅ | Copy states where it goes; submission verified with a real POST (200) |
| 5.3 | As a reviewer, I see a professional inbox, not a dump. | Spam would bury a real message | ✅ | Honeypot (`bot-field`), off-canvas, out of tab order |
| 5.4 | As a reviewer, I can reach him on LinkedIn or GitHub directly. | Some recruiters never use a web form | ✅ | Both links in the contact sidebar and the footer |
| 5.5 | As a reviewer using a keyboard or screen reader, the form is usable. | Accessibility is part of "professional" | ✅ | Real labels, visible focus, 44 px targets, `aria-hidden` honeypot |
| 5.6 | As a reviewer, I get a confirmation after sending. | Silence creates doubt | ⬜ | Phase 2 — inline success state instead of Netlify's default page |

---

## 4. The MVP Cut

**The rule applied to every rib:** it ships in Phase 1 if it changes what the reviewer decides
inside her 60 seconds, **or** if its absence breaks trust (a dead link, a failed form, a false
claim). Everything else waits.

### Phase 1 — the MVP (shipped)

Bilingual PRD · five-section single page · four languages · dark/light theme · live dashboard
with real data and offline fallback · CV download · Netlify contact form with anti-spam ·
correct external links · Open Graph card · mobile and keyboard support.

**Definition of done used:** deployed on Netlify with a public URL, four languages complete,
dashboard showing real data, documentation in the repo, history visible in commits.

### Phase 2 — deliberately deferred

| Deferred | Why it is not in the MVP | What would bring it back |
|---|---|---|
| **Chatbot / assistant** (PRD non-goal) | It answers questions the CV and About section answer faster, and adds a failure mode a 60-second visit cannot afford | Feedback showing reviewers want to *interrogate* the profile |
| **Advanced dashboard filters, search, date ranges** (PRD non-goal) | The category selector already narrows 58 tasks; a recruiter orients, she does not query | The tracker growing past a few hundred tasks |
| **Backend / serverless** (PRD non-goal) | Nothing needs writing; the Google Sheet is the write surface | A feature that must write to the site itself |
| **Inline form confirmation (5.6)** | Netlify's default response already confirms receipt | Recruitment feedback that the flow feels unfinished |
| **Professional FR/DE translation** | v1 is AI-drafted and validated by the owner (ES native, FR C1, DE B2) — the honest level is stated on the CV | Reviewers flagging language quality |
| **Analytics** | A cookie notice costs more trust than the funnel data is worth at this scale | Wanting measured evidence of what reviewers actually open |
| **Process blog / build diary** | README, `docs/` and the commit history already tell that story | Reviewers asking for narrative rather than evidence |
| **Testimonials** | Nothing credible to show yet | A professional reference willing to be quoted |

### What the cut cost — stated honestly

Skipping analytics means the funnel is **verified manually, not measured**: every rib above was
checked by hand on desktop and at 360 px, and the contact form was proven with a real POST
(`200` for the registered form, `404` for a control name). That is deliberate: for a portfolio
reviewed once per application, a cookie banner is a net loss.

---

## 5. Decisions this map forced

1. **One page with hash sections instead of five routes.** The PRD listed five tabs; the
   journey only needed five destinations and zero page loads. The tabs survive as anchors.
2. **The dashboard stays its own self-contained page** at `/dashboard/`. It has to remain
   runnable and honest even as the portfolio changes around it.
3. **The photo was compressed from 3.59 MB to 32 KB** after measuring it: the biggest threat
   to step 1 was a slow first paint, not a missing feature.
4. **The social preview card uses a real capture**, not a stock illustration: the card must
   promise exactly what the click delivers, or the visit starts with a small disappointment.
5. **The contact note was rewritten** once the form went live — publishing "coming soon" next
   to a working form is the kind of contradiction this map exists to prevent.

---

## 6. How the map is validated

- **Walk the map as the persona**, with a 60-second timer, on a laptop and on a 360 px screen.
- **Every rib is verified against the running site**, not against the code: statuses in §3 are
  records of checks, not intentions.
- **Re-read this document at each block boundary**; a rib that moves from Phase 2 to Phase 1
  needs a reason written here, not just a commit.
