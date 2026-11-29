# Troubleshooting

Messages that block publishing a template are listed in [Publishing checks](reference/publish-checks.md).

## On a page

### The template I want is not in the list.
*No process template you may start applies to this page.* Check in the designer: the template is published; its **Scope** includes this space; **Who may start and end this process** includes you; and if it starts **On a page event**, **Also allow a manual start** is ticked.

### The document does not move on although the ticket is done.
Click **Check again**. LINA learns of a closed ticket from Jira, and Jira tells it only while LINA may see the ticket's project: if LINA had no access when the ticket was closed, nothing reached it — restore the access, then click **Check again**. If the ticket is in a status that Jira puts in the category *In Progress* (for example "In review"), it does not count as done — ask a space admin to [tick that category](space-settings.md#when-is-a-ticket-done) or move the ticket to a *Done* status.

### Not found in Jira, or LINA may not see it.
The ticket was deleted, or the project's permissions changed. (A ticket moved to another project is still found under its new key.) The document waits. When LINA tried to read a required ticket and could not, its daily check looks again for a week — if access is back and the ticket is done within that week, the document moves on without anyone opening the page. After that week, or if nobody opened the page while access was missing, open the panel or click **Check again** once access is back. Restore the ticket's access, [remove it from the gate](work-on-a-page.md#remove-a-ticket-from-the-gate), or [continue anyway](work-on-a-page.md#continue-anyway).

### Could not be read from Jira
Jira answered, but said it could not return this ticket this time — or did not answer at all. A ticket that is not required never holds the document. For a required one the document waits, and LINA looks again in its daily check for a week: if the ticket can be read and is done within that week, the document moves on without anyone opening the page; after that, click **Check again**. If the message stays for days, check the project's permissions for LINA.

### Jira did not create this ticket
The step went through, but the ticket was not created — the message says why (usually permissions or a mandatory field). The gate stays closed for the missing required ticket. Fix the cause (or the template) and click [Create again](work-on-a-page.md#create-a-ticket-again), or [remove the ticket from the gate](work-on-a-page.md#remove-a-ticket-from-the-gate) or [continue anyway](work-on-a-page.md#continue-anyway), or end the process and start again.

### Jira was busy or did not answer, so this ticket was not created
Jira was overloaded or unavailable at that moment; nothing was wrong with the template. LINA does not try again by itself. Click [Create again](work-on-a-page.md#create-a-ticket-again) — LINA first checks whether Jira created the ticket after all — or [remove the missing one from the gate](work-on-a-page.md#remove-a-ticket-from-the-gate), or end the process and start again.

### LINA is still creating this ticket in Jira.
The step went through and LINA is creating the required ticket right now. The gate waits for it, so the document cannot move on before the ticket exists. Click **Check again** in a moment. If the message stays, the creation was interrupted (for example, Jira was very slow): after a quarter of an hour click [Create again](work-on-a-page.md#create-a-ticket-again) — LINA finds the ticket if Jira created it, and creates it otherwise — or [remove it from the gate](work-on-a-page.md#remove-a-ticket-from-the-gate), or end the process and start again.

### The stored data of this page's process can no longer be read
An older version of LINA saved it in a form the current one does not read. The process cannot go on. People who may [continue anyway](work-on-a-page.md#continue-anyway) in the space can end it with a reason; then a new process can be started. The history of the page stays.

### Confluence is busy right now, so LINA could not check your permission.
Confluence answered "too many requests" or did not answer. Nothing happened; try again in a minute.

### LINA has no valid licence on this site, so it does nothing right now.
The subscription ended or was not renewed. Processes do not move and nothing new starts until a site admin renews LINA in *Manage apps*. Without a licence the history of the processes cannot be opened either; nothing is deleted while LINA stays installed.

Uninstalling LINA removes its data: a new installation starts empty (the processes and their history are gone; Atlassian can link the old data back only through its support, within 21 days). Badges left on pages from before disappear the first time someone opens them.

### Someone moved the process in the meantime.
Someone else clicked at the same time. The panel is refreshed; look and try again.

### LINA could not save the step right now, so nothing changed.
Forge storage did not accept the write at that moment. Nothing happened — no ticket, no e-mail, no new state. Try again in a minute; a due date is picked up again by the next daily check.

### The process is stuck: no line fits.
An automatic fork has no line for the current state. Ask the template owner to add one, or an *Otherwise branch*.

### You may not continue before this holds.
You are not among the people the [space settings](space-settings.md#who-may-continue-anyway) allow to continue anyway.

### The badge shows only "LINA" on a restricted page.
LINA cannot see restricted pages. See [Permissions](permissions.md#restricted-pages).

## In the designer

### Someone else saved this template in the meantime.
Reload the template before saving, otherwise you would overwrite their changes.

### Only a Confluence administrator can set or change the service account.
Ask a Confluence admin to set it, or leave **Service account** empty — LINA then creates the tickets.

### This subprocess cannot be deleted while another template uses it.
Remove it from the templates that use it first. The designer names them.

### Unknown user
Confluence returned no name for a person chosen in the template — usually an account that was deleted or deactivated. Remove the person (×) and choose someone else. Hover over the name to see the account ID.

### The ticket form shows few projects or fields.
The form reads Jira with the rights of the template's service account (after **Save**), or LINA's when there is none. Projects the account cannot create issues in are not offered.

## Space settings

### LINA could not load the settings of this space.
Space settings open only for admins of that space.

### Personal spaces have no LINA settings.
The defaults apply there: tickets count as done in the *Done* category, space admins may continue anyway.

## Getting started

### You cannot create issues in that Jira project yourself
The sample creates its ticket only in a project where you can create issues. Choose another project, or tick **No Jira — run the sample without a ticket**.
