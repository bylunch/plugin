---
name: build-page
description: Build a new page on an existing Bylunch website, such as a landing page, a services page, an about page or a contact page with a form, in the site's own look. Use when someone asks for a new page on their Bylunch site.
---

# Build a new Bylunch page

A page is always added to a site that already exists. If `list_sites` comes back empty, tell the person to create their first site at https://app.bylunch.ai, then carry on from there.

## 1. Know what the page is for

Find out who the page is for, the one thing a visitor should do on it, and the facts it needs. Read what the person already gave you and look at the site before asking. Ask for what is missing in one message, not one question at a time.

Never make up prices, reviews, client names, numbers, awards or addresses. Leave the element out, or use words that are plainly a placeholder and tell the person where they are.

## 2. Learn the site's look

1. Call `list_pages`, then `get_page_tree` and `render_page` for the page closest to the new one, usually the home page.
2. Call `get_design_tokens` for the colours, fonts and spacing.
3. Call `list_components` and reuse the site's header, footer and cards where they exist.

## 3. Plan it, then build it

Tell the person the sections you plan, in order, one line each, with the headline you would use. Change the plan if they want something different.

- For a simple page, call `create_page_with_content` with real words.
- For a page with its own layout, call `create_page` and then `set_page_tree` once to lay it out. After that, change single elements with the `set_node` tools.
- For a form, call `create_form` first, then place it on the page.
- Use pictures from `list_media`. If there are none that fit, leave a clear space for one and say so.

Write plain headlines that say what the section is about. Use one main button per screen. Keep paragraphs short.

## 4. Check it

1. Call `render_page` for desktop and mobile. Fix overlaps, cut-off text, low contrast, tiny text and sideways scrolling.
2. Compare it with the page you started from. It should look like the same site.
3. Call `save_page_seo` with a search title and description. If the connected account may not do that, tell the person instead.

## 5. Hand it over

Say what you built and list every placeholder that needs a real picture or fact. Ask whether to publish, and call `publish_page` only after a clear yes. Then call `finish_editing` with a one-sentence summary.
