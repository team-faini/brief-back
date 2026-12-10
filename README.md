# Brief Back 🔁: the mirror test for campaign briefs

**Hackathon challenge:** M2 · The brief nobody understood

> How might we help a team agree, before work starts, what a campaign must achieve and how its success will be measured?

## The problem
Brand managers think their briefs are clear. Agencies don't. Work gets redone, deadlines slip and money is wasted, because nobody checks *before* work starts that both sides understood the same thing.

## The solution
Brief Back is a mirror test:

1. **Goals:** the brand writes the brief and privately answers 12 intent questions (goal, audience, KPI, target, deadline, budget, message…). A live SMART check and a vague-word detector show how strong the brief is.
2. **Read-back:** the agency gets a link with the brief text only and answers the same 12 questions.
3. **Gaps:** the app compares the answers and shows a **clarity score**, a **mirror table** (match / close / misread / missing), the agency's pains and gains, and a **15-minute alignment call agenda** built from the gaps only.
4. **Lock:** both sides set the agreed values and sign one locked brief.
5. **Control:** during the campaign, enter the real KPI value and see whether you're on track.

## Course model inside the app
| Model | Where the user sees it |
|---|---|
| **Planning: goals → plan → control** | 5-step bar at the top; mirror table (what the agency would plan against); lock step; control check in step 5 |
| **SMART goals** | S-M-A-R-T lights + tips on the brand screen and on the result; vague-word check on the brief text |
| **Value Proposition Canvas: the agency as the customer of the brief** | Pains & gains checklist on the agency screen; canvas with pain relievers and a fit % on the result |

The **ⓘ Theory** button (top right) explains all three in the app.

## How to use
- Open the app → **"I'm the brand"**, write a brief (or tap *Fill with an example*), create the agency link and send it.
- Or try **"Play the agency"** / **"See a finished demo result"** on one phone.

## Tech
One static `index.html` (HTML, CSS, vanilla JavaScript). No backend, no accounts, no keys: all data travels inside the link (`#agency=` / `#result=`). Hosted on Vercel from this GitHub repository.
