Closes [#1526](https://github.com/dpologdvinity/daydaze/issues/1526)

The Car meets launcher and the board's buttons were raw `<button>`s (unstyled white box). They now use the UI kit `Button`.

Checked: eslint and prettier on the file; the existing `tests/client.spec.ts` locator is by role and name, so it is unaffected. Screenshot review to follow from the PR shots.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1541-fix-car-meets-button/README.md)