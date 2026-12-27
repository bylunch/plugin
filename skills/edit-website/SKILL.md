---
name: edit-website
description: Change an existing page on a Bylunch website, such as its words, pictures, colours, spacing or sections, then publish it if the person agrees. Use when someone asks to update, fix, rewrite or restyle a page of their Bylunch site.
---

# Edit a Bylunch page

## 1. Find the page

1. Call `get_current_user` to see the person's name and current workspace. Change workspace with `switch_organization` only if they ask for another one.
2. Call `list_sites`, then `list_pages` for the site. If two pages could be the one they mean, ask which.
3. Call `get_page_tree` to read the page: every element, its words and its main styles.
4. Before changing how anything looks, call `get_design_tokens` and use the site's own colours, fonts and spacing.

## 2. Make the change

- For a big change, first call `name_canvas_page_version`, so there is a version to go back to.
- Change one element at a time: `set_node_text` for words, `set_node_style` for looks, `set_node_layout` and `set_node_sizing` for position and size.
- Use `add_section`, `update_section` and `reorder_sections` only when `get_page_tree` says the page is made of sections.
- For words or pictures inside a shared component, use `hold_instance_wording`, which changes this page only and waits for publishing.
- Do what was asked and leave the rest of the page alone. If you see another problem, mention it instead of fixing it.
- Never invent facts for the page: prices, names, reviews, awards, dates or opening hours. Ask for them.

## 3. Look at it

Call `render_page` for desktop and mobile. Look at the pictures as well as the list of findings, and fix what the change broke. Each account has a daily number of pictures, so look after a round of changes, not after every edit.

## 4. Publish, if they say yes

1. Say in a sentence or two what changed.
2. Call `get_page_publish_readiness` and pass on anything it says still needs a look.
3. Ask whether to publish. Call `publish_page` only after a clear yes. Without one, the change stays in the draft and visitors see no difference.
4. Call `finish_editing` with a one-sentence summary.

## What goes live at once

Page edits wait in the draft. These do not, so say what will change and get a yes first: site colours and other design tokens, fonts, the brand, global styles, forms and shared components. A page's search title and description also go live at once on a published page, unless you call `save_page_seo` with `holdUntilPublish: true`.

## If a tool says no

- "Not done yet": nothing has changed. Tell the person what would be lost, and call again with `confirmedByUser: true` only if they agree.
- `PLAN_LIMIT_REACHED`: the plan's allowance is used up. Say so and stop.
- `PLAN_FEATURE_LOCKED`: that feature is not in their plan. Say so and carry on with the rest.
