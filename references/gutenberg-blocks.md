# Gutenberg Block Markup Reference

This file documents the exact Gutenberg block syntax required for proposals to render correctly in WordPress. The block editor uses HTML comments to define block boundaries. Without these comments, WordPress treats content as a "Classic" block and may not render it properly.

## Core Blocks Used in Proposals

### Paragraph

```html
<!-- wp:paragraph -->
<p>Your paragraph text here.</p>
<!-- /wp:paragraph -->
```

With a custom class:
```html
<!-- wp:paragraph {"className":"lead-text"} -->
<p>Styled paragraph.</p>
<!-- /wp:paragraph -->
```

### Heading

H2 (major sections):
```html
<!-- wp:heading -->
<h2 class="wp-block-heading">Section Title</h2>
<!-- /wp:heading -->
```

H3 (subsections):
```html
<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Subsection Title</h3>
<!-- /wp:heading -->
```

### Separator

Used between major sections:
```html
<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->
```

### List (Unordered)

```html
<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>First item</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Second item</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->
```

### List (Ordered)

```html
<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li>Step one</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Step two</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->
```

### Table

```html
<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Phase</th><th>Duration</th><th>Deliverables</th></tr></thead><tbody><tr><td>Phase 1</td><td>2 weeks</td><td>Architecture audit</td></tr><tr><td>Phase 2</td><td>4 weeks</td><td>Platform build</td></tr></tbody></table></figure>
<!-- /wp:table -->
```

### Group (Used for Header Layout)

```html
<!-- wp:group {"layout":{"type":"flex","flexWrap":"nowrap"}} -->
<div class="wp-block-group"><!-- wp:site-logo {"shouldSyncIcon":false,"align":"left"} /-->

<!-- wp:paragraph -->
<p>Content next to logo</p>
<!-- /wp:paragraph --></div>
<!-- /wp:group -->
```

### Post Title

Renders the WordPress post title dynamically:
```html
<!-- wp:post-title /-->
```

### Site Logo

Renders the site logo from WordPress settings:
```html
<!-- wp:site-logo {"shouldSyncIcon":false,"align":"left"} /-->
```

## Common Patterns

### Bold + Italic Inline

```html
<!-- wp:paragraph -->
<p><strong>Bold text</strong> and <em>italic text</em> and <strong><em>bold italic</em></strong>.</p>
<!-- /wp:paragraph -->
```

### Links

```html
<!-- wp:paragraph -->
<p>Visit <a href="https://doasromans.com/">DoAsRomans</a> for more.</p>
<!-- /wp:paragraph -->
```

### Deliverable Callout Pattern

Used in Scope sections to highlight the concrete output:
```html
<!-- wp:paragraph -->
<p><strong>Deliverable:</strong> Technical Architecture Report</p>
<!-- /wp:paragraph -->
```

## Critical Rules

1. **Every block must have opening and closing comments.** Self-closing blocks like `<!-- wp:post-title /-->` and `<!-- wp:separator /-->` are exceptions (though separator can use either form).

2. **Never use raw HTML without block wrappers.** A bare `<h2>Title</h2>` becomes a Classic block in the editor and may break theme styling.

3. **Ampersands must be escaped** as `&amp;` in all content.

4. **Smart quotes**: Use XML entities for professional typography:
   - `&#x201C;` — left double quote
   - `&#x201D;` — right double quote
   - `&#x2018;` — left single quote
   - `&#x2019;` — right single quote / apostrophe

5. **No nested blocks inside paragraphs.** A paragraph block contains only inline HTML (bold, italic, links). Block-level elements (lists, tables, headings) are always siblings, never children.

6. **Whitespace matters in lists.** Keep list items tightly formatted — the `<!-- wp:list-item -->` comment should be adjacent to the `<li>` tag.
