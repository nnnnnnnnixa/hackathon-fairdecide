# Build log: FairDecide

**Team:** Team Apex · Builder - Adrijus, Nika · Product lead - Daria · Researcher - Kaja · Tester and video lead - Muhammad, Yakov
**Challenge:** I2 · One team, five countries, no decisions
**App link:** https://nnnnnnnnixa.github.io/hackathon-fairdecide/
**GitHub repository:** https://github.com/nnnnnnnnixa/hackathon-fairdecide
**AI used:** Claude (Anthropic), as a coding assistant and as reviewer and tester agents

## First prompt

Our first build prompt, copied exactly, was: "Делай. Сделай ещё агента который будет тебя проверять чтобы не было никаких ошибок." In English this means: "Do it. Also make an agent that checks you, so there are no mistakes." We wrote it in the same chat right after we had agreed on the idea: everyone in the team votes anonymously, an AI devil's advocate points out the risks, a decision matrix combines the scores and shows the best option, and the app writes a short decision card for the whole team.

## Three biggest changes

The first big change was making the app simpler and more stylish. The first version had too much text and too many settings, so we asked for a clear step-by-step flow that goes from the question to the ideas, what matters, how sure we are, the vote and the results. Voting became one question per screen with five faces. We also sent two reference designs and asked the AI to copy their look: a light theme in desert-dusk colours with glass cards, a warm dark theme, and a switch between the two.

The second big change was adding team rooms with an Instagram-style chat. Anyone can create a private room or a room for everyone. A room for everyone can be found by name and joined directly. When someone opens the link to a private room, they see a "Please wait for the organiser" page, the organiser gets a notification and taps Approve, and the teammate is let in automatically. Messages arrive on the phones of everyone in the room.

The third big change was group voting inside the room. Any member can start a vote. The vote is posted to the room automatically, every member gets a "New vote" notification and a "Vote now" card, and their secret votes go straight back to the person who started the vote, so the results chart updates by itself. We also made FairDecide an app that can be installed on a phone.

## What the AI got wrong, and how we fixed it

The most important mistake was that group votes did not reach the team. When we tested with two phones, one member started a vote in a private group and the others received nothing. The AI had hidden the sharing behind a separate "Post the vote" button, and only the person who created the room could collect votes. We explained the problem and asked for a fix, and now the vote is posted automatically, every member is notified, and whoever starts the vote collects the votes.

The AI also built the invite flow the wrong way round at first. The teammate had to copy a link and send it back to the organiser, and the organiser then had to send another link back. We asked for the approval to happen inside the app instead, so the AI connected the free ntfy.sh relay, which now carries join requests, approvals, chat messages and votes between phones.

Testing found several smaller bugs, and the AI fixed them all. Editing the options after voting made the results page crash and stay blank. Two teammates who gave the same scores got the same vote code, so the second vote was rejected. A full tie was reported as groupthink. Tapping a face twice quickly skipped a question and filled in a fake score. In the design, the result stamp covered the numbers, the message box covered the chat, and the header covered the messages when scrolling.

## Course models inside our app, and where the user sees them

The app uses five models from the course, and the user sees each of them on a specific screen. Programmed versus nonprogrammed decisions appear in the first step, which asks "Have you decided this before?". A routine decision gets the advice to use the team's existing rule, and only a new, big decision goes through the full process. Certainty, risk and uncertainty appear in the "How sure" step. Under risk, the team enters the chance of success for each option, the options are ranked by expected value, and the decision card adds a plan B. Under uncertainty, the card becomes a trial decision that the team reviews later.

The decision matrix with weighted criteria is set up in the "What matters" step, and the results page shows the weighted ranking, the table and the donut chart. Group decision making, groupthink and the devil's advocate show up in several places. Voting is secret and has no names, so the loudest voice does not win. A groupthink alert appears when everyone agrees too quickly, the advisor asks devil's advocate questions, and the team room warns when someone has not been heard yet or when one person writes most of the messages. Escalation of commitment appears as a question about money or time the team has already spent on one option, followed by a sunk-cost alert on the results page. A small 📘 chip on each screen explains the model in one sentence.

## AI-use declaration

| Tool | What for | What we checked | What we changed |
|---|---|---|---|
| Claude (AI assistant) | Wrote the code, the design, README and this log draft; ran automated tests | _fill in: e.g. tested a full group vote on our phones, checked the maths in the table by hand, checked the text_ | _fill in_ |
| Claude reviewer agents | Tested all features on several simulated phones; checked bugs, UX/UI and code quality | We read the reports and asked for the fixes | Bugs listed above were fixed |

The problem choice, the evidence (Capterra 2024, our interview) and the decision on what to build were made by our team.
