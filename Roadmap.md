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

ES expressions to add:

- `ES_ALL_OF` same as [JSON Schema's allOf](https://json-schema.org/draft/2020-12/json-schema-core.html#allOf)
- `ES_ANY_OF` same as [JSON Schema's anyOf](https://json-schema.org/draft/2020-12/json-schema-core.html#anyOf)
- `ES_ONE_OF` same as [JSON Schema's oneOf](https://json-schema.org/draft/2020-12/json-schema-core.html#oneOf)
- `ES_NOT` same as [JSON Schema's not](https://json-schema.org/draft/2020-12/json-schema-core.html#not)

And also:

- deno CLI
- VSCode extension
- Monorepo setup