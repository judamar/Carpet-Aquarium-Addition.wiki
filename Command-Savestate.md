# How to use the `/savestate` command

## Usage

```
/savestate <b1|b2>
```

Enable it with `/carpet commandSavestate true`. It does not need op.

## Description

Turns the blank book and quill in your main hand into a signed savestate book: 50 pages of fixed text that compresses badly, so the book takes a lot of space in the saved chunk or player data. The title is `b1` or `b2` and you are the author.

There are two different books. Alternate `b1` and `b2` when you store them, because identical books next to each other compress very well and lose most of their size.

* **Survival:** each command uses one book and quill. A book that already has text is refused, so you cannot overwrite your own by mistake.
* **Creative:** `/savestate` gives both signed books, no book and quill needed.

## Example

```
/carpet commandSavestate true
/savestate b1
/savestate b2
```

Hold a new book and quill for each one.

## Related rules

* `disableBookBan`, `saveSavestates` and `whereToChunkSavestate` in [Carpet Rules](Carpet-Rules).
