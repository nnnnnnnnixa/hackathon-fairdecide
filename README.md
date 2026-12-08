# FairDecide ⚖️

**Big team decisions, made fairly, across countries and time zones.**

| | |
|---|---|
| **App name** | FairDecide |
| **Problem area** | Working across cultures. Challenge **I2 · One team, five countries, no decisions** |
| **User** | An international student start-up team (5 people, 5 countries) that works remotely |
| **Problem** | Big decisions happen in a group chat: messages are misread, the loudest voice wins, quiet members are not heard, and disagreement turns into conflict. |
| **Tools used** | Claude (AI coding assistant), GitHub, GitHub Pages |
| **Live link** | https://nnnnnnnnixa.github.io/hackathon-fairdecide/ |

## Evidence

- 42% of employees who collaborate across countries name **language barriers** as a top challenge, and 44% name **volatile work hours** (time zones). Source: [Capterra Collaboration and Productivity Survey, 2024](https://www.capterra.com/resources/global-team-collaboration/).
- Interview: _add our quote, the job and age range, and one sentence on the problem it shows_.

## What the app does

1. **What kind of decision is this?** Routine decisions get a rule. New, big decisions get the full process.
2. **How sure are we?** Certainty, risk or uncertainty. This changes the final output: a final decision, a decision with plan B, or a trial decision.
3. **Set up the decision matrix:** options, criteria and weights, the chance of success for each option, and anything already spent.
4. **Secret scoring:** one link for the whole team, so people vote in any time zone and send back a vote code. Or pass one phone around. No names are saved.
5. **Results and warnings:** a weighted decision matrix, expected value, a **groupthink** alert, **devil's advocate** questions (plus an optional AI devil's advocate) and a **sunk-cost / escalation** alert.
6. **Decision card:** one short message in simple English that says what we decided, why, who does what and by when.

**Team room:** a discussion space that shows who has **not been heard yet** and warns when **one person writes more than 40%** of the messages.

## Course theory inside the app

| Course model | Where the user sees it |
|---|---|
| Programmed vs nonprogrammed decisions | Step 1: the app routes the decision, and a routine one gets "use your rule" |
| Certainty, risk, uncertainty | Step 2: the choice changes the ranking (expected value) and the type of decision card |
| Decision matrix, expected value | Steps 3 and 5: weighted criteria, the ranking, the table and the donut chart |
| Group decisions: groupthink, devil's advocate | Step 4 secret scoring; step 5 groupthink alert and devil's advocate questions; team room alerts |
| Escalation of commitment | Step 3 sunk-cost question; step 5 sunk-cost alert |

Every screen has 📘 chips that explain the model in one sentence.

## How to run it

It is a single file, `index.html`, with no build step and no keys. Open it in a browser, or use the live link.
Data is example data only and stays in the browser (localStorage).
