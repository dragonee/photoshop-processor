# Automation guide with Photoshop Processor

This guide is for people who have **never written code** but want to use the Photoshop
Processor to make many files from one template — for example, fifty diplomas with fifty
different names on them.

You don't need to learn programming. You only need to copy a small example and change the
words inside it. This guide walks you through every part.

> **The big idea:** you make *one* Photoshop file (the template) with named layers, then you
> write a short list of the words and pictures that should change for each output. The
> Processor makes one finished file per entry on your list.

## 1. Introduction to scripting with Processor

To use the Processor you create two files that live in the same folder:

1. **A Photoshop file** (`.psd`) — your template. It has layers with names like `TEXT` or
   `IMAGE`. These are the parts that will change.
2. **A script file** (`.jsx`) — a plain text file with instructions. This is the file you
   edit. It tells the Processor *which* layers to change and *what* to put in them.

A "script" is just a text file with a list of instructions. You write it in any plain text
editor (Notepad on Windows, TextEdit on Mac in plain-text mode, or a free code editor like
VS Code). When you're done, you run it from inside Photoshop (see the last section).

You also need the `Processor.jsxinc` file — that's the engine. Copy it into the same folder
as your script.

## 2. Basic JavaScript syntax

The script is written in a language called JavaScript. You only need to recognise a few
shapes. Here they are, in plain language.

**Text goes in quotes.** A piece of text (called a "string") is wrapped in single quotes:

```javascript
'Albert Einstein'
```

If your text needs a line break, type `\r` where the new line should start:

```javascript
'Albert Einstein\rPhysicist'
```

**Lists use square brackets,** with commas between items:

```javascript
['Albert Einstein', 'Max Planck', 'Marie Curie']
```

**Labelled values use curly braces.** Each line is a label, a colon, then a value:

```javascript
{
    'einstein': 'Albert Einstein',
    'planck': 'Max Planck',
}
```

**Commas separate things, and a stray comma is harmless.** A comma after the last item in a
list is fine.

