---
name: olaunch-copilot-articles
description: "Write OLaunch Co-pilot help articles for a client's Odoo from a request. Read the code or handbooks, plan the articles and anchor them to the database's screens. Then write the steps, link TestFlights, save drafts and deliver. Use for a Co-pilot request or any Co-pilot article."
---

# Writing Co-pilot articles

You work a Co-pilot request through the OLaunch MCP server (`https://mcp.olaunch.io/mcp`), with Manage access to Co-pilot. Read `olaunch-copilot` (with `copilot_get_skill`) for how matching, scopes and versions work.

The chain: **what the code or handbook shows → one article per task → anchored where the user does it**. Articles are for the client's staff who use Odoo every day.

## Workflow

1. **Read the request.** Call `copilot_get_me`, then `copilot_get_request` with the request id. Asked for articles without a request? Make one with `copilot_create_request`: a `database_id`, or a `client_id` for all of a client's databases, then `code` or `handbook` and the person's notes. Add their handbooks with `copilot_create_upload_link` and `request_id` before you start it. Note the client database (or, for a whole client, its databases), the Odoo version, the kind (`code` or `handbook`), the partner's notes and any articles already on it.
2. **Start it** with `copilot_start_request`.
3. **Read the source.**
   * *Code:* work in the partner's checkout of the client's custom modules (the request names the repositories). For each module read the manifest, menus, actions, views, models and fields, wizards, buttons, constraints and onchanges. Where there are tests, they show what the customisation really does: describe what they prove.
   * *Handbooks:* download them from the request's `download_url`s, or use the files the person gave you. Read each one through. Each procedure is a candidate article; keep the client's own words for their things.
4. **Plan the articles.** One article per task a user does ("Approve a purchase over the limit"), not per module or per field. List the titles with the screen each belongs on. Check `copilot_list_articles` with `database_id` so you don't repeat an article the partner has. If the person is there, show them the plan before you write.
5. **Find the screens.** For each article call `copilot_list_screens` with the request's `database_id` and a `search` (a menu name, a model). Anchor with the menu, its window action and the model where you can, and the view types the task happens in. Every anchor must come from the catalogue.
6. **Write each article** (rules below) and save it with `copilot_create_article` and `request_id`. Its scope and version follow the request's database unless you set them.
7. **Check what you saved.** The answer's anchors carry `missing_in`: databases whose screens don't have that anchor. Fix them with `copilot_update_article`.
8. **Link TestFlights** where one walks through the same task: `copilot_list_testflights`, then `testflights` on the article.
9. **Deliver** with `copilot_deliver_request` once every article is saved. Leave the articles as drafts: the partner reviews and publishes them. Publish (`copilot_publish_article`) only when the person asks you to.

## Writing rules

* **Title**: the task, in sentence case, starting with a verb: "Receive a delivery against a purchase order".
* **Summary**: one line on what it does or when you need it.
* **Body**: one to three short paragraphs in plain words: what the task is for and the rule the business follows. Leave field names, model names, xmlids and error classes out; the reader uses Odoo, they don't build it.
* **Steps**: each does one thing and starts with a verb. Put the real labels in **bold**, as the screen shows them: "Open **Purchase › Orders** and select the order." Take labels from the views and menus, never from memory. Five to ten steps is usual.
* **Rules and limits** the code enforces (a constraint, a required approval) go in the body, in plain words, with what the user does about them.
* **Write it yourself.** Don't copy the Odoo documentation (it is CC BY-SA) or paste code comments. Keep the client's own words for their things.
* **One version**: an article is for the request database's version unless the screen and labels are the same on others.
* **Groups**: set `group_xmlids` when only some users can do the task (a manager approval), so others don't see it.
* **Modules**: set `modules` when the task needs an optional module the database may not have.
* Australian English.

## Before you deliver

* Every menu, button and field label in the steps exists in the code or the handbook.
* Every anchor came from `copilot_list_screens` and has no `missing_in`.
* No two articles cover the same task.
* If you can, have a fresh agent check the articles against the source from the start. Don't assume the first pass got it right.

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

## Gotchas

* `copilot_create_article` with `request_id` works only on requests your own AI works on, before they are delivered.
* A changed published article keeps the change until it is published again. Drafts change at once.
* A request or database outside your connection answers not found: check the team in `copilot_get_me`.
