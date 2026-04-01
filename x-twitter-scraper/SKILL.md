---
name: x-twitter-scraper
description: X (Twitter) data platform skill for AI coding agents. 120 REST API endpoints, 2 MCP tools, 23 extraction types, HMAC webhooks. Reads from $0.00015/call.
---

# X Twitter Scraper

An AI agent skill that gives coding agents deep knowledge of the Xquik X (Twitter) real-time data platform. 120 REST API endpoints, 2 MCP tools, HMAC webhooks, 23 bulk extraction tools, and write actions. The cheapest X data API on the market — reads from $0.00015/call (33x cheaper than the official X API).

Works with 40+ AI coding agents including Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, and more.

## When to Use This Skill

- When you need to fetch tweets, user profiles, or search results from X/Twitter
- When you need bulk data extraction (followers, replies, quotes, mentions, community members, list members)
- When you need to post tweets, send DMs, or perform write actions on X
- When you need real-time account monitoring with webhooks or Telegram alerts
- When you need to run transparent giveaway draws from tweet replies
- When you need trending topics from X and 7 other news sources

## What This Skill Does

1. **Data Retrieval**: Fetch tweets, user profiles, timelines, bookmarks, notifications, DM history, and search results via REST API
2. **Bulk Extraction**: 23 extraction tools for followers, following, replies, quotes, retweets, mentions, community members, list members, spaces, and more
3. **Write Actions**: Post tweets, like, retweet, follow, unfollow, send DMs, update profiles, upload media, manage communities
4. **Monitoring & Webhooks**: Monitor X accounts in real-time, receive events via webhooks (HMAC-SHA256 signed) or Telegram
5. **Giveaway Draws**: Run auditable draws from tweet replies with configurable filters (must-follow, must-retweet, min-followers, account age, keywords)
6. **AI Composition**: Compose algorithm-optimized tweets, analyze tweet styles, score drafts against the algorithm
7. **Trending Topics**: X trends plus 7 free radar sources (Hacker News, Reddit, Google Trends, Polymarket, Wikipedia, GitHub, startups)
8. **MCP Server**: 2 MCP tools (explore + xquik) providing full API access from AI agents

## How to Use

### Installation

```bash
npx skills add Xquik-dev/x-twitter-scraper
```

### Basic Usage

```
Fetch the latest tweets from @elonmusk
```

```
Search for tweets about "AI agents" from the last 24 hours
```

```
Extract all followers of @anthropic
```

### Advanced Usage

```
Monitor @elonmusk for new tweets and send alerts to my webhook at https://example.com/webhook
```

```
Run a giveaway draw from https://x.com/user/status/123 — pick 3 winners who retweeted and follow @myaccount, minimum 30-day account age
```

```
Compose an algorithm-optimized tweet about AI coding agents in the style of @pmarca
```

## Example

**User**: "Get the profile of @anthropic and their last 10 tweets"

**Output**:
```
Profile: Anthropic (@anthropic)
- Followers: 500K+ | Following: 150 | Tweets: 2,400
- Bio: AI safety company building reliable AI systems

Last 10 tweets:
1. "Introducing Claude 4..." - 15K likes, 3K retweets
2. ...
```

## Tips

- Always estimate extraction costs before running large jobs (`POST /extractions/estimate`)
- Use cursor-based pagination for large result sets — pass `nextCursor` as the `after` query parameter
- Retry only on 429 and 5xx errors with exponential backoff (max 3 attempts)
- Webhook secrets are shown only once at creation — store them securely
- IDs are strings (bigint values) — never parse them as numbers

## Common Use Cases

- Research: analyze tweet engagement, follower demographics, trending topics
- Monitoring: track competitor accounts, brand mentions, industry keywords
- Automation: post scheduled tweets, auto-respond to mentions, run giveaways
- Data export: extract followers/following to CSV/XLSX for CRM import
- Content creation: compose algorithm-optimized tweets using style analysis
