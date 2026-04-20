# Reflection Tree — Visual Diagram (Mermaid)

```mermaid
flowchart TD
    START([START\nGood evening...]) --> A1_OPEN

    subgraph AXIS1["🧭 AXIS 1: Locus — Victim vs Victor"]
        A1_OPEN[Q: Weather report for today?\nSunny / Cloudy / Stormy / Foggy]
        A1_D1{Decision:\nPositive or Negative day?}
        A1_Q1_HIGH[Q: When things went well,\nwhat made it happen?]
        A1_Q1_LOW[Q: When things got hard,\nwhat was your first instinct?]
        A1_D2_HIGH{Decision}
        A1_D2_LOW{Decision}
        A1_Q2_INTERNAL[Q: One deliberate call you made today?]
        A1_Q2_MIXED[Q: You had luck/people help — but\nyou also made a call. Which fits?]
        A1_Q2_EXTERNAL[Q: Even on hardest days, one\nsmall moment of choice?]
        A1_D3{Decision:\nDominant axis1 signal?}
        A1_R_INTERNAL[REFLECT: You see your hand in today.]
        A1_R_MIXED[REFLECT: You moved between ownership\nand circumstance.]
        A1_R_EXTERNAL[REFLECT: A hard day pulls attention\noutward — but you made a call.]
    end

    A1_OPEN --> A1_D1
    A1_D1 -->|Sunny/Cloudy| A1_Q1_HIGH
    A1_D1 -->|Stormy/Foggy| A1_Q1_LOW
    A1_Q1_HIGH --> A1_D2_HIGH
    A1_D2_HIGH -->|Prepared/Adapted| A1_Q2_INTERNAL
    A1_D2_HIGH -->|Lucky/People| A1_Q2_MIXED
    A1_Q1_LOW --> A1_D2_LOW
    A1_D2_LOW -->|Control/Push through| A1_Q2_INTERNAL
    A1_D2_LOW -->|Frustrated/Waited| A1_Q2_EXTERNAL
    A1_Q2_INTERNAL --> A1_D3
    A1_Q2_MIXED --> A1_D3
    A1_Q2_EXTERNAL --> A1_D3
    A1_D3 -->|internal ≥ 2| A1_R_INTERNAL
    A1_D3 -->|internal = 1| A1_R_MIXED
    A1_D3 -->|external ≥ 2| A1_R_EXTERNAL

    A1_R_INTERNAL --> BRIDGE_1_2
    A1_R_MIXED --> BRIDGE_1_2
    A1_R_EXTERNAL --> BRIDGE_1_2

    BRIDGE_1_2([BRIDGE:\nNow let's look at what you gave.])

    subgraph AXIS2["🤝 AXIS 2: Orientation — Contribution vs Entitlement"]
        A2_OPEN[Q: Where did most of your\nenergy go today?]
        A2_D1{Decision:\nContribution or Entitlement leaning?}
        A2_Q1_CONTRIBUTION[Q: Did you give without\nexpecting something back?]
        A2_Q1_ENTITLEMENT[Q: Was there a moment you\ngave without that calculation?]
        A2_D2_CONT{Decision}
        A2_D2_ENT{Decision}
        A2_Q2_HIGH[Q: How did it feel after\nyou gave that effort?]
        A2_Q2_LOW[Q: Was there a cost to\nkeeping score today?]
        A2_D3{Decision:\nDominant axis2 signal?}
        A2_R_CONTRIBUTION[REFLECT: You gave genuinely today.]
        A2_R_MIXED[REFLECT: Real generosity — and\nmoments where the math crept in.]
        A2_R_ENTITLEMENT[REFLECT: Attention went to what\nyou were or weren't getting.]
    end

    BRIDGE_1_2 --> A2_OPEN
    A2_OPEN --> A2_D1
    A2_D1 -->|Work/People| A2_Q1_CONTRIBUTION
    A2_D1 -->|Perception/Owed| A2_Q1_ENTITLEMENT
    A2_Q1_CONTRIBUTION --> A2_D2_CONT
    A2_D2_CONT -->|Helped/Patient| A2_Q2_HIGH
    A2_D2_CONT -->|Kept score/Own work| A2_Q2_LOW
    A2_Q1_ENTITLEMENT --> A2_D2_ENT
    A2_D2_ENT -->|Helped anyway| A2_Q2_HIGH
    A2_D2_ENT -->|Resentment/Nothing left| A2_Q2_LOW
    A2_Q2_HIGH --> A2_D3
    A2_Q2_LOW --> A2_D3
    A2_D3 -->|contribution ≥ 2| A2_R_CONTRIBUTION
    A2_D3 -->|contribution = 1| A2_R_MIXED
    A2_D3 -->|entitlement ≥ 2| A2_R_ENTITLEMENT

    A2_R_CONTRIBUTION --> BRIDGE_2_3
    A2_R_MIXED --> BRIDGE_2_3
    A2_R_ENTITLEMENT --> BRIDGE_2_3

    BRIDGE_2_3([BRIDGE:\nWho was in your view today?])

    subgraph AXIS3["🌍 AXIS 3: Radius — Self-Centric vs Altrocentric"]
        A3_OPEN[Q: In today's biggest moment —\nwho's in the frame?]
        A3_D1{Decision:\nRadius of concern?}
        A3_Q1_SELF[Q: Was anyone else\naffected by that moment?]
        A3_Q1_DYAD[Q: Did you focus on what you\nneeded or what they needed?]
        A3_Q1_WIDE[Q: When did that wider\nawareness show up?]
        A3_D2_SELF{Decision}
        A3_D2_DYAD{Decision}
        A3_D2_WIDE{Decision}
        A3_Q2_EXPANDING[Q: How did that wider awareness\nchange how you showed up?]
        A3_Q2_NARROW[Q: Someone in today's story whose\nperspective you haven't considered?]
        A3_D3{Decision:\nDominant axis3 signal?}
        A3_R_ALTROCENTRIC[REFLECT: Today you held more\nthan yourself in mind.]
        A3_R_MIXED[REFLECT: You moved between\nyour view and theirs.]
        A3_R_SELF[REFLECT: Today you were mostly\nin your own frame.]
    end

    BRIDGE_2_3 --> A3_OPEN
    A3_OPEN --> A3_D1
    A3_D1 -->|Just me| A3_Q1_SELF
    A3_D1 -->|One person| A3_Q1_DYAD
    A3_D1 -->|Team/User| A3_Q1_WIDE
    A3_Q1_SELF --> A3_D2_SELF
    A3_D2_SELF -->|Others affected| A3_Q2_EXPANDING
    A3_D2_SELF -->|Isolated/Unsure| A3_Q2_NARROW
    A3_Q1_DYAD --> A3_D2_DYAD
    A3_D2_DYAD -->|What they needed/Exchange| A3_Q2_EXPANDING
    A3_D2_DYAD -->|What I needed/Managing| A3_Q2_NARROW
    A3_Q1_WIDE --> A3_D2_WIDE
    A3_D2_WIDE -->|Before/During| A3_Q2_EXPANDING
    A3_D2_WIDE -->|After/Background| A3_Q2_NARROW
    A3_Q2_EXPANDING --> A3_D3
    A3_Q2_NARROW --> A3_D3
    A3_D3 -->|altrocentric ≥ 2| A3_R_ALTROCENTRIC
    A3_D3 -->|altrocentric = 1| A3_R_MIXED
    A3_D3 -->|self ≥ 2| A3_R_SELF

    A3_R_ALTROCENTRIC --> SUMMARY
    A3_R_MIXED --> SUMMARY
    A3_R_SELF --> SUMMARY

    SUMMARY[SUMMARY:\nToday you leaned axis1.dominant on agency,\naxis2.dominant on contribution,\naxis3.dominant on radius.]
    SUMMARY --> END([END:\nSee you tomorrow.])
```

## Node Count Summary

| Type | Count |
|---|---|
| start | 1 |
| question | 15 |
| decision | 11 |
| reflection | 9 |
| bridge | 2 |
| summary | 1 |
| end | 1 |
| **Total** | **40** |

## All Possible Paths

The tree has **3 axes × 3 possible reflection outcomes = up to 27 distinct summary combinations**, with branching within each axis creating dozens of unique conversation paths. Every path is fully deterministic — the same answers always produce the same conversation.
