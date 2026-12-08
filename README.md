# WP A11y Headings Focus

Adds `tabindex="-1"` to every **Heading** block on the front end.

## Why

`tabindex="-1"` makes an element **focusable by script and by in-page links, without adding it to the Tab order**. For headings, that means:

- In-page links (`#section-2`, tables of contents, "skip to" links) move keyboard focus to the heading. The next Tab continues from there, and screen readers start reading from it.
- Scripts can call `heading.focus()`, for example to move focus to a section after it loads.

Keyboard users still Tab only between interactive elements; headings are never Tab stops.

## Requirements

- WordPress 6.5 or later (uses `WP_HTML_Tag_Processor` and the block-specific render filter).
- PHP 8.2 or later.

## Installation

1. Copy or clone the `wp-a11y-headings-focus` folder into `/wp-content/plugins/`.
2. Activate **WP A11y Headings Focus** on the **Plugins** screen.

There are no settings, and no build step.

## Files

| File | Purpose |
|---|---|
| `wp-a11y-headings-focus.php` | The whole plugin: one render filter |

## How it works

`add_tabindex_to_heading_block( $block_content )` is hooked to **`render_block_core/heading`**, so it runs only for Heading blocks, as each one is rendered:

1. Returns the HTML unchanged if it's empty.
2. Uses `WP_HTML_Tag_Processor` to find the first tag with the class `wp-block-heading` (the `<h1>`–`<h6>` that core outputs).
3. Adds `tabindex="-1"` **only if the heading has no `tabindex` already**, so a value an author set deliberately is kept.

`WP_HTML_Tag_Processor` edits attributes in place without re-parsing or re-serialising the rest of the HTML, so the block's markup is otherwise untouched.

## Contracts

- Relies on core's Heading block output having the class `wp-block-heading` (core adds it to every Heading block).

## Notes for theme developers

- **Focus styles:** clicking a focusable heading's text focuses it. Style focus with `:focus-visible` (not `:focus`) so mouse users don't see a focus ring on click, while keyboard and in-page-link focus still shows one.
- **Other headings aren't affected:** headings from other blocks (Post Title, Query Title, captions created by the Table Enhancements plugin, or headings in custom HTML) don't get `tabindex`. Add them yourself if they're link targets.

## Testing checklist

- [ ] View source: Heading blocks have `tabindex="-1"`; a heading with an existing `tabindex` keeps it.
- [ ] Following an in-page link to a heading's anchor, then pressing Tab, moves to the first link *after* that heading.
- [ ] Tab never stops on a heading.
- [ ] Non-heading blocks are unchanged.

## License

GPL-2.0-or-later.
