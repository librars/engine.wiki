# Markdown syntax
This document describes the modified Markdown syntax supported by the engine.

## Headings and text
As in plain Markdown, headings use the `#` syntax:

```
# Main heading
Text goes here.

## Subtitle
Some more text here.
```

## Links
Links are supported with the following syntax only:

```
Follow [this link](https://mylink.net) and see you.
```

Optionally, a title can be specified:

```
Follow [this link](https://mylink.net "Just click me") and see you.
```

## Media to display
Images, video and media to display:

```
![Alt text](https://mymedia.net)
```

**Note:** Needs to be in its own paragraph.

## Quote
Quotation is performed via the `>` operator:

```
> This is a quote
> which can span on more lines
```

## Lists
As in plain Markdown:

```
- Item A
- Item B
- Item C
```

```
1. Item 1
2. Item 2
3. Item 3
```

Automatic counting:

```
+ Item 1
+ Item 2
+ Item 3
```

Mixing also possible:

```
- Bullet 1
- Bullet 2
    1. Item 1
    2. Item 2
- Bullet 3
    + Item 11
    + Item 12
```

## Code blocks
Using triple back-tick:

    ```
    This is a code block.
    ```

To do inline, using single:

    `This is inline`

## Inline formatting
Italic is achieved like: `*Italic*` or `_Italic_`. Bold can be set using: `**Bold**` or `__Bold__`.

---

## Example document
Following is an example:

```md
# Title of the document
Headings are basically the same.

#{theorem} Fundamental theorem of Algebra
:[thm-alg]
A polynomial with degree $n$ has as many roots.


As shown in theorem @[thm-alg], this is a cool result.
3 newlines are at least needed to end an environment or the
beginning of another environment will mark its end.
```