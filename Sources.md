# Sources

## Scraping XML

When the website you want to monitor exposes a standard **RSS 2.0** feed, set the source's **Format** to `XML` and provide the feed URL. No extra configuration is needed: FeedWatch reads each `<item>` inside the feed's `<channel>` and extracts the `<title>`, `<link>` and `<pubDate>` fields out of the box.

This is the recommended format whenever a feed is available — it is faster, more reliable and does not break when the site's HTML changes.

## Scraping HTML

When a website does not provide an RSS/Atom feed, FeedWatch can still collect its articles by **scraping the HTML page** with XPath selectors. The rest of this section explains the four selector fields shown on a source's form when its **Format** is set to `HTML`, and walks through a complete real-world example.

### When to use HTML scraping

Use the `HTML` format when:

- The site has no RSS or Atom feed at all, or
- The available feed is truncated, broken or does not include the items you care about.

If a usable feed exists, prefer the `XML` format (see above).

### The four selector fields

Every HTML source must define three XPath selectors, plus an optional fourth one:

| Field | Required | What it must point to |
| --- | --- | --- |
| **Item container** | yes | The repeating block that wraps **one** article (e.g. each `<article>` card in the list). |
| **Item title** | yes | An element *inside* the container whose **text content** is the article title. |
| **Item link** | yes | An attribute *inside* the container that holds the absolute URL of the article (typically `…/a/@href`). |
| **Item published at** | no | An attribute or element *inside* the container holding the publication date in any format `DateTimeImmutable` can parse (ISO 8601 is recommended). |

Two important rules:

1. **All selectors are XPath expressions** — not CSS selectors. `article.article-card` will not work; you need the XPath equivalent (see below).
2. **Title, link and published-at selectors are evaluated relative to the container.** Always start them with `.//` so they only match descendants of the current item — never `//`, which would search the whole document.

### A short XPath primer

Below are the patterns you will use 95 % of the time. They are enough to scrape most blogs and news sites.

#### Match an element by tag

```
.//article
```

Matches every `<article>` descendant of the current node.

#### Match an element by class

CSS lets you write `article.article-card`. In XPath there is no direct class syntax, so the safe pattern is:

```
.//article[contains(concat(" ", normalize-space(@class), " "), " article-card ")]
```

The wrapping spaces and `normalize-space` are what make it robust: they ensure you match the exact class name `article-card` and not, say, `article-card-title` or `featured-article-card`. Use the same pattern for any tag — just swap `article` and `article-card`.

#### Combine selectors (descendants)

CSS `h2.article-card-title a` becomes:

```
.//h2[contains(concat(" ", normalize-space(@class), " "), " article-card-title ")]//a
```

The `//` between the two parts means "any descendant," equivalent to the space in CSS.

#### Extract an attribute

To grab an attribute's value rather than an element's text, append `/@attribute-name`:

```
.//time/@datetime
.//h2[…]//a/@href
```

This is what you need for **Item link** (you want the `href`, not the link's text) and usually for **Item published at** (the `datetime` attribute of a `<time>` tag).

#### Filter by attribute value

```
.//time[@itemprop="datePublished"]
```

Useful when several elements of the same tag exist and you need to disambiguate.

### Complete example — Korben.info

Given the following HTML on a Korben.info listing page:

```html
<div class="articles-grid">
  <article class="article-card focused" itemscope itemtype="https://schema.org/BlogPosting">
    <div class="article-card-content">
      <h2 class="article-card-title" itemprop="headline">
        <a href="https://korben.info/cles-api-google-actives-apres-suppression.html"
           itemprop="url">
          Les clés API Google encore en vie même après leur suppression
        </a>
      </h2>
      <div class="article-card-meta">
        <time datetime="2026-05-22T09:43:33+02:00" itemprop="datePublished">
          Le 22 mai 2026
        </time>
      </div>
    </div>
  </article>

  <article class="article-card" itemscope itemtype="https://schema.org/BlogPosting">
    <!-- … another article with the same structure … -->
  </article>
</div>
```

The four selectors are:

| Field | XPath |
| --- | --- |
| **Item container** | `.//article[contains(concat(" ", normalize-space(@class), " "), " article-card ")]` |
| **Item title** | `.//h2[contains(concat(" ", normalize-space(@class), " "), " article-card-title ")]` |
| **Item link** | `.//h2[contains(concat(" ", normalize-space(@class), " "), " article-card-title ")]//a/@href` |
| **Item published at** | `.//time[@itemprop="datePublished"]/@datetime` |

What each one does:

- **Container** matches each `<article>` whose class list contains `article-card`. The first article on the page has `class="article-card focused"`; the safe `contains(...)` pattern still matches it because we are checking for the word `article-card` surrounded by spaces.
- **Title** points to the `<h2 class="article-card-title">` inside the container. The scraper reads its **text content** ("Les clés API Google…"), trimming whitespace.
- **Link** descends from that same `<h2>` into the `<a>` tag and grabs the `href` **attribute** — the absolute article URL.
- **Published at** picks the `datetime` attribute of the `<time itemprop="datePublished">` element. The value is ISO 8601, which FeedWatch parses natively.

### Tips and common pitfalls

- **Always start with `.//`**, not `//`. A leading `//` would scan the whole page on every iteration and may pull values from other articles.
- **Use the `contains(concat(...))` pattern for classes.** A naive `@class="article-card"` will fail as soon as the element has a second class (e.g. `article-card focused`).
- **Pick the URL from an attribute, not from text.** `…//a` would give you the link's visible text; `…//a/@href` gives you the URL.
- **Inspect the page in your browser first.** Open DevTools, right-click the element you want, and choose *Copy → Copy XPath* as a starting point — then tighten it using the patterns above. Copied paths are often too brittle (full positional paths like `/html/body/div[3]/…`); rewrite them in terms of tags, classes and attributes.
- **Test on the live page.** Most browsers let you run XPath in the console via `$x("…")`. If `$x("…").length` returns the number of articles on the page, your container selector is correct.
- **Date parsing is forgiving.** Any string accepted by PHP's `DateTimeImmutable` constructor works (ISO 8601, RFC 2822, `YYYY-MM-DD`, …). When in doubt, target a machine-readable attribute like `datetime` rather than the human-formatted text.
- **Change detection is automatic.** FeedWatch hashes the fetched HTML; unchanged pages are skipped so you can set a short periodicity without re-processing the same articles.
