# BaZi Brief MCP

- **Website:** https://bazibrief.com/
- **Repository:** https://github.com/bazibrief/bazi-brief-mcp
- **Install:** `npx -y bazi-brief-mcp`
- **Transport:** stdio (a Cloudflare Worker entry for self-hosted Streamable HTTP is included)
- **Category:** Art & Culture
- **License:** MIT

## Overview

BaZi Brief MCP is a small TypeScript server for the traditional Chinese Four Pillars (BaZi) chart. Given a birth date, clock time, longitude, IANA time zone and gender, it resolves the civil time to UTC with the historical offset for that date, including daylight saving time, then converts it to true solar time. The year and month pillars come from the Sun's apparent geocentric ecliptic longitude, so the BaZi year changes at Li Chun rather than at Lunar New Year.

The result includes a `pillarShiftCheck` that puts the clock-time pillars beside the true-solar-time pillars and reports whether the Hour Pillar or Day Pillar moved. This matters for births close to a two-hour boundary or to the 23:00 late-Zi day change. Hidden stems, Ten Gods, pinyin and visible five-element counts are returned as structured content.

Calculations are deterministic: no LLM calls and no network access at calculation time. The server returns natal chart and true solar time facts only; it does not compute luck cycles or annual interpretations.

繁體中文：BaZi Brief MCP 是以真太陽時計算傳統四柱八字的開源 MCP 伺服器，會校正經度、均時差與歷史時區／夏令時，並列出時鐘時間與真太陽時兩組四柱，方便比較時柱或日柱是否改變。
