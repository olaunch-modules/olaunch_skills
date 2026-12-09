---
name: olaunch-copilot
description: "How OLaunch Co-pilot works: in-Odoo help articles and TestFlights, their layers and scopes, screen anchors, Odoo versions, staging, pairing and requests, and the copilot_* MCP tools. Use when asked about Co-pilot or its articles. To write articles from a request, use olaunch-copilot-articles."
---

# OLaunch Co-pilot

Connect `https://mcp.olaunch.io/mcp` (or `https://mcp.olaunch.io/mcp/copilot` for the Co-pilot tools only) and sign in. When you connect, you choose the team and the Co-pilot level: View reads, Manage also writes and publishes.

## What Co-pilot is

A help panel inside a client's Odoo. It knows the screen the user is on and shows the articles anchored to it, with steps to tick off. It also offers TestFlights to try in their staging database. Matching happens in the client's own Odoo: the screen, the user's trail and their searches never leave it.

Articles come in layers:

* **Odoo guides**: OLaunch's own articles on standard Odoo, per version. Read only to partners.
* **Partner articles**: a support partner's, for all their clients (scope `partner`) or chosen client databases (scope `clients`).
* **Client articles**: for one client database (scope `client`).
* **The client's own**: Odoo Knowledge articles the client writes in their database. They stay in that database, out of these tools' reach.

## Tools

* Access and skills: `copilot_get_me`, `copilot_get_skill`.
* Requests: `copilot_list_requests`, `copilot_get_request`, `copilot_create_request`, `copilot_start_request`, `copilot_deliver_request`.
* Screens and TestFlights: `copilot_list_screens`, `copilot_list_testflights`.
* Articles: `copilot_list_articles`, `copilot_get_article`, `copilot_create_article`, `copilot_update_article`, `copilot_publish_article`, `copilot_unpublish_article`, `copilot_lint_article`.
* Images and videos: `copilot_create_upload_link`, `copilot_complete_upload`.

Key arguments:

* `copilot_create_article` takes `title`, `summary`, `body_md` (short Markdown) or `body_html`, `steps`, `anchors`, `scope`, `database_ids`, `odoo_versions`, `group_xmlids`, `modules`, `app`, `video_url`, `docs_url`, `testflights` and `request_id`.
* `copilot_create_request` with `update_of` (a delivered request) makes an update instead: it checks that request's articles (or `article_ids` of them) after a change to the code or handbooks. `copilot_get_request` lists them in `check_articles`.
* `copilot_update_article` takes `article_id` and only the fields to change. A list you give (steps, anchors, testflights) replaces the old one. `video_chapters` (`{"<media id>": [{"start", "name"}]}`) changes only the videos it names.
* `copilot_complete_upload` takes `file_id`, and for a video `duration` and `chapters`: `[{"start": 0, "name": "Introduction"}, {"start": "2:44", "name": "Part 2"}]`.
* `steps` are text, `{text, media}`, or `{"group": "Heading"}` entries that start a group of steps shown as its own checklist: one per way of finishing the task (see olaunch-copilot-articles). A `{"group": null}` entry after the last group starts the closing steps every way ends with.
* `copilot_list_screens` takes `database_id` (or `odoo_version`), `kind` (`menus`, `actions`, `models`), `search`, `app`, `limit` and `offset`.
* `copilot_list_articles` filters by `request_id`, `state`, `scope`, `database_id`, `odoo_version` and `search`.

## How an article is matched

* **Anchors** say where an article shows. Each names a `model`, a window `action` xmlid or a `menu` xmlid (at least one), and `view_types` (`list`, `form`, `kanban`, ...; empty means any). A menu matches its child menus too. An anchor that names a menu matches only on that menu or below it, and falls back to its model only when the screen has no menu.
* Take anchors from `copilot_list_screens`: the menus, actions and models the client database itself reported. An anchor its catalogue doesn't name never matches there; `copilot_get_article` lists those databases in each anchor's `missing_in`.
* A menu that runs a server action: anchor the menu and the model, and leave the action out.
* `global: true` shows an article on every screen, at low weight. Keep it for the few articles that are really about everything.
* **Versions**: `odoo_versions` lists the versions an article is for; empty means every version. A database only sees articles for its own version (`copilot_get_me` gives it).
* **Who sees it**: `group_xmlids` (empty: everyone), `modules` (shown only when every module listed is installed) and, for one client, company ids. The panel also hides an article when the user can't read its model.

## Drafts, publishing and requests

* A new article is a draft. Drafts reach no client until they are published.
* `copilot_lint_article` checks an article's wording (lengths, filler, developer words, mixed ways of doing the task) by `article_id` or from the fields you'd save, and with `database_id` its menu paths. Saving answers with the same `lint`; `copilot_publish_article` refuses an article with lint errors.
* Changing a published article keeps the change apart (`pending_values`) until it is published again, as in the portal. `copilot_publish_article` publishes it with the changes; `copilot_unpublish_article` makes it a draft again.
* Publishing is checked against your connection: the article as it will be must be within the clients your connection reaches. A connection limited to some clients can't write for all clients.
* **Requests**: a partner asks for articles from a client's code or handbooks, written by OLaunch (`writer: olaunch`, priced) or by their own AI (`writer: own`, free). You work only the `own` ones: start, write drafts on it, deliver. The partner reviews and publishes them.

## TestFlights and staging

* A TestFlight is a guided scenario the user plays in their **staging** database, never in production. Co-pilot offers it on an article ("Try it in staging") when the client has a staging database linked.
* Link TestFlights with `testflights: [{scenario_id, odoo_versions}]` from `copilot_list_testflights`. A link with no versions follows the article's; one with versions is for those only, within the article's.
* An article for several versions can link a different TestFlight for each.

## Pairing

* A client database pairs with Co-pilot from the portal (Co-pilot › Databases, a pairing code). Until it pairs, it has no catalogue and no version, and its articles reach nobody.
* A staging database is paired on its own and linked to its production database.

## Gotchas

* A request, article or database outside your connection answers not found.
* `copilot_start_request` and `copilot_deliver_request` refuse a request OLaunch works on.
* Handbook download links work for an hour. Fetch the files straight away.
* Images: `copilot_create_upload_link` gives one upload link per region the article's databases are in. PUT the same bytes to each, call `copilot_complete_upload` for each `file_id`, then use the `media` id in a step's `media` or as `<img data-id="MEDIA_ID" alt="..."/>` in `body_html`. A video in a step's `media` plays in the step, with its chapters listed under the player.
* Odoo guides are OLaunch's: you can read published ones but not change them.

## Portal

Partners manage articles and requests in the OLaunch portal, under Co-pilot.
