| Title       | Markdown User Guide         |
|-------------|-----------------------------|
| Description |                             |
| Published   | true                        |
| Date        | 2023-10-22T09:22:44.192Z    |
| Tags        |                             |
| Editor      | markdown                    |
| DateCreated | 2023-10-22T09:21:48.118Z    |

# Overview  
Markdown is a lightweight markup language with plain text formatting syntax. It's the go-to syntax for writing documentation on major code repositories such as GitHub.
GitHub Flavored Markdown (GFM) is based on the [CommonMark specification](https://spec.commonmark.org/) but includes some useful extensions, such as tables, task lists, and strikethroughs, that make it even more powerful for writing on GitHub.
This way, it maintains compatibility with CommonMark while enhancing the capabilities for a richer documentation experience.


# Markdown Guide

## Headings
Use `#` to create headings:
```markdown
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

## Styling Text
Add emphasis with **bold** and *italics*:
```markdown
**bold text**
*italicized text*
```

## Quoting Text
Create blockquotes with `>`:
```markdown
> This is a blockquote.
```

## Quoting Code
Show code blocks with triple backticks:
<pre>
```javascript
function greet() {
  console.log("Hello, world!");
}
```
</pre>

## Supported Color Models
Use HTML `span` tags to add color:
```html
<span style="color: red;">This is red text</span>
```

## Links
Create links with `[text](URL)`:
```markdown
[GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
```

## Section Links
Create section links with `#`:
```markdown
[Section Title](#section-title)
```

## Relative Links
Create relative links:
```markdown
[Relative Link](../path/to/file.md)
```

## Custom Anchors
Create custom anchors using `<a>`:
```html
<a name="custom-anchor"></a>
```

## Images
Add images with `![alt text](URL)`:
```markdown
![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```

## Lists
Create unordered lists with `-`, `*`, or `+`:
```markdown
- First item
- Second item
- Third item
```
Or ordered lists with numbers:
```markdown
1. First item
2. Second item
3. Third item
```

## Task Lists
Create task lists with `- [ ]`:
```markdown
- [x] Completed task
- [ ] Incomplete task
```

## Mentioning People and Teams
Mention people and teams with `@`:
```markdown
@username
```

## Referencing Issues and Pull Requests
Reference issues and PRs with `#`:
```markdown
#123
```

## Referencing External Resources
Reference external resources with full URLs:
```markdown
[External Resource](https://example.com)
```

## Uploading Assets
You can upload files by dragging and dropping them into the editor.

## Using Emojis
Use emojis with `:emoji_name:`:
```markdown
:smile:
```

## Paragraphs
Separate paragraphs with a blank line:
```markdown
This is a paragraph.

This is another paragraph.
```

## Footnotes
Create footnotes with `[^1]` and define them at the end of the document:
```markdown
Here is a footnote reference[^1].

[^1]: Here is the footnote.
```

## Alerts
Create alerts with blockquotes:
```markdown
> **Note:** This is an alert.
```

## Hiding Content with Comments
Hide content with HTML comments:
```html
<!-- This content is hidden -->
```

## Ignoring Markdown Formatting
Ignore Markdown formatting with backslashes `\`:
```markdown
\*This text is not italicized\*
```

## Disable Markdown Rendering
Disable Markdown rendering with HTML pre tags:
```html
<pre>
This is not rendered as Markdown.
</pre>
```

## Further Reading and References
For more details, you can check out the [GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).
