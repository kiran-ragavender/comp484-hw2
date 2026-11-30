# HW2 – Structuring Strategy

## 1. Document outline of `structure.html`

```
<header role="banner">
  h1  Comp 484
  h2  Structuring Pages
  <nav role="navigation">           site links
<main role="main">
  <article>
    <header>
      h3  Conveying meaning through structure
    <section>
      h3  Sectioning elements
    <section>
      h3  Document outlines
      <aside role="complementary">
        h4  W3C Warning
    <section>
      h3  WAI-ARIA Roles
<footer role="contentinfo">         CSUN address
```

Screenshot of the outline for every page: `images/document-outline.png`.

## 2. How the structural tags are used in `structure.html`

- **`header role="banner"`**: the site masthead at the top of `body`. It holds the site name (`h1`), the page title (`h2`) and the main navigation.
- **`nav role="navigation"`**: the list of links to the six pages. It sits inside the banner because it's part of the site's chrome.
- **`main role="main"`**: the content that's unique to this page. There's only one per page.
- **`article`**: holds the page's actual lesson content. It makes sense on its own, so it's an article and not just a `div`.
- **`header` (inside `article`)**: the article's intro, with its first heading and lead paragraph. It doesn't get the banner role because only the page-level header is the banner.
- **`section`**: one per topic. Each starts with an `h3`, which is what creates a new entry in the outline.
- **`aside role="complementary"`**: the "W3C Warning" callout. It's related to the "Document outlines" section but not part of its main text.
- **`footer role="contentinfo"`**: the CSUN link and address at the bottom of the page.

## 3. Strategy applied to every page

The tag diagram is in `images/tag-structure-diagram.png`.

| Page | Structure added |
|------|-----------------|
| all pages | `header role="banner"` wraps `h1` and `h2`; `nav role="navigation"` wraps the link list; `main role="main"` > `article`; `footer role="contentinfo"` wraps the CSUN line |
| all pages | The intro paragraph goes in the article's `header`. Each `h3` starts a `section`. Each `h4` starts a nested `section`. |
| index.html | The two images are now `figure` + `figcaption`. The W3C logo now loads from `images/W3C_Icon.png` instead of an outside CDN. Timeline years are wrapped in `time datetime="…"`. |
| syntax.html | "DOCTYPES" has nested sections for each doctype (`h4`), and "Commenting code" has one for "Comment syntax". |
| links.html | "Link types" has nested sections for absolute, document-relative and site-root-relative links. |
| reference.html | "HTML Terms" (`dl`) and the named character entities table each get their own section. The `#named` fragment still works. |
| next.html | "Web Design Resources" is an `aside role="complementary"` because it's a list of related links, not part of the main lesson. |

## 4. ARIA roles

| Element | Role | Why |
|---------|------|-----|
| top-level `header` | `banner` | The site masthead |
| `nav` | `navigation` | The main site navigation |
| `main` | `main` | The page's main content |
| `aside` | `complementary` | Related content that supports the main content |
| `footer` | `contentinfo` | Information about the site, here the CSUN address |

All pages pass the W3C Nu validator with no errors.
