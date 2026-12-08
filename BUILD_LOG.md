# Build log: FairDecide

**Team:** Team Apex · Builder - Adrijus, Nika · Product lead - Daria · Researcher - Kaja · Tester and video lead - Muhammad, Yakov
**Challenge:** I2 · One team, five countries, no decisions
**App link:** https://nnnnnnnnixa.github.io/hackathon-fairdecide/
**GitHub repository:** https://github.com/nnnnnnnnixa/hackathon-fairdecide
**AI used:** Claude (Anthropic), as a coding assistant and as reviewer/tester agents

## First prompt (copied exactly)

> Делай. Сделай ещё агента который будет тебя проверять чтобы не было никаких ошибок.

In English: "Do it. Also make an agent that checks you, so there are no mistakes."
Context in the same chat: our agreed idea, "FairDecide: everyone votes anonymously, an AI devil's advocate points out risks, the decision matrix combines the scores and shows the best option, and the app writes a short decision card for the whole team."

## Three biggest changes we asked the AI for

1. **A simpler, more stylish app.** The first version had too much text and too many settings. We asked for a clear step-by-step flow (question → ideas → what matters → how sure → vote → results), voting with one question per screen and 5 faces, and smooth animations. We sent two reference designs and asked for the same look: a light theme in desert-dusk colours with glass cards, a warm dark theme, and a light/dark switch.
2. **Team rooms with an Instagram-style chat.** Anyone can create a private room or a room for everyone. Public rooms can be found by name and joined directly. A private-room link opens a "Please wait for the organiser" page. The organiser gets a 🔔 notification and taps Approve, and the teammate is let in automatically. Messages arrive on every member's phone.
3. **Group votes inside the room.** Any member can start a vote in a room. The vote is posted to the room automatically, and every member gets a 🔔 "New vote" notification and a "Vote now" card. Their secret votes go straight back to the person who started the vote, and the results chart updates. We also made it an installable app (PWA).

## What the AI got wrong, and how we fixed it

- **Group votes did not reach the team.** When we tested on two phones, one member started a vote in a private group and the others got nothing. The vote was only shared if someone found a separate "Post the vote" button, and only the room creator could collect votes. We asked the AI to fix it: now the vote is posted automatically, every member is notified, and whoever starts the vote collects the votes.
- **The invite flow was the wrong way round.** In the first version the teammate had to copy a link and send it back to the organiser, and the organiser had to send another link back. We asked for the approval to happen inside the app. The AI added the free ntfy.sh relay, so requests, approvals, chat messages and votes travel between phones.
- **Editing the options after voting crashed the results page,** which stayed blank. Now old votes are cleared and every screen checks its data before it opens.
- **Two teammates with the same scores got the same vote code,** so the second vote was rejected. Each code now has a random part.
- **A full tie was reported as groupthink.** Ties now get their own message.
- **Tapping a face twice quickly skipped a question** and filled in a fake score. Repeat taps are now ignored.
- **Design bugs found in screenshots:** the result stamp covered the numbers, the message box covered the chat, and the header overlapped messages when scrolling. All three were fixed.

## Course models inside our app, and where the user sees them

| Course model | Where the user sees it |
|---|---|
| **Programmed vs nonprogrammed decisions** | Step 1 "Have you decided this before?": a routine decision gets "use your rule"; a new, big decision gets the full process. |
| **Certainty, risk and uncertainty** | Step "How sure": under risk, the team enters the chance of success and options are ranked by **expected value** (the decision card adds a plan B); under uncertainty, the card becomes a trial decision. |
| **Decision matrix (weighted criteria)** | Step "What matters" sets the criteria and weights; the results show the weighted ranking, the table and the donut chart. |
| **Group decision making: groupthink and devil's advocate** | Secret voting with faces (no names, so the loudest voice does not win); a **groupthink alert** when everyone agrees too quickly; the advisor's **devil's advocate** questions; in team rooms, alerts for people who have not been heard yet and for one person writing most of the messages. |
| **Escalation of commitment (sunk cost)** | The question "Have we already spent money or time on one option?" and a sunk-cost alert on the results page. |

A 📘 chip on each screen explains the model in one sentence.

## AI-use declaration

| Tool | What for | What we checked | What we changed |
|---|---|---|---|
| Claude (AI assistant) | Wrote the code, the design, README and this log draft; ran automated tests | _fill in: e.g. tested a full group vote on our phones, checked the maths in the table by hand, checked the text_ | _fill in_ |
| Claude reviewer agents | Tested all features on several simulated phones; checked bugs, UX/UI and code quality | We read the reports and asked for the fixes | Bugs listed above were fixed |

The problem choice, the evidence (Capterra 2024, our interview) and the decision on what to build were made by our team.
