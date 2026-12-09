# Markdown Guide

## Introduction

Markdown is a lightweight markup language used to format plain text.

It allows you to create formatted content using simple syntax without writing complex HTML.

Markdown is commonly used for:
- Technical documentation
- README files
- Project documentation
- Blogs and articles
- Notes and knowledge bases

This guide covers the basic Markdown syntax with practical examples.

## Headings

Markdown supports six levels of headings.

Use the hash (`#`) symbol to create headings. The number of hash symbols determines the heading level.

### Syntax

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```
## Text Formatting

Markdown supports different text formatting options to emphasize content.

### Bold

Use two asterisks (`**`) or two underscores (`__`) around the text to make it bold.

**Syntax:**
```markdown
**This text is bold.**

__This text is also bold.__

*This text is italic.*

_This text is also italic._

~~This text is crossed out.~~
```

## Lists

Markdown supports ordered and unordered lists.

### Unordered Lists

Use hyphens (`-`), asterisks (`*`), or plus signs (`+`) to create unordered lists.

**Syntax:**

- Installation Guide
- User Guide
- Troubleshooting Guide

### Ordered Lists

Use numbers followed by periods to create ordered lists.

**Syntax:**

1. Install the application.
2. Configure the settings.
3. Launch the application.

### Nested Lists

Indent list items to create nested lists.

**Syntax:**

- User Documentation
  - User Guide
  - Installation Guide
- Developer Documentation
  - API Reference
  - Architecture Guide

## Links

Use the following syntax to create hyperlinks.

**Syntax:**

[Link text](https://www.example.com)

**Output:**

[Visit Example](https://www.example.com)

## Images

Use the following syntax to insert an image.

**Syntax:**

![Screenshot of my GitHub repository](images/github-repository.png)

The alternative text describes the image for users who cannot see it and helps make documentation more accessible.

## Code Blocks

Use three backticks to create a fenced code block.

Specify the programming language after the opening backticks for syntax highlighting.

**Syntax:**

```python
def greet():
    print("Hello, World!")
```

## Inline Code

Use single backticks to format text as inline code.

**Syntax:**

Run the `mkdocs build` command to build the documentation.

## Tables

Use pipes (`|`) to separate columns and hyphens (`-`) to create the header separator.

**Syntax:**

| Method | Description |
| --- | --- |
| GET | Retrieve a resource |
| POST | Create a resource |
| PUT | Update a resource |
| DELETE | Delete a resource |

## Blockquotes

Use the greater-than symbol (`>`) to create a blockquote.

**Syntax:**

> Good documentation makes software easier to understand and use.

## Horizontal Rules

Use three or more hyphens (`---`), asterisks (`***`), or underscores (`___`) to create a horizontal rule.

**Syntax:**

---

## Task Lists

Use square brackets to create task lists.

- [x] Create a GitHub repository.
- [x] Write the introduction.
- [ ] Complete the Markdown guide.
- [ ] Publish the documentation website.
