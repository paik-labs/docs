# Design a process template

Templates are designed by Confluence admins in the LINA administration (tab **Templates**), and — if the app configuration allows it — by space admins for their own space (*Space settings* → *Integrations* → LINA → **Process templates**). The designer is the same in both places.

The quickest start is a copy of a [sample template](examples.md#ready-made-sample-templates): select one marked **Bundled** and click **Copy** (the two-sheet icon). Then change what you need.

## The designer at a glance

![The template designer](assets/screens/designer.png)

- *Left:* the list of templates. **Create** → **Create process** or **Create subprocess**. Each template has icon buttons for **View** (eye), **Edit** (pencil), **Copy** (two sheets), **Export** (arrow down) and **Delete** (bin); hover over an icon to see its name. **Search** above the list finds templates by name or description (upper / lower case and accents do not matter). A badge says whether a template is a **Draft** or **Published v3** (which version runs).
- *Middle:* the canvas, with the **Objects** palette. The double-arrow icon next to **Objects** opens all groups of the palette (**Expand all**) or folds them (**Collapse all**).
- *Right:* **Selected object** — the properties of the figure or line you clicked. A click on a figure or line always switches to this tab.
- *Top:* **Save** (keeps a draft) and **Publish** (checks the template and freezes it as a new version). Tabs **Document states** and **Settings** belong to the open template.

When you let go of a figure, its centre settles on the nearest dot of the canvas, so figures line up easily. **Tidy up the drawing** (the button under the zoom buttons, bottom left) puts all figures in columns and rows from Start and lines back on their automatic route; **Save** keeps the result, **Discard changes** takes it back.

Each column can be folded to get more room for the canvas. The folded right panel still lists its tabs; click one to open it.

## Create a template

1. **Create** → **Create process**.
2. Enter **Name** (unique) and optionally **Description**.
3. **Scope**: **Global** (offered in every space) or **Selected spaces**.
4. The template starts with a **Start** figure. Add figures and lines, then **Save**.

## Add figures

Drag a figure from the **Objects** palette onto the canvas. Hover over an object in the palette to see what it is for. The last icon in the palette header switches between pictures and **Text only**. New figures get a name like *Condition 1*; rename them in **Selected object** — the name is what people see on the page (*LINA · Review*).

| In the palette | Figure |
|---|---|
| **Condition (waits, then goes on)** | waits for tickets, a person or a due date |
| **Manual fork** | a person chooses the branch |
| **Automatic fork** | the branch follows the document state |
| **Branch end** | an End |
| **Subprocess (choose template)** | runs a subprocess template; saved subprocesses are also listed by name under *Subprocesses* |

To delete a figure or line, select it and press Delete (or **Delete** in the panel). The key removes everything selected; the panel button only the object the panel shows. Start cannot be deleted.

## Draw lines

![A selected line and its panel](assets/screens/designer-line.png)

1. In the header of the **Objects** palette, click the line icon (**Draw a line**, two dots joined by a line).
2. Click a figure, then another. A line joins them.
3. The line tool stays on, so you can draw the next line right away. Switch back to moving and selecting with the hand icon (**Move and select**), or press Esc.

You can also drag from the dot on a figure's edge to another figure. Esc or a click on an empty spot cancels a half-drawn line.

Or right-click a figure and choose **Add line**, then click the figure the line leads to. Nothing leads out of an End, so there the item is greyed out.

To move a line, drag one of its ends onto another figure — over a line end the cursor turns into a pencil. The line keeps its actions and settings. The same rules apply as for drawing: no line into Start or out of an End, and a second line out of a Condition gets a Manual fork.

A new line picks its sides **Automatically** — by where the other figure is (to the right: out right, in left; below: out bottom, in top), and follows when you move a figure. Lines drawn before this leave on the right and enter on the left. Each figure has a dot on all four sides; the dots show when you point at the figure or draw a line. The dot under a figure sits below its name and marks. Drag a line end onto another dot to use that side, or select the line and choose **Leaves at** and **Enters at** (**Automatically**, **Right**, **Bottom**, **Top**, **Left**). A side you choose stays as chosen. Where two lines end at the same dot, select the one you want first — dragging takes the selected line.

On a selected line, its label in the middle (the condition and action circles, framed in blue) is a grip; a line without a label shows a small square instead. Drag it to move the line across, for example away from another line or figure. Only the direction across the line counts; a straight line between two figures in a row has nothing to move. Double-click the grip, or click **Automatic route again** in the line's panel, to let LINA route the line by itself again. The run view on a page shows the line the same way.

Start, a Condition and a Subprocess have *one* line out. If you draw a second line from a Condition, LINA inserts a **Manual fork** after it, and both lines go from the fork.

## Set what a Condition or End waits for

Select the figure. Under **Goes on when** (or **Ends when** for an End) tick any of:

- **All required tickets of this process are done** — every ticket created as *required* on the way so far. "Done" means a Jira status category chosen in the [space settings](space-settings.md) (by default *Done*).
- **A person confirms (clicks Continue)**
- **The due date has passed** — then set **Where the due date comes from**, see [Due dates and reminders](due-dates.md).

All ticked must hold. Without **A person confirms (clicks Continue)**, LINA moves the process on once they do — when a ticket changes in Jira, when someone opens the panel on the page, or in its daily check once a due date has passed (see [The gate](concepts.md#the-gate)).

An End with nothing ticked ends the process as soon as it gets there. An End in a subprocess must wait for something — that says when the subprocess is over.

## Forks

*Manual fork:* each line out needs a label — select the line and fill **Condition (shown above the line)**, for example *Approve*. People see the labels as choices on the page. Tick **Choosing this branch needs a comment** where a reason is needed, for example for *Reject*.

*Automatic fork:* set **Branches by** to **Document state**. Each line out is **For the document state** of one state; mark one line **Otherwise branch** for all the other states and for a document without a state. The template needs [document states](document-states.md) first.

> In this version, an automatic fork can branch only by the document state. The option **Yes / no** cannot be published yet.

Lines may lead back to an earlier figure, for example *Reject* back to *Draft*. The process then starts a new round there. Such a loop must wait for something — a person (**A person confirms (clicks Continue)**, a manual fork), a due date or a required ticket; otherwise publishing refuses it, because the process would go round by itself and repeat the actions of its lines.

## Add actions to a line

1. Pick an action in the palette (**Create ticket**, **Send e-mail**, **Set state**, **Change labels**) and click a line. Or select the line and use **Add** under **Actions on this line**.
2. Fill the action in **Selected object**.

Actions on the first line (from Start) run when the process starts.

### Create ticket

1. **Find project**, then choose **Project** and **Issue type**. LINA loads the fields of the create screen from Jira.
2. Fill **Summary**, **Description** and any mandatory fields.
3. Tick **Required for approval (the gate waits for this ticket)** if the document must wait for it.
4. **Copy the due date of the figure this line leads to into the ticket's Due date** is on by default — see [Due dates](due-dates.md#due-date-in-jira).

Tickets are created as the template's **Service account** (see [Settings](#settings)), or by LINA itself when there is none.

### Send e-mail

Write **Text** and choose people under **Mention**. LINA writes the text as a comment on the page mentioning them; Confluence sends the e-mail — by its own rules: someone who cannot see the page, or whose account is deactivated, may get nothing. Without anyone under **Mention** the comment is only a note on the page and in the history.

### Set state

Choose the **State**. See [Document states](document-states.md).

### Change labels

Under **What to do** choose **Add labels**, **Remove labels** or **Remove all labels**, and type the **Labels**, separated by commas or spaces (at most 20). LINA changes the page's labels as itself when the process takes the line:

- **Add labels** keeps the labels the page already has.
- **Remove labels** removes the listed ones; a label the page does not have is skipped.
- **Remove all labels** removes every label of the page except personal ones, up to 100.

Labels are lowercase and cannot contain spaces or any of `: ; , . ? & [ ] ( ) # ^ * @ ! /` — the designer and publishing say which label is wrong. If Confluence refuses the change (for example LINA may not edit the page), the history says so and the process goes on.

Labels never start, restart or change a process — not even a label a template's [automatic start](start-automatically.md) looks for: that is checked only when a page is created.

### Placeholders

In ticket fields and e-mail texts you can write:

| Placeholder | Filled with |
|---|---|
| `{page}` | page title (if LINA cannot read it, "page" and the page id — the history and the panel say so) |
| `{link}` | link to the page |
| `{user}` | who made the step |
| `{date}` | today |
| `{process}` | template name |
| `{step}` | where this line leads |
| `{due}` | the due date of the figure this line leads to (empty when that figure has none) |

## Subprocesses

A subprocess is a template of type **Subprocess** (**Create** → **Create subprocess**). Use it for a part that repeats in several processes, for example a language review with its own ticket.

- In the main process, add a Subprocess figure and choose the template.
- The subprocess starts by itself when the process gets there; when its End holds, the main process goes on by itself.
- A subprocess cannot contain another subprocess.
- When a subprocess ends, it can set the document state (**When the subprocess ends, set the document state**).
- On the page, the badge shows where the run is inside the subprocess, for example *Language review › Proofreading*.
- A process can be published only when every subprocess it uses is published, and the process with its subprocesses fits the size limit.
- A subprocess has no service account of its own: its tickets are created by the service account of the process that uses it (or by LINA). Publishing a new version of a subprocess checks it again for every published process that uses it — as that process's account, and for a process that starts by itself, that the subprocess does not ask for a due date at start. A problem names the process, for example *Process "Policy review": …*.

## Settings

Tab **Settings** of a template:

- **Service account** — the account that creates the tickets. In global templates only Confluence admins can set it, in a space's templates also the space admins — always only from the [allowed list](app-configuration.md#allowed-service-accounts). Without it, LINA creates the tickets.
- **Who may start and end this process** — for **Start** and **End** separately: **Anyone who can see the page**, **Anyone who can edit the page**, or **Only these people and groups**. Space admins may always start and end. People who may not start a template do not see it on the page. This applies after **Save**, without publishing.

## Save and publish

- **Save** keeps a draft. Pages still use the last published version.
- **Discard changes** throws away what you changed since the last **Save** and shows the last saved version again — handy after an accidental delete. LINA asks first; **Keep editing** goes back without discarding. There is no step-by-step undo.
- **Publish** checks the saved template and freezes it as a new version. If something is missing, LINA lists what and where — for example *The line "Manual fork 1 → End" from the manual fork needs a label.* All checks are listed in [Publishing checks](reference/publish-checks.md). The figures and lines named in the list are marked red on the canvas until you change something. A problem with a document state (no name, no group, the same name twice) marks the **Document states** tab red instead.
- Publishing also checks access in Jira: that the account creating tickets may create them in the project, that the issue type exists, and that mandatory fields are filled. It names what is missing.
- If someone else saved the template in the meantime, LINA refuses to overwrite it — reload first. To keep your changes, click **Download my version** first and **Import…** the file as a new draft.

Runs that already started keep the version they started with.

## Copy and delete

- **Copy** makes a new draft template with the same drawing and states. The service account is not copied.
- **Delete** removes the template. Running processes finish by the copy they started with. A subprocess template that another template uses cannot be deleted. A name with *(?)* in the message is a template LINA could not read just then — to be safe it counts as using it; try again later.

## Export and import

Use a file to back up your templates or to bring the same process to another Confluence site.

- **Export** (arrow down on a template) downloads the template as a JSON file, together with the subprocess templates it uses. The file has the *saved* version: with unsaved changes in the open template, LINA asks first (**The open template has unsaved changes. The file gets its last saved version. Export anyway?**) — **Save** before you export.
- **Export all** above the list downloads every template of this place in one file: in the app administration the global templates, in *Space settings* → *LINA* the templates of that space. Sample templates and global templates shown in a space are not included — copy them first. One file holds at most 200 templates and 20 MB — the limit of **Import…**; over it, export the templates one by one. Template names are at most 200 characters.
- **Import…** reads such a file and adds each template as a new *draft*; nothing is published by itself. A template whose name is taken gets "(imported)" at the end. Subprocess figures point at the subprocess templates imported with them. If an import stops halfway (the page closed, the connection lost), importing the file again makes a second set of drafts: first delete the drafts the stopped import made — the processes, then the subprocesses they use — and import again.

What the file carries: the name, description, scope, who may start and end, the drawing and the states. What it does not: the service account, the owner, published versions and running processes. Jira projects, people and spaces in the drawing stay as they were — on another site check them before you publish. Publishing checks the Jira side of the ticket actions — project, issue type, mandatory fields, and fields or options this site does not have (the line panel marks those with **Remove**) — but not people and spaces. A start rule (*On a page event*) loses its space and parent page on import — they belong to the site the file came from; choose them again before you publish. In a space, an imported template is always scoped to that space.

## Sample templates

The list starts with ready-made samples marked **Bundled**: *Document lifecycle*, *Procedure with proofreading* (with its subprocess *Proofreading*), *New procedures start by themselves*, *Specification to Jira work* and *Decision record*. You can only view and copy them. What each is for and what to fill in after **Copy**: [Examples](examples.md#ready-made-sample-templates).

Copying a sample that uses a subprocess copies the subprocess too, and the copy points at the copied subprocess. Publish the subprocess first.
