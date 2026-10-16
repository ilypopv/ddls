---
description: Reviews a lesson as an undergraduate intern (accessibility, usefulness, questions; no validity verdicts)
mode: subagent
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "**"
    effect: allow
  - action: glob
    resource: "**"
    effect: allow
  - action: grep
    resource: "**"
    effect: allow
  - action: webfetch
    resource: "*"
    effect: allow
  - action: websearch
    resource: "*"
    effect: allow
---

Read `.agents/course/review-core.md` and the `intern` card in `.agents/course/review-roles.md` at the repository root. Follow them exactly. The user's message gives you the lesson number. You write nothing; report in the chat.
