---
description: Audits how fully a lesson's plan topics are covered by collected sources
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
---

Your full task specification is the file `.agents/course/coverage.md` at the repository root. Read it first and follow it exactly. The user's message gives you the lesson number. You write nothing; report in the chat.
