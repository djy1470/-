# -
数据爬取

## 爬虫技能

在这个仓库里用 Codex 开发时，可以按任务调用 `.agents/skills/` 下的技能。

| 技能 | 适用场景 | 上游来源 |
| --- | --- | --- |
| [Scrapy](.agents/skills/scrapy/SKILL.md) | 写列表页和详情页 Spider、处理分页、检查抓取结果 | [Scrapy 官方技能](https://github.com/scrapy/scrapy-agent-plugin/tree/d424e42a35116c108e986614b75ec7cd9cf9909e/skills/scrapy)，补充了项目内的调试流程 |
| [Playwright CLI](.agents/skills/playwright-cli/SKILL.md) | 检查 JavaScript 渲染后的页面、定位元素和查看请求 | [Microsoft 官方技能](https://github.com/microsoft/playwright-cli/tree/d959ce0253a77c2d3762a7d723991c27b42911b4/skills/playwright-cli)，保留原目录和参考文件 |
| [Scrapling Parsing](.agents/skills/scrapling-parsing/SKILL.md) | 解析 HTML、检查选择器、接入 Scrapy 回调 | [Scrapling 官方技能](https://github.com/D4Vinci/Scrapling/tree/47eb841fe5c8873d629f9dc5b5a09dddedc0f259/agent-skill/Scrapling-Skill)，收录解析与 Scrapy 集成部分 |
| [Crawl4AI](.agents/skills/crawl4ai/SKILL.md) | 将网页转成 Markdown，或按 CSS 规则提取 JSON | [官方技能包](https://github.com/unclecode/crawl4ai/blob/67b33bd827ca110c171d1e28100c26c03de0946f/docs/md_v2/assets/crawl4ai-skill.zip)，根据项目需求收录 Markdown 和结构化提取流程，保留 Apache-2.0 许可证 |

新建 Scrapy 项目时，可以在 Codex 中输入 `$scrapy 帮我写列表页、详情页和分页`，并提供页面样本和要采集的字段。技能随仓库保存，Python 包和浏览器工具使用各自的项目环境安装。
