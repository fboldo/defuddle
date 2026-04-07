---
name: defuddle
description: Use this skill whenever the user wants to extract or clean content from web pages — removing clutter like ads, navigation, footers, and sidebars to get the main article text. Use it when working with the defuddle library or CLI, parsing URLs or HTML files, converting web content to Markdown, extracting metadata (title, author, date, description) from pages, or debugging why content extraction produces wrong results. Also use it when integrating defuddle into a Node.js or browser project.
---

# Defuddle

Defuddle extracts the main content from web pages, removing clutter like ads, navigation, sidebars, headers, and footers, leaving only the primary article content.

## Quick Reference

```bash
# CLI: parse a URL or file
npx defuddle parse https://example.com/article
npx defuddle parse page.html --markdown
npx defuddle parse page.html --json
```

```javascript
// Node.js
import { parseHTML } from 'linkedom';
import { Defuddle } from 'defuddle/node';
const { document } = parseHTML(html);
const result = await Defuddle(document, url);

// Browser
import Defuddle from 'defuddle';
const result = new Defuddle(document).parse();
```

## Installation

```bash
npm install defuddle
npm install linkedom   # or jsdom / happy-dom for Node.js usage
```

For CLI use without installing:
```bash
npx defuddle parse https://example.com/article
```

---

## Environments

Defuddle ships three bundles:

| Bundle | Import | Use case |
|--------|--------|----------|
| `defuddle` | `import Defuddle from 'defuddle'` | Browser (sync API) |
| `defuddle/full` | `import Defuddle from 'defuddle/full'` | Browser + math/markdown extras |
| `defuddle/node` | `import { Defuddle } from 'defuddle/node'` | Node.js (async API) |

### Browser

```javascript
import Defuddle from 'defuddle';

const result = new Defuddle(document).parse();
console.log(result.content);   // cleaned HTML string
console.log(result.title);
console.log(result.author);
console.log(result.published);
```

### Node.js with linkedom

```javascript
import { parseHTML } from 'linkedom';
import { Defuddle } from 'defuddle/node';

const html = await fetch(url).then(r => r.text());
const { document } = parseHTML(html);
const result = await Defuddle(document, url, { markdown: true });

console.log(result.content);        // Markdown string
console.log(result.contentMarkdown); // only if separateMarkdown: true
```

### Node.js with JSDOM

```javascript
import { JSDOM } from 'jsdom';
import { Defuddle } from 'defuddle/node';

const dom = new JSDOM(html, { url });
const result = await Defuddle(dom.window.document, url);
```

> **Note:** your `package.json` must have `"type": "module"` for `defuddle/node` imports to work.

---

## CLI

```bash
npx defuddle parse <url-or-file> [options]
```

| Option | Alias | Description |
|--------|-------|-------------|
| `--output <file>` | `-o` | Write output to a file |
| `--markdown` | `-m` | Convert content to Markdown |
| `--md` | | Alias for `--markdown` |
| `--json` | `-j` | Output as JSON with all metadata |
| `--property <name>` | `-p` | Extract a single property (e.g., `title`, `author`, `description`) |
| `--debug` | | Enable debug mode |
| `--lang <code>` | `-l` | Preferred language (BCP 47, e.g. `en`, `fr`) |

```bash
# Examples
npx defuddle parse https://example.com/article --markdown
npx defuddle parse page.html --json
npx defuddle parse page.html --property title
npx defuddle parse page.html --output result.md --markdown
npx defuddle parse page.html --debug
```

---

## Response Object

`parse()` / `Defuddle()` returns:

| Property | Type | Description |
|----------|------|-------------|
| `content` | string | Cleaned HTML (or Markdown if `markdown: true`) |
| `contentMarkdown` | string | Markdown version (only if `separateMarkdown: true`) |
| `title` | string | Article title |
| `author` | string | Author name |
| `description` | string | Page description / summary |
| `published` | string | Publication date |
| `site` | string | Website name |
| `domain` | string | Domain name |
| `favicon` | string | Favicon URL |
| `image` | string | Main image URL |
| `language` | string | BCP 47 language tag |
| `wordCount` | number | Word count of extracted content |
| `parseTime` | number | Time taken in milliseconds |
| `metaTags` | object | Raw meta tags |
| `schemaOrgData` | object | Raw schema.org data |
| `debug` | object | Debug info (when `debug: true`) |

