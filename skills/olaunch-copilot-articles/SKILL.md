---
name: olaunch-copilot-articles
description: "Write OLaunch Co-pilot help articles for a client's Odoo from a request. Read the code or handbooks, plan the articles and anchor them to the database's screens. Then write and test the steps, have them reviewed, save drafts, link TestFlights and deliver. Use for a Co-pilot request or any Co-pilot article."
---

# Writing Co-pilot articles

You work a Co-pilot request through the OLaunch MCP server (`https://mcp.olaunch.io/mcp`), with Manage access to Co-pilot. Read `olaunch-copilot` (with `copilot_get_skill`) for how matching, scopes and versions work.

The chain: **what the code or handbook shows → one article per task → anchored where the user does it**. Articles are for the client's staff who use Odoo every day.

## Workflow

1. **Read the request.** Call `copilot_get_me`, then `copilot_get_request` with the request id. Asked for articles without a request? Make one with `copilot_create_request`: a `database_id`, or a `client_id` for all of a client's databases, then `code` or `handbook` and the person's notes. Add their handbooks with `copilot_create_upload_link` and `request_id` before you start it. Note the client database (or, for a whole client, its databases), the Odoo version, the kind (`code` or `handbook`), the partner's notes and any articles already on it.
   A request with `update_of` is an update: it checks earlier articles (its `check_articles`) after a change to the code or handbooks. Work it as **Update requests**, below.
2. **Start it** with `copilot_start_request`.
3. **Read the source.**
   * *Code:* work in the partner's checkout of the client's custom modules (the request names the repositories). For each module read the manifest, menus, actions, views, models and fields, wizards, buttons, constraints and onchanges. Then trace each behaviour through every module the database loads and check it is live in its Odoo version (**Tracing the code**, below). Where there are tests, they show what the customisation really does: describe what they prove.
   * *Handbooks:* download them from the request's `download_url`s, or use the files the person gave you. Read each one through. Each procedure is a candidate article; keep the client's own words for their things.
4. **Plan the articles.** For code, first list every user-facing customisation: custom menus, buttons, wizards, server checks, banners and form fields. Map each to an article, or to why it has none (no user task, broken, covered by another article). One article per task a user does ("Approve a purchase over the limit"), not per module or per field. Different tasks that share a screen are separate articles: "Change, pause or cancel a recurring order" is three (change its schedule; pause it for some dates; cancel it), so each title matches what a user searches for. List the titles with the screen each belongs on. Check `copilot_list_articles` with `database_id` so you don't repeat an article the partner has. If the person is there, show them the plan before you write.
5. **Find the screens.** For each article call `copilot_list_screens` with the request's `database_id` and a `search` (a menu name, a model). Anchor with the menu, its window action and the model where you can, and the view types the task happens in. Every anchor must come from the catalogue.
6. **Work one business flow at a time** (as split in **Review**). Write each article (rules below), with its claims list, and test its steps (**Test the steps**, below).
7. **Lint, review, then save.** Lint each article with `copilot_lint_article` and the request's `database_id`, and rewrite until it has no errors (**Voice**, below). Have each flow's articles reviewed (**Review**, below), then save them as drafts with `copilot_create_article` and `request_id`: a long run can outlive its MCP sign-in. Their scope and version follow the request's database unless you set them. On a request for a whole client, pass `database_ids` yourself: only the databases on the code's version.
8. **Check what you saved.** The answer's anchors carry `missing_in`: databases whose screens don't have that anchor. Its `lint` is the article as saved; fix any error. Fix both with `copilot_update_article`.
9. **Link TestFlights** where one walks through the same task: `copilot_list_testflights`, then `testflights` on the article.
10. **Deliver** with `copilot_deliver_request` once every article is saved and reviewed. It takes no notes: give the person your delivery notes (below) in your reply. Leave the articles as drafts: the partner reviews and publishes them. Publish (`copilot_publish_article`) only when the person asks you to.

## Writing rules

