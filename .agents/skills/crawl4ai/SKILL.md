---
name: crawl4ai
description: Use Crawl4AI to extract Markdown or structured JSON from web pages in scope, including JavaScript-rendered pages. Use for AsyncWebCrawler, CrawlerRunConfig, CSS extraction schemas, and preparing web content for search or RAG.
---

# Crawl4AI

This project skill adapts the Markdown and CSS extraction workflows from the [official Crawl4AI skill archive](https://github.com/unclecode/crawl4ai/blob/67b33bd827ca110c171d1e28100c26c03de0946f/docs/md_v2/assets/crawl4ai-skill.zip). The upstream license is included in [LICENSE](LICENSE).

## Set up the environment

Use Python 3.10 or newer and the project's virtual environment. Check the installed version against the [Crawl4AI quick start](https://docs.crawl4ai.com/core/quickstart/). For a new environment, install the project-approved Crawl4AI version, then run `crawl4ai-setup` and `crawl4ai-doctor` from that environment. Confirm the browser setup before debugging selectors.

## Extract Markdown from one page

Start with a representative URL that is in scope. For a smoke test, use `https://example.com/`. Respect the site's crawl rules. Check `success` before reading the result, and write Markdown as UTF-8.

```python
import asyncio
from pathlib import Path

from crawl4ai import AsyncWebCrawler, CrawlerRunConfig


async def main():
    config = CrawlerRunConfig(check_robots_txt=True, page_timeout=30_000)

    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url="https://example.com/", config=config)

    if not result.success:
        raise RuntimeError(result.error_message or "Crawl failed")
    if result.markdown is None or not result.markdown.raw_markdown.strip():
        raise RuntimeError("The page produced no Markdown")

    Path("page.md").write_text(result.markdown.raw_markdown, encoding="utf-8")


if __name__ == "__main__":
    asyncio.run(main())
```

Set `css_selector` to a verified content container if headers or footers dominate the output. For pages that render content after load, use a verified readiness selector such as `wait_for="css:main article"`. Compare `raw_markdown` with `fit_markdown` only when a Markdown content filter is configured.

## Extract records with CSS selectors

Inspect the HTML and select the container for one record. Choose field selectors relative to that container, including a field that identifies the record. Set `extraction_strategy=JsonCssExtractionStrategy(schema)` in `CrawlerRunConfig` and decode `result.extracted_content` with `json.loads` after checking success.

```python
schema = {
    "name": "Articles",
    "baseSelector": "main article",
    "fields": [
        {"name": "title", "selector": "h2", "type": "text"},
        {
            "name": "detail_url",
            "selector": "h2 a",
            "type": "attribute",
            "attribute": "href",
        },
    ],
}
```

Replace the example selectors with selectors verified on representative pages. Resolve relative links against the result URL. Check records with missing optional fields and pages with empty lists before expanding the URL set. Start with a small, explicit list of URLs for batch work. For list and detail pagination in an existing Scrapy project, keep Scrapy as the primary scheduler.

## Upstream references

- [Markdown generation](https://docs.crawl4ai.com/core/markdown-generation/)
- [CSS and XPath extraction without an LLM](https://docs.crawl4ai.com/extraction/no-llm-strategies/)
