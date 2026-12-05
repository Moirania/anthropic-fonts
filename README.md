# Anthropic Fonts · An Unofficial Font Archive

> The glyph has a shape; the right has an owner. What is kept here is neither a grant nor a permission, but a record.

![English](https://img.shields.io/badge/English-README-1F6FEB?style=flat-square) ![status](https://img.shields.io/badge/status-unofficial%20mirror-C0392B?style=flat-square) ![rights](https://img.shields.io/badge/rights-Anthropic-2C3E50?style=flat-square) ![license](https://img.shields.io/badge/license-not%20granted-7F8C8D?style=flat-square) ![families](https://img.shields.io/badge/families-3-34495E?style=flat-square) ![weights](https://img.shields.io/badge/weights-300--800-34495E?style=flat-square) ![formats](https://img.shields.io/badge/formats-TTF%20%2F%20WOFF2-34495E?style=flat-square)

![stars](https://img.shields.io/github/stars/Moirania/anthropic-fonts?style=flat-square&label=stars) ![forks](https://img.shields.io/github/forks/Moirania/anthropic-fonts?style=flat-square&label=forks) ![last commit](https://img.shields.io/github/last-commit/Moirania/anthropic-fonts?style=flat-square&label=last%20commit)

[中文说明 / Chinese README](README.zh-CN.md) · This page is the English README

---

## I. Origin

Sans is brisk, Serif is stately, Mono is even. Three families set side by side, originally Anthropic's own brand letterforms. The original keeper, finding it inconvenient to fetch them across machines, placed a copy on GitHub for ready access. This repository inherits that shape, and inherits that understanding.

Forms may be copied; rights do not travel with them. What is visible is the outline; what is absent is the license.

## II. What Is Kept

| Path | Contents | Form |
| --- | --- | --- |
| `ttf/` | Static instances, weights 300 to 800 | Light / Regular / Medium / SemiBold / Bold / ExtraBold / Black |
| `woff2-original/` | Original variable fonts with a `wght` axis | Romans and Italics |

Three families: AnthropicSans (Romans + Italics), AnthropicSerif (Romans + Italics), AnthropicMono (Romans).

## III. Rights (Read This First)

- This is not an official Anthropic repository, nor an authorized distribution point.
- The upstream notice states `personal use only` and `I do not own the rights — they belong to Anthropic`.
- No identifiable LICENSE file accompanies this repository; the text, badges and labels on this page are informational only and do not constitute a license.
- Redistribution, commercial use, or embedding in a product requires separate authorization from Anthropic.
- If the rights holder asks for removal, the files are taken down.
- Visibility on the web is not permission to reuse; the existence of other mirrors creates no rights.

## IV. Use

Use locally, personally, and only from a lawfully obtained copy. For web projects the variable files are referenced with `@font-face`:

```css
@font-face {
  font-family: 'AnthropicSans';
  src: url('./woff2-original/AnthropicSans-Romans.woff2') format('woff2');
  font-weight: 300 800;
  font-style: normal;
}

@font-face {
  font-family: 'AnthropicSans';
  src: url('./woff2-original/AnthropicSans-Italics.woff2') format('woff2');
  font-weight: 300 800;
  font-style: italic;
}
```

For any public project, confirm the rights status first. The Chinese README carries the same boundary in fewer words.

## V. Provenance

- Upstream: matthieuhuguet/anthropic-fonts (its key notice is quoted above)
- Letterform design: Anthropic
- This repository: Moirania/anthropic-fonts, a mirror and a record only

## VI. Takedown

The original keeper put it lightly: "If you are from Anthropic and want this removed, just reach out." One sentence suffices; this repository makes no argument to stay.

---

> Visible is the form, invisible is the right. To copy a glyph is easy; to obtain a license is not. A record is kept here; it is not claimed as a collection.
