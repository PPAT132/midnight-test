# The Midnight Test

An equity check for campus AI licence decisions. Final product for BET 360 (Design Frameworks for Social Ventures), University of Waterloo, Fall 2026.

**Problem statement:** How might we design for equitable access to advanced AI learning support in Canadian universities' campus AI services for undergraduate students who cannot afford a paid AI subscription?

**Audience:** the people who buy and renew AI tools at a university (IT, teaching and learning, student government).

## What it does

1. **Be the student.** A two-minute role-play. You have 5 free messages left to study the lac operon before a 9 AM exam. When they run out, you see what the university's licence report recorded: a login, and nothing about the unfinished study session.
2. **Run the check.** Twelve questions in six areas, each tied to a course concept (market failure, interdependence, Manzini and equifinality, humanity-centred design and holism, regulation and leverage points, test and refine). The result lists actions to take before renewal and carries an expiry date, because AI tools change within months.
3. **See the path.** The theory of change and the four areas of the Transition Design framework.
4. **Who it is built around.** Microsoft's three inclusive design principles applied to exclusion by cost.

## Run it

Open `index.html` in a browser. There is no build step, no backend and no dependencies. It uses system fonts only, so it works offline.

## How the tutor works

The tutor in step 1 has two modes, chosen automatically.

| Mode | When | What happens |
|---|---|---|
| Live | The page is opened as a Claude artifact by someone signed in to Claude | Free typing. Answers come from Claude through `window.claude.use("sample")`, on the viewer's own account. No API key is stored anywhere. |
| Scripted | Everywhere else, including this file opened locally | Fixed questions with fixed answers. |

The 5-message limit is part of the role-play in both modes.

## Code map

Everything is in `index.html`.

- `<style>`: design tokens are the CSS variables on `:root` (paper, navy, sky, ink, fonts, hard shadows), following the look of patrickmxma.com. Step 1 is a dark navy band (`.night`) on purpose. Restyling mostly means changing those variables.
- `PROMPTS`, `RULES`: the scripted questions and the instruction given to the live tutor.
- `AREAS`: the twelve check questions, their course concepts and the action shown for each.
- `compute()`: scoring. Yes is 2, Partly is 1, No and We don't know are 0. Pass needs 19 of 24 with no area below 2.

Answers to the check are kept in `localStorage` only.

## Publishing

The hosted version is a Claude artifact. That copy is the same file without the outer `<!doctype>`, `<html>`, `<head>` and `<body>` tags, which the artifact host adds itself.
