# Models

## Bot

| attribute name | attribute type | default value |
| -------------- | -------------- | ------------- |
| id | int | |
| username | str | |
| discriminator | str | |
| avatar_url | str | `None` |
| default_avatar | str | |
| avatar | str | avatar_url or default_avatar |
| prefix | str | |
| short_description | str | |
| long_description | str | `None` |
| tags | List[str] | `[]` |
| website | str | `None` |
| support | str | `None` |
| github | str | `None` |
| owners | List[int] | `[]` |
| featured_guilds | List[int] | `[]` |
| invite | str | |


`user(state = none)`

Returns a discord.User object from self.id.

Unless you constructed this yourself (don't), it's usually safe to leave `state` blank. 
If for whatever reason you need to provide a state, make sure it has a `get_user` attribute.

Returns [discord.User](//discordpy.readthedocs.io/en/latest/api.html#discord.User)

## User

| attribute name | attribute type | default value |
| -------------- | -------------- | ------------- |
| id | int | |
| username | str | |
| discriminator | str | |
| avatar_url | str | `None` |
| default_avatar | str | |
| avatar | str | avatar_url or default_avatar |
| bio | str | `None`|
| banner_url | str | `None` |
| socials | [WeakRef](//docs.top.gg/api/user/) | |
| colour | [Colour](//discordpy.readthedocs.io/en/latest/api.html#discord.Colour) | |
| color | *alias for self.colour* | |
| supporter | bool | `False` |
| site_mod | bool | `False` |
| site_admin | bool | `False` |
| certified | bool | `False` |


`user(state = none)`

Returns a discord.User object from self.id.

Unless you constructed this yourself (don't), it's usually safe to leave `state` blank. 
If for whatever reason you need to provide a state, make sure it has a `get_user` attribute.

Returns [discord.User](//discordpy.readthedocs.io/en/latest/api.html#discord.User)

## SimpleUser

| attribute name | attribute type | default value |
| -------------- | -------------- | ------------- |
| id | int | |
| username | str | |
| discriminator | str | `#0000` |
| avatar | str | |

# Functions

*async* `fetch_bot(bot_id: int, *, fail_if_ratelimited: bool = False)`

Fetches a bot from top.gg

* bot_id: The bot's client ID
* fail_if_ratelimited: Whether to raise an error if we get ratelimited or just 
wait an hour

Returns: A [bot](#bot) model

---

*async* `fetch_bots(limit: int = 50, offset: int = 0, search: dict = None, sort: str = None, fail_if_ratelimited: bool = True)`

Fetches up to &lt;limit&gt; [bot](#bot)s. It's best you read [top.gg's docs](//docs.top.gg) on this one.

* limit: Up to this many [bot](#bot)s will be fetched. Maximum of 500.
* offset: just read top.gg's docs for this one
* search: Search options (e.g. `{"library": "discord.py"}`)
* sort: gg's docs don't explain much to be honest
* fail_if_ratelimited: Whether to raise an error if we get ratelimited or just 
wait an hour

Returns: A list of [bot](#bot) objects.

---

*async* `bulk_fetch_bots(limit: int = 500, *args)`

Similar to fetch_bots, except allows for requesting more than 500.
This is equivalent to:

```python
batch_one = await TopGG.fetch_bots(500)
batch_two = await TopGG.fetch_bots(500, offset=500)
batch_three = await TopGG.fetch_bots(500, offset=1000)
...
```

--- 

*async* `fetch_votes(fail_if_ratelimited: bool = True)`

Fetches the most recent 1,000 voters for the current bot.

* fail_if_ratelimited: if True, will raise Ratelimited instead of waiting the ratelimit out.

Returns: A list of [SimpleUser](#simpleuser)s