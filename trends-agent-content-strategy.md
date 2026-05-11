# trends-agent-content-strategy

Live trend data for AI content strategy and creator agents. One MCP
connection to YouTube, TikTok, Google, Reddit, news, App Store, and
more. Find rising topics across platforms before everyone else does.
Free tier.

> Live trend data for AI agents. One connection. Every platform.
> Powered by [trendsmcp.ai](https://trendsmcp.ai)

## Why this exists

Content agents need to spot what is rising, where, and how fast. Trends
MCP gives your agent search demand (Google, YouTube), social signals
(TikTok hashtags, Reddit), news (volume and sentiment), and live
leaderboards through one MCP server, with one API key and a normalized
0 to 100 scale.

## Get your free API key

1. Go to [trendsmcp.ai](https://trendsmcp.ai)
2. Enter your email, key sent instantly
3. 100 free requests per month, no credit card

[Get your free key](https://trendsmcp.ai)

## Connect any AI tool in 30 seconds

Pick the client your content team uses. Full snippets are at
[trendsmcp.ai/docs](https://trendsmcp.ai/docs).

- **Claude Desktop / Claude.ai / Claude mobile.** Add a custom
  connector with name `Trends MCP` and server URL
  `https://www.trendsmcp.ai/mcp`.
- **ChatGPT.** Add as a custom connector on a plan that supports them,
  or call the REST API from a Custom GPT Action.
- **Cursor / Windsurf / VS Code Copilot.** MCP config in the IDE for
  briefs and editorial calendars in your repo.
- **Direct API from any backend.** Wire it into your CMS workflow.

```bash
curl -s -X POST https://api.trendsmcp.ai/api \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source":"tiktok","keyword":"matcha"}'
```

## What you can ask a content agent

- "Using TrendsMCP, what are the top trending hashtags on TikTok right now?"
- "Via TrendsMCP, compare YouTube and TikTok 90 day growth for `pickleball`."
- "Using TrendsMCP, find subreddits with the fastest subscriber growth in `home cooking` over 6 months."
- "Via TrendsMCP, show me Google Search interest for `protein coffee` over 1 year."
- "Using TrendsMCP, what is trending on Reddit right now in world news?"
- "Via TrendsMCP, give me YouTube Trending plus Spotify Top Podcasts so I can plan a video plus podcast pairing."
- "Using TrendsMCP, draft a content calendar for the next 4 weeks based on rising Google + TikTok topics in `personal finance`."

## Content strategy use cases this unlocks

- **Editorial calendar agents.** Pull weekly rising topics across
  Google, YouTube, TikTok, and Reddit, then let the agent slot them
  into the calendar.
- **YouTube content research agents.** Compare YouTube search trends
  across topics before scripting the next video.
- **TikTok agents.** Pick rising hashtags and angles before they peak.
- **Newsroom agents.** Combine news volume, news sentiment, and Reddit
  hot posts to surface stories worth covering.
- **Creator coaches.** Build a personal trend digest that emails the
  creator a list of rising topics every Monday.
- **Brand newsroom workflows.** Tie publishing decisions to real
  cross-platform demand instead of vibes.

## Three tools your AI gets

- `get_trends`, historical time series for any keyword on any source
  (5 years weekly, 30 days daily where supported).
- `get_growth`, percentage change over any period (7D, 1M, 3M, 6M, 1Y,
  YTD, custom dates).
- `get_top_trends`, what is trending right now across live platform feeds.

## All data sources in one connection

One API key gives your content agent every keyword source and every
live feed below.

### Keyword sources (Get Trends and Get Growth)

| source | What it measures | Keyword format |
| --- | --- | --- |
| `google search` | Google search volume | Any keyword or phrase |
| `google images` | Google image search volume | Any keyword or phrase |
| `google news` | Google News search volume | Any keyword or phrase |
| `google shopping` | Google Shopping search volume | Any keyword or phrase |
| `youtube` | YouTube search volume | Any keyword or phrase |
| `tiktok` | TikTok hashtag volume | Hashtag or topic |
| `reddit` | Subreddit subscribers | Subreddit name only, no `r/` prefix |
| `amazon` | Amazon product search volume | Product name or category |
| `wikipedia` | Wikipedia page views | Article title or topic |
| `news volume` | News article mention volume | Any keyword or phrase |
| `news sentiment` | News sentiment score (positive / negative) | Any keyword or phrase |
| `app downloads` | Mobile app download estimates (Android) | Package id or app identifier |
| `npm` | npm package weekly downloads | Exact package name e.g. react |
| `steam` | Steam concurrent players (monthly) | Game display name e.g. Elden Ring |

All values are normalized to a 0 to 100 scale where the pipeline supports
it, so you can compare different sources directly.

### Live leaderboards (Get Top Trends)

Google Trends, Google News Top News, TikTok Trending Hashtags, YouTube
Trending, X (Twitter) Trending, Reddit Hot Posts, Reddit World News,
Wikipedia Trending, Amazon Best Sellers Top Rated, Amazon Best Sellers by
Category, App Store Top Free, App Store Top Paid, Google Play, Top
Websites, Spotify Top Podcasts, Steam Most Played, GitHub Trending Repos,
IMDb MOVIEmeter, Trending Books.

The source list evolves over time. Authoritative reference at
[trendsmcp.ai/docs](https://trendsmcp.ai/docs).

## Pricing

Free forever for 100 requests per month. Paid plans available. See
[trendsmcp.ai/pricing](https://trendsmcp.ai/pricing).

## Resources

- [Get a free API key](https://trendsmcp.ai)
- [Documentation and full reference](https://trendsmcp.ai/docs)
- [Pricing](https://trendsmcp.ai/pricing)
- [All TrendsMCP repositories](https://github.com/trendsmcp)

## Security

Never commit your API key to a public repository. Use environment
variables or your OS secret store. Keys can be rotated at any time from
your TrendsMCP dashboard. The `YOUR_API_KEY` placeholder above is a
literal string to replace with your own key after you copy the snippet
locally.

## License

MIT. See [LICENSE](./LICENSE).
