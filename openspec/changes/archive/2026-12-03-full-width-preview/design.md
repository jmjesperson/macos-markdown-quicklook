# Design

## Context

`page.css` wraps `github-markdown-css` in the layout its readme recommends: `max-width: 980px; margin: 0 auto`. `github-markdown-css` makes tables (`display: block; max-width: 100%; overflow: auto`) and `pre` blocks (`overflow: auto`) scroll horizontally. In WebKit on macOS those scroll areas use overlay scrollbars, which stay hidden until the user scrolls.

## Decisions

### 1. Drop the article's max-width

Remove `max-width: 980px` from `.markdown-body` and keep its padding and `min-width`. A wider Quick Look window then makes wider tables and code blocks fit. `PreviewProvider` still asks for a 980×800 window to start, so the first view looks as before. **Alternative considered:** lift the cap for tables only, which keeps prose at GitHub's line length. @jmjesperson chose the full-width layout.

### 2. Styled WebKit scrollbars on tables and code blocks

Once an element styles `::-webkit-scrollbar`, WebKit draws a classic scrollbar there instead of an overlay one, and it shows whenever the content overflows. The styles target `.markdown-body table` and `.markdown-body pre`, the two elements `github-markdown-css` makes scroll. Colors come from `github-markdown-css`'s `--borderColor-default` and `--fgColor-muted` variables, so they follow light and dark. Only the horizontal size is set because these elements never scroll vertically. The page's own scrollbar keeps the system style. **Alternative considered:** a fade at the edge that scrolls, using `background-attachment: local`. It's subtler, but it doesn't show how far the content goes.
