# HTML & CSS Practice

A collection of nine small web pages that build up from basic HTML text formatting to CSS styling, Flexbox layouts and the Bootstrap grid. Each file is standalone and can be opened directly in a browser.

## Contents

| File | Topic | What it demonstrates |
|------|-------|----------------------|
| `test01.html` | HTML basics | Headings (`h1`–`h3`), paragraphs, line breaks, `strong`, `em`, `u`, ordered and unordered lists |
| `test02.html` | Inline CSS | Styling with `style=""` attributes: backgrounds, linear gradients, borders, padding, `display: inline-block`, `text-align`, fixed and percentage widths |
| `test03.html` | CSS classes | The same page refactored into a `<style>` block: `.adjective` class, `:hover` effects with `transition`, and one class per paragraph block |
| `test04.html` | CSS selectors | Extends `test03` with descendant selectors (`.paragraph1 .adjective`), hover on the parent affecting children, and a reusable `.bordered` class |
| `test05.html` | Flexbox rows | `display: flex` with `flex-grow` and `flex-basis`, fixed-width vs flexible blocks, Font Awesome 6 icons |
| `test06.html` | Flexbox columns | `flex-direction: column` with `align-items` and `justify-content` (`flex-start`, `flex-end`, `center`, `space-evenly`, `stretch`) |
| `test07.html` | Bootstrap grid | The 12-column grid with `col-*` and `offset-*` classes |
| `test08.html` | Bootstrap utilities | `test06` rebuilt with Bootstrap utility classes (`d-flex`, `flex-column`, `m-2`, `p-2`, `align-items-*`, `justify-content-*`) |
| `test09.html` | Flexbox layout | A character card built from nested flex containers: image and title on the left, text and stats on the right |

## Technologies

- HTML5
- CSS3 (inline styles, `<style>` blocks, Flexbox, gradients, transitions)
- [Bootstrap 5.0.2](https://getbootstrap.com/) (`test07`, `test08`)
- [Font Awesome](https://fontawesome.com/) icons (`test05`, `test06`, `test08`, `test09`)

Bootstrap and Font Awesome are loaded from a CDN, so an internet connection is needed for the grid styles and icons to appear.

## How to run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```
2. Open any file in a browser, for example:
   ```bash
   open test01.html        # macOS
   start test01.html       # Windows
   xdg-open test01.html    # Linux
   ```
   Or simply double-click the file.

No build step or dependencies to install.

## What I practiced

- Structuring documents with semantic HTML tags
- Moving from inline styles to reusable CSS classes
- Using selectors, pseudo-classes and `transition` for hover effects
- Laying out pages with Flexbox, including nested flex containers
- Building the same layouts with Bootstrap utilities and the grid system

## Notes

- `test05.html` and `test09.html` contain some Russian text labels.
- `test09.html` loads its image from an external URL, so it needs a connection to display.
