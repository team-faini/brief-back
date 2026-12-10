# Build log: Brief Back (M2 · The brief nobody understood)

**App:** https://team-faini.github.io/brief-back/
**Repository:** https://github.com/team-faini/brief-back

## First prompt
"what about this M2 · The brief nobody understood. Every campaign starts from a brief: a short document that says what the campaign must achieve. Brand managers think their briefs are clear, agencies do not. Work is redone, deadlines slip and money is wasted. → How might we help a team agree, before work starts, what a campaign must achieve and how its success will be measured? Theory: Planning: goals → plan → control · SMART goals · Value Proposition Canvas: the agency as the customer of the brief"

## Three biggest changes
1. **A working concept instead of an idea list.** We chose "Brief Back", a mirror test: the brand writes the brief and its real intent (hidden), the agency answers the same 12 questions from the brief alone, and the app compares them (clarity score, gap table, 15-minute agenda, lock, control).
2. **From finding the problem to fixing it.** We added a rewritten SMART brief built from the agreed values, a re-check link that shows Before → After (demo: 9% → 100%), and an estimate of what the misunderstanding would cost (rework rounds, € and weeks).
3. **Design.** We went from a plain first version to a colourful one, then to a calmer professional design with line icons, our own logo (B monogram) and the "brief back" wordmark.

## What the AI got wrong and how we fixed it
- **The first concept contradicted itself.** The AI said the agency answers "without seeing the original", but the agency has to read the brief to answer. Fix: the agency sees the brief text, and only the brand's intent answers stay hidden.
- **Publishing plan didn't fit our setup.** The AI planned Vercel, but GitHub's "New repository" page stayed blank in our older Safari. Fix: we created the repository in the browser inside the Claude desktop app and published with GitHub Pages instead.
- **An update was almost built on an old copy of the file.** When applying the professional design, the AI's first attempt used a cached, outdated version of index.html. Fix: it checked a fingerprint (hash) of the file before uploading, caught the mismatch and rebuilt the update from the correct version.

## The course model inside our app and where the user sees it
- **Planning: goals → plan → control:** the 5-step bar at the top (Goals → Read-back → Gaps → Lock → Control). Goals = the brand's brief; plan = the agency's read-back (what it would plan against), shown in the mirror table; control = step 5 (real KPI vs agreed target) and the Before → After re-check.
- **SMART goals:** live S-M-A-R-T lights and tips on the brand screen and again on the result; vague words in the brief are flagged; the rewritten brief is SMART.
- **Value Proposition Canvas (the agency as the customer of the brief):** the agency ticks its pains and gains on its screen; the result shows customer jobs, pains, gains, pain relievers and a brief–agency fit %.
- Every theory box is labelled "Course model", and the "Course models" button (top right) explains all three.
