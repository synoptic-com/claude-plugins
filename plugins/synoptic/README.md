# Synoptic

Follow live news, company events and data releases with [Synoptic](https://www.synoptic.com/) in Claude. Monitor Telegram channels and GitHub repositories, and bring your sources together in one workspace.

Track posts, follows, unfollows and profile updates from selected social accounts, or follow topics using keywords, hashtags, cashtags and search queries. Before tracking another person’s activity, you must tell them which activity you intend to track and get their consent, even if their account is public. Synoptic does not contact that person when you select a target. The stream owner can see the combined targets selected by subscribers.

Set up ongoing monitoring for company announcements, competitor activity, product launches and other topics. Choose supported channels, repositories and collection criteria, or request a custom stream for sources, events or data you need.

Discover financial, business and technology feeds, including press releases from PRNewswire and GlobeNewswire, SEC EDGAR filings, IPO developments, court proceedings and Supreme Court opinions.

Keep up with economic indicators such as CPI, PPI and employment reports. Explore feeds covering federal contracts, defense awards, trademark registrations, White House announcements, executive orders, congressional trading disclosures and Truth Social posts.

Organize feeds into dashboards and narrow incoming updates using supported keyword rules, exclusions, regular expressions or AI filters. Read relevant items from streams you can access.

Connect feeds to applications and AI agents using available APIs, WebSockets and structured data. Check each feed’s coverage and access requirements before integrating.

Publish your own research, news, discoveries or datasets through Synoptic’s marketplace, where users can both consume and distribute feeds.

Synoptic handles ongoing collection. Coverage, monitoring options, delivery speed, filtering and API availability depend on the feed and account.

## Skills

- **read-streams**: find source-specific feeds and read accessible updates.
- **configure-source-monitoring**: set up supported tracking and change target selections without dropping existing ones.
- **connect-feed-to-app**: prepare REST, WebSocket and structured publishing integrations.
- **publish-content**: create your own feeds and publish content you approve.
- **manage-workspace**: organize dashboards, collections, and keyword, regex or AI filters.
- **manage-account**: read or edit your profile, author follows, notification preferences and notifications.
- **request-stream-or-feature**: send a stream or feature request to the Synoptic team.

The skills change only what you ask for and keep settings you didn't ask to change.

## Get started

1. Add the plugin, then connect the Synoptic connector: in Claude, open the plugin's **Connectors** tab and select **Connect**; in Claude Code, run `/mcp`, select `synoptic` and authenticate.
2. Sign in to Synoptic and choose permissions. **Research** (read streams, posts, authors and follows) is selected by default; **Read only**, **Organize workspace**, **Publish content** and **Full** are also available, or set each category yourself.
3. Ask Claude, for example: "Find a feed for new SEC filings and show me the latest updates."

In Claude Code you can also install the plugin with `/plugin install synoptic --marketplace synoptic-com/claude-plugins`.

Public stream discovery (`search`, `streams_all`, `get_stream`, `fetch`) doesn't need a Synoptic account; every other tool does. The [MCP documentation](https://docs.synoptic.com/s/mcp/mcp) lists every tool and the permission it needs.

## Data and privacy

The plugin contains skills and one remote connector. It runs nothing on your computer: no hooks, scripts or local servers.

Tool calls go to Synoptic's MCP server at `https://mcp.api.synoptic.com/mcp`, operated by Synoptic. Depending on what you ask, Claude sends:

- search terms and stream, post and user IDs, to find feeds and read posts;
- stream names, descriptions and post text you ask Claude to publish;
- changes to your follows, target selections, workspace, profile and notification settings;
- stream and feature requests, each of which opens a support ticket with the Synoptic team.

Synoptic receives these tool inputs, not the rest of your conversation. Permissions never go beyond what your Synoptic account can already do. Posts and notifications can contain text written by other people, so review changes Claude proposes after reading them. See the [privacy policy](https://synoptic.com/policy) and [terms](https://synoptic.com/terms).

The connector doesn't offer administrator actions, billing or checkout, API-key or exchange-credential management, or live trading.

## Troubleshooting

- **Tools are missing or Claude asks you to sign in**: connect the Synoptic connector as in Get started.
- **A tool says a permission is missing**: reconnect and grant that category. Added permissions apply after you reconnect; removed ones apply right away.
- **A rate-limit error (HTTP 429)**: following a stream or author, posting, profile and username changes, and requests each allow 120 calls per hour; other changes share a limit of 30 calls per minute. Wait and retry.
- **Disconnect**: in Synoptic, open **Settings → Connected Accounts** and select **Disconnect** next to **AI apps (MCP)**.

For help, email [info@synoptic.com](mailto:info@synoptic.com).

## License

[Apache License 2.0](LICENSE). The license doesn't grant rights to the Synoptic name or logo.
