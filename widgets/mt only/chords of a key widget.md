---
description: "The chords of a key widget, live, with its settings."
---
Back to [[all widgets]].

Pick a key and a scale and it lays out the seven chords that live there, numerals and all.

```html-embed
chord_progressions/resources/html/chords_of_a_key.html
339
```

Taught in [[the three jobs of a chord]].

## Settings

They stand after the `#` in the first line of the block, with `&` between them.

| setting | values | without it | what it does |
|---|---|---|---|
| `key` | one of the 13 keys of the list, like `G`, `Bb` or `F%23` | `C` | the key it opens with |
| `dev` | on | off | a folded line Settings under the widget: a control for each setting, and the line to copy |

## Variants

> [!example]- The chords of a key
> ```html-embed
> chord_progressions/resources/html/chords_of_a_key.html
> 339
> ```
> Used in [[the three jobs of a chord]].

> [!example]- With its Settings panel
> ```html-embed
> chord_progressions/resources/html/chords_of_a_key.html#dev
> 367
> ```
> Open Settings under the widget. Each change there changes the widget and the line to copy into a note.
