# Getting Started > Creating your first Form

Now you have set up the tool, it's time to make your first form! In this guide, I will lead you through the process, so
you can create your first form.

## 1. Create the File

The first step is, to create the file. It's recommended that you turn on file extensions for this.

In your file explorer select a spot where you want the file to be. Create a new file and name it anything you like.
However, the extension should be `.fmd`.

This extension is short for formsMD, so you know, that this file is a formsMD file. formsMD is an addition to plain
Markdown, which includes different form related elements, such as questions. This also means, that you can type any
Markdown syntax in this file and it will get rendered.

Now, open this file with any text editor.

## 2. Create your first question

Now, to create your first question you need to start any line with an question mark followed by a colon (`?:`), after
that you can type your question title (e.g. `?: What are your hobbies?`)

All lines after this initial line are considered part of the question. The question only ends once there is a completely blank line. You may indent lines as you wish, but it's good practice to either use nothing or exactly one tab character.

- `>`: This line is an description, and will be displayed below the question title to further explain it.
- text: this acts as an label without corresponding checkbox or radio select. A text between, before or after other options.
- an option marker, this can be any of the following:
    - `[ ]` or `[]` means it's a *unchecked* checkbox
    - `[x]` means it's a *checked* checkbox
    - `( )` or `()` means it's an *unchecked* radio button (multiple-chice selection)
    - `(x)` menas it's a *checked* radio button (multiple-choice selection)

> *Notes*:
>
> You can't mix different answer types (checkbox and radio) in one question. You can create another question for that.
>
> Although there can be multiple checked checkboxes, on radio buttons, only the last checked button will be checked in
> most browsers. Pre-selecting multiple radio-selects in the *fMD* code is bad practice, only pre-select one.

In the end the question could look something like this:

```formsMD
?: What are your hobbies?
	> Please select all that apply.
	[ ] Swimming
	[ ] Reading
		This is a paragraph
	[x] Reading documentations
```

which would get rendered to something similar to this:

<h3>What are your hobbies?</h3>
Please select all that apply.<br>
<input type="checkbox" id="1"></input><label for="1">Swimming</label><br>
<input type="checkbox" id="2"></input><label for="2">Reading</label><br>
<label>    This is a paragraph</label><br>
<input type="checkbox" id="3" checked></input><label for="3">Reading documentations</label><br>

---

With that concept in mind, just repeat with different questions until you are done with your survey and you can convert it.