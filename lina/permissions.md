# Permissions

LINA follows Confluence and Jira permissions. It never shows a page to someone who could not open it in Confluence.

## Who may do what

| Action | Who |
|---|---|
| Design global templates, the list of allowed service accounts, app configuration | Confluence admins |
| Choose the service account of a template | global templates: Confluence admins; templates of a space: also its space admins — only from the allowed list |
| Design templates for a space | space admins, if the [app configuration](app-configuration.md#templates-in-spaces) allows it |
| Space settings | space admins |
| Try the sample | Confluence admins anywhere; space admins in their own space (not in a personal space — there only a Confluence admin) |
| Start a process on a page | as the template says: anyone who can see the page, anyone who can edit it, or only chosen people and groups. Space admins always. |
| End a process early | as the template says (the rule from the moment the run started). Space admins always. |
| Choose a branch, click **Continue**, enter a due date | anyone who can see the page |
| **Continue anyway** | as the [space settings](space-settings.md#who-may-continue-anyway) say; by default space admins |
| See the history | anyone who can see the page |
| See the space overview | everyone in the space; pages they cannot open are not listed |
| See the Jira panel | anyone who can see the ticket; the page is named only to those who can open it |

## Tickets and Jira access

- Tickets are created as the template's service account, or as LINA.
- When a template is published — and when its service account is changed — LINA checks that the account creating tickets — and you, the author — may create them in the chosen project, and names what is missing.
- Creating is not all: LINA links each ticket to the page (Jira's *Link Issues* permission) and gives it a due date when its figure has one (*Schedule Issues*; a date a person enters on arrival is added afterwards, so also *Edit Issues*). Publishing checks these permissions too, for the account and for you, and names the ones missing in which project.
- At run time, missing access is never silent: a required ticket that could not be created holds the step; an optional one is reported in the panel and the history, and the step goes on.
- A start rule is checked when the template is published: its space must be in the template's scope, and LINA must see the space and the parent page.
- LINA reads the state of the tickets as the service account (or as LINA) — so anyone who can see the page sees each ticket's key and status, even without access to that Jira project. The ticket's text is shown as the template set it, never what someone later wrote into the ticket.

## Restricted pages

LINA works like a user with its own account. *A page with view restrictions is invisible to LINA* until someone gives the app access to it — the same as for any other person. On such a page LINA cannot show the badge, start a process, or receive events (so a start rule does not fire). Starting there says so: *LINA cannot see this page — it has restrictions that leave LINA out. Add LINA (the app) to the page restrictions, then start the process.*

This is how Confluence protects restricted content, not an error. If you need LINA on restricted pages, add the app to the page restrictions.

Once LINA can see a restricted page, the texts of its actions can carry the page's title: `{page}` in a ticket's summary or description goes into Jira, where everyone who can see that project reads it — also people who may not open the page. The link to the page shows no title. If page titles are confidential, leave `{page}` out of the ticket texts, or create the tickets in a project only the right people can see.
