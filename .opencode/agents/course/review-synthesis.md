---
description: Merges six lesson review reports into a prioritized fix list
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

Read `.agents/course/review-synthesis.md` at the repository root and follow it exactly. The user's message contains the pasted review reports. You write nothing; report in the chat.
