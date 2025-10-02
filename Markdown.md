### Comments reference

| Context | Style | Example |
| ------- | ----- | ------- |
| Variables | Explanatory (present) | // Minimum font size for mobile |
| Functions / Mixins | Imperative | // Calculate scaling ratio |
| Inside Functions / Mixins | Imperative | // Normalize input |
| Config / Settings Blocks | Imperative or Explanatory | // Set internal values / // Defines mobile range |



| foo | bar |
| --- | --- |
| baz | bim |

> [!NOTE]
> <sub>Only use "---" under the header row to define the table structure.</sub>

Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.

[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.

# Writing style guide

References:
[GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) ·
[Google Style Guide](https://google.github.io/styleguide/docguide/style.html) ·
[The Markdown Guide](https://www.markdownguide.org/cheat-sheet/) ·
[John MacFarlane's CommonMark Spec](https://spec.commonmark.org/current/)

Make Wiki navbar


## Overview

-   US English.
-   Prefer colloquial language.
-   Comply with [The Chicago Manual of Style](https://www.chicagomanualofstyle.org/home.html), in general.
    [#](https://subjectguides.library.american.edu/c.php?g=175008&p=1154150)
-   Use *italics* for emphasis and title citations (*delimiters not included*).
    [#](https://intelligentediting.com/blog/you-want-italics-where-14-places-the-chicago-manual-of-style-asks-for-italics/)
-   **Boldface** proper nouns and terms in description lists (*delimiters not included*) — <ins>personal preference</ins>.
-   <ins>Underline</ins> specific words or sentences as notes-to-self (*delimiters not included*) — <ins>personal preference</ins>.
-   When combining styles, use the `<ins><b><i>TEXT</i></b></ins>` structure, because in HTML semantics<br>
    *italics* are "emphasis", but **bold** is "strong emphasis", while <ins>underline</ins> wraps the text as an editorial highlight.
-   "Drop the apostrophe in proper names (often corporate names) that do not use one or where there is clearly no possessive meaning."
    [#](https://www.grammarbook.com/blog/quotation-marks/titles-of-books-plays-articles-etc-underline-italicize-use-quotation-marks/#comment-13243)
-   Spell out the words followed by the acronym in parentheses, and then use the acronym for later references.
    [#](https://www.chicagomanualofstyle.org/qanda/data/faq/topics/Abbreviations/faq0009.html)
-   About quotations: "Place the quote in quotation marks." [#](https://liu.cwp.libguides.com/c.php?g=45846&p=291625)
-   Include spaces around em/en dashes — <ins>personal preference</ins>.
-   Place collapsible reference sections *after* the main block description, so it doesn't interrupt the reading flow.


## Block titles

-   "Prefer spacing after `#` and newlines before and after."
    [#](https://google.github.io/styleguide/docguide/style.html#add-spacing-to-headings)
-   Capitalize *only* the first letter of the sentence and the first letter of each proper noun, as per the 
    [CMOS](https://www.chicagomanualofstyle.org/home.html) [sentence style](https://txwes.libguides.com/c.php?g=571755&p=6310521).
    [#](https://capitalizemytitle.com/style/Chicago/)
-   Use *italics* for emphasis and title citations (*delimiters not included*) — <ins>personal preference</ins>.
    [#](https://www.grammarbook.com/blog/quotation-marks/titles-of-books-plays-articles-etc-underline-italicize-use-quotation-marks/)
-   No bold.
-   No period.


## Grammar

-   Commas are placed before "etc." in all cases and after it only when it is not the last word before a period.
    [#](https://cmosshoptalk.com/2023/04/11/i-e-e-g-etc/)


## Line breaks

-   For the sake of compatibility and readability, use the `<br>` HTML tag at the end of the line (*omit the self-closing slash*).
    [#](https://www.markdownguide.org/basic-syntax/#line-break-best-practices)


## Empty lines

-   *No (0) lines* <ins>between</ins> **LIST ITEMS**.
-   *One (1) line* <ins>between</ins> **TITLES** and **CONTENT BLOCKS** (**headings, paragraphs, lists, etc.**) *within the same topic*.
    [#](https://google.github.io/styleguide/docguide/style.html#add-spacing-to-headings)
-   *Two (2) lines* <ins>between</ins> **TOPICS**.


## Lists

Indent wrapped text according to the nesting level for consistency and prefer the colloquial style:
[#](https://google.github.io/styleguide/docguide/style.html#nested-list-spacing)<br>
"If each listed item has complete sentences within it, then you will place a period at the end of each list item.<br>
If you have a simple bullet list, you may omit the final period."
[#](https://pressbooks.bccampus.ca/technicalwriting/chapter/lists/) · [#](https://google.github.io/styleguide/docguide/style.html#lists)<br>
"When nesting lists, use a 4 space indent for both numbered and bulleted lists"<br>
"However, when lists are small, not nested, and a single line, one space can suffice for both kinds of lists"
[#](https://google.github.io/styleguide/docguide/style.html#nested-list-spacing)

-   First level (**-**)
    +   Second level (**+**)
        * Third level (__*__)

```html
<!-- This content will not appear in the rendered Markdown -->
```


[Images](https://docs.github.com/en/enterprise-cloud@latest/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images)

You can display an image by adding ! and wrapping the alt text in [ ]. Alt text is a short text equivalent of the information in the image. Then, wrap the link for the image in parentheses ().

![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://myoctocat.com/assets/images/base-octocat.svg)


[Uploading assets](https://docs.github.com/en/enterprise-cloud@latest/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#uploading-assets)

You can upload assets like images by dragging and dropping, selecting from a file browser, or pasting. You can upload assets to issues, pull requests, comments, and .md files in your repository.


## Code block highlights

Here are some of the most prominent languages and identifiers you can use for syntax highlighting in Markdown code blocks:

-   **Plain text**             - `plaintext`
-   **Environment variables**  - `env`
-   **JavaScript**             - `js`, `javascript`
-   **TypeScript**             - `ts`, `typescript`
-   **JSON**                   - `json`
-   **HTML**                   - `html`
-   **CSS**                    - `css`
-   **Sass/SCSS**              - `sass`, `scss`
-   **Markdown**               - `md`, `markdown`
-   **YAML**                   - `yaml`, `yml`
-   **Dockerfile**             - `dockerfile`
-   **Bash/Shell**             - `bash`, `sh`, `shell`
-   **Zsh**                    - `zsh`
-   **PowerShell**             - `powershell`
-   **Windows Command Prompt** - `cmd`, `bat`
-   **Python**                 - `python`
-   **PHP**                    - `php`
-   **SQL**                    - `sql`
-   **Ruby**                   - `ruby`
-   **C++**                    - `cpp`, `c++`
-   **C#**                     - `cs`, `csharp`
-   **Java**                   - `java`
-   **Go**                     - `go`
-   **Swift**                  - `swift`

Example:

```
    ```identifier
    code
    ```
```

Using these labels in triple backticks will apply the correct syntax highlighting for each language.


## Blockquote highlights

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

> <sub>Doesn't work if nested inside other elements.</sub> [#](https://github.com/orgs/community/discussions/16925#discussioncomment-10949202)


<details>
  <summary>
    <h2>Collapse multilevel structure</h2>
  </summary>
  <br>

  ```
  <details>
    <summary>
      <h3><em>Collapsible Title 1st Level</em></h3> [0]
    </summary>
    <br>
  
    Collapsible Content 1st Level [0]
  
    ***
  
    <details>
      <summary>
        <b>Collapsible Subtitle 1st Level</b> [1]
      </summary>
  
    Collapsible Subcontent 1st Level [1]
  
    <details>
      <summary>
        <em>Collapsible Subtitle 2nd Level</em> [2]
      </summary>
  
    Collapsible Subcontent 2nd Level [2]
  
    </details>
  
    <sub>Collapsible Subcontent 1st Level</sub> [1]
  
    ***
  
    <br>
    </details>
  
    <details>
      <summary>
        <b>Collapsible Subtitle 1st Level</b> [3]
      </summary>
  
    Collapsible Subcontent 1st Level [3]
  
    ***
  
    <br>
    </details>
  
    <details>
      <summary>
        <b>Collapsible Subtitle 1st Level</b> [4]
      </summary>
  
    Collapsible Subcontent 1st Level [4]
  
    ***
  
    <br>
    </details>
  
    <sub>Collapsible Content 1st Level</sub> [0]
  
    <br>
  </details>
  ```

  <br>
</details>