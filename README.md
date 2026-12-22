# Relay | Smartsheet feature concept

- **[Try the live demo](https://jeremenode.github.io/relay-demo/)**
- **The problem:** Smartsheet automates work assignments and reminders, but managers still need to keep instructions valid when plans change.
- **Customer evidence:** PMs managing [50+ concurrent projects](https://community.smartsheet.com/en/discussion/85757/status-update-requests-when-predecessor-tasks-have-not-yet-been-completed) reported premature reminders; a healthcare team managing [100+ dependent tasks](https://community.smartsheet.com/en/discussion/137725/tracing-predecessors-of-late-tasks) struggled to trace blockers.
- **What I designed:** Relay checks task readiness, requests a pause when an approval changes, tracks acknowledgment, and escalates unanswered requests.
- **Business value:** Reduce avoidable rework and manual follow-ups while keeping managers in control. I would validate this through a small pilot.
- **30-second test:** Top-right role pill → **Scenarios** → **Approval withdrawn** → **I’ve paused** → **Confirm pause** → **Jamie (Mgr)**.

*Independent, AI-assisted HTML/CSS/JavaScript prototype. Simulated workflow, not an official Smartsheet feature.*
