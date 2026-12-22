# Relay | Smartsheet design exploration

**[Live Demo](https://jeremenode.github.io/relay-demo/)**

**Before:** Smartsheet is a work management platform for tracking projects, assigning tasks, routing approvals and [automating notifications](https://help.smartsheet.com/learning-track/build-automated-workflows/see-workflow-automation-action). I wanted to explore what happens when an approval changes *after* someone has already started the work.

**What I designed:** Relay is a proposed coordination feature that checks whether assigned work is still ready to proceed. It flags invalidated tasks in a personalized work queue, requests a pause, shows the manager whether the worker confirmed it, and escalates unanswered requests. Work stays on hold until the necessary approval and release are in place.

**Why it matters:** Catching outdated instructions before more work is done could reduce rework and manual follow-ups. The manager can distinguish a notification that was sent from a pause that was actually acknowledged.

**30-second test:** Open the top-right role pill → **Scenarios** → **Approval withdrawn** → **I’ve paused** → **Confirm pause**. Switch to **Jamie (Mgr)** and look for **Leo confirmed a pause** in the Relay pane.

Independent, AI-assisted interactive prototype built with HTML, CSS and JavaScript. Simulated workflow; not an official Smartsheet feature or a live integration.