---

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `debug` | boolean | false | Enable debug logging and return debug info |
| `url` | string | — | URL of the page (for resolving relative links) |
| `markdown` | boolean | false | Return `content` as Markdown |
| `separateMarkdown` | boolean | false | Keep HTML `content`, also return `contentMarkdown` |
| `removeExactSelectors` | boolean | true | Remove elements matching exact CSS selectors (ads, social buttons, etc.) |
| `removePartialSelectors` | boolean | true | Remove elements matching partial CSS selectors |
| `removeHiddenElements` | boolean | true | Remove CSS-hidden elements |
| `removeLowScoring` | boolean | true | Remove low-scoring non-content blocks (navigation, link lists) |
| `removeSmallImages` | boolean | true | Remove small images (icons, tracking pixels) |
| `removeImages` | boolean | false | Remove all images |
| `standardize` | boolean | true | Normalize HTML (footnotes, headings, code blocks, callouts) |
| `contentSelector` | string | — | CSS selector to use as main content, bypassing auto-detection |
| `useAsync` | boolean | true | Allow fetching from third-party APIs for SPAs |
| `language` | string | — | Preferred language (BCP 47) |
| `includeReplies` | boolean \| 'extractors' | 'extractors' | Include replies in forum/social extractors |

---

## HTML Standardization

When `standardize: true` (default), defuddle normalizes the HTML:

- **Headings**: first H1/H2 matching the title is removed; H1s become H2s; anchor links removed
- **Code blocks**: line numbers and syntax highlighting stripped, language preserved as `data-lang` and `class="language-*"`
- **Footnotes**: inline refs and footnote lists converted to a consistent `<sup id="fnref:N">` / `<div id="footnotes">` format
- **Math**: MathJax and KaTeX converted to standard MathML with `data-latex` attribute
- **Callouts**: GitHub alerts, Bootstrap alerts, Obsidian callouts all become `<blockquote data-callout="type">`

---

## Debugging

### Enable debug mode

```javascript
const result = new Defuddle(document, { debug: true }).parse();

// See which element was chosen as main content
console.log(result.debug.contentSelector);

// See everything that was removed, and why
console.log(result.debug.removals);
// Each entry: { step, selector, reason, text }
```

### Override content detection

If defuddle picks the wrong element, override it:

```javascript
const result = new Defuddle(document, {
  contentSelector: 'article.post-body'
}).parse();
```

### Disable pipeline steps one at a time

Narrow down which step is causing a problem:

```javascript
new Defuddle(document, { removeLowScoring: false }).parse();
new Defuddle(document, { removeHiddenElements: false }).parse();
new Defuddle(document, { removeExactSelectors: false }).parse();
new Defuddle(document, { removePartialSelectors: false }).parse();
new Defuddle(document, { removeSmallImages: false }).parse();
new Defuddle(document, { removeContentPatterns: false }).parse();
new Defuddle(document, { standardize: false }).parse();
```

### Pipeline order (for understanding removals)

1. Flatten shadow DOM
2. Resolve React streaming SSR
3. Find main content (auto-detection or `contentSelector`)
4. Standardize footnotes
5. Standardize callouts
6. Remove small images
7. Remove hidden elements
8. Remove low-scoring blocks
9. Remove by exact/partial selectors
10. Remove by content patterns
11. Standardize content (headings, code, math)
12. Resolve relative URLs

---

## Site-specific Extractors

Defuddle has built-in extractors for sites where the HTML doesn't contain readable content (e.g. client-side SPAs). These run automatically.

- **Twitter/X** — fetches via FxTwitter API (requires `useAsync: true`)
- **Reddit, Hacker News, GitHub** — extracted from page HTML

To disable async API calls:
```javascript
const result = await Defuddle(document, url, { useAsync: false });
```

To exclude replies (comments/threads):
```javascript
const result = new Defuddle(document, { includeReplies: false }).parse();
// or: only exclude from built-in extractors (default)
const result = new Defuddle(document, { includeReplies: 'extractors' }).parse();
```

---

## Common Patterns

### Fetch a URL and convert to Markdown

```javascript
import { parseHTML } from 'linkedom';
import { Defuddle } from 'defuddle/node';

async function fetchArticle(url) {
  const html = await fetch(url).then(r => r.text());
  const { document } = parseHTML(html);
  const result = await Defuddle(document, url, { markdown: true });
  return {
    title: result.title,
    author: result.author,
    content: result.content,
  };
}
```

### Extract just the title or metadata

```bash
npx defuddle parse https://example.com/article --property title
npx defuddle parse https://example.com/article --property author
npx defuddle parse https://example.com/article --property description
```

```javascript
const result = new Defuddle(document).parse();
const { title, author, description, published, domain } = result;
```

### Parse a local HTML file

```bash
npx defuddle parse ./saved-article.html --markdown --output article.md
```

### Save JSON with all metadata

```bash
npx defuddle parse https://example.com/article --json --output article.json
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Content is missing | Use `debug: true` and check `removals`; disable steps one at a time |
| Wrong content element selected | Set `contentSelector` to the CSS path of the correct element |
| Math not rendering | Use `defuddle/full` bundle or `defuddle/node` which includes math libs |
| Relative URLs not resolved | Pass `url` option with the page's original URL |
| Twitter/X content missing | Ensure `useAsync: true` (default); check network access |
| `import` errors in Node.js | Add `"type": "module"` to `package.json` |
