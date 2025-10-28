## 📘 **Change Log — Bibby CLI v0.2**

> > ### Update: `feat(book-commands): implemented author search flow and Bibby dialogue system`

> > **Date:** October 28, 2025
> >  **Author:** Leo Penrose

> > ------

> > ### 🧩 Summary

> > This release expands Bibby’s interactive capabilities with a complete **Author Search Flow** and the foundation of his **dialogue system**.
> >  Bibby can now search by author, display styled search results, recommend shelf placements, and ask for user confirmation — all with his modern librarian voice.

> > ------

> > ### ✨ New Features

> > - **Author Search Flow**
> >   - Users can now search for books by author name through an interactive prompt.
> >   - Displays formatted results with title, shelf, and availability.
> >   - Added graceful “no results found” responses using Bibby’s voice lines.
> > - **Bibby Dialogue System**
> >   - Introduced conversational prompts for recommending shelves and confirming placements.
> >   - Added dynamic responses for search outcomes (found / not found / check-out options).
> >   - Developed tone variations (Friendly, Conversational, Playful, Technical) for contextual output.
> > - **UI & Style Enhancements**
> >   - Implemented ANSI color styling for Bibby’s identity marker `</>` and multi-tone dialogue.
> >   - Improved formatting for multi-line output and readability.
> > - **Code Architecture**
> >   - Organized dialogue strings into contextual response lists for randomization.
> >   - Prepared framework for future search flows: **Title**, **Genre**, **Shelf**, **Status**, and **Show All Books**.

> > ------

> > ### 🧱 Technical Details

> > - Built with **Spring Shell 3.4.1 ComponentFlow**.
> > - Added modular `List<String>` voice banks for Bibby’s speech variations.
> > - Uses randomization for natural, non-repetitive dialogue.
> > - Updated book command flow logic and prompt handling.

> > ------

> > ### 🧭 Next Steps

> > - Implement remaining search types: **Title**, **Genre**, **Shelf**, **Status**, **Show All**.
> > - Create `BibbyVoice` helper class for centralized voice control and easy tone adjustments.
> > - Add persistence for shelf assignments and check-out state tracking.
> > - Continue refining Bibby’s tone and phrasing to balance warmth and clarity.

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
