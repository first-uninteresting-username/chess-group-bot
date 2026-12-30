# chess-group-bot

A Slack bot that lets people in #chess on Hack Club join a Slack user group, so
they can be pinged together when somebody wants to play.

`/chess-invite` posts a message with a Join button. The button adds whoever
clicks it and tells them "you have been added to <group> for pings". Pin the
message so people can find it.

It uses [Bolt for Python](https://github.com/slackapi/bolt-python) in Socket Mode,
so it only makes outbound connections and needs no public URL.

## Setup

1. At <https://api.slack.com/apps>, choose **Create New App** → **From a manifest**
   and paste `manifest.yaml`.
2. **Basic Information**: upload `icon.png` as the app icon, then create an
   app-level token with the `connections:write` scope (`xapp-…`).
3. **Install App**: install it and copy the bot token (`xoxb-…`).
4. In each channel to use it in, run `/invite @chess-group-bot`.

## Configuration

| Variable              | Meaning                                        |
| --------------------- | ---------------------------------------------- |
| `SLACK_BOT_TOKEN`     | Bot token (`xoxb-…`), secret                   |
| `SLACK_APP_TOKEN`     | App-level token (`xapp-…`), secret             |
| `CHANNEL_IDS`         | Comma-separated channel IDs to post invites in |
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
