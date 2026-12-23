# Kanz dynamic collections

This repository's `testing` branch holds JSON read by Kanz when it opens or returns to the foreground. Add a `.json` file in `sholawat/`, `syair/`, `doa/`, or `other/` to add a reading. The app discovers files in those folders and caches each complete collection on the phone. Each file can contain one item like the examples here.

Every item needs a unique `item_id`, a `title`, and a nonempty `content` list. Every content block needs `item_id`, `order`, `type: "text"`, at least one Arabic line in `arabic`, and an Indonesian `translation_id`. `latin`, `translation_eng`, `subtitle`, `group`, and item `order` are optional. The contract is in [`schema/content-item.schema.json`](schema/content-item.schema.json).

For example, copy [`syair/data.json`](syair/data.json) to `syair/new-title.json`, then change its IDs, title, Arabic, and translation. Keep IDs stable after publishing so bookmarks continue to point to the same reading. You do not need to edit a manifest to add a file.

The sample prayer is from [Al-Baqarah 2:201](https://quran.muhammadiyah.or.id/al-baqarah/201).

## More examples

Each folder now has three independent readings. `sholawat/ya-rabbi-sholli.json` demonstrates two content blocks in one reading; `other/istighfar.json` demonstrates the optional `latin` field. The two additional prayers are from [Ali Imran 3:8](https://quran.muhammadiyah.or.id/ali-imran/8) and [Al-Baqarah 2:286](https://quran.muhammadiyah.or.id/al-baqarah/286). Edit or remove one file without rewriting the other readings in its folder.
