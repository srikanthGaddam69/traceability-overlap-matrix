# Overlap Matrix

A single-file, offline web tool that shows **who shares what**. Load any table of items (requirements, tests, defects, risks…) where one column lists one or more categories (team, component, owner, subsystem…).

Open `OverlapMatrix.html` in a browser, load an `.xlsx` or `.csv`. Nothing is uploaded.

## Reading the matrix
- **Diagonal (yellow)** – items allocated to that category *only*.
- **Other cells** – items allocated to *both* the row and column category.
- **Total** – all items allocated to the row's category.
- Click any cell to list the item IDs (copy / download CSV).

## Features
- Auto-detects sheet, header row, ID, category and filter columns (all changeable)
- Separator: newline, comma, semicolon, slash, pipe or custom
- Multiple filter columns with per-value tick boxes
- Focus on one category or view all; counts or % of row
- Data-quality panel (unassigned, duplicate IDs, spelling variants)
- Export CSV, Excel (.xlsx) and a styled HTML report
- Settings remembered in the browser
