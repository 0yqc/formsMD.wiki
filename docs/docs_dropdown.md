# Documentation > Dropdown

## Syntax:

```fMD
? [qID]: [name]
{[options]}
> [description]
|| [aID]: [text]
|x| [aID]: [text]
[text]
```

- `[qID]`: Question ID: Identification text of the question. Allowed chars: Alphanumeric, hyphen (optional)
- `[name]`: Question Title. Rendered as `<h3>` (optional)
- `[options]`: multi-line string of options, seperated by `,` or newline. Each line must start with `{` and end with `}`. Syntax: `key=value`, value may be enquoted (optional)
- ``[description]``: multi-line string, every line started by `>`(optional)
- `||` or `| |`: unselected entry
- `[x]`: pre-selected entry
- `	` (second tab character): `<optgroup>`, group or unselectable entry.
	- `[text]`: optgroup text
- `[aID]`: Answer ID: Identification text of the answer. Allowed chars: Alphanumeric, hyphen (optional)
- `[text]`: text for the `<select>` or `<optgroup>` tags, will be displayed in the dropdown.