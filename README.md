# ModelsList

The list of local AI models that the **Racoonr Preview** app shows, kept online so the app can stay up to date
without a new version of the app.

## What the file is

`catalogue.json` is one JSON file. It lists each model the app knows about: its name, what it is good at, its
size, the exact model file the app uses (the Q4_K_M build, with its size and checksum), the makers' published
scores and short tags (such as coding or tool calling), each checked against the maker's own page and linked to
it, and the speed and energy we measured on our own test laptop.

It holds only public facts about the models and our own measurements (from our test laptop). It holds nothing
about the PC of anyone using the app.

The app reads it from this address:

```
https://raw.githubusercontent.com/AkshayReddyGujjula/ModelsList/main/catalogue.json
```

## When the app checks it

- Only while the switch **Settings › Privacy & online › Check for new models** is on. It is on by default.
- Once when the app starts, then every 6 hours while it stays open. **Check now** in Settings checks straight away.
- The app sends a plain download request. Nothing about the PC is sent.
- The app also has its own built-in copy of the list, so it works with no network at all.

## When the app takes a new version, and when it ignores it

The app takes the file only if all of these are true:

- it is a JSON file with `"schema_version": 1`;
- its `serial` is a whole number **higher** than the serial of the list the app already has;
- it has at least one usable model (with an `id`, a `name` and the Q4_K_M file size);
- it is 5 MB or smaller (5,000,000 bytes) and arrives within 15 seconds.

Otherwise the app keeps the list it has, with no error box. That covers: no network, a broken file, a web page
instead of JSON, a file over 5 MB, and a serial that is the same or lower. A file with a `schema_version` above 1
shows "This model list needs a newer Racoonr" and the app keeps its current list.

Models that are new in a taken version get a "New" badge on the Models page until the user has seen them.

## How to publish an update

1. **Make the new list.** In the team repo, either rebuild it with the build script
   (`app/tools/catalogue`, run `python build_catalogue.py`; it raises the serial by one when the content
   changes), or edit a copy of `catalogue.json` by hand.
2. **Raise `serial` by one** if you edited by hand. The app ignores a file whose serial is not higher, so a
   version can never be taken back by lowering the serial. To undo a change, publish a fixed file with a
   higher serial.
3. **Check it** before you publish, from `app/tools/catalogue` in the team repo:
   - `python build_catalogue.py --validate <path to the new catalogue.json>` (the app's own rules);
   - `python -m unittest discover -s tests` (the list's tests).
4. **Commit and push** the new `catalogue.json` to `main` here. Every copy of the app that checks will take it at
   its next check.

A daily automatic update is planned for later. For now the list is updated by hand.
