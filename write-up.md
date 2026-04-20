# Write-Up: Design Rationale — The Daily Reflection Tree

## Why These Questions

The central design challenge was this: how do you ask someone who's tired and depleted at the end of a workday to be honest about their psychological state — without them feeling judged, surveyed, or lectured?

Every question in this tree was designed around one principle: **the question itself should do the work, not the label it's trying to surface.**

### Axis 1 — Locus of Control

The opening question ("If today were a weather report...") is not arbitrary warmth. It does two things at once: it lowers guard by using a metaphor (less threatening than "how did you feel?"), and it immediately signals which emotional register the person is in. A person who says "stormy" is in a very different place than someone who says "sunny." The branching off this answer ensures the follow-up questions meet them where they are, not where the rubric wants them to be.

The hardest design decision on Axis 1 was the "external locus" branch. People who feel things happened *to* them don't respond well to questions that presuppose agency they don't feel. So the question "Can you find one moment of choice today?" is intentionally humble — it acknowledges the hard day, then asks for *one small thing*, not a full reframe. The option "I genuinely can't identify a moment like that today" is included deliberately. A tree that doesn't let you say "no" is a trap, not a reflection.

### Axis 2 — Orientation (Contribution vs Entitlement)

The key psychological insight from Campbell et al. (2004) is that entitlement is **invisible to the person holding it**. Nobody thinks of themselves as entitled. So direct questions ("did you feel entitled today?") produce defensive noise, not useful signal.

The approach here is oblique: ask where the *energy went*, not what the *motivation was*. "Into managing how I was being perceived" and "Into figuring out what I was owed" are phrased in neutral, recognizable language — the person can select them without feeling accused. The branching then gently probes whether generosity was present, and what it felt like.

The reflection nodes on this axis avoid the word "entitlement" entirely. "The ledger was nearby" is a more honest and less shaming way to name the same thing.

### Axis 3 — Radius of Concern

Maslow's later work on self-transcendence (1969) argues that mature human functioning involves orienting outward — not as self-sacrifice, but as the natural trajectory of a person who has stopped fighting themselves. The Axis 3 questions try to surface this without pushing it.

The opening question ("who's in the frame?") is deliberately visual. It doesn't ask "did you think about others?" — it asks the person to *replay* the day's key moment and notice who appears. This is closer to how memory actually works, and it's harder to game.

The progression of options (self → dyad → team → downstream user) mirrors Batson's (2011) framework for perspective-taking: from egocentric to sociocentric to allocentric. The tree branches differently depending on where the person lands, and asks a follow-up that probes the *quality* of that awareness — was it active or passive? Did it shape behavior, or just exist in the background?

---

## How I Designed the Branching

The branching logic follows a simple rule: **route the person to a question that is honest for where they are, not corrective of it**.

Someone on the "external locus" path doesn't get asked "what did you do well?" They get asked "somewhere in there, you made a call — what was it?" The goal is not to push them toward internal attribution, but to help them *find evidence that is already there*. The tree is a search, not a nudge.

The signal system (axis1:internal, axis1:external, etc.) tallies across multiple questions before a routing decision is made. This prevents one moment of pessimism from defining the whole axis. A person can say "I got lucky" on one question and "I adapted when things shifted" on another, and the dominant signal still reflects the fuller picture.

**Trade-offs made:**
- Depth vs. length: 3+ questions per axis creates a real conversation, but risks fatigue. The bridge nodes ("Now let's shift...") are designed to create a sense of transition and rest, signaling the person that they've moved through something.
- Honesty vs. comfort: several "unflattering" options are included (e.g., "I waited for someone to fix it", "into figuring out what I was owed"). This is intentional. A reflection tool where all paths feel equally good is useless. The goal is not shame — it's *recognition*.
- Interpolation: reflection nodes use the person's earlier answers ({A1_OPEN.answer}, etc.) to make the reflection feel personal, not generic. "You said today felt like 'stormy'" is more arresting than "You had a hard day."

---

## Psychological Sources

| Source | How it informed the tree |
|---|---|
| Rotter, J.B. (1954). *Locus of Control* | Core framework for Axis 1; internal vs. external attribution underpins all branching on that axis |
| Dweck, C. (2006). *Mindset* | Growth mindset framing — questions avoid fixed-trait language ("you are someone who..."), focusing on behavior and choice instead |
| Campbell, W.K. et al. (2004). *Psychological Entitlement* | Entitlement is invisible to its holder; oblique framing on Axis 2 follows from this |
| Organ, D.W. (1988). *Organizational Citizenship Behavior* | "Giving without being asked" as the positive pole of Axis 2 |
| Maslow, A. (1969). *The Farther Reaches of Human Nature* | Self-transcendence as the mature orientation; Axis 3 progression mirrors his hierarchy's upper levels |
| Batson, C.D. (2011). *Altruism in Humans* | Perspective-taking as a cognitive act, not an emotional state; Axis 3 questions ask *who is in the frame*, not *do you care* |

---

## What I'd Improve With More Time

1. **More nuanced signal weighting.** Right now, each signal tally is unweighted (every question counts equally). In practice, some questions are more diagnostic than others. A more refined tree would weight earlier questions less (people are still warming up) and later questions more.

2. **Axis cross-referencing in reflections.** The summary node references all three axes, but the individual reflection nodes don't connect across them. A stronger tree would have reflection nodes that say things like: "You said you felt foggy today (Axis 1) — and you also said your energy went into managing perceptions (Axis 2). Those tend to travel together." That cross-axis insight is where the real psychology lives.

3. **A "carry-forward" question.** The current tree looks backward only. A final question like "What's one thing you'd do differently tomorrow?" would close the loop and convert reflection into intention — which is where behavior actually changes.

4. **Testing against real personas.** The question options were designed to be mutually exclusive and exhaustive, but that's hard to verify without running the tree past 20-30 real employees at different seniority levels, in different industries, on different kinds of days. Edge cases (e.g., a day where nothing happened, a remote worker with no team interactions) would reveal gaps quickly.
