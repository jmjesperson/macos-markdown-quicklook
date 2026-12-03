# Proposal

## Why

The preview capped the article at 980px, GitHub's page width. Making the Quick Look window wider only added empty margins, so a table wider than the article stayed clipped. That table is a horizontal scroll area, as on GitHub, but macOS hides overlay scrollbars until you scroll, so the cut-off column looked lost rather than scrollable. @jmjesperson asked on 2026-12-03 to remove the width cap everywhere and keep a scrollbar visible on wide content.

## What Changes

- The article fills the Quick Look window's width instead of stopping at 980px. The padding stays the same.
- Wide tables and code blocks always draw a horizontal scrollbar instead of the hidden macOS overlay scrollbar.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `quicklook-preview`: adds requirements for using the window's full width and for showing that wide content scrolls.

## Impact

- `Packages/MarkdownRenderer/Sources/MarkdownRenderer/Resources/page.css` only. No Swift changes. Page snapshots don't include CSS, so they don't change.
- The preview no longer matches GitHub's 980px page width in a wide window. Element rendering is unchanged.