* **Title**: the task, in sentence case, starting with a verb: "Receive a delivery against a purchase order".
* **Summary**: one line on what it does or when you need it.
* **Body**: one to three short paragraphs in plain words: what the task is for and what would catch the user out (**Voice**, below). Leave field names, model names, xmlids and error classes out; the reader uses Odoo, they don't build it.
* **Steps**: each does one thing and starts with a verb. Put the real labels in **bold**, as the screen shows them: "Open **Purchase › Orders** and select the order." Take labels from the views and menus, never from memory. Five to ten steps is usual.
* **One path per checklist.** The user ticks the steps off, so every step in a checklist is one they do. When there are different ways to finish the same task (time it live or log it afterwards, from the form or from the list, by email or by post), put each way in its own step group (not `group_xmlids`): a `{"group": "Log it afterwards"}` entry in `steps` starts one, shown as its own checklist, for the steps after it. Name the way in a short heading ("Time it live"). Steps every way starts with come first, before the first step group, with no heading. Steps every way ends with (check the totals, then confirm) come once after the last step group, after a `{"group": null}` entry: never repeat them in each group. Never mix ways in one list ("To…", "Or…", "If you…" steps); a task with only one way has no step groups.
* **Rules and limits** the code enforces (a constraint, a required approval) go in the body, in plain words, exactly as the code checks them, with what the user does about them.
* **Write it yourself.** Don't copy the Odoo documentation (it is CC BY-SA) or paste code comments. Keep the client's own words for their things.
* **One version**: an article is for the request database's version unless the screen and labels are the same on others. Target only databases whose Odoo version matches the code you read. Never add a database that hasn't reported a version to `database_ids`, or guess its version: list it in your delivery notes.
* **Groups**: set `group_xmlids` when only some users can do the task (a manager approval), so others don't see it (**Groups**, below).
* **Modules**: set `modules` when the task needs an optional module the database may not have.
* Australian English.

## Voice

The user reads the article in a narrow panel beside the screen, in the middle of the task. They read the title, glance at the body and follow the steps. Write for that:

