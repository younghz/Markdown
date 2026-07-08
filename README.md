---

## Main Content

> #### *What* is Markdown?
> 
> 
> #### *Who* created it?
> 
> 
> #### *Why* use it?
> 
> 
> #### *How* to use it?
> 
> 
> #### *Who* is using it?
> 
> 
> #### Try it out
> 
> 

## Body

### 1. *What* is Markdown?

**Markdown** is a lightweight **markup language**. It allows people to write documents in a plain text format (*easy to read, easy to write, and easy to modify*), which can eventually be published as HTML.

**Markdown** can also be understood as a tool that converts text written in Markdown syntax into HTML content.

### 2. *Who* created it?

It was co-designed by **[Aaron Swartz](http://www.aaronsw.com/)** and **John Gruber**. Aaron Swartz was the programmer who lived a **legendary, larger-than-life** journey before tragically passing away by suicide last year (*January 11, 2013*). Wikipedia introduces him as a **software engineer, writer, political organizer, Internet activist, and Wikipedian**.

He had an incredibly awe-inspiring life journey:

* **At age 14**, he co-authored the RSS 1.0 specification.
* **In 2004**, he entered **Stanford University** but later dropped out.
* **In 2005**, he founded [Infogami](http://infogami.org/), which later merged with [Reddit](http://www.reddit.com/), making him a co-founder.
* **In 2010**, he founded Demand Progress, actively campaigning against the Stop Online Piracy Act (SOPA), which was ultimately withdrawn.
* **In July 2011**, he was arrested after being accused of downloading 4.8 million academic articles from MIT and JSTOR to make them freely available on the internet.
* **In January 2013**, he ended his own life.

Geniuses often walk a path that cuts short too soon.

### 3. *Why* use it?

* It is **plain text** that is easy to read (looks clean), easy to write (simple syntax), and easy to modify. It reflects **minimalism** everywhere.
* It is fully compatible with HTML and can be easily converted into HTML format for publishing.
* Cross-platform availability.
* An increasing number of websites natively support Markdown.
* Helps organize your emails more cleanly and clearly (e.g., Markdown-here, Airmail).
* Break free from Word (just kidding!).

### 4. *How* to use it?

Excluding its **extensions**, standard Markdown syntax is so **simple** that you will absolutely fall in love with it.

The syntax is primarily divided into the following sections:
**Headings**, **Paragraphs**, **Blockquotes**, **Code Blocks**, **Emphasis**, **Lists**, **Horizontal Rules**, **Links**, **Images**, **Backslash `\**`, and **Backtick `**.

#### 4.1 Headings

There are two formats available:

1. Use `=` and `-` underlines to mark Level 1 and Level 2 headings.

> Level 1 Heading
> `=========`
> Level 2 Heading
> `---------`

Effect:

> # Level 1 Heading
> 
> 
> ## Level 2 Heading
> 
> 

2. Use `#` symbols to represent Level 1–6 headings.

> # Level 1 Heading
> ## Level 2 Heading
> ### Level 3 Heading
> #### Level 4 Heading
> ##### Level 5 Heading
> ###### Level 6 Heading

Effect:

> # Level 1 Heading
> 
> 
> ## Level 2 Heading
> 
> 
> ### Level 3 Heading
> 
> 
> #### Level 4 Heading
> 
> 
> ##### Level 5 Heading
> 
> 
> ###### Level 6 Heading
> 
> 

#### 4.2 Paragraphs

Paragraphs must be separated by empty lines. An empty line means a line containing no text content. If you want to force a line break within a paragraph, add **two or more spaces** at the end of the line and hit Enter (in blockquotes, the Enter key can sometimes be omitted depending on the parser).

#### 4.3 Blockquotes

Place the `>` symbol at the beginning of each line, or just on the first line. You can also nest quotes using multiple symbols:

> > Blockquote
> >> Nested blockquote

Effect:

> Blockquote
> > Nested blockquote
> 
> 

#### 4.4 Code Blocks

To create a code block, indent every line of the block by 4 spaces or 1 tab (just like writing code). For example:

Regular paragraph:

void main()

{

printf("Hello, Markdown.");

}

Code block:

```
void main()
{
    printf("Hello, Markdown.");
}

```

**Note**: An empty line is required between the regular paragraph and the code block.

#### 4.5 Emphasis

Wrap your text with a single `*` or `_` for italics, and double `` or `__` for bold:

> *Italics*, _Italics_
> **Bold**, __Bold__

Effect:

> *Italics*, *Italics*
> **Bold**, **Bold**

#### 4.6 Lists

Use `*`, `+`, or `-` to create unordered lists:

> - (+ *) Item 1
> - (+ *) Item 2
> - (+ *) Item 3

**Note**: The marker must be followed by at least one *space* or *tab*. If it is not inside a blockquote, an empty line is required before the list starts.

Effect:

> * Item 1
> * Item 2
> * Item 3
> 
> 

For ordered lists, replace the bullet symbols with numbers followed by a `.`:

> 1 . Item 1
> 2 . Item 2
> 3 . Item 3

Effect:

> 1. Item 1
> 2. Item 2
> 3. Item 3
> 
> 

#### 4.7 Horizontal Rules

A horizontal rule is most commonly created using three or more asterisks `*`. You can also use hyphens `-` or underscores `_`.

#### 4.8 Links

Links can be generated in two ways: **Inline** and **Reference**.

**Inline Style**:

> $$younghz's Markdown Repository$$
> 
> 
> $https:://github.com/younghz/Markdown "Markdown"$.

Effect:

> [younghz's Markdown Repository](https://www.google.com/search?q=https:://github.com/younghz/Markdown).

**Reference Style**:

> $$younghz's Markdown Repository 1$$
> 
> 
> $$1$$
> 
> 
> $$younghz's Markdown Repository 2$$
> 
> 
> $$2$$
> 
> 
> $$1$$
> 
> 
> :https:://[github.com/younghz/Markdown](https://github.com/younghz/Markdown) "Markdown"
> $$2$$
> 
> 
> :https:://[github.com/younghz/Markdown](https://github.com/younghz/Markdown) "Markdown"

Effect:

> [younghz's Markdown Repository 1](https://www.google.com/search?q=https%3A%3A%2F%2F%5Bgithub.com%2Fyounghz%2FMarkdown%5D%28https%3A%2F%2Fgithub.com%2Fyounghz%2FMarkdown%29)
> [younghz's Markdown Repository 2](https://www.google.com/search?q=https:://github.com/younghz/Markdown)

**Note**: The definition block like `[1]:https:://github.com/younghz/Markdown "Markdown"` will not visible in the rendered layout.

#### 4.9 Images

Adding an image is very similar to adding a link; you simply add an exclamation mark `!` right before the link syntax.

#### 4.10 Backslash `\`

Serves as an **escape character**. It allows you to display markdown-formatting characters as literal text symbols.

#### 4.11 Backtick `

Used for inline code highlights. For example:

> `ctrl+a`

Effect:

> `ctrl+a`

#### 5. *Who* is using it?

Markdown users include:

* GitHub
* Jianshu
* Stack Overflow
* Apollo
* Moodle
* Reddit
* And many more...

#### 6. Try it out

* **Chrome** extensions like `stackedit` and `markdown-here` are incredibly convenient, removing cross-platform barriers.
* **Online** editor dillinger.io is highly rated.
* **Windows** tool MarkdownPad works, though the free version offers a limited experience.
* **Mac** tool Mou, contributed by a Chinese developer, has a solid reputation.
* **Linux** tool ReText performs quite well.

**Ultimately, the highest mastery is when the syntax flows naturally beneath your pen, and the formatting renders effortlessly in your mind :).**

---

**Note**: Different Markdown parsers or tools may interpret syntax extensions slightly differently. Please refer to your specific tool's documentation for exact details.
Although some tried to step up and create a standardized version of Markdown, [it unexpectedly ended up frustrating the living founder, John Gruber](http://blog.codinghorror.com/standard-markdown-is-now-common-markdown/).

---

The above covers almost all traditional Markdown syntax.

### Other Syntax:

Tables (An extended, non-traditional Markdown syntax feature):

Use `|` to represent vertical grid boundaries. Separate the header from the content using dashes `-`. You can use colons `:` for cell alignment: placing colons on both sides `|:---:|` centers the text, while omitting colons defaults to left alignment.

| Repository | Link |
| --- | --- |
| MarkDown | [https://github.com/younghz/Markdown](https://github.com/younghz/Markdown) |
| MarkDownCopy | [https://github.com/younghz/Markdown](https://github.com/younghz/Markdown) |

For other extended syntax rules, please refer to the documentation of your specific Markdown editor or tool.
