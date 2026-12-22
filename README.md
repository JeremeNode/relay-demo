# Relay | Smartsheet design exploration

**[Live Demo](https://jeremenode.github.io/relay-demo/)** · Independent, AI-assisted feature prototype.

**Before:** Smartsheet helps teams track projects, assign tasks, route approvals and [automate notifications](https://help.smartsheet.com/learning-track/build-automated-workflows/see-workflow-automation-action).

**What I designed:** Relay adds a proposed coordination layer that keeps assigned work aligned with changing dependencies and approvals. It requests a pause when requirements change, tracks the worker's response, and escalates unanswered requests.

**30-second test:** Open the top-right role pill → **Scenarios** → **Approval withdrawn** → **I’ve paused** → **Confirm pause**. Switch to **Jamie (Mgr)** and look for **Leo confirmed a pause** in the Relay pane.

## The problem I found

**Project managers have quietly become responsible for keeping yesterday’s instructions valid as circumstances change.**

Two actual Smartsheet community discussions helped me understand the problem:

- **50+ concurrent projects per project manager:** A team’s automated reminders reached employees whose predecessor tasks were still incomplete. Constantly adjusting planned finish dates wasn't practical. A formula and checkbox workaround helped. [Customer discussion](https://community.smartsheet.com/en/discussion/85757/status-update-requests-when-predecessor-tasks-have-not-yet-been-completed)
- **100+ interdependent onboarding tasks:** A healthcare team used helper columns, readiness checkboxes and nested formulas to trace what was blocking physician onboarding. Identifying the original blocker across multiple dependencies remained difficult. [Customer discussion](https://community.smartsheet.com/en/discussion/137725/tracing-predecessors-of-late-tasks)

## My design contribution

I explored how to take this coordination burden off project managers without taking control away from them. Relay gives employees a work queue that reflects task readiness and gives managers a clear view of unresolved dependencies and pause requests.

The demo takes the problem one step further: an artwork approval changes after printing has started. Relay asks the worker to stop and reports a confirmed pause only after the worker acknowledges it. A missing response is escalated, and restarting requires approval and release.

The intended benefit is less avoidable rework, fewer unnecessary follow-ups, and greater confidence that people are acting on current instructions. These are design goals, not measured customer outcomes.

Built with HTML, CSS and JavaScript. The Bellevue scenario is fictional; Relay is not an official Smartsheet feature or a live integration.
