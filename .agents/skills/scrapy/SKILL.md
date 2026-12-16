---
name: scrapy
description: Use when working on a Scrapy project — writing or debugging spiders, running or inspecting crawls.
---

# Scrapy

Adapted from the upstream Scrapy agent plugin for use as a standalone repository skill.

## Build or debug a spider

1. Check the Python and Scrapy versions in the project's selected environment. Inspect `scrapy.cfg`, the dependency file, and existing spiders before scaffolding. Respect the site's published access rules.
2. Use one representative list response and one detail response to confirm the required fields, detail links, and pagination. Determine whether the data comes from HTML or a documented JSON endpoint. Check selectors in `scrapy shell` or against saved responses.
3. Keep list parsing, each detail callback, and pagination explicit. Use `response.follow` for relative links and `cb_kwargs` to pass only the context the detail callback needs. Follow a next link or cursor only when present and let Scrapy deduplicate requests. Use `FormRequest` or `JsonRequest` when the documented endpoint expects the respective format.
4. Run a bounded smoke crawl with `scrapy crawl <spider> -s CLOSESPIDER_PAGECOUNT=5 -O smoke.jsonl` in the project environment. Inspect the logs, crawl stats, sample fields, and duplicate IDs. Check the last-page behavior and missing optional fields against fixtures. If testing with JSONL, use a disposable output path since `-O` overwrites it.

## LLM-friendly documentation

The official documentation for Scrapy and many related libraries is LLM-friendly: `llms.txt` provides a table of
contents, and all pages are available in Markdown; just replace `.html` with `.md` in the URL. Fetch this documentation
when needed.

For example:

```
https://docs.scrapy.org/llms.txt
https://web-poet.readthedocs.io/en/stable/page-objects/fields.md
```

## Using the Scrapy MCP server

If the environment separately configures the [Scrapy MCP server](https://github.com/scrapy/scrapy-mcp-official), it can inspect locally running Scrapy 2.19.0+ jobs through RemoteControl. The standalone skill does not configure the server. Use Scrapy logs and stats when it is unavailable.

Some tasks where this MCP server can be useful:

- listing running crawl processes
- investigating why a crawl is slow, doesn't make requests, or makes requests without producing items
- checking the progress and statistics of a crawl
- modifying the state or even the code of a crawl to fix runtime issues or change its configuration without restarting
  it

## Differences in API and behavior between Scrapy versions

Code written for one Scrapy version may be broken when running with a different one because the Scrapy API and behavior
evolves over time, and your training data may be outdated compared to the Scrapy version used in the project. Always
check which Scrapy version is used by a project or a running spider and always consult the Scrapy documentation for the
specific version when writing code or troubleshooting problems with existing code. Consult
https://docs.scrapy.org/en/latest/news.md for the full list of changes in each Scrapy version.

Here are the most important changes between recent Scrapy versions, covering 2.8.0–2.18.0.

- **Start requests:** since 2.12 `start_requests()` may yield items; since 2.13 spiders should define
  `async def start()` instead of `start_requests()`; since 2.16 `start_requests()` is never called, so a spider that
  defines only it produces no requests and no warning.
- **Component instantiation:** since 2.14 Scrapy never calls `from_settings()` methods of components (use
  `from_crawler()`) and `scrapy.utils.misc.create_instance()` is removed in favor of `build_from_crawler()`.
- **Component search methods:** 2.12 adds the `get_addon()`, `get_downloader_middleware()`, `get_extension()`,
  `get_item_pipeline()` and `get_spider_middleware()` methods to `Crawler`.
- **Crawler attribute initialization:** since 2.18 `crawler.engine`, `extensions`, `logformatter`,
  `request_fingerprinter` and `stats` raise `RuntimeError` when read before the crawl starts instead of being `None`.
- **Add-ons:** since 2.10 third-party components can be configured through the `ADDONS` setting.
- **Spider middleware async output:** since 2.16 `process_spider_output()` must be an async generator or be paired with
  a `process_spider_output_async()` method; `process_start_requests()` is replaced by the async `process_start()` in
  2.13 and removed in 2.16.
- **Reactor defaults:** since 2.13 the default `TWISTED_REACTOR` is the asyncio one.
- **Process and runner classes:** 2.14 adds `AsyncCrawlerProcess` and `AsyncCrawlerRunner`, coroutine-based counterparts
  of `CrawlerProcess` and `CrawlerRunner`.
- **httpx-based download handler:** 2.15 adds `HttpxDownloadHandler`; it gains proxy support in 2.16, HTTP/2 support and
  SOCKS proxies in 2.17.
- **Compression:** since 2.18 Brotli and Zstandard support is always available (`brotli` and, on Python 3.13 and lower,
  `backports.zstd` are required dependencies), so `Accept-Encoding` always advertises `br` and `zstd` and such responses
  are always decoded; on older Scrapy versions the `brotli` and `zstandard` packages must be installed explicitly for
  this.
- **scrapy.utils.url re-exports:** the functions re-exported from w3lib, including `canonicalize_url`,
  `safe_url_string`, `add_or_replace_parameter`, `url_query_parameter`, `url_query_cleaner`, `parse_url`, `is_url`,
  `any_to_uri`, `file_uri_to_path`, `path_to_file_uri`, `parse_data_uri` and `safe_download_url`, are removed in 2.16;
  always import them from `w3lib.url`.

## Additional useful libraries

There are many third-party libraries that may be helpful when writing spiders; here are some examples:

- **Better code structure:** `web-poet` and `scrapy-poet` (separation of crawling and extraction code),
  `scrapy-spider-metadata` (structured spider arguments)
- **Better data extraction:** `extruct` (getting structured data embedded in HTML), `dateparser` (parsing date strings),
  `price-parser` (parsing price strings), `number-parser` (parsing number strings), `clear-html` (cleaning and
  normalizing HTML), `html-text` (extracting text from HTML), `zyte-parsers` (extracting some data like ratings/review
  counts from HTML)
- **JavaScript rendering for pages in scope:** `scrapy-playwright` (using a local browser)
- **QA:** `spidermon` (verifying crawl success and data quality)
