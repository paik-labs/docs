# Work with a process on a page

Everything happens in the **LINA** badge next to the page title. Click it to open the panel.

![The LINA badge next to a page title](assets/screens/page-badge.png)

The badge shows where the document is:

| Badge | Meaning |
|---|---|
| *LINA* | no process runs on the page |
| *LINA · Review* | a process runs and is at the figure *Review* |
| *LINA · Approved* | no process runs; the document state is *Approved* |
| *LINA · In review · Review* | state *In review*, process at *Review* |

## Start a process

1. Click the badge.
2. In **Process to start**, choose a template. 🌐 marks a template for all spaces, 🗂️ a template of this space. Your space may have one preselected.
3. If the process needs due dates at the start, enter them.
4. Click **Start**.

The process enters its first figure; actions on the first line run right away (for example a ticket is created).

You see only templates you may start on this page. If the list is empty: *No process template you may start applies to this page.* — the templates are for other spaces, start only by a rule, or allow only some people. Ask the template owner.

## See what the document waits for

![A page waiting for its review ticket](assets/screens/page-waiting.png)

When the process is at a Condition or End that waits, the panel shows:

- every ticket created on the way, with its Jira status and a link; tickets that are not required are marked *(not required)*;
- how many required tickets are still open, for example *Cannot continue: 1 of 2 required tickets are not done.*;
- the due date, if it waits for one;
- *LINA checks this when a ticket changes in Jira, when someone opens this panel and, once a due date has passed, in its daily check. Ticket done but still waiting? Click Check again.* — when no click is needed.

LINA moves the process on when Jira tells it that a ticket changed, or when someone opens this panel. If LINA tried to read a required ticket and could not, its daily check looks again for a week. Jira tells LINA nothing while LINA may not see the project — a ticket closed in that time is picked up when someone opens this panel. Click **Check again** to look right now.

If a ticket cannot be read — *Not found in Jira, or LINA may not see it.* — the document waits. This happens when the ticket was deleted or moved to a project LINA cannot access. See [Troubleshooting](troubleshooting.md).

## Continue

If the figure waits for **A person confirms (clicks Continue)**, click **Continue** once everything else holds. If not everything holds, LINA refreshes the list and tells you what is missing.

## Choose how to continue

![A manual fork: Approve or Reject](assets/screens/page-fork.png)

At a manual fork, the panel shows **Choose how to continue** with one button per branch, for example *Approve* and *Reject*. Some branches need a comment: write it and confirm. The comment goes to the history.

## Enter or change a due date

If the figure waits for a due date someone has to enter, the panel says *Waiting for someone to enter the due date.* Click **Enter the due date**, choose a date and **Save the date**. Later you can **Change the due date**. Tickets created on the way that copy the due date get the new date in Jira too. See [Due dates and reminders](due-dates.md).

## Continue anyway

Sometimes the work cannot be finished — the person responsible left, the ticket is no longer needed. People allowed in the [space settings](space-settings.md#who-may-continue-anyway) (by default the space admins) see **Continue anyway…**:

1. Click **Continue anyway…**.
2. Write why — this is required.
3. Click **Continue anyway**.

The history records your name and reason. The open tickets stay as they are in Jira.

If you continue anyway at the End of a subprocess, the tickets it was still waiting for do not hold the main process again.

When the space settings allow a *group*, everybody sees **Continue anyway…** — LINA checks the membership only when you click, and says so if you may not.

Below a closed gate, the panel says who may continue anyway in this space, for example *Only space admins can continue before this holds.*

### Remove a ticket from the gate

A required ticket that Jira did not create, that LINA is still creating after a long time, or that Jira no longer finds would keep every later gate of the process closed. The same people see **Remove from the gate…** next to such a ticket:

1. Click **Remove from the gate…**.
2. Write why the document should stop waiting for it — this is required.
3. Click **Remove from the gate**.

The document stops waiting for that ticket only; the other tickets still count. If nothing else is missing, the process moves on by itself. The history records your name and reason. A ticket moved to another project is not dead: LINA follows it under its new key.

### Create a ticket again

A required ticket that Jira did not create — or whose creation was interrupted a quarter of an hour ago or more — shows **Create again** to the people who may end the process.

LINA first looks in Jira for a ticket this very action created on this visit of the figure (each ticket LINA creates carries that mark). If Jira did create it and only its answer was lost, LINA attaches that ticket and creates nothing. Only when there is none does it create the ticket once more, as the process's account. The history says which of the two happened, with your name.

- If Jira refused the first attempt (it said why), LINA creates the ticket right away. If Jira did not answer clearly — busy, down, or the creation was interrupted — it may have created the ticket after all: LINA then looks for it only 15 minutes after the attempt, and asks you to try again then.
- If Jira holds more than one such ticket, LINA cannot tell which one counts: remove the entry from the gate, or continue anyway.
- Tickets of processes started before this feature carry no such mark: you can only remove them from the gate.
- In a rare case LINA can still create a second ticket: when Jira did create the first one but, even a quarter of an hour later, does not return it when searched. If you find two, close the extra one in Jira — or, instead of **Create again**, remove the entry from the gate and create the ticket by hand.

## End the process early

1. Click **End the process…**.
2. Write why — this is required.
3. If the template has document states, choose **Document state after ending**: keep the current one, set another one, or no state.
4. Click **End the process**.

LINA adds a comment to every open ticket of the run that the process ended, and the history names each ticket it told. The tickets themselves are not closed.

The template decides who may end a process. If you may not: *The template of this process lets only some people end it.*

To use a different process on the page, end the running one and start the new one. A running process cannot be swapped.

## History

![The history of a process on a page](assets/screens/page-history.png)

Click **Show history**. The newest entries are first; **More** loads older ones. Each entry says who did what and when — for example *started the process*, *created ticket DOC-12 (as the app)*, *continued Review anyway: author left the company*. Ticket keys link to Jira, e-mail entries link to the comment on the page.

Tick **Show every step (lines taken, reaching an end)** to see every line the process took.

The history stays after the process ends, and after the page is moved to the trash.

## View process flow

**View process flow** shows the drawing of the template the run follows, with the current figure highlighted (green while it waits normally, red when the process is stuck). After the run ends, **View the flow of the last run** shows where it ended. Zoom and drag to look around; nothing can be changed here.

## When the process is stuck

*The process is stuck: no line fits.* means an automatic fork found no line for the current document state. Ask the template owner — the template needs a line for that state or an *otherwise* line. The [space overview](space-overview.md) lists stuck documents under **Stuck**.

## After the process ends

The badge keeps the document state, if any. The panel says *The last process (…) is finished.* or *The last process (…) was ended: reason*, and offers to start a process again.
