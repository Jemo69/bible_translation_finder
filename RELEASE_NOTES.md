Adds the Bible Gateway downloader that generates JSON/SQL translation files, with EasyEnglish support.

**New `bible_gateway.py`** — downloads a translation book-by-book from Bible Gateway and writes `<TR>_books/*.json`, `<TR>_bible.json`, and `<TR>_bible.sql` for the whole 66-book canon.

**EasyEnglish Bible (EASY)** — registered explicitly because the `meaningless` package does not ship it. Verified end-to-end: 66 books, 30,943 verses, SQL reloads row-for-row into the JSON.

**Fixes** — translations that omit a verse (Mark 11:26 in EASY) no longer emit an empty row; empty verses are dropped when combining and when writing SQL.

**Faster iteration** — `combine()` and `write_sql()` rebuild JSON/SQL from already-downloaded books, and `python bible_gateway.py EASY` downloads only the translations you name.

Note: generated Bible text is not redistributed with this repository. Run the script yourself; check the translation's licence before publishing output.
