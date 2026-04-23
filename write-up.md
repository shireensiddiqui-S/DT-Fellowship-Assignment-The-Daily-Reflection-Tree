# Design Write-Up: The Daily Reflection Tree

## Why These Questions

The core design challenge was avoiding survey-mode — the feeling that you're filling out a form rather than being heard. Every question had to earn its place by doing two things at once: surfacing a signal for the tree's routing, and making the employee *actually pause*.

**On Axis 1 (Locus):** I split the opening into two branches based on the employee's one-word day descriptor. Someone who said "Productive" needs a different question than someone who said "Draining" — not because one deserves better treatment, but because the route to recognizing agency looks different from different starting points. The "agency high" path asks *what made it happen*, gently probing attribution style. The "agency low" path asks *what was your first instinct*, which is softer and more honest — first instincts reveal locus of control more reliably than deliberate retrospection, because they're harder to perform.

The second question on each branch asks about a specific moment of choice. This is grounded in Rotter's observation that locus of control is most visible in the interpretation of events, not the events themselves. By asking "what did you actually do?" or "what call did you make?", the tree pulls the employee into concrete memory rather than abstract self-assessment. Concrete memories are harder to distort.

**On Axis 2 (Orientation):** The hardest problem here is that entitlement is invisible to the person who has it. Campbell et al. (2004) found that entitled individuals consistently overestimate their relative contribution — not out of malice, but because the internal accounting is genuinely skewed. A direct question ("do you feel entitled?") would be worse than useless.

The approach I took: ask about a *moment*, not a trait. "Think about one interaction you had today" grounds the question in specificity, which bypasses the self-protective reflex. The options are written to be equally plausible — someone can pick "I felt my effort wasn't noticed" without shame, because it's a real and common experience. But the follow-up question then asks *what's under that*, which is where the honesty lands.

**On Axis 3 (Radius):** Maslow's 1969 paper on self-transcendence (often omitted from the standard pyramid) argues that the highest-functioning humans orient toward something beyond personal fulfillment. Batson's (2011) work on perspective-taking distinguishes between imagining how *you'd* feel in someone's situation (which tends to increase personal distress) vs imagining how *they* feel (which produces empathic understanding). I wanted the Axis 3 questions to probe the latter.

"Who came to mind?" is the most important question in the tree. Its answer — just me, my team, a specific person, or the wider purpose — maps almost perfectly to Maslow's hierarchy of transcendence. The follow-up questions then probe the *quality* of that relationship: was it instrumental (I needed to understand them to do my job) or genuinely other-directed (I was moved by what they were dealing with)?

---

## Branching Design and Trade-offs

**The opening word as a routing anchor:** Using a single-word day descriptor as the first branch was a deliberate choice over asking a more precise question upfront. The blunt single word "Draining" carries emotional signal that a more precise question ("rate your day 1–5") destroys. It also avoids anchoring the employee in analytical mode — the tree should feel like a conversation, and conversations start with feelings.

**Two-question depth per axis:** Each axis uses two questions before a reflection, rather than one. This was a considered trade-off against session length. A single question per axis would be faster but would too easily allow someone to pick an option that *sounds* good without genuine self-examination. The second question is always more specific than the first — it asks for an example, a motivation, or a mechanism — which creates a mild friction that serves the reflection. The cost is ~3 additional minutes. I believe it's worth it.

**Signal tallying over single-answer routing:** The tree routes based on accumulated axis signals, not the most recent answer. This means a question that shows internal locus partially offsets an earlier external locus answer. This models the psychological reality better — a person isn't fully victor or fully victim; they lean. The summary reflects that lean, not a binary verdict.

**Reflections that don't moralize:** Every reflection was written with a specific rule: it cannot tell the employee what they *should* have done. The internal-locus reflection doesn't say "great job staying in control." The entitlement reflection doesn't say "you should give more." Each reflection offers a *frame* — a way of seeing what already happened — and then gets out of the way. The employee draws their own conclusion. This follows motivational interviewing principles: insights that people arrive at themselves are stickier than insights they're handed.

---

## Psychological Sources

- **Julian Rotter (1954)** — Locus of Control. The original IE Scale framing. Internal locus correlates with persistence, better outcomes under stress, and higher job satisfaction.
- **Carol Dweck (2006)** — Growth vs Fixed Mindset. Used to inform the framing of failure moments in Axis 1 — a growth-oriented question asks "what did you try?" rather than "what went wrong?"
- **Campbell, Bonacci, Shelton, Exline & Bushman (2004)** — Psychological Entitlement Scale. The finding that entitlement operates below conscious awareness shaped the indirect approach in Axis 2.
- **Dennis Organ (1988)** — Organizational Citizenship Behavior. The taxonomy of discretionary effort (helping, courtesy, conscientiousness) shaped the options in A2_OPEN.
- **Abraham Maslow (1969)** — "The Farther Reaches of Human Nature." The argument that self-transcendence sits above self-actualization shaped the Axis 3 progression from narrow to wide radius.
- **C. Daniel Batson (2011)** — "Altruism in Humans." The distinction between self-focused and other-focused perspective-taking shaped A3_Q_OTHER's options.

---

## What I'd Improve With More Time

**Longitudinal signals.** The tree currently has no memory of previous sessions. With persistent state, Axis 2's questions could adapt based on patterns — someone who has shown consistent entitlement signals over five sessions gets a different second question than someone for whom it's a one-off rough day. This would make the tool genuinely developmental rather than just reflective.

**Micro-personalization without LLM.** The `{A0_OPEN}` interpolation in the questions is effective but thin. With more time, I'd build a larger interpolation library — 15–20 response fragments per option per question — that the tree selects from deterministically. Same routing logic, much richer language.

**A "hard day" escape hatch.** If someone says today was "Draining" and then confirms they're running on empty across two axes — the tree should have a short path that acknowledges the ceiling and closes gracefully rather than running the full sequence. Exhausted people deserve a shorter, warmer exit.

**Testing with real personas.** I used LLMs to roleplay five employee archetypes during design (the high-performer with attribution bias, the cynical veteran, the anxious new joiner, the overtly entitled manager, the quietly altrocentric IC). But the best test would be 10 real human walkthroughs with retrospective interviews. The questions I'd most want to pressure-test: are options B and C on A1_Q_CHOICE_EXT distinguishable to a tired person? Is A2_Q_ENTITLE's phrasing too soft to surface genuine entitlement?
