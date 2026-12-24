# Product Teardowns

Product analytics case studies of two consumer apps. Each teardown covers the user journey, a north-star metric, three product problems, prioritised fixes with success metrics, and a test plan.

## Teardowns

| App | Key metric | Main problem | Top fix | Document |
|---|---|---|---|---|
| Swiggy (food checkout) | Checkout completion rate | Multi-restaurant cart may confuse users at checkout | Per-restaurant breakdown before payment | [PDF](./swiggy/Swiggy_Product_Teardown.pdf) |
| Duolingo (language learning) | Weekly Learning-Qualified Active Learners (W-LQAL) | Streaks and XP measure activity more easily than learning | Learning recap with spaced review | [PDF](./duolingo/Duolingo_Product_Teardown_Case_Study.pdf) |

## What the two have in common

Both teardowns treat engagement as necessary but not sufficient. Swiggy's checkout is measured by completed purchases, while Duolingo's is measured by learning that lasts beyond the session. In each case, the proposed fix protects the real outcome against a metric that is easier to move.

## Method

- Built from public product information, company-reported figures and secondary reporting. No internal data was used.
- Every problem is a hypothesis to validate with funnel data, usability tests or user interviews.
- Impact estimates are judgement-based, not measured results.

## Structure

```
product-teardowns/
├── swiggy/
│   └── Swiggy_Product_Teardown.pdf
└── duolingo/
    └── Duolingo_Product_Teardown_Case_Study.pdf
```

## Author

Anushka Bansode · [LinkedIn](https://www.linkedin.com/in/anushka-bansode-0b3666280) · [Portfolio](https://anushkabansode09.github.io) · [GitHub](https://github.com/Anushkabansode09)
# Duolingo Product Teardown

A desk-research case study of Duolingo's core language-learning journey.

📄 **[Read the full case study (PDF)](./Duolingo_Product_Teardown_Case_Study.pdf)**

**Question:** How might Duolingo help more learners build a durable learning habit, not just complete another lesson?

## Summary

- **Scope:** discover → onboard → learn → reinforce → return/monetise
- **Proposed north-star metric:** Weekly Learning-Qualified Active Learners (W-LQAL), defined as learners who complete at least 3 meaningful sessions across 2 or more days and show improvement on a delayed-recall check. This is a proposed metric, not one Duolingo reports.
- **Supporting metrics:** activation, DAU/MAU, D1/D7/D30 retention, delayed-recall accuracy, and free-session interruption rate

## Problems identified

1. **Progress is measured as activity.** Streaks, XP, and quests show habit, but not whether learners retain material.
2. **Free-tier friction may interrupt learning.** Ads and the hearts system may disrupt a free learner's session.
3. **Streak pressure may not fit every routine.** Daily streaks can feel punitive for busy, ill, or travelling learners.

## Prioritised fixes

| Priority | Fix | Primary success metric |
|---|---|---|
| 1 (High) | Learning recap with spaced review | +5% relative lift in 7-day delayed-recall accuracy vs. control |
| 2 (High) | Clearer hearts recovery path that does not interrupt a lesson mid-flow | −10% relative reduction in free-session abandonment after a hearts limit |
| 3 (Medium) | Flexible weekly learning goals and a restart plan after a missed day | +3 percentage points in D30 retention for users choosing flexible goals |

## Experiment plan

- **Hypothesis:** showing learners what they retained and what to review next improves learning quality without reducing engagement.
- **Test:** randomly assign eligible active learners to control or to the learning recap, run for 2 to 4 weeks, then allow 7 days for delayed-recall measurement.
- **Ship decision:** only if the primary metric improves and guardrails hold. If recall improves but completion falls, simplify the recap and retest.

## Limitations

- Desk research only, not a usability study. Public company metrics are historical and aggregated.
- Problem statements and target lifts are hypotheses, not measured outcomes.

## Sources

1. [Duolingo FY2025 shareholder letter / SEC filing](https://investors.duolingo.com)
2. [Duolingo Help Center: What is a streak?](https://support.duolingo.com)
3. [Google Play editorial: Gamify your learning with Duolingo](https://play.google.com/store)
4. [Duolingo 2026 Year in Review](https://blog.duolingo.com)
5. [WIRED: Duolingo Went "AI First." Some Power Users Are Rage-Quitting](https://www.wired.com)

*Source links above are domain-level. Replace them with the exact article URLs before publishing.*
