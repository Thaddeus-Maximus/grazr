*Anything that is an unchecked checkbox is ready to be worked on - bullet points are not ready to be worked on*
# Features
- [ ] 
# Bugs
- [x] every screen is giving messages about "This editor has an unsaved draft, but the page changed since it was saved." — conflict choice is now only offered for file-backed editors (raw note / properties), where the file can actually change underneath; other forms restore quietly. Snapshot comparison also ignores checkbox DOM order.
- [x] generally, need to fine-tooth-comb and iron out inconsistencies. add a list of cleanups that we can do here in the product backlog. — list below.
- [x] "stopped feeding" doesnt seem to be retroactive — a stop dated before a rate started was processed first and the rate then ran forever; backdated stops now cancel it.

# Cleanups
- [x] `docs/QUESTIONS.md` Q8 still says "leave empty herds occupying + lint", but `docs/DECISIONS.md` D-8 was revised to auto-close occupancies when the last animal leaves. Reconcile the docs; the `empty-occupying` warning in `derive.py` is now nearly unreachable.
	- lets auto-close occupancies
	- Q8 now points at D-8; the warning stays as a fallback only.
- [x] `writes.new_note()` disambiguates same-minute files with a `-2` suffix. `dates.parse_filename()` now accepts that suffix, but the cleanest fix may be to bump the timestamp/minute instead so a filename always reads as its own date. Decide one convention and document it.
	- A suffix is fine and solves in all cases, no need to do this
	- Documented the suffix as grazr's collision convention in SPEC §5.2.
- [x] `note_edit.html` still says "If Obsidian saves this file too, the last save wins." Now that drafts offer a conflict choice, update the wording.
- [x] `create.html` auto-selects the first configured series, despite the first option being "untagged (give it a name)". Make the default explicit or stop auto-selecting.
- [x] The bulk page's per-animal note inputs don't get `[[`/`#` completion or photo drop, unlike `textarea[data-editor]` in the note editors. Reuse the editor helper or intentionally document the difference.
- [x] `r_bulk()` duplicates `r_new_note()`'s `?when=` prefill parsing. Extract a helper.
- [x] `list.html` remembers `cols` in localStorage but `sort` only in the URL; filters live in neither. Pick one persistence model for list view state.
	- URL only now: shareable, and Back/Forward restores what was on screen.
- [x] `error.html`'s Back link uses `javascript:history.back()`. Provide a real link fallback (e.g. to `/`) for when there is no history.
- [x] `app.js` defines `MONTHS` twice (`sortValue` and `shortDate`). Share one table.
- [x] `r_bulk_save()` validates ticked animals against current herd members, but `/move-animals` accepts arbitrary IDs. Make link validation consistent across write handlers.
	- `/move-animals` now checks each ID is an animal and rejects empties/duplicates.
- [x] `api.feed_ledger()` is recomputed per feed inside `herd_feed()` (O(feeds × events)); cache a ledger per call if feed pages ever feel slow.
	- No change needed: a feed page builds its own ledger once and passes it to `feed_status`; `herd_feed` builds one per feed. Revisit only if profiling shows a real cost.
