Options to match `grep`:

- `-i, --ignore-case`
- `-c, --count`
- `--no-color` (and also honor [`NO_COLOR`](https://no-color.org/))
- `-L, --files-without-match`
- `-l, --files-with-matches`
- `-o, --only-matching`
- `-h, --no-filename`

Options to add, proper to esgrep:

- `-f, --format`, probably one of `pretty` (default), `jsonl`, `json`. Might conflict with `-o`
- `-w, --conserve-whitespace` conserve whitespaces and newlines in output

And also:

- deno CLI
- VSCode extension
- Monorepo setup