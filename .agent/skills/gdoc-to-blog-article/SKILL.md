---
name: gdoc-to-blog-article
description: Import a Google Doc into the personal-page Astro blog as a formatted MDX article with footnotes, .ai-abstract.md, build verification, and git commit/push. Use when the user shares a docs.google.com/document URL and wants it published as an article in this repository.
---

# Google Doc to Astro Blog Article

Convert a Google Doc into a published blog post in `src/content/blog/` for the `personal-page` Astro repository.

## 1. Fetch and Export the Google Doc

Extract `FILE_ID` from the `https://docs.google.com/document/d/<FILE_ID>/...` URL.

```bash
gdrive auth status
gdrive readonly info <FILE_ID>
gdrive readonly export <FILE_ID> /tmp/gdoc-export.md --format md
```

Note the document title, language, and modified/created date from `gdrive readonly info`.

## 2. Create the Blog Post (`index.mdx`)

Create a slug-style directory under `src/content/blog/<slug>/` and write `index.mdx`:

1. **Frontmatter** (must match `src/content.config.ts`):
   ```yaml
   ---
   title: "<Full Article Title>"
   description: "<Concise 1-2 sentence summary in the article's language>"
   date: "YYYY-MM-DD"
   tags:
     - ai-engineering
     - engineering-culture
     # 3-5 lowercase kebab-case tags matching existing blog tags
   ---
   ```
2. **Body cleanup**:
   - Remove the top `# **...**` H1 heading (Astro renders `title` from frontmatter).
   - Remove redundant bolding in section headings (`## **Heading**` → `## Heading`).
   - Unescape Google Docs markdown artifacts (`\)` → `)`, `\.` → `.`, `\|` → `|`, `\-` → `-`, `\:` → `:`).
3. **Citations → Markdown footnotes**:
   - Convert inline citation numbers (e.g., `weiterleitet1.`, `würde?“4.`, `„Nonsense Filter“1`, `202522.`) into Markdown footnotes (`[^1]`, `[^2]`, etc.).
   - Carefully verify that real numbers (percentages, years, CVE IDs, `1:1`, etc.) are not converted.
   - Replace the `#### **Works cited**` section at the bottom with standard Markdown footnote definitions:
     ```markdown
     [^1]: [Source Title](https://example.com)
     ```

## 3. Generate `.ai-abstract.md`

Per `.ai/rules.md`, every blog post directory MUST contain `.ai-abstract.md` written in **German** using the exact template in `.ai/rules.md`:
- Header metadata (`ID`, `Original-Titel`, `Beschreibung`, `Datum`, `Tags`)
- `## Kernbotschaft (Core Message)`
- `## Haupterkenntnisse (Key Insights)`
- `## Struktur & Inhalt (Structure & Content)`
- `## Kontext & Praxiserfahrung (Context & Practical Experience)`

## 4. Verify Build

```bash
# Install dependencies if node_modules is missing
[ -d node_modules ] || npm ci --ignore-scripts

npm run build
```

Confirm `astro check` and `astro build` exit with code `0` and that `dist/blog/<slug>/index.html` is generated.

## 5. Commit and Push

When ready to publish:

```bash
git add src/content/blog/<slug>/
git commit -m "📚 Add post about <short topic>"
git push
```
