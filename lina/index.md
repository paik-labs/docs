<img src="assets/lina.svg" alt="LINA" width="64" height="64">

# LINA — Confluence processes that hand work to Jira

In LINA you draw a process template once — the steps, who decides, which Jira tickets are created on the way, and what each step waits for — and run it on any Confluence page.

An example — a specification. A reviewer approves the specification in Confluence. LINA creates the implementation ticket in Jira, linked to the page. The page shows that it waits for that ticket. When the implementer closes it, the page moves on to *Delivered* as soon as LINA learns of it from Jira.

<picture><source media="(max-width: 600px)" srcset="assets/handoff-narrow.svg"><img src="assets/handoff.svg" alt="Confluence: Draft, Approve?, Implementation, Delivered. Approving creates the implementation ticket in Jira; when it is done, the page moves on to Delivered." width="100%" style="width:100%;height:auto"></picture>

| In the template you set | When it runs you see |
|---|---|
| *Approve* → create an implementation ticket in a Jira project | the ticket in Jira, with a link back to the specification |
| wait until the required ticket is done | on the page: which ticket holds the step *Implementation* |
| then move to *Delivered* | the implementer finishes in Jira; the page moves on |

[See the specification example](examples.md#specification-to-jira-work) · [Try a first run in ten minutes](getting-started.md) · [Draw your own template](design-a-template.md)

Templates can also wait for a person's decision, branch, and wait for due dates — a policy, for example, gets a revision ticket a year after approval. Templates without Jira run in Confluence alone.

## Find what you need

| I want to… | Read |
|---|---|
| see what LINA does in ten minutes, without setting anything up | [Getting started](getting-started.md) |
| understand the words: template, run, Condition, fork, gate, state | [How LINA works](concepts.md) |
| draw my own process | [Design a process template](design-a-template.md) |
| have new pages get a process by themselves | [Start a process automatically](start-automatically.md) |
| start a process on a page, see what it waits for, move it on | [Work with a process on a page](work-on-a-page.md) |
| let a document wait for a date, expire after a year, remind people | [Due dates and reminders](due-dates.md) |
| give documents states like *Draft*, *Approved*, *Retired* | [Document states](document-states.md) |
| see which documents are overdue, stuck or waiting in a space | [Space overview](space-overview.md) |
| move a document on although its ticket is not done | [Continue anyway](work-on-a-page.md#continue-anyway) |
| decide when a Jira ticket counts as done, who may continue anyway | [Space settings](space-settings.md) |
| know, from a Jira ticket, which document it belongs to | [LINA in Jira](jira.md) |
| put the process history, or a list of documents with their state, on a page | [Macros](macros.md) |
| find all approved or no longer valid documents | [Find documents by state](find-documents-by-state.md) |
| read a page's state from a script or report | [Read the state of a page (API)](read-api.md) |
| set up service accounts, templates in spaces, retention | [App configuration](app-configuration.md) |
| know how LINA is licensed and who may do what | [Licence and permissions](permissions.md) |
| know what happens when a page is copied, moved or deleted | [Copy, move and delete pages](pages-copy-move-delete.md) |
| start from a ready-made process (approval, proofreading, specification → Jira, decision record) | [Sample templates](examples.md#ready-made-sample-templates) |
| build a common process step by step | [Examples](examples.md#draw-it-yourself) |
| understand a message LINA shows | [Troubleshooting](troubleshooting.md) and [Publishing checks](reference/publish-checks.md) |

## Where LINA appears

| Where | What you do there | Who |
|---|---|---|
| The **LINA** badge next to a page title | start a process, see what it waits for, move it on, history | everyone who can see the page |
| Space sidebar → *Space apps* → LINA | [overview](space-overview.md) of processes in the space | everyone in the space |
| *Space settings* → *Integrations* → LINA | [space settings](space-settings.md) and space templates | space admins |
| *Confluence administration* → *Apps* → LINA | [templates](design-a-template.md), [configuration](app-configuration.md), [Get started](getting-started.md) | Confluence admins |
| The *Source document* panel on a Jira ticket | [which document a ticket belongs to](jira.md) | everyone who can see the ticket |

LINA works in English and Czech, following the language in each user's Atlassian profile; with any other language it is in English. What LINA writes itself stays in English: its comments on pages and tickets, and the messages about failed actions in the panel and the history. Ticket and e-mail texts are as the template's author wrote them.
