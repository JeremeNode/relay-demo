# Relay | Smartsheet design exploration

**[Live Demo](https://jeremenode.github.io/relay-demo/)** · Independent, AI-assisted prototype

**30-second test:** Open the top-right role pill → **Scenarios** → **Approval withdrawn** → **I’ve paused** → **Confirm pause**. Switch to **Jamie (Mgr)** and look for **Leo confirmed a pause**.

## Situation: The hidden cost of changing plans

Project managers have quietly become responsible for keeping yesterday’s instructions valid as circumstances change. When teams act on outdated instructions, they risk doing work twice.

Two Smartsheet customer discussions illustrate the problem:

- **50+ concurrent projects per manager:** Automated reminders reached people whose work couldn't begin. Constantly adjusting finish dates wasn't practical; the team adopted a formula and checkbox workaround. [Customer discussion](https://community.smartsheet.com/en/discussion/85757/status-update-requests-when-predecessor-tasks-have-not-yet-been-completed)
- **100+ interdependent onboarding tasks:** A healthcare team used helper columns, readiness checkboxes and nested formulas to trace delays. Finding the original blocker across several dependencies remained difficult. [Customer discussion](https://community.smartsheet.com/en/discussion/137725/tracing-predecessors-of-late-tasks)

## Complication: A notification is not confirmation

Smartsheet already supports [task assignments, approvals and automated notifications](https://help.smartsheet.com/learning-track/build-automated-workflows/see-workflow-automation-action). But sending instructions and knowing whether they are still valid are different problems. I wanted to explore what happens when the conditions change after work has already begun.

## Resolution: Relay

I designed Relay to keep employees' work queues aligned with current approvals and dependencies. When an approval is withdrawn, Relay requests a pause, records whether the worker confirms it, and escalates unanswered requests. A manager must clear the hold before work resumes.

The intended benefit is less rework and fewer manual follow-ups, while keeping managers in control. The interactive demo shows the approval reversal and confirmation in both employee and manager views.

## The decision

- **Test Relay:** Run a small pilot to measure unnecessary follow-ups, outdated instructions acted on, and time to confirm a pause.
- **Keep the current approach:** Continue using existing rules and manual follow-ups, accepting the coordination effort that comes with them.

I recommend testing the concept before committing to a broader rollout.

Built with HTML, CSS and JavaScript. The scenario is fictional. This is not an official Smartsheet feature, a live integration, or evidence of measured customer outcomes.
