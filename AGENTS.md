# Global agent instructions

- Never write em dashes (`—`) in chat replies, commit messages, pull request text, docs, code comments, or any other output; use a comma, colon, parentheses, or a new sentence instead.
- Prefer modern CLI replacements when installed (`rg` over `grep`, `fd` over `find`), keep committed scripts on portable tools, and avoid `rg -a`/`--binary` unless searching binary files.
- Keep temporary files in your harness's scratch space (never loose in `/tmp`), delete them before handing back unless needed, and never store anything durable there.
