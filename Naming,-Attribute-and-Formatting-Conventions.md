```html
<body class="fx_load">
  <div className="cont_structure container-fluid">
    <div className="grid_wrap">
      <div className="page_partial">
        <div className="cont_space_1">
          <div className="cont_mw_1">
            <section class="section_wrapper">
              <div class="block_cont">
                <div class="block_wrapper">
                  <div class="group_cont">
                    <h1 class="el_title">Title of the element.</h1>
                    <h2 class="el_abstract">Brief summary or description.</h2>
                    <h3 class="el_subtitle">Subtitle of the element.</h3>
                    <p class="el_body">Main content goes here.</p>
                    <span class="el_txt">Secondary content goes here.</span>
                  </div>
                </div>
              </div>
            </section>
          </div>
        </div>
      </div>
    </div>
  </div>
</body>
```

### Comparison Tables

| Term | Use Case | Examples |
| ---- | -------- | -------- |
| Wrapper | Lightweight grouping for alignment or styling. | col-wrapper, block-wrapper |
| Container | Semantic grouping or a structured layout. | main-container, grid-container |

| Term | Scope | Use Case | Examples |
| ---- | ----- | -------- | -------- |
| Group | Smallest scope | Logical grouping of related elements. | group-btn, group-nav |
| Block | Medium scope | Self-contained, reusable content unit. | block-card, block-banner |
| Section | Largest scope | Major structural areas of a layout. | sect-header, sect-main |


https://codeguide.co/

- [Attribute order](https://codeguide.co#attribute-order):

    ```
    class > href > id > name > type > role > value > title > data > placeholder > aria
    ```

    `<form>`
    ```
    class > id > action > method > enctype
    ```

Variables should follow the `$component-state-property-size` formula for consistent naming.

Section title (skip two lines before and one line after):

```css
// Comment title
//
// Comment description.
```

Block title (skip a line after):