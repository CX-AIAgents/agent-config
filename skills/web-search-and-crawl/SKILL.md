---
name: web-search-and-crawl
description: Agent Skill for web search and crawl. Use when you want to search the web for anything, or read a webpage
---

# Web Search and Crawl

This is a combination of following skills:

- [`exa`](./exa/SKILL.md)
- [`treg`](../treg/SKILL.md)
- [`bocha`](./bocha/SKILL.md)
- [`deepseek-search-and-crawl`](./deepseek-search-and-crawl/SKILL.md)

## When to use which:

For web searching, use both `exa` and `treg` for web search. They provides great results

For crawling, you need to find the suitable tool in `treg`, then perform webpage crawling

Chinese specific: for any topic in Chinese, or related to China, or the contents are likely in China internet, use `deepseek-search-and-crawl` and `bocha` first, then also find suitable tool in `treg` to cross check.

And don't forget to search for videos like TikTok, Youtube, Bilibili, and etc, as sometime contents may not be available in text, `treg` can help you.

And when searching internet, people's opinion and throught in communities and formns are also valuable. So try search on Reddits, Zhihu, X (Twitter), Xiaohongshu, Tieba, and etc site via `treg`.

## Note

- In above section, when saying "and", you must use both to cross check
