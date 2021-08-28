This wiki page will explain the fields in the `config_example.json`. Please fill your config file according to this, **then rename your config file to `config_BOTNAME.json`** where `BOTNAME` is the name that you pass to `run.py` while running your bot.

**(string)** -> Required string.  
**[integer]** -> Optional integer.

## Absolutely required fields:
* `token` **(string)** -> Your bot's token, which can be acquired from https://discord.com/developers/applications. **Please make sure you have both the `Presence Intent` and `Server Members Intent` enabled.** Otherwise bot might get stuck in a loop.

* `ipc_port` **(integer)** -> The port that the `ipc.py` runs on. For example, if you are going to run your IPC with `python3 ipc.py --port 13337`, input `13337` to this field.

* `db_credentials` **(dict)** -> Your PostgreSQL credentials for the bot the able to store data.
  - `user` **(string)** -> The user which owns the database. This is usually `postgres`.
  - `password` **(integer)** -> Password of the user specified above.
  - `database` **[string]** -> Name of your database. If you haven't created one, a new database with the specified name here will be automatically created.
  - `host` **(string)** -> Host IP of your database. If your database is installed locally, use `127.0.0.1`.

## Optional fields:
* `playing` **[string]** -> The playing status that will be shown when the bot is loaded up.

* `default_prefix` **[string]** -> The default prefix that will be used for new guilds.

* `default_embed_color` **[string]** -> The HEX code of your desired color which will be used in embed responses.

* `log_channel_id` **[integer]** -> The ID of the channel which the bot will use to post errors and guild join/leave announcements.

* `daily_amount` **[integer]** -> Amount of donuts users will get from the daily command.

* `base_waifu_price` **[integer]** -> The minimum amount required to claim a waifu.

* `owner_ids` **List[integer]** -> The ID list of the owners.

* `cooldowns` **[integer]** -> Cooldowns for the daily command and XP earning (in seconds).

* `topgg_credentials` **[string]** -> Top.gg / DBL credentials. Set this up if you want users to vote for dailies. To set it up, replace "YOUR_BOT_ID" with your bot ID in this link https://top.gg/bot/YOUR_BOT_ID/webhooks and open it.
On that page, paste `http://YOUR_IP:5000/dblwebhook` to the "Webhook URL" section and replace "YOUR_IP" with your IP.
Additionally, enter a password to the "Authorization" section and click on "Save".
  - `post_guild_count` **(bool)** -> Whether you want the bot to automatically post guild count to Top.GG or not.
  - `token` **(string)** -> On the page you opened, click on "Show Token" next to "Token for this bot:" and copy-paste that to this field.
  - `bot_id` **(integer)** -> The ID of the bot which the token belongs to. This is useful when you use the credentials of another bot.
  - `webhook_auth` **(string)** -> Paste what you entered in the "Authorization" section on the website.
  - `webhook_port` **(integer)** -> This must be the same as the port used in the "Webhook URL" on the website. Above, we used `5000`.
  - `webhook_path` **(string)** -> This must be the same as the path used in the "Webhook URL" on the website. Above, we used `/dblwebhook`.

* `lavalink_nodes` **List[dict]** -> Credentials of each Lavalink node. To set it up, install and configure a Lavalink node (check out https://github.com/freyacodes/Lavalink#server-configuration) and enter the credentials you entered in the `application.yml`.
  - `host` **(string)**
  - `port` **(integer)**
  - `rest_uri` **(string)**
  - `password` **(string)**
  - `identifier` **(string)**
  - `region` **(string)**

* `spotify_credentials` **[dict]** -> SpotifyAPI credentials. Create an application on https://developer.spotify.com/dashboard/applications and paste its credentials to this field.
  - `client_id` **(string)** -> Your application's client ID.
  - `client_secret` **(string)** -> Your application's client secret.

* `reddit_credentials` **[dict]** -> RedditAPI credentials. Create an application on https://www.reddit.com/prefs/apps and paste its credentials to this field.
  - `client_id` **(string)** -> Your application's client ID.
  - `client_secret` **(string)** -> Your application's client secret.

* `blizzard_credentials` **[dict]** -> BlizzardAPI credentials. Create a client on https://develop.battle.net/access/clients and paste its credentials to this field.
  - `client_id` **(string)** -> Your application's client ID.
  - `client_secret` **(string)** -> Your application's client secret.

* `patreon_credentials` **[dict]** -> Enter your PatreonAPI application's credentials.
  - `creator_access_token` **(string)** -> Your creator access token. Must be updated every 30 days.
  - `campaign_id` **[integer]** -> Your campaign ID.

* `danbooru_credentials` **[dict]** -> Your DanbooruAPI credentials. Go to https://danbooru.donmai.us/profile and click on "API Key" at the bottom for your credentials.
  - `username` **(string)** -> Your Danbooru username.
  - `api_key` **(string)** -> Your danbooru application's API key.

* `currency_api_key` **[string]** -> Create an account and get a token from https://currencyapi.net/account and place it to this field. **Exchange features work without this,** so this is entirely optional.

