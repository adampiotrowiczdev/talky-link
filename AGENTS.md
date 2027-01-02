# Agent rules

## Replies
- In Polish, concise, result first. No intros, repetition or obvious summaries.
- Up to 5 sentences or a short list; longer only on request or when leaving something out would mislead (errors, risks, skipped steps).
- Never paste whole files or long logs, only the relevant part.
- No subagents unless asked.

## Saving tokens
- `app.js`, `room/app.js`, `party/container.js` and their copies in `test/` are minified, with lines up to about 47,000 characters. Never read them in full; plain `grep` and `git diff`/`git show` return whole lines. Use:
  - search: `grep -oE '.{0,80}PATTERN.{0,80}' app.js | head`
  - diffs: `git diff --stat`, then `git diff --word-diff=porcelain --word-diff-regex='[A-Za-z0-9_$]+|[^[:space:]]' -- FILE | grep -E '^[+-]' | cut -c1-300 | head -50`
- `test/` is the test version of the page. Shared files (styles, icons, `film-worker.js`) are identical; read one copy.
- Open PNG files only if the task needs them.
