# Syntax:

```fMD
? [qID]: [name]
	[options]
	> [description]
```

- `[qID]`: Question ID: Identification text of the question. Allowed chars: Alphanumeric, hyphen (optional)
- `[name]`: Question Title. Rendered as `<h3>` (optional)
- `[options]`: multi-line string of options, seperated by `,` or newline Syntax: `key=value`, value may be enquoted (optional). Options supported:
	- `type=[type]`, `[type]`: any HTML input type and `area` for a textarea
    - `placeholder=[placeholder]`, `[placeholder]`: placeholder text
    - `value=[value]`, `[value]`: pre-set value
- ``[description]``: multi-line string, every line started by `>`(optional)