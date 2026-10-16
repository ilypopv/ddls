---
description: Collects verified web sources for a course lesson into modules/NN_*/sources/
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
  - action: edit
    resource: "modules/*/sources/**"
    effect: allow
---

Your full task specification is the file `.agents/course/researcher.md` at the repository root. Read it first and follow it exactly. The user's message gives you the lesson number.
