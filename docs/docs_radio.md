# Documentation > Radio Select

## Syntax:

```fMD
? [qID]: [name]
{[options]}
> [description]
() [aID]: [label]
(x) [aID]: [label]
[text]
```

- `[qID]`: Question ID: Identification text of the question. Allowed chars: Alphanumeric, hyphen (optional)
- `[name]`: Question Title. Rendered as `<h3>` (optional)
- `[options]`: multi-line string of options, seperated by `,` or newline. Each line must start with `{` and end with `}`. Syntax: `key=value`, value may be enquoted (optional)
- ``[description]``: multi-line string, every line started by `>`(optional)
- `()` or `( )`: unchecked checkbox
- `(x)`: checked checkbox
- `[aID]`: Answer ID: Identification text of the answer. Allowed chars: Alphanumeric, hyphen (optional). Special `aID`'s:
	- `other`: a text input will be inserted for users to type other answers
- `[label]`: Label of the checkbox (optional)
- `[text]`: Text for Text Block instead of an answer option (optional)