**Quotes and brackets come in pairs.** Every `'` needs a closing `'`; every `[` needs a `]`;
every `{` needs a `}`. Most mistakes are just a missing pair — see [Troubleshooting](#6-troubleshooting).

That's all the JavaScript you need.

## 3. What needs to be in a file

Here is a complete, working script. Copy it, then change the parts in the explanations below.

```javascript
#include "Processor.jsxinc"

processor = new Processor()

processor.transform(function(t) {
    t.putTextOnLayer('TEXT')
     .centerToBoundaryLayer('BOUNDARY')
})

processor.generate({
    'paths': {
        'output': 'C:/My/Path/To/A/Directory',
    },

    'putTextOnLayer.TEXT': {
        'einstein': 'Albert Einstein',
        'planck': 'Max Planck',
    },
})
```

What each part means:

- **`#include "Processor.jsxinc"`** — loads the engine. Leave this line exactly as is. The
  `Processor.jsxinc` file must be in the same folder as your script.
- **`processor = new Processor()`** — starts the tool. Leave as is.
- **`processor.transform(...)`** — the list of changes to make. Here it puts text on the layer
  named `TEXT` and centers it on the layer named `BOUNDARY`. (More on this in the next section.)
- **`processor.generate({...})`** — your data, plus where to save. This is what you edit most.
  - **`paths` → `output`** — the folder where finished files are saved. Use forward slashes
    `/`, even on Windows. Change this to a real folder on your computer.
  - **`putTextOnLayer.TEXT`** — the words for the `TEXT` layer. Each labelled line makes one
    output file. The label (`einstein`, `planck`) becomes part of the file name.

When you run this with a template called `example.psd`, you get two finished files per format,
inside `JPG`, `PDF` and `PSD` folders:

- `example-einstein.jpg`
- `example-planck.jpg`

> **Tip:** the layer names in your script (`TEXT`, `BOUNDARY`) must match the layer names in
> your Photoshop file *exactly* (capitalisation doesn't matter, but spelling does).

## 4. Adding transforms

A "transform" is one kind of change. You list them inside `processor.transform(function(t) { ... })`,
one after another. For each transform you also add a matching line in the data.

Here are all four kinds, with examples. Mix and match the ones you need.

### Put text on a layer

Replaces a text layer's contents.

```javascript
// in transform:
t.putTextOnLayer('NAME')

// in data:
'putTextOnLayer.NAME': {
    'first': 'Albert Einstein',
    'second': 'Max Planck',
},
```

### Fit and center text

Chain these onto a text transform so long names don't overflow. `BOUNDARY` is the name of a
(usually invisible) rectangle layer in your template:

```javascript
t.putTextOnLayer('NAME')
 .centerToBoundaryLayer('BOUNDARY')
```

If the text is too long, the Processor shrinks the font to fit. If it *still* won't fit, it
leaves the text full size and turns it **red** so you can spot it.

### Pick a variant (he / she, Mr / Mrs)

When the only thing that changes is a choice between a few fixed options. You list the
options once, then give the *number* of the option to use (counting from **0**):

```javascript
// in transform:
t.putTextVariationOnLayer('PRONOUN')

// in data:
'putTextVariationOnLayer.PRONOUN.choices': ['she', 'he'],
'putTextVariationOnLayer.PRONOUN':         [0, 1],   // first file uses "she", second uses "he"
```

### Replace parts of a sentence

Keeps the sentence on the layer and only swaps in the changing bits. Put placeholders like
`{0}` or `{name}` in the layer's text in Photoshop:

```javascript
// layer text in Photoshop: "Certificate no. {0} awarded to {name}"

// in transform:
t.replaceTextOnLayer('CERT')

// in data:
'replaceTextOnLayer.CERT':      [ ['001'], ['002'] ],  // fills {0}
'replaceTextOnLayer.CERT.name': [ 'Ada', 'Alan' ],     // fills {name}
```

### Add an image (e.g. a logo)

Drops a picture file onto a layer. The filenames are looked up in the `input` folder:

```javascript
// in transform:
t.addImageLayer('IMAGE')

// in data (note the extra 'input' path):
'paths': {
    'input':  'C:/My/Pictures',
    'output': 'C:/My/Path/To/A/Directory',
},
'addImageLayer.IMAGE': {
    'first':  'logo-a.png',
    'second': 'logo-b.png',
},
```

The image is scaled to fit and centered automatically.

### Making many files at once (think of a spreadsheet)

When you have lots of outputs, the labelled form gets long. Instead you can use **lists**
(square brackets) and line them up like columns in a spreadsheet:

- each transform is a **column**,
- each position in the lists is a **row**, and
- every row produces one finished file.

The `suffixes` list names each row — and that name becomes the file name, so put useful
information in it (language, variant, even how many copies to print):

```javascript
processor.data({
    'suffixes': [
        'eval-pl', 'eval-en',
        'intl-pl', 'intl-en',
    ],

    'paths': { 'output': 'C:/My/Output' },

    'putTextOnLayer.TITLE': [
        'Konkurs Ewaluacji',  'Evaluation Contest',
        'Konkurs Mów',        'International Speech Contest',
    ],

    'putTextOnLayer.DATE': [
        '2026-02-24', '2026-02-24',
        '2026-02-24', '2026-02-24',
    ],
})
```

Read it in columns, top to bottom: the first file is `…-eval-pl` with the title *Konkurs
Ewaluacji*; the second is `…-eval-en` with *Evaluation Contest*; and so on. Keep every list the
**same length**, and use blank lines to group related rows so it stays readable.

> **Blank spares for free.** Leave a value empty (`''`) and that layer comes out blank — so you
> can add a few empty rows to print spare, unwritten certificates in the same batch.

### Choosing the output formats

By default you get PSD, JPG and a flattened PDF. To choose yourself, replace
`processor.generate({...})`'s effect by adding this **as the last line** instead of changing
generate — or simply set it once with `processor.output([...])` after your data:

```javascript
processor.output(['PSD', 'JPG', { format: 'PDF', merged: true }])
```

You can use `'PSD'`, `'PDF'`, `'PNG'`, `'JPG'`. `merged: true` flattens the layers (handy for
a clean PDF). If you set the formats this way, use `processor.data({...})` instead of
`processor.generate({...})` so the run happens only once, on the `output` line.

## 5. Where to click in Photoshop to run an automation

Once your `.jsx` script and `Processor.jsxinc` are saved in the same folder:

1. **Open your template** in Photoshop (the `.psd` file with the named layers). It must be the
   active, front-most document — the file name in the script's output is taken from it.
2. In the top menu, go to **File → Scripts → Browse…**
   *(On some versions it's **File → Automate → Scripts**, but **File → Scripts → Browse…** is
   the usual place.)*
3. In the file picker that opens, find and select your **`.jsx` script** (for example
   `example.jsx`), then click **Open / Load**.
4. The script runs. A small **"Generating output files…"** progress bar appears while it works.
   Photoshop may open, change, and close documents on its own — that's normal, don't touch it.
5. When the bar disappears, the files are ready in your **output** folder, sorted into
   `JPG`, `PDF` and `PSD` subfolders.

**Running it again:** any time you change the script, just repeat **File → Scripts → Browse…**
and pick it again. If you'll run the same script often, after running it once it also appears
directly under **File → Scripts**, so you can pick it from there without browsing.

## 6. Troubleshooting

**Nothing happens / I get an error about a quote or bracket.**
Almost always a missing pair. Check that every `'` has a closing `'`, every `[` has a `]`, and
every `{` has a `}`. The error message usually tells you the line number.

**A layer didn't change.**
The layer name in the script must match the layer name in Photoshop. Check the spelling. The
Processor looks inside groups too, so the layer can be in a folder.

**A name is missing from a file (the layer is blank/hidden).**
If an entry has no text for a layer, the Processor hides that layer for that file. Make sure
every entry in your list has a value, or that hiding it is what you want.

**My text turned red.**
The text was too long to fit, even after shrinking. Shorten the text, make the `BOUNDARY`
layer bigger, or accept a longer name.

**The image didn't appear.**
Check that `paths` → `input` points at the folder holding the images, and that the filename in
your data matches the file exactly (including the `.png`/`.jpg` ending).

**I can't find my finished files.**
They're in the `output` folder you set, inside `JPG` / `PDF` / `PSD` subfolders. Use forward
slashes `/` in the path, even on Windows.

**"File not found" for Processor.jsxinc.**
The `Processor.jsxinc` engine file must sit in the **same folder** as your `.jsx` script.

Still stuck? Open an issue on the project's repository describing what you did and what
happened.
