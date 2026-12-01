# Changelog

## v0.4.0

Adds the Bible Gateway downloader used to generate JSON/SQL translation files.

- **New `bible_gateway.py`**: downloads any supported translation book-by-book from Bible Gateway and emits `<TR>_books/*.json`, `<TR>_bible.json`, and `<TR>_bible.sql`.
- **EasyEnglish Bible (EASY)**: registered explicitly, since the `meaningless` package does not ship it; verified end-to-end (66 books, 30,943 verses).
- **Omitted verses dropped**: translations that skip a verse (e.g. Mark 11:26 in EASY) no longer produce an empty row.
- **Rebuild without re-downloading**: `combine()` and `write_sql()` can regenerate JSON/SQL from existing per-book files.
- **CLI arguments**: `python bible_gateway.py EASY` downloads only the requested translations.

## v0.3.0

Brings together full Scripture querying/lookup capabilities with the OpenSong XML download and conversion pipeline.

- **Restored verse lookup & query API**: `get_verse()`, `get_passage()`, `get_chapter()`, `load()`, and domain classes (`Bible`, `Passage`, `Verse`, `Reference`).
- **Restored full-text search**: `find()` / `search()`.
- **Restored CLI query commands**: `btm get <ref>` and `btm find <query>`.
- **OpenSong XML export & download**: `download()`, `batch()`, `fetch_xml()`, `Bible.to_opensong_xml()`, `Bible.save()`, and CLI `btm download` / `btm batch` / `btm downloaded`.
- **Dual module support**: Both `import btf` and `import btm` are supported.
- **USFX converter fix**: Handles direct book children without `<p>` wrappers (e.g. Cherokee New Testament).


## v0.2.0

First release as a Python package. `pip install bible_translation_finder`.
