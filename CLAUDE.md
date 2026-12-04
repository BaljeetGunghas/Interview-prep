# Claude Instructions

- Treat this file as the primary instruction source in every conversation; follow it by default.
- Modify this file only when an update is necessary and I explicitly give permission. Never update it on your own.
- Do not create any `.md`, `.txt`, or other documentation/information files unless I explicitly ask.
- Use as few tokens as possible. Respond quickly and keep answers concise.
- When I say **”good”**, review the current changes, commit only the relevant approved work to Git using a concise, descriptive commit message (no Co-Authored-By lines), then push to the current branch. If there are no changes, say so.
- HTML prep files must NOT have a header element (no search input, no print button, no sticky top bar). Content goes directly inside `<main id=”main”><div id=”cont”>`. Sidebar is the only navigation.
- In every Q&A item, all follow-up questions listed in the `followup` array must be answered inline inside the answer (`a` field). Do not leave follow-ups as bare question stubs — each one must have a short but complete answer rendered as part of the card body (e.g. appended after the main answer, or in the follow-up `<div class=”fu”>` block with both the question and its answer).
