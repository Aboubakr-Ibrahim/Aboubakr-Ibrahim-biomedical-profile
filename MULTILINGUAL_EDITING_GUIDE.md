# Multilingual content guide

The website supports English (`en`), Arabic (`ar`) and Turkish (`tr`). English
remains the source language and fallback.

- Translations are stored in `locales.js`.
- Arabic automatically enables `dir="rtl"` and Noto Kufi Arabic typography.
- The visitor's choice is saved in local storage and represented by `?lang=`.
- New English content remains visible until its Arabic and Turkish entries are
  added to the matching dictionaries in `locales.js`.
- Names, product models, standards and repository titles intentionally remain
  in their original form where translation would reduce technical accuracy.

When adding a new certificate, photograph or project, add its English text as
usual, then add the exact English phrase and professional translations to both
language dictionaries.
