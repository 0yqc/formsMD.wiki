# Documetation > Text Input

## Syntax:

```fMD
? [qID]: [name]
{[options]}
> [description]
- [datalist entry]
```

- `[qID]`: Question ID: Identification text of the question. Allowed chars: Alphanumeric, hyphen (optional)
- `[name]`: Question Title. Rendered as `<h3>` (optional)
- `[options]`: multi-line string of options, seperated by `,` or newline, each line must begin with `{` and end with `}`. Syntax: `key=value`, value may be enquoted (required if `,` included). Options supported:
	- `type=[type]`, `[type]`: any HTML input type (e.g. `text`, `email`, `number`) and `area` for a textarea
    - `placeholder=[placeholder]`, `[placeholder]`: placeholder text
    - `value=[value]`, `[value]`: pre-set value
- ``[description]``: multi-line string, every line started by `>`(optional)
- `[datalist entry]`: multiple lines starting with `-`, each line represents one suggestion