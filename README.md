# Book Prioritization Simulator

An interactive simulator of how a Customer Success Manager decides where to spend the week across a book of business. Twelve fictional accounts, each with live signals. Adjust five weighting sliders and watch the worklist re-rank in real time, with the reasoning shown for every rank.

**The pitch:** "Twelve accounts. One week. Here's how I decide who gets my time: move the sliders and argue with me."

The judgment is the product. There is no AI in this demo; it makes a prioritization method visible and playable.

> All accounts, names, and figures are fictional sample data. This is Demo 2 of 4 in a live-demo suite, and it shares its design system with [Demo 1](https://jermainebuilds.github.io/account-intelligence-layer/).

## Run it

- **Live:** https://jermainebuilds.github.io/book-prioritization-simulator/
- **Locally:** open `index.html` in a browser. There is no build step, no backend, no API keys, and no network calls.

## The prioritization model

Each account carries: ARR, health score (0-100), usage trend (%), days since last meaningful engagement, days to renewal, and 0-2 risk flags.

Five signals are normalized to 0-1:

| Slider | Signal (0 = no pull, 1 = maximum pull) |
|---|---|
| Health risk | Lower health scores. Health 40 or below is 1. |
| Renewal proximity | Sooner renewals. 30 days or fewer is 1; 300 days or more is 0. |
| Usage decline | Falling usage. A 20% drop or worse is 1; rising usage is 0. |
| Engagement silence | Days since a meaningful touch. 57 days or more is 1; a week or less is 0. |
| Revenue weight | ARR. $1.5M or more is 1. |

**Score** = the weighted average of the five signals using the slider weights (0-10 each), scaled to 0-100.

**Tiers** come from the score distribution, not fixed ranks. Scores are scaled between the highest and lowest in the current ranking: the top third of that range is *Act this week*, the bottom quarter is *Nurture on autopilot*, and the rest is *Watch*. If every score is equal, everything is Watch.

**Strategies** (presets) set the sliders to a stance: *Renewal Defense*, *Growth Mode*, and *Balanced Book* (the default).

### Why "Why this rank" matters

Every row names the one or two factors contributing most to its score, in plain language (for example, "Renewal in 58 days + usage down 18%"). A ranking you cannot interrogate is a ranking people stop trusting. Explainability is what lets a CSM, a manager, or a skeptical visitor disagree with the list on specifics instead of on faith.

### Built-in tension cases

- High-ARR account, falling usage, renewal inside 60 days.
- Small account with a new champion and rising usage (a growth sleeper; the list flags it but cannot rank on upside it has no signal for).
- Healthy enterprise account that needs a cadence rather than extra time; it sinks under Renewal Defense.
- Mid-size account whose champion went silent for 45+ days.
- Account with great engagement but poor product usage: busy, not successful.

## How it would run automated

1. **Nightly:** pull signals from the CRM and product analytics.
2. **Score:** apply the CSM's saved weights.
3. **Every Monday:** deliver the ranked worklist, with reasons, to the CSM's inbox.
4. **Human in the loop:** a CSM reviews the list and approves any outreach. Nothing is sent automatically.

## Transparency

The workflow was designed by Jermaine Frazier-Collins and built with Claude, as an example of AI-assisted building. The ranking runs entirely in the browser on hard-coded fictional data.

## Notes

- Static HTML, CSS, and vanilla JavaScript in a single file.
- Sliders are native range inputs with labels and values, fully keyboard operable. Rows re-order with a short animation that respects `prefers-reduced-motion`.
- Panels collapse and expand, and a progress rail on the right tracks scroll position.
