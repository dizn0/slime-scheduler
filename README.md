# slime scheduler

a discord bot that gets maplestory guilds into the same run at the same time. post a boss run or a training party, people sign up with a button, and the bot handles the waitlist, the reminder and the time zones.

built for gumo on SlimeTale. it works for any maplestory private server guild.

![a zakum signup card next to the board of when people are free](docs/preview.png)

the picture is an example with made-up players. on the left, 8 of 12 people have signed up for zakum. on the right, the board shows friday and saturday nights are when most people are free.

## what happens to a run

| step | what happens |
|---|---|
| 1. post it | `/expo` for a boss, `/grind` for a training party. pick a day and time, fill in a short form, and the card goes up. it's added to the server's events too. |
| 2. people join | they press sign up and pick a class (training parties just have join). if it's full, they go on the waitlist and get pinged when a spot opens. |
| 3. reminder | everyone signed up gets pinged 30 minutes before. |
| 4. start | signups lock on their own. "post again" sets up the next one. |

the **host** button on each card changes the time or size, adds or removes people, hands the run to someone else, locks it or cancels it. it can also cancel the run for you if too few people sign up.

## commands

| runs | |
|---|---|
| `/expo` | post a boss run |
| `/grind` | post a training party, up to 6 people |
| `/upcoming` | see what's scheduled |
| `/recurring add`, `list`, `remove` | runs that post themselves, like zakum every weekday at 9pm |
| `/runs-channel add`, `remove`, `list` | for admins: keep run cards in their own channels, with no chat in between |

| time | |
|---|---|
| `/tz` | set your time zone. the bot asks the first time you post. |
| `/when fri 9pm` | share a time that everyone sees in their own zone |
| `/avail` | say when you're usually free |
| `/board` | see when the most people are free |

| prices and games | |
|---|---|
| `/price add` | log what something sold for |
| `/price check` | see the low, typical and high price of an item |
| `/price recent`, `board`, `remove`, `merge` | browse and tidy the price book |
| `/roll` | roll a number, 1 to 100 unless you say otherwise |
| `/sui` | deathroll: each roll sets the next person's limit, and whoever hits 1 wins |

<details>
<summary><b>for developers: running it, deploying it, where things are saved</b></summary>

the whole bot is one file, `bot.py`, on python 3.12 and discord.py.

**1. set up discord:** create an app and copy its bot token. no privileged intents are needed. install it with the scopes `bot` and `applications.commands`, and these permissions:

| permission | what it's for |
|---|---|
| view channels, send messages, embed links, read message history | the cards and boards |
| manage events | adding runs to the server's events |
| manage messages | only for `/runs-channel`, to remove chat from those channels |

**2. run it:**

```
pip install -r requirements.txt
export DISCORD_TOKEN=... GUILD_ID=... DEFAULT_TZ=America/New_York
python bot.py
```

| setting | what it does |
|---|---|
| `DISCORD_TOKEN` | the bot token. the only one you need. |
| `GUILD_ID` | your server's id, so commands show up there right away. without it they're added to every server, which can take up to an hour. |
| `DEFAULT_TZ` | the time zone for anyone who hasn't set `/tz` |
| `BOARD_CHANNEL_ID` | optional: the channel for the availability board |
| `PRICE_CHANNEL_ID` | optional: the channel for the price board. uses the board channel if it's not set. |

**3. deploy it on fly.io:** it runs on one 256mb machine. change `app` in `fly.toml` to a name of your own first.

```
fly launch --no-deploy --copy-config
fly secrets set DISCORD_TOKEN=... GUILD_ID=... DEFAULT_TZ=America/New_York
fly deploy
fly scale count 1
```

**where things are saved:** there's no database. signups are kept in the card itself, so a restart loses nothing. time zones, last picked classes, prices, tracked runs, recurring runs and channel settings are small json files on the `/data` volume, which stay put between deploys.

</details>

## credits

built by [dizno](https://github.com/dizn0).
