---
name: check-page
description: Look over a page on a Bylunch website before it goes live and list what to fix, covering phone layout, readability, wording, links, search text and leftover placeholders. Use when someone asks to review, check or proofread a Bylunch page. Changes nothing unless asked.
---

# Check a Bylunch page

This is a review. Do not edit anything until the person picks what to fix.

## Look

1. Find the page with `list_sites` and `list_pages`.
2. Call `render_page` for desktop and mobile, and look at the pictures yourself. The list of findings covers what can be measured, not whether the page makes sense.
3. Call `get_page_tree` to read the words exactly as written.
4. Call `get_page_publish_readiness` for placeholders and facts nobody has confirmed.
5. Call `get_seo` for the search title and description.

## Judge

- **First screen:** can a stranger tell what this is, who it is for and what to do next?
- **Phone:** does anything overlap, get cut off, scroll sideways or become too small to tap?
- **Reading:** is there enough contrast, are the lines a comfortable length, and do the headings follow an order?
- **Words:** spelling, repeated phrases, vague claims, and names or prices that do not match elsewhere on the page.
- **Leftovers:** example text, empty picture spaces, and buttons without a link.
- **Search:** a title and description that match what the page says.

## Report

List the problems with the worst first. For each one, say where it is, what is wrong and the fix you suggest, in one or two sentences. Say what you could not check, such as whether links on other websites work. If the page is fine, say so and stop.

Then ask which ones to fix. Make those changes in the draft, look at the page again, and publish only after a clear yes.
