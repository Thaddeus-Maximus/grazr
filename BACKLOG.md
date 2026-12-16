*Anything that is an unchecked checkbox is ready to be worked on - bullet points are not ready to be worked on*
# Features
- [ ] 
# Bugs
- [x] every screen is giving messages about "This editor has an unsaved draft, but the page changed since it was saved." — conflict choice is now only offered for file-backed editors (raw note / properties), where the file can actually change underneath; other forms restore quietly. Snapshot comparison also ignores checkbox DOM order.
- [x] generally, need to fine-tooth-comb and iron out inconsistencies. add a list of cleanups that we can do here in the product backlog. — list below.
- [x] "stopped feeding" doesnt seem to be retroactive — a stop dated before a rate started was processed first and the rate then ran forever; backdated stops now cancel it.

# Cleanups
- [ ] `docs/QUESTIONS.md` Q8 still says "leave empty herds occupying + lint", but `docs/DECISIONS.md` D-8 was revised to auto-close occupancies when the last animal leaves. Reconcile the docs; the `empty-occupying` warning in `derive.py` is now nearly unreachable.
- [ ] `writes.new_note()` disambiguates same-minute files with a `-2` suffix. `dates.parse_filename()` now accepts that suffix, but the cleanest fix may be to bump the timestamp/minute instead so a filename always reads as its own date. Decide one convention and document it.
- [ ] `note_edit.html` still says "If Obsidian saves this file too, the last save wins." Now that drafts offer a conflict choice, update the wording.
- [ ] `create.html` auto-selects the first configured series, despite the first option being "untagged (give it a name)". Make the default explicit or stop auto-selecting.
- [ ] `bulk.html` uses field names like `note:orange-010` while the rest of the forms use `snake_case` (`when_date`, `qty`, `comment`). Pick one convention for form field names.
- [ ] The bulk page's per-animal note inputs don't get `[[`/`#` completion or photo drop, unlike `textarea[data-editor]` in the note editors. Reuse the editor helper or intentionally document the difference.
- [ ] `r_bulk()` duplicates `r_new_note()`'s `?when=` prefill parsing. Extract a helper.
- [ ] `list.html` remembers `cols` in localStorage but `sort` only in the URL; filters live in neither. Pick one persistence model for list view state.
- [ ] `error.html`'s Back link uses `javascript:history.back()`. Provide a real link fallback (e.g. to `/`) for when there is no history.
- [ ] `app.js` defines `MONTHS` twice (`sortValue` and `shortDate`). Share one table.
- [ ] `r_bulk_save()` validates ticked animals against current herd members, but `/move-animals` accepts arbitrary IDs. Make link validation consistent across write handlers.
- [ ] `api.feed_ledger()` is recomputed per feed inside `herd_feed()` (O(feeds × events)); cache a ledger per call if feed pages ever feel slow.
