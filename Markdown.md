<details>
  <summary>
    <h3><em>Collapsible Title 1st Level</em></h3>
  </summary>
  <br>

  Collapsible Content 1st Level

  ***

  <br>
  <details>
    <summary>
      <b>Collapsible Subtitle 1st Level</b>
    </summary>
  <br>

  Collapsible Subcontent 1st Level

  <br>

  ***

  <details>
    <summary>
      <em>Collapsible Subtitle 2nd Level</em>
    </summary>
  <br>

  Collapsible Subcontent 2nd Level

  ***

  <br>
  </details>
  <br>

  Collapsible Subcontent 1st Level

  ***

  <br>
  </details>

  <details>
    <summary>
      <b>Collapsible Subtitle 1st Level</b>
    </summary>
  <br>

  Collapsible Subcontent 1st Level

  ***

  <br>
  </details>
  <br>

  Collapsible Content 1st Level

  <br>
</details>



# Writing style guide

References:
[Google's Styleguide](https://google.github.io/styleguide/docguide/style.html) ·
[The Markdown Guide](https://www.markdownguide.org/cheat-sheet/) ·
[John MacFarlane's CommonMark Spec](https://spec.commonmark.org/current/)

Make Wiki navbar

## Overview

-   US English.
-   Prefer colloquial language.
-   In general, follow [The Chicago Manual of Style](https://www.chicagomanualofstyle.org/home.html).
    [#](https://subjectguides.library.american.edu/c.php?g=175008&p=1154150)
-   Use *italics* for emphasis and title citations (*delimiters not included*).
    [#](https://intelligentediting.com/blog/you-want-italics-where-14-places-the-chicago-manual-of-style-asks-for-italics/)
-   **Boldface** proper nouns, and terms in description lists (*delimiters not included*) — <ins>personal preference</ins>.
-   "Drop the apostrophe in proper names (often corporate names) that do not use one or where there is clearly no possessive meaning."
    [#](https://www.grammarbook.com/blog/quotation-marks/titles-of-books-plays-articles-etc-underline-italicize-use-quotation-marks/#comment-13243)
-   Spell out the words followed by the acronym in parentheses, and then use the acronym for later references.
    [#](https://www.chicagomanualofstyle.org/qanda/data/faq/topics/Abbreviations/faq0009.html)
-   About quotations: "Place the quote in quotation marks." [#](https://liu.cwp.libguides.com/c.php?g=45846&p=291625)
-   Include spaces around em/en dashes — <ins>personal preference</ins>.


## Block titles

-   Capitalize *only* the sentence's first letter and proper nouns, according to the 
    [CMOS](https://www.chicagomanualofstyle.org/home.html) [sentence style](https://txwes.libguides.com/c.php?g=571755&p=6310521).
    [#](https://capitalizemytitle.com/style/Chicago/)
-   Use *italics* for emphasis and title citations (*delimiters not included*) — <ins>personal preference</ins>.
    [#](https://www.grammarbook.com/blog/quotation-marks/titles-of-books-plays-articles-etc-underline-italicize-use-quotation-marks/)
-   "Prefer spacing after `#` and newlines before and after."
    [#](https://google.github.io/styleguide/docguide/style.html#add-spacing-to-headings)
-   No boldface.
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


## Collapse

```
<details>
  <summary>
    <h3><em>Collapse Title 1st Level</em></h3>
  </summary>
  <br>

  Collapse Content 1st Level

  <details>
    <summary>
      <b>Collapse Subtitle 1st Level</b>
    </summary>
  <br>

  Collapse Subcontent 1st Level

  <details>
    <summary>Collapse Subtitle 2nd Level</summary>
  <br>

  Collapse Subcontent 2nd Level

  <br>
  </details>

  Collapse Subcontent 1st Level

  <br>
  </details>

  Collapse Content 1st Level

  <br>
</details>
```