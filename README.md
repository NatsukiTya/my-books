# My books

A minimal reading tracker for iPhone: Plan, Reading and Done, with a volume number, a part, chapter and page bookmark, stars, a summary, thoughts and a list of characters.

Lists run A to Z, or newest added first.

Plain HTML with no build step. Served by GitHub Pages from the root of the main branch.

- Books are saved only in the browser on the phone (`localStorage`, key `my-books`). Nothing personal is in this repository.
- Your own cover pictures are shrunk to 240 x 360 and kept on the phone too (IndexedDB, `my-books-pictures`). Backups include them.
- The bookshelf (books placed by id, decorations, colors) is saved apart from the books, under `my-books-shelf`.
- Titles typed in the add screen are sent to openlibrary.org to find matches and covers.
- Back up saves a `.json` file; Restore reads it back and never replaces a newer copy of a book.
