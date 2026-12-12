# Threads MCP Server

Post to Threads, schedule text, a photo or a video, read the replies and answer them, and pull the insights, from Claude, ChatGPT, Cursor or any client that speaks the Model Context Protocol.

```
You: post this thought on Threads now, and tell me who replied to yesterday's post
Claude: [post_to_threads] Posted. [list_threads_comments] 4 replies, here they are…
```

The post goes out through the Threads API on a connected account. Nothing has to be confirmed in the Threads app afterwards.

## Install

The server runs over stdio and needs one environment variable: a Breakreach API key, which is what holds your connected Threads account. Sign up at [breakreach.com](https://www.breakreach.com), start the trial, connect your Threads account, then take the key from **Settings → API & MCP**. Breakreach is a paid service: without an active trial or plan the API answers 402.

**Claude Code**

```bash
claude mcp add threads --env BREAKREACH_API_KEY=br_your_key -- npx -y @breakreach/threads-mcp
```

**Claude Desktop** — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "threads": {
      "command": "npx",
      "args": ["-y", "@breakreach/threads-mcp"],
      "env": { "BREAKREACH_API_KEY": "br_your_key" }
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json`, same block as above.

**ChatGPT, and anything that wants a remote server**: ChatGPT connectors cannot run a local command, so point it at the hosted Breakreach server instead, `https://api.breakreach.com/mcp`, which covers Threads and 20 other networks behind OAuth. Setup per client: [breakreach.com/agents](https://www.breakreach.com/agents).

## Tools

| Tool | What it does |
| --- | --- |
| `list_threads_accounts` | The connected Threads accounts and their ids. Call it first. |
| `post_to_threads` | Post now: text alone, or with one photo or one video. |
| `schedule_threads_post` | Put it on the calendar at a time, at the next free slot, or as a draft. |
| `get_next_threads_slot` | The next free slot in the posting schedule. |
| `upload_threads_media` | A local file to an https URL Threads can fetch. |
| `list_threads_posts` | Drafts, scheduled, published and failed, with their ids. |
| `get_threads_post_metrics` | Views, likes, replies, shares. |
| `get_threads_insights` | Views, likes, replies, reposts, quotes and shares for one post, on Threads alone. |
| `get_threads_account_stats` | Followers, and views and likes over 30 days. |
| `list_threads_comments` | Recent replies under your posts, with the ids needed to answer. |
| `reply_to_threads_comment` | A public reply under a reply. |

Every tool is named after the network, so an assistant reaches for the right one without being told which server to use. Set `BREAKREACH_WORKSPACE` if the account has several workspaces and you want one of them by default.

## What Threads allows, and what this does about it

These are the platform's rules, not ours, and they are the part that usually breaks a home-made integration:

- **500 characters** per post.
- **One photo or one video.** Text alone is fine. When both are sent, the video goes out. There is no carousel tool here.
- **Media is fetched by Threads**, from a public URL, then processed before the post exists: a video can take a minute to appear.
- **One post per call.** A long text is not split into a chain of posts.
- **You do not need an Instagram connection** in Breakreach: Threads is connected on its own.
- **No direct messages.** Threads has no messaging API.

## Why a single-network server

An assistant handed two dozen tools spread over twenty-one networks spends its first turn working out which one it wants. Handed `post_to_threads`, it posts. If you do want every network in one place (Threads, Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Pinterest, Bluesky, Reddit, Telegram, Discord, Slack, Mastodon, Pixelfed, WordPress, Ghost, Dev.to, Hashnode, Tumblr, Google Business Profile), that is the hosted server at `https://api.breakreach.com/mcp`.

Sister servers, same shape: [instagram-mcp](https://github.com/Breakreach/instagram-mcp), [linkedin-mcp](https://github.com/Breakreach/linkedin-mcp), [tiktok-mcp](https://github.com/Breakreach/tiktok-mcp), [youtube-mcp](https://github.com/Breakreach/youtube-mcp), [twitter-mcp](https://github.com/Breakreach/twitter-mcp), [facebook-mcp](https://github.com/Breakreach/facebook-mcp), [pinterest-mcp](https://github.com/Breakreach/pinterest-mcp).

## Questions people actually ask

**Is it free?** This server is MIT licensed, and free to use and change. It talks to Breakreach, which is paid: plans start at $29 a month and there is a 7-day trial. The key needs one of the two, for reading as well as publishing.

**Does it post without me confirming?** Yes. It is a direct publish on the connected account.

**Can it read other people's posts or search Threads?** No. It publishes on your account and reads your own posts and the replies under them.

**Can it run without Breakreach?** No. The Meta-reviewed app and its permissions, the token refresh and the two-step publish live there. A Threads integration is mostly that work, not the HTTP call.

## Build it yourself

```bash
npm install
npm run build
node scripts/smoke.mjs   # MCP handshake, then the tool list
```

MIT licensed. Issues and pull requests welcome.
