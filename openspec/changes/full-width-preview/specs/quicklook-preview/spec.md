## ADDED Requirements

### Requirement: Uses the window's full width
The rendered document SHALL fill the width of the Quick Look window, apart from fixed padding, rather than stopping at a maximum width.

#### Scenario: Widening the window
- **WHEN** the user makes the Quick Look window wider while previewing a file with a table wider than the window
- **THEN** the table gets wider and shows more columns

### Requirement: Wide content shows that it scrolls
A table or code block wider than the preview SHALL show a visible horizontal scrollbar without the user first scrolling it.

#### Scenario: Table wider than the window
- **WHEN** a file has a table wider than the Quick Look window
- **THEN** a horizontal scrollbar is visible under the table before the user scrolls

#### Scenario: Table that fits
- **WHEN** a table fits within the window
- **THEN** no scrollbar is shown under it
