# Markdown Help Sheet

--> [The Markdown Guide](https://www.markdownguide.org)

## Basic Syntax

These are the elements outlined in John Gruber’s original design document. All Markdown applications support these elements.

### Heading

# H1
## H2
### H3
#### H4
##### H5
###### H6

### Bold

**bold text**

### Italic

*italicized text*

### Blockquote

> blockquote

> > nested block quote

### Ordered List

1. First item
2. Second item
3. Third item

### Unordered List

- First item
- Second item
- Third item

### Code

`code`

### Horizontal Rule

---

### Link

[Markdown Guide](https://www.markdownguide.org)

### Image

![alt text](https://www.markdownguide.org/assets/images/tux.png)

## Extended Syntax

These elements extend the basic syntax by adding additional features. Not all Markdown applications support these elements.

### Linebreak

Two or more spaces at end of line.

### More blockquotes

> [!TIP]
> Tip

> [!WARNING]
> Warning

> [!CAUTION]
> Caution

> [!IMPORTANT]
> Important

> [!NOTE]
> Note

- in text below other Markdown-Syntax possible
- no : behind marker ([])

### Table

| Syntax | Description |
| ----------- | ----------- |
| Header | Title |
| Paragraph | Text |

text align: with : on left or right side:

| Syntax | Description |
| ---: | ---: |
| Header | Title |
| Paragraph | Text |

### Fenced Code Block

```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

### Code Block with Syntax Highlight

```JSON
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

### Footnote

Here's a sentence with a footnote. [^1]

[^1]: This is the footnote.

### Heading ID

### My Great Heading {#custom-id}

### Definition List

term
: definition

### Strikethrough

~~The world is flat.~~

### Task List

- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

### Emoji

That is so funny! :joy:

(See also [Copying and Pasting Emoji](https://www.markdownguide.org/extended-syntax/#copying-and-pasting-emoji))

### Highlight

I need to highlight these ==very important words==.

### Subscript

H~2~O

### Superscript

X^2^

### References in same document

--> for table of contents automatically: in Visual Studio Code extension "Markdown for all" --> cmd: "Create Table of Contents"

[This text is shown](#html-syntax)

Slug (last part of syntax):
- minor letters
- every space to "-"
- no punctuation marks (.,;?!)

### HTML-Syntax

supported