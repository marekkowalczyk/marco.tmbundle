# Marco.tmbundle

A TextMate grammar for [Marco](https://marta.sh/docs/configuration/syntax/) — the configuration language used by
[Marta](https://marta.sh), a dual-pane file manager for macOS.

Works with TextMate 2 and any editor that supports TextMate-format grammars
(Sublime Text, VS Code via conversion, etc.).

## What it highlights

The grammar covers the full Marco syntax as defined in the
[MarcoKit specification](https://github.com/marta-file-manager/MarcoKit/blob/main/docs/GRAMMAR.md):

- **Keys** — bare identifiers and quoted string keys, distinguished from values
- **Strings** — double-quoted, with valid escape sequences (`\n`, `\t`, `\r`,
  `\"`, `\\`, `\uXXXX`) highlighted and invalid escapes flagged
- **Color literals** — `#RGB`, `#RRGGBB`, `#AARRGGBB`
- **Hex literals** — `0xFF`, `-0x1A`
- **Numbers** — integers (`42`, `-1`) and doubles (`3.14`, `1E6`)
- **Booleans** — `true`, `false`
- **Null** — `null`
- **Value escaping** — the `!` prefix (Marco's equivalent of commenting out a
  key-value pair or array element)
- **Structural delimiters** — `{}` objects and `[]` arrays with proper nesting

## Installation

### TextMate 2

Double-click `Marco.tmbundle`, or copy it to the Bundles directory:

```bash
cp -r Marco.tmbundle ~/Library/Application\ Support/TextMate/Bundles/
```

TextMate picks up new bundles automatically. If it doesn't, use
**Bundles → Bundle Editor → Reload Bundles**.

### Sublime Text

Copy `Syntaxes/Marco.tmLanguage` into your Sublime Text `Packages/User/`
directory. Sublime reads `.tmLanguage` files natively.

## File association

The grammar activates on any file with the `.marco` extension. Marta's
configuration file is typically `~/.config/marta/conf.marco`.

## A note on comments

Marco has **no comment syntax**. The `!` prefix is value escaping — it
suppresses a key-value pair or array element while keeping it parseable. The
grammar highlights `!` accordingly; there is no line-comment or block-comment
rule because the language does not support them.

## Marco syntax at a glance

Marco is a JSON-like format stripped of colons, commas, and mandatory root
braces. A configuration file is a sequence of key-value pairs:

```marco
environment {
    textEditor "Sublime Text"
}

keyBindings {
    "Cmd+T"  "core.tab.new"
    "Cmd+W"  "core.tab.close"
}
```

For the full specification see the
[MARCO.md](https://github.com/marta-file-manager/MarcoKit/blob/main/docs/MARCO.md)
and
[GRAMMAR.md](https://github.com/marta-file-manager/MarcoKit/blob/main/docs/GRAMMAR.md)
documents in the MarcoKit repository.

## Scope mappings

For theme authors or anyone extending the grammar:

| Token | TextMate scope |
|-------|----------------|
| String | `string.quoted.double.marco` |
| Escape sequence | `constant.character.escape.marco` |
| Invalid escape | `invalid.illegal.escape.marco` |
| Color literal | `constant.other.color.marco` |
| Hex literal | `constant.numeric.hex.marco` |
| Float | `constant.numeric.float.marco` |
| Integer | `constant.numeric.integer.marco` |
| Boolean | `constant.language.boolean.marco` |
| Null | `constant.language.null.marco` |
| Key (identifier) | `entity.name.tag.key.marco` |
| Object braces | `punctuation.definition.object.{begin,end}.marco` |
| Array brackets | `punctuation.definition.array.{begin,end}.marco` |
| Value escaping `!` | `comment.marco` |

## License

MIT
