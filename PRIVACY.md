# USACO Standings Bot — Privacy Policy

_Last updated: November 27, 2026_

This policy explains what the USACO Standings Bot Discord application (the "Bot"), run by skittles1412 ("we", "us"), collects and why. The short version: the Bot keeps your Discord user ID and a count of how many searches you've made. That's it.

## 1. What we store

| Data | Why | How long |
|---|---|---|
| Your Discord user ID and the number of `/search` queries you've made | To show aggregate usage stats in `/botinfo` ("Queries Made", "Users Queried") | Until you ask us to delete it |

We do **not** store the names you search for, your message content, your username, or anything about your servers.

## 2. What we process but don't keep

To work, the Bot briefly handles some data in memory, which is gone when the Bot restarts:

- **Your commands and their text** (e.g. the name you search for), to answer them. If you use a command by mentioning the Bot, it remembers that message for up to one hour so it can update or delete its reply when you edit or delete your message.
- **Basic server info Discord sends to all bots** (server IDs and member counts), to show server and user counts in `/botinfo`.
- **Error logs.** If a command fails, the error may be written to the server's logs to help us fix it.

## 3. USACO results shown by the Bot

The Bot displays results that USACO publishes on [usaco.org](https://usaco.org): contestant names, countries, graduation years, scores, and for training camp and international teams, schools and states. We copy this public data; we don't collect it from Discord users.

## 4. Sharing

We don't sell, rent, or share your data with anyone. The data is stored on the server that hosts the Bot. Discord itself processes everything you send on Discord under [Discord's Privacy Policy](https://discord.com/privacy).

## 5. Your choices

- **Delete your data:** ask us (see below; a Discord DM keeps your user ID private) and we'll delete your user ID and query count.
- **Stop data collection:** stop using `/search`. Removing the Bot from a server stops it from receiving anything from that server.
- **Private results:** use `/search` with `private: true` so only you see the result.

## 6. Children

Discord requires users to be at least 13 (or older where local law requires). The Bot is meant for Discord users who meet Discord's age requirements.

## 7. Changes

We may update this policy. The "Last updated" date shows when it last changed.

## 8. Contact

Open an issue at <https://github.com/ryanbai1412/usaco-standings-bot/issues> or DM skittles1412 on Discord. For deletion requests, include your Discord user ID.
