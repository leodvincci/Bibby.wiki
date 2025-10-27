## [0.2] - 2025-10-27
### Added
- Introduced full `book` command suite under the CLI command group.
- Commands include:
  - `book add`
  - `book search`
  - `book list`
  - `book check-in`
  - `book check-out`
  - `book assign-shelf`
  - `book suggest-shelf`
- Implemented `ComponentFlow` interactivity for `book add` (collects title, author, genre, and year).
- Added help descriptions and placeholder console output for all commands.

### Notes
- Other commands are placeholders; logic and data persistence will be implemented in the next release.
- This version establishes the structure, naming conventions, and documentation for the Book Command Suite.

---

## [0.1] - 2025-10-25
### Added
- Initial `book check-out` command specification (flag-based prototype)
