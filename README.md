# The Midnight Test

An equity check for campus AI licence decisions. Final product for BET 360 (Design Frameworks for Social Ventures), University of Waterloo, Fall 2026.

**Problem statement:** How might we design for equitable access to advanced AI learning support in Canadian universities' campus AI services for undergraduate students who cannot afford a paid AI subscription?

**Audience:** the people who buy and renew AI tools at a university (IT, teaching and learning, student government).

## What it does

1. **Be the student.** A two-minute role-play. You have 5 messages left today on the AI tutor your university provides, and a 9 AM exam on the lac operon. When they run out, you see what the university's licence report recorded: a login, and nothing about the unfinished study session.
2. **Run the check.** Twelve questions in six areas, each tied to a course concept (market failure, interdependence, Manzini and equifinality, humanity-centred design and holism, regulation and leverage points, test and refine). The result lists actions to take before renewal and carries an expiry date, because AI tools change within months.
3. **See the path.** A theory of change (strategies, short-term, interim and long-term outcomes, goal, assumptions) and the four areas of the Transition Design framework.
4. **Inclusive design.** Microsoft's three inclusive design principles applied to exclusion by cost, and three steps for taking the check to a renewal meeting.

## Run it

Open `index.html` in a browser. There is no build step, no backend and no dependencies. It uses system fonts only, so it works offline.

## How the tutor works

The tutor in step 1 is scripted: the reader picks from fixed questions and gets fixed answers, so the page works for anyone with no account. The 5-message limit is part of the role-play.

The same file also runs as a Claude artifact. There, for a viewer signed in to Claude, a text box appears and answers come from Claude through `window.claude.use("sample")` on the viewer's own account. No API key is stored anywhere. Outside that host the live code never runs.

## Code map

Everything is in `index.html`.

- `<style>`: design tokens are the CSS variables on `:root` (paper, navy, sky, ink, fonts, hard shadows), following the look of patrickmxma.com. Restyling mostly means changing those variables.
- `PROMPTS`, `RULES`: the scripted questions and the instruction given to the live tutor.
- `AREAS`: the twelve check questions, their course concepts and the action shown for each.
- `compute()`: scoring. Yes is 2, Partly is 1, No and We don't know are 0. A pass needs at least 19 of 24 and no area marked Gap (an area scoring below 2 of 4).
- `dates()`: the result expires four months after the last answer was given.

Answers to the check and the date they were given are kept in `localStorage` only. "Clear answers and start again" removes them.

## Publishing

Hosted with GitHub Pages from the `main` branch, root folder. Pushing to `main` updates the site.
