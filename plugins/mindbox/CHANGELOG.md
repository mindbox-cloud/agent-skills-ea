# Changelog

## 1.0.0

First Early Access release. The same five skills as the main marketplace, at their latest
state: changes reach this channel before they reach
[agent-skills](https://github.com/mindbox-cloud/agent-skills), and may still change before
they do.

- **`/mindbox:flow-create`** — designs a marketing scenario from a plain-language description,
  fills and wires its blocks, verifies each one by reading it back, and hands the flow over as
  a draft with a link and a checklist of what is left to a human.
- **`/mindbox:filter-build`** — builds an audience filter from a request, validates it on the
  platform and returns a link to the list when one is available; it also edits an existing
  filter.
- **`/mindbox:filter-explain`** — explains in plain words which audience a filter selects,
  where its limits are, and what could not be interpreted.
- **`/mindbox:email`** — lays out an email for the Mindbox visual editor: structure, text,
  images, buttons, styles, personalization and product rows, with an unsubscribe link. Newer
  here than in the main marketplace: editor blocks are edited through their own settings,
  images are always placed through the project gallery, and dividers follow the editor's real
  rules.
- **`/mindbox:email-ops`** — creates and edits campaigns, finds or uploads images in the
  project gallery, previews the email, saves it into the campaign and sends a test to the
  project's test recipients.

Nothing is launched or sent to customers, no campaign is activated or deleted, and no filter is
saved as a segment. Saving an email, editing a campaign and a test send each wait for your
explicit confirmation.

Install either this marketplace or the main one, not both: both ship a plugin named
`mindbox`, and their commands would collide.

```
/plugin marketplace add https://github.com/mindbox-cloud/agent-skills-ea
/plugin install mindbox@mindbox-cloud-plugins-ea
```

```
codex plugin marketplace add mindbox-cloud/agent-skills-ea
codex plugin add mindbox@mindbox-cloud-plugins-ea
```

## 1.1.0

- **`/mindbox:analytics`** — new: answers questions about a project's figures from its
  analytics data — a metric, why it changed, how a campaign or a flow performed, a summary
  of a period. Answers follow fixed rules, end with the matching report in the admin menu,
  and give no benchmark without a named source.

## 1.2.0

- **`/mindbox:whypromo`** — new: explains in plain language why a promotion did not apply to an
  order, gave no benefit or gave less than expected. Takes the explanation link from the admin panel
  or a promotion link with an order number, names one reason and who to go to, and gives the detailed
  version on request. Read-only; it never shows the customer's promo code.

## 1.2.1

- **`/mindbox:analytics`** — the report link is now built from the project's admin address.
- **`/mindbox:whypromo`** — works over the client connection: no project name in tool calls
  unless a tool asks for one.

## 1.3.0

Emails catch up with the main marketplace.

- **`/mindbox:email`**
  - Reads each element's attributes, defaults and allowed values from the editor's reference
    served by the `wiki` tool, instead of a copy bundled with the skill. When the reference
    cannot be read, it stops rather than guesses.
  - Builds an email from a saved template.
  - Takes a block from the editor's library and changes its settings; a block shared between
    emails is inserted as is, without editing its content.
  - Shows a block or a row only to a segment of customers.
  - Uses the project's custom fonts, keeps the segments and fonts of an email it edits, and
    changes shared styles field by field.
  - Lays out an email from a mockup by the role and position of each element, and asks which
    width to take when the mockup's differs from the email's.
  - Adds an unsubscribe link to every new email, except a transactional one or one whose
    wrapper or campaign settings carry the link.
- **`/mindbox:email-ops`**
  - Creates, edits and copies saved templates.
  - Shows a preview after every change, and before sending, a short list of what the campaign
    still needs.
  - Takes the parameter names for reading, previewing and saving an email from the tools
    themselves, so it keeps working as the project's MCP server updates its email tools.

Emails now also need the `wiki` tool of the project's MCP server.

Setup: the Mindbox MCP server has one address for everyone, https://mcp.mindbox.ru. Add it as a
custom connector and choose the project when you sign in — there is no separate server per
project anymore.

## 1.4.0

Filters run on the filter tools of the project's MCP server: `entities_search`,
`filter_compile_core` and `filter_json_to_sql_core`. The server is retiring the filter tools
the earlier skills called, so update the plugin — earlier versions of `/mindbox:filter-build`
and `/mindbox:filter-explain` stop working once those tools are gone.

- **`/mindbox:filter-build`**
  - Finds the records a filter needs — brands, segments, promotions and the like — with
    `entities_search`, all in one step before the draft, and keeps each chosen hit as it came.
    A search shows up to ten hits per catalogue; when there are more, it narrows the query
    instead of paging through the catalogue.
  - Checks and builds the filter in one `filter_compile_core` call. When the platform reports
    a problem, it applies the suggested repair only if the repair changes how a condition is
    written, never which condition or record it is.
  - Reads an existing filter for editing with `filter_json_to_sql_core` and names the
    conditions it could not read.
- **`/mindbox:filter-explain`** reads the filter with `filter_json_to_sql_core`, looks up the
  records it refers to before naming them, and names the conditions it could not read.
- **`/mindbox:email-ops`** uses a filter for recipients only when the platform confirmed it.

To update in Claude Code: `/plugin marketplace update mindbox-cloud-plugins`, then
`/plugin update mindbox@mindbox-cloud-plugins`.

The README now names the `wiki` tool that emails need.

## 2.0.0

Scenarios run on the flow tools of the project's MCP server — `flow_query`, `flow_save` and
`flow_manage` — with the `flows` reference in the `wiki` tool. The server is retiring the flow
tools the earlier skill called, so update the plugin: earlier versions of
`/mindbox:flow-create` stop working once those tools are gone.

- **`/mindbox:flow-create`**
  - Reads and changes a scenario with one script per save. Every save is previewed first, then
    checked by reading the block back; the parts the save itself does not compare — the steps,
    the condition, the start event, the schedule and the scenario's settings — the skill reads
    and checks itself.
  - A save refused because someone changed the scenario meanwhile is rebuilt from a fresh read,
    and an edit someone else made right after a save is kept, not overwritten.
  - A mailing for a send step is created in the channel the step sends through — push, SMS, a
    universal channel and the other channels a campaign can be created for — not only email.
  - A test run starts only on the version you accepted and only when every mailing the version
    uses is ready to send, and the offer says that a test run activates the mailings already
    ready to send. A mailing whose step is in test mode is named separately.
  - The hand-over links to the exact draft version, and says so when a scenario's trigger is not
    yet confirmed after a quick change.
- **`/mindbox:whypromo`** explains external promotions in a max-benefit group: a discount
  dropped for one line while the promotion still applied to its other lines, a discount kept
  on only part of a line's items because another promotion took the rest, a promotion the
  group itself left out, a promotion left without lines because the group's discount cap ran
  out, and a promo code whose pool is archived.
- **`/mindbox:email`** and **`/mindbox:email-ops`** — each description now says when the other
  skill is the right one.

Update the plugin in your client to get the new version.
