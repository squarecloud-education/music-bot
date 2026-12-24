<p align="center">
  <a href="https://squarecloud.app/en/bots/discord"><img alt="JMusicBot on Square Cloud: a Discord music bot in Java" src="https://cdn.squarecloud.app/png/github/cover/jmusicbot.png" width="100%"></a>
</p>

# JMusicBot on Square Cloud: a Discord music bot in Java

[JMusicBot](https://github.com/jagrosh/MusicBot) 0.4.3, a Discord music bot written in Java with JDA, packed to run on Square Cloud.

> [!WARNING]
> **This bot can't join voice channels today.** Since March 2026, Discord requires [DAVE](https://daveprotocol.com/) (end-to-end encrypted voice) to join them. JMusicBot 0.4.3, the latest release of the [JMusicBot project](https://github.com/jagrosh/MusicBot), does not support DAVE, so **the bot logs in but plays no music**.
>
> To host music for your bot now, use our [Lavalink server](https://github.com/squarecloud-education/lavalink-web) with a client library [that supports DAVE](https://lavalink.dev/clients).

| What you need | |
| --- | --- |
| Memory | 1 GB of RAM |
| Plan | [Hobby](https://squarecloud.app/en/pricing) or higher |
| Runtime | Java |

## How to host it on Square Cloud

### 1. Create your account and choose a plan

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/account-dark.png"><img alt="Your account, the plan and the payment" src="https://cdn.squarecloud.app/png/github/band/account-light.png" width="100%"></picture></p>

Sign up on the [Square Cloud signup page](https://squarecloud.app/en/signup) with your email. Hosting on Square Cloud requires an active plan, and the upload asks for one. JMusicBot needs **1 GB of RAM**: the **Hobby plan** runs it. The [pricing page](https://squarecloud.app/en/pricing) compares every plan.

### 2. Create your bot on Discord

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/bot-dark.png"><img alt="The bot on Discord, its token and the invite" src="https://cdn.squarecloud.app/png/github/band/bot-light.png" width="100%"></picture></p>

1. In the [Discord Developer Portal](https://discord.com/developers/applications), click **New Application** and give it a name.
2. On the **Bot** tab, click **Reset Token** and copy the token. Keep it secret: it controls your bot.
3. On the same tab, under **Privileged Gateway Intents**, turn on **Server Members Intent** and **Message Content Intent**.
4. Invite the bot to your server: on **OAuth2 > URL Generator**, check `bot`, choose its permissions and open the generated link.

### 3. Download the project

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/download-dark.png"><img alt="From the repository to a ready-made zip" src="https://cdn.squarecloud.app/png/github/band/download-light.png" width="100%"></picture></p>

Download **`project.zip`** from the [latest release](https://github.com/squarecloud-education/music-bot/releases/latest). You don't need to extract it.

### 4. Upload it to Square Cloud

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/upload-dark.png"><img alt="The zip goes up and the application is online" src="https://cdn.squarecloud.app/png/github/band/upload-light.png" width="100%"></picture></p>

1. Open the [new application page](https://squarecloud.app/en/dashboard/new) and drop the `project.zip` there.
2. Under **Environment variables**, add:

   | Variable | Value |
   | --- | --- |
   | `BOT_TOKEN` | The token from step 2 |
   | `BOT_OWNER_ID` | Your Discord user ID: turn on **Developer Mode** in Discord's **Advanced** settings, right-click your name and choose **Copy User ID** |
   | `PREFIX` | The command prefix, for example `!` |

3. Click **Deploy**.

### 5. Test it

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/test-dark.png"><img alt="The bot answers on Discord and the logs show it" src="https://cdn.squarecloud.app/png/github/band/test-light.png" width="100%"></picture></p>

In your Discord server, send `!help` (with your prefix) to see the bot's commands. If it doesn't answer, open your application in the [Square Cloud dashboard](https://squarecloud.app/en/dashboard) and check its logs. The [Discord bot guide](https://docs.squarecloud.app/en/tutorials/bots/discord) has more details.

## What's inside

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/inside-dark.png"><img alt="The project's files, its settings and its start command" src="https://cdn.squarecloud.app/png/github/band/inside-light.png" width="100%"></picture></p>

- `JMusicBot-0.4.3.jar`: the bot.
- `config.txt`: its other settings, such as status, playlists folder and skip ratio.
- `squarecloud.app`: the [Square Cloud configuration file](https://docs.squarecloud.app/en/getting-started/config-file). Its `START` command passes the three variables above to the bot.

## Help and contributing

- Questions about hosting: [Square Cloud support](https://squarecloud.app/en/support) or the [Discord community](https://discord.gg/squarecloudofc).
- A problem in this project: open an issue or a pull request in this repository.
- A security problem: report it in private, as the [vulnerability disclosure policy](https://squarecloud.app/en/legal/disclosure) explains.

More projects ready to host: [Square Cloud Education](https://github.com/squarecloud-education).

## Credits

JMusicBot is made by [John Grosh and contributors](https://github.com/jagrosh/MusicBot) under the Apache License 2.0. The Square Cloud version is maintained by [@JoaoOtavioS](https://github.com/JoaoOtavioS).

<p align="center">
  <a href="https://squarecloud.app/en/signup"><img alt="Square Cloud: all-in-one cloud hosting. Applications, databases, storage, network and AI in one place" src="https://cdn.squarecloud.app/png/github/cover/footer-en.png" width="100%"></a>
</p>