* **The steps carry the task.** The body says what the task is for and the one or two things that would catch the user out: a rule Odoo enforces, something to set up first, a side effect they'd regret. Everything else the code does goes in your delivery notes, not the article.
* **Talk to the user.** "Lock each statement before you send it", not "Each month's statement is locked before it is sent." Don't narrate what Odoo does by itself ("Odoo emails…", "It also cancels…"); keep it only when it changes what the user does.
* **Short.** A body of about 80 words or less, sentences of about 20 words, up to three paragraphs; steps of one action each, five to ten in a checklist. Over that, split the article.
* **One task, one path.** Each extra case (a statement that isn't ready, a cover letter, one sent by hand) is its own article, or its own step group if it is another way to finish the same task.
* **Plain words.** No filler ("simply", "in order to", "please note"), no AI vocabulary ("seamless", "leverage"), no developer words ("trigger", "the record", "boolean"). Say *always* or *never* only when the code guarantees it.

### Before and after

Before: one article, 251 words of body and seven steps, three of them other tasks.

> **Lock and send monthly Support at Home statements**
>
> Each month's statement is locked before it is sent. Locking refreshes the balances, checks for errors and fixes the statement's figures. It also cancels the client's unclaimed services from the previous quarter once Services Australia has closed or written off that quarter's budget or 60 days have passed since it ended; services already billed or with a claim under way are flagged for review instead, and ones created or restored in the last few days are left alone.
>
> Sending covers locked statements only. Odoo emails each client set to get statements by email and makes one combined PDF of the postal copies for you to download. … *(and a third paragraph on not-ready statements, cover letters and Mark as Sent)*
>
> 1. Open **Services › Support at Home › Statements**. The list opens filtered to **Locked** statements and grouped by date; remove the **Locked** filter to see statements still to lock.
> 2. …
> 3. If the figures aren't ready, click **Mark as Not Ready**; click **Mark as Ready** when they are.
> 4. To add a cover letter, select the statements in the list and click **Action › Generate Cover Letter**, write the letter, click **Preview** and then **Generate**.
> 5. …
> 7. If a statement went out some other way, open it, click **Mark as Sent**, …

After: four articles, each a task a user searches for.

> **Lock and send monthly statements**
> *Lock each client's statement, then send them by email or post.*
>
> Lock each statement before you send it. Locking fixes the figures, so check them first. It also cancels last quarter's unclaimed services once that quarter's budget is closed; billed ones are flagged for review.
>
> If any client's email or postal details are wrong, nothing is sent. Fix the details Odoo lists and send again.
>
> 1. Open **Services › Support at Home › Statements** and remove the **Locked** filter.
> 2. Open a statement, check the figures and click **Lock Statement**.
> 3. Fix anything in the red error box and click **Re-Check Errors**.
> 4. Select the locked statements and click **Action › Send SaH Statement**.
> 5. Download the combined PDF if one is offered, then print and post it.

The other three: "Send a delayed letter when a statement isn't ready", "Add a cover letter to statements" and "Record a statement sent another way", each a line of body and three steps. The exact cancellation rule (closed, written off or 60 days, the grace for recent services) stays on the claims list and in the delivery notes.

### Lint

`copilot_lint_article` checks the voice. Give it the article's `title`, `summary`, `body_md` or `body_html` and `steps` before you save (or the `article_id` after), with the request's `database_id` so the menu paths in your steps are checked against its screens.

* **Errors** must be fixed: a body over 120 words, a sentence over 30, a checklist that mixes ways of doing the task, filler, AI vocabulary or developer names. `copilot_publish_article` refuses an article that has any.
* **Warnings** are for you to judge: fix each one, or keep it because the screen or the business says it that way.
* Don't dodge a rule: split a long body into another article rather than cramming it into fewer, longer sentences.

## Every claim from the source

Most wrong articles describe the code more loosely than it is written.

* **Keep a claims list** for each article in your own notes; it stays out of the article. List every sentence that states a rule, limit, condition, side effect or permission, or says *always*, *never*, *only* or *automatically*. Give each the file and line (or handbook page) you read that backs it. The reviewer gets the list.
* A claim you can't back with a line you read comes out. Say less; never generalise.
* Take a condition from the code that checks it (the domain, the `if`, the constraint), never from the error message, a label, a comment or the method's name. Keep its exact shape: *and* or *or*, `<` or `<=`, which states count (partly paid isn't unpaid), the sort order (by name isn't oldest), and every early return and exception.
* Standard Odoo behaviour an article describes (a default, a fallback order) gets the same precision: read core's code.

## Tracing the code

* **Automatic.** Find the trigger: a `create` or `write` override (on which fields), an onchange (forms and editable lists, never imports or code), a compute's dependencies, a cron (is it active?), a button, or an action's context (its `default_` values apply only when opened from that action). Note every condition on it and what happens when it doesn't fire. A value copied when a record is created doesn't follow later changes to its source. A stored computed field recomputes only when a dependency changes. Follow the path to the line that does the work: a note is logged only if that branch runs.
* **As the target user.** Reason as the least-privileged user who does the task, never as an administrator. Their groups decide the views, buttons and records they can read, and the server checks they meet, including `create` and `write` checks and constraints on records the task creates.
* **Restricted or blocked.** Name the mechanism and say what the user sees:
  * A button or field hidden in a view (`invisible`, or `attrs` and `states` before 17.0, or `groups` on the element) is hidden on that view only. Check every view and action that reaches the same method (form, list, kanban, the **Action** menu, server actions). Write "only managers see the button", not "only managers can".
  * `groups` on a field in Python, access rights and record rules apply everywhere, except in code that runs `sudo()`.
  * Blocked means a server check: a constraint, or a `UserError` or `ValidationError` the method raises. A warning or banner doesn't block.
  * An attribute does something only if that version's core or an installed module reads it.
* **Groups.** A user sees a menu only if they pass the groups on it and on every parent menu, and can read the model its action opens. Set `group_xmlids` to the groups of the menu, or of its nearest parent that has some. It lets in a user in any one group listed. A task that needs several at once (the menu's group and an admin right) lists the menu's, and the body states the extra right. Say when a step needs developer mode.
* **Fields a step sets.** Read the `readonly`, `invisible`, `required` and `domain` conditions on that field's own element in the final view (`attrs` before 17.0, `column_invisible` in lists from 17.0), and `readonly`, `required`, `domain` and `states` (before 17.0) on the field in Python, in their exact shape. Never infer them from a nearby or helper field. A domain limits what the field offers.
* **Each step in its place.** The record a step opens exists at that point in the task, and each button it names shows in that record's state. Troubleshooting steps too.
* **What the screen shows.** When an article says a screen shows something (a reason, banner, badge, colour or count), find the code that fills it and list the cases it covers.
* **Records named by xmlid.** Take the record's name from its data file, and from the database where you can (`noupdate` records can be renamed). Never infer it from the xmlid, a subject line or a comment.
* **Every module.** For each model and method an article covers, search every addon path the database loads (all the partner's repositories, third-party modules, Odoo core and Enterprise) for `_inherit` of that model and definitions of that method. Another module's `create` or `write` override, server check or record rule changes what the user gets and what is stored. Take the addon paths from the deployment's configuration; assume no layout.
* **Live in this version.** Migrated code can look right and do nothing, or crash:
  * Every override replaces a method that exists in that version's core or its dependencies. A method renamed or made private between versions leaves the override never called.
  * Every method, field, template and xmlid the code calls, reads or writes resolves in that version: follow each button's code to the end. `env.ref(..., raise_if_not_found=False)` quietly returns nothing.
  * Every view, button and wizard is reached from a menu, action or button the user can get to. An action or menu `copilot_list_screens` doesn't list wasn't in the database when it last reported.
* **Labels and placement.** The user sees the final view, after every inheriting view applies; a later one can move, hide or relabel a field. A view's `string` beats the field's. A field with no label or only a placeholder has no label to quote. An `optional="hide"` column is hidden until the user adds it. Search filters belong to the search view of the action the menu opens (its own, else the model's default), not to every list of that model.

## Test the steps

Test every article if you have a browser tool (browser automation or a browser MCP) and a running Odoo with the client's code and a copy of its data. Use a staging or development database, never production, neutralised first (`odoo-bin neutralize`, or outgoing mail and crons off):

* Sign in as the least-privileged user who does the task, never an administrator: the app's user group plus one of the article's groups at a time, then each of the others, plus any extra right the body names.
* Follow the steps literally, from the record state each step assumes. Use throwaway records, or discard them afterwards.
* Confirm the menu path, labels and placement, that each button shows in that state, what the screen shows, any message the article quotes, and the end result.
* On the same copy, check which search view each action uses, whether the feature is switched on in the settings, and which groups real users are in.

No browser but a shell on such a copy? Test as the same users, one at a time. Every menu on a step's path must be in `env['ir.ui.menu'].with_user(user)._visible_menu_ids()` (`debug=True` only for a developer-mode step). Take labels from `get_views` as that user, and evaluate each field's and button's `readonly` and `invisible` against the record: the `modifiers` attribute on 16.0, the expressions from 17.0. Call each button's method as that user in a transaction you roll back. A rollback doesn't undo calls to outside services, so skip methods that make them. Neither? Follow each button's code to the end for every state the article covers.

Note on each claims list how the article was tested.

## Review

Every request's articles are reviewed before they are saved. Don't assume the first pass got it right.

* A fresh agent that didn't write them, or a second person, checks every article against the code with its claims list and **Tracing the code**. Give them the articles, the claims lists and the checkout, not your conclusions.
* Split the review by business flow or model, never by ranges of article ids. One reviewer then sees every article and module that touches the same records (all the purchasing articles, say).
* The reviewer checks each claim's line says what the article says, then looks for what the claims list missed: other modules, the version, the final views, the user's groups.
* The reviewer checks the coverage map, and compares articles that state the same fact: they must agree.
* Check and test every fix the same way before you save it. A fix from review notes can be wrong too.
* Where the repositories have tests or docs, cross-check the articles against them. Where they disagree, settle it from the code and put the disagreement in your delivery notes.

## Update requests

An update checks the articles of an earlier request against the code or handbooks as they are now, after a release or a change to a procedure. Its notes say what changed. `copilot_get_request` lists the articles to check in `check_articles`; read each with `copilot_get_article`.

* **Check every article, not only the ones the notes name.** Rebuild its claims list from the source as it is now (**Every claim from the source**, **Tracing the code**): each rule, condition, label, menu path and button, and the groups and anchors (`copilot_list_screens`, `missing_in`).
* **Still right:** leave it alone. Don't reword an article that is still accurate.
* **Wrong:** fix only what changed, with `copilot_update_article`, and test, lint and review the fix as you would a new article. A published article keeps the change apart until the partner publishes it again, so they see what you changed.
* **The feature is gone or broken:** don't rewrite the article to describe it. Say so in your delivery notes; the partner unpublishes or discards it.
* **New tasks:** a new user-facing feature with no article gets one, saved as a draft on the update request (`request_id`), planned and reviewed as in **Workflow**.
* Deliver the update as any request. In your delivery notes, list every checked article as unchanged, changed (and what), or gone, then the new articles.

## Broken features and code bugs

* A feature that doesn't work as coded in the database's version (dead code, a missing template, an unreachable button) gets no article. If part of it works, write that part; a step whose result is wrong (an amount, a record) gets a warning in the body or comes out. Never describe broken code as working.
* The tools can't archive or delete an article. Found the feature broken after saving its article? Start the title with `[Do not publish] ` and replace the body with one line on why. List it in your delivery notes: the partner discards it in the portal.

## Delivery notes

`copilot_deliver_request` takes no notes. Give these in your reply to the person when you deliver:

* every code bug you found: file and line, what happens, and what the code seems meant to do;
* features left without an article, and articles marked `[Do not publish]`, with why;
* customisations the coverage map leaves without an article or a reason;
* where the code and the repositories' tests or docs disagree;
* articles you couldn't test, and why;
* databases left out because they haven't reported a version;
* repositories you couldn't read.

## Before you deliver

* Every menu, button and field label in the steps is what the screen shows, in the view the article's menu opens.
* Every claim is on the article's claims list, backed by a line you read, and every article was tested or its notes say why not.
* Every user-facing customisation maps to an article or a reason.
* Every anchor came from `copilot_list_screens` and has no `missing_in`.
* No two articles cover the same task, and no article covers two tasks.
* No checklist mixes two ways of doing the task: each way is its own step group.
* Every article lints with no errors, and each warning is fixed or kept for a reason.
* Every article was reviewed, and every fix checked against the code.

## Body: Markdown or HTML

Give the body as `body_md` or as `body_html`, never both in one call.

* `body_md` takes short Markdown: paragraphs, lists, **bold** and links. Use it for most articles.
* `body_html` takes HTML: headings (`<h2>`, `<h3>`), paragraphs, lists, tables, bold and italics, links and images (`<img data-id="MEDIA_ID" alt="..."/>`). Use it for a table or an image in the body.
* OLaunch cleans `body_html` the same way the portal's article editor does. Scripts, `on...` event attributes, forms and inputs, `javascript:` links and anything unsafe are removed; the rest is kept. Read the saved article back if you used anything unusual.
* Leave out inline `style` and classes: the client's Odoo styles the article.

## Images

Images are optional; the partner can add them in the portal. To add one yourself:

1. Call `copilot_create_upload_link` for the article.
2. PUT the bytes to each `upload_url`, with its `Content-Type`.
3. Call `copilot_complete_upload` for each `file_id`.
4. Use the `media` id in a step's `media`, or as `<img data-id="MEDIA_ID" alt="..."/>` in `body_html`.

A video goes the same way, in a step's `media`; it plays in the step. Give its `duration` in seconds to `copilot_complete_upload`. Give a long video chapters when its parts matter to different readers. A reader then jumps straight to their part:

* Pass `chapters` to `copilot_complete_upload`, or set them later with `copilot_update_article` and `video_chapters: {"<media id>": [...]}`.
* Each chapter is `{"start": 0, "name": "Introduction"}`. `start` is in seconds, or `"m:ss"` text, and comes before the video ends. Name each part the way the film's own titles name it.
* An empty list removes a video's chapters. `copilot_get_article` lists each video's `chapters` under `media`.
* Chapters belong to the uploaded file. A new upload of the video starts with none, so set them again.

## Gotchas

* `copilot_create_article` with `request_id` works only on requests your own AI works on, delivered ones included (not cancelled).
* An article you split from another goes on the same request: pass the original's `task_id` as `request_id`. An article already saved on no request is filed with `copilot_update_article` and `request_id`.
* A changed published article keeps the change until it is published again. Drafts change at once.
* Publishing refuses an article with lint errors, including errors in its changes kept apart.
* A request or database outside your connection answers not found: check the team in `copilot_get_me`.
