---
name: scrapling-parsing
description: Parse saved HTML with Scrapling and integrate its parsing API into Scrapy callbacks. Use for CSS or XPath extraction, selector maintenance, and fixture checks when the project calls for Scrapling.
---

# Scrapling parsing

Use Scrapling where its parsing features are helpful. Keep request scheduling, pagination, and exports in Scrapy for an existing Scrapy project.

1. Check the project's Python and Scrapling versions. Confirm the selected Scrapling release supports the interpreter before adding it as a dependency.
2. Use saved HTML from a list page and a detail page. For a standalone selector check, initialize `Selector(html)` from `scrapling.parser`. Compare `.css(...).get()` or `.xpath(...).getall()` across several fixtures before changing a selector.
3. When integrating into a Scrapy callback, read [the integration reference](references/scrapy.md). For ordinary pages, start with Scrapy's built-in selectors. Use Scrapling when a concrete extraction requirement calls for it.
4. Verify optional fields, whitespace normalization, and records with repeated layout blocks. If an adaptive selector is used, verify the element still belongs to the correct list card or detail record.

Scope: parse saved HTML and responses already retrieved by Scrapy.
