# Build log: FairDecide

**Team:** Team Apex · Builder - Adrijus, Nika · Product lead - Daria · Researcher - Kaja · Tester and video lead - Muhammad, Yakov
**Challenge:** I2 · One team, five countries, no decisions
**App link:** https://nnnnnnnnixa.github.io/hackathon-fairdecide/
**GitHub repository:** https://github.com/nnnnnnnnixa/hackathon-fairdecide

## First prompt (copied exactly)

> Делай. Сделай ещё агента который будет тебя проверять чтобы не было никаких ошибок.

Context in the same chat: our agreed idea, "FairDecide: everyone votes anonymously, an AI devil's advocate points out risks, the decision matrix combines the scores and shows the best option, and the app writes a short decision card for the whole team."

## Biggest changes we asked the AI for

1. **Redesign:** we sent two reference designs and asked for their warm glass UI/UX (no photos), a **light/dark mode** switch and a **group chat** to discuss the decision.
2. **Testing:** we asked for extra AI reviewer agents to check the UX/UI design, the code quality and the full end-to-end flow.
3. **Simpler and richer:** we asked for a clearer step-by-step flow for normal users (question → ideas → what matters → how sure → vote), smooth animations, and **public and private team rooms** with search, where the organiser approves who joins a private room.
4. **Fixes from testing:** clear old votes when the options change, give identical votes different codes, count "ranked first" on expected value, and show a tie instead of a false groupthink alert.
5. **Easier voting and real invites:** one question per screen with 5 faces. A teammate opens the private-room link, asks to join, and the organiser gets a 🔔 notification in the app and taps Approve. The teammate is let in automatically, votes, and the secret vote arrives on the organiser's phone. Installable app (PWA).

## What the AI got wrong, and how we fixed it

- The demo did not show the warnings it was meant to show, because the expected value made another country win. We changed the demo chances and votes.
- Editing the options after voting made the results page crash and stay blank. Now old votes are cleared, and every screen checks its data before it opens.
- Two teammates who gave the same scores got the same vote code, so the second vote was rejected. Each code now has a random part.
- A full tie was reported as groupthink. Ties now get their own message.
- Tapping a face twice quickly skipped the next question and filled in a fake score. Now repeat taps are ignored.
- A real-time link between phones needs a server. We use the free ntfy.sh relay: join requests, approvals and secret votes go straight to the right phone. The chat itself stays on each device in this prototype.

## Course theory behind our solution: where the user sees it

- **Programmed vs nonprogrammed decisions:** step 1 sends routine decisions to "use your rule".
- **Certainty, risk and uncertainty:** step 2 changes the result. Under risk, options are ranked on **expected value** and the card has a plan B. Under uncertainty, the card becomes a **trial decision**.
- **Decision matrix:** steps 3 and 5 show the weights, the table and the ranking.
- **Group decisions, groupthink and devil's advocate:** secret voting with faces (no names), the groupthink alert, the decision advisor's devil's-advocate questions, and team room alerts for loud and quiet members.
- **Escalation of commitment:** the sunk-cost question in step 3 and the alert in step 5.

## AI-use declaration

| Tool | What for | What we checked | What we changed |
|---|---|---|---|
| Claude (AI assistant) | Wrote the code, the design, README and this log draft; ran automated tests | _fill in: e.g. tested the demo and a full vote on our phones, checked the maths in the table by hand, checked the text_ | _fill in_ |
| Claude reviewer agents | Checked bugs, UX/UI, code quality and the full flow | We read the reports and asked for the fixes | Bugs listed above were fixed |

The problem choice, the evidence (Capterra 2024, our interview) and the decision on what to build were made by our team.
