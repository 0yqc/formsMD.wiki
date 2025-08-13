# Documentation > Global Options

## Syntax:

```fMD
? options
{[options]}
```

`[options]`: multi-line string of options, seperated by `,` or newline. Each line must start with `{` and end with `}`. Syntax: `key=value`, value may be enquoted (optional)

### Submission

- `submit_method=[method]`, `[method]` being one of:
	- `custom`: set a custom url for submission, will be converted to `<form action="[url]">
	- `mail`: open `mailto:[mail_adress]` link client-side (default)
	- `formsubmit`: sends an email with results from formsubmit servers, will be converted to
	  `<form action="https://formsubmit.co/[mail_address]">`
    - `none`: no default method, e.g. for custom solutions
- `mail_address=`: sets an email address to receive form submissions (for `submit_method=mail` and
  `submit_method=formsubmit.co`). If `submit_method=formsubmit.co` this may be your formsubmit random string.
- `mail_subject=`: sets an subject for mails sent to you (for `submit_method=mail` and
  `submit_method=formsubmit.co`). Default: "New `[title]` Submission"
- `url=`: sets url for `submit_method=url`
- `title=`: sets the HTML document title (defualt "fMD Form")
- `redirect=`: sets url to redirect after form submission (currently only works with `submit_method=mail` or `submitmthod=formsubmit`)