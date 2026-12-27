# chess-welcome-bot

A Slack bot that welcomes people who join #chess on Hack Club:

> welcome @someone to #chess, hack club's home for chess!

It also invites each person who joins to a Slack user group, so they can be
pinged together: a Join button adds whoever clicks it and tells them
"you have been added to <group> for pings".
Anyone in the channel can post an invite for everyone with `/chess-invite`.

It uses [Bolt for Python](https://github.com/slackapi/bolt-python) in Socket Mode,
so it only makes outbound connections and needs no public URL.

## Setup

1. At <https://api.slack.com/apps>, choose **Create New App** → **From a manifest**
   and paste `manifest.yaml`.
2. **Basic Information**: upload `icon.png` as the app icon, then create an
   app-level token with the `connections:write` scope (`xapp-…`).
3. **Install App**: install it and copy the bot token (`xoxb-…`).
4. In each channel to greet in, run `/invite @chess-welcome-bot`.

## Configuration

| Variable              | Meaning                                        |
| --------------------- | ---------------------------------------------- |
| `SLACK_BOT_TOKEN`     | Bot token (`xoxb-…`), secret                   |
| `SLACK_APP_TOKEN`     | App-level token (`xapp-…`), secret             |
| `WELCOME_CHANNEL_IDS` | Comma-separated channel IDs to greet in        |
| `PING_GROUP_ID`       | User group ID (`S…`) the Join button adds to   |

## Run

```sh
uv run --env-file .env src/main.py
```

## Credits

Adapted from [first-uninteresting-bot](https://github.com/first-uninteresting-username/first-uninteresting-bot).

The icon is the [Lichess](https://lichess.org) logo by sadsnake1. This bot is not
affiliated with Lichess.

## AI usage

The code and docs were written with Claude Code.
