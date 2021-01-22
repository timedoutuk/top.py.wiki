<link rel="stylesheet" type="text/css" href="pydoc_data/_pydoc.css">
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="heading">
<tr bgcolor="#7799ee">
<td valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial">&nbsp;<br><big><big><strong><a href="toppy.html"><font color="#ffffff">toppy</font></a>.client</strong></big></big> (version 0.1.3)</font></td
><td align=right valign=bottom
><font color="#ffffff" face="helvetica, arial"><a href=".">index</a><br><a href="getfile?key=c%3A%5Cusers%5Csamue%5Cappdata%5Clocal%5Cprograms%5Cpython%5Cpython38-32%5Clib%5Csite-packages%5Ctoppy%5Cclient.py">c:\users\samue\appdata\local\programs\python\python38-32\lib\site-packages\toppy\client.py</a></font></td></tr></table>
    <p></p>
<p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#aa55cc">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Modules</strong></big></font></td></tr>
    
<tr><td bgcolor="#aa55cc"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><table width="100%" summary="list"><tr><td width="25%" valign=top><a href="aiohttp.html">aiohttp</a><br>
</td><td width="25%" valign=top><a href="asyncio.html">asyncio</a><br>
</td><td width="25%" valign=top></td><td width="25%" valign=top></td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ee77aa">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Classes</strong></big></font></td></tr>
    
<tr><td bgcolor="#ee77aa"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl>
<dt><font face="helvetica, arial"><a href="builtins.html#object">builtins.object</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="toppy.client.html#TopGG">TopGG</a>
</font></dt></dl>
</dd>
</dl>
 <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="TopGG">class <strong>TopGG</strong></a>(<a href="builtins.html#object">builtins.object</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#TopGG">TopGG</a>(bot:&nbsp;Union[discord.client.Client,&nbsp;discord.ext.commands.bot.Bot,&nbsp;discord.shard.AutoShardedClient,&nbsp;discord.ext.commands.bot.AutoShardedBot],&nbsp;*,&nbsp;token:&nbsp;str,&nbsp;autopost_every:&nbsp;int&nbsp;=&nbsp;60)<br>
&nbsp;<br>
The&nbsp;client&nbsp;class&nbsp;for&nbsp;the&nbsp;top.gg&nbsp;API.<br>
&nbsp;<br>
This&nbsp;class&nbsp;handles&nbsp;everything&nbsp;for&nbsp;the&nbsp;top.gg&nbsp;API,&nbsp;APART&nbsp;FROM&nbsp;voting&nbsp;webhooks&nbsp;-&nbsp;Those&nbsp;are&nbsp;handled&nbsp;by&nbsp;the&nbsp;server<br>
class.<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%">Methods defined here:<br>
<dl><dt><a name="TopGG-__del__"><strong>__del__</strong></a>(self)</dt></dl>

<dl><dt><a name="TopGG-__init__"><strong>__init__</strong></a>(self, bot: Union[discord.client.Client, discord.ext.commands.bot.Bot, discord.shard.AutoShardedClient, discord.ext.commands.bot.AutoShardedBot], *, token: str, autopost_every: int = 60)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt>async <a name="TopGG-fetch_bot"><strong>fetch_bot</strong></a>(self, bot_id: int, *, fail_if_ratelimited: bool = True) -&gt; toppy.models.user.Bot</dt><dd><tt>Fetches&nbsp;a&nbsp;bot&nbsp;from&nbsp;top.gg<br>
&nbsp;<br>
:param&nbsp;bot_id:&nbsp;The&nbsp;bot's&nbsp;client&nbsp;ID<br>
:param&nbsp;fail_if_ratelimited:&nbsp;Whether&nbsp;to&nbsp;raise&nbsp;an&nbsp;error&nbsp;if&nbsp;we&nbsp;get&nbsp;ratelimited&nbsp;or&nbsp;just&nbsp;wait&nbsp;an&nbsp;hour<br>
:return:&nbsp;A&nbsp;bot&nbsp;model</tt></dd></dl>

<dl><dt>async <a name="TopGG-fetch_bots"><strong>fetch_bots</strong></a>(self, limit: int = 50, search: dict = None, sort: str = None, fail_if_ratelimited: bool = True) -&gt; dict</dt></dl>

<dl><dt>async <a name="TopGG-fetch_votes"><strong>fetch_votes</strong></a>(self, *, fail_if_ratelimited: bool = True) -&gt; List[toppy.models.user.SimpleUser]</dt><dd><tt>Fetches&nbsp;the&nbsp;last&nbsp;1000&nbsp;voters&nbsp;for&nbsp;your&nbsp;bot.</tt></dd></dl>

<dl><dt>async <a name="TopGG-get_stats"><strong>get_stats</strong></a>(self, bot_id: int, *, fail_if_ratelimited: bool = True) -&gt; toppy.models.user.BotStats</dt><dd><tt>Fetches&nbsp;the&nbsp;server&nbsp;&amp;&nbsp;shard&nbsp;count&nbsp;for&nbsp;a&nbsp;bot.<br>
&nbsp;<br>
NOTE:&nbsp;this&nbsp;does&nbsp;NOT&nbsp;fetch&nbsp;votes.&nbsp;Use&nbsp;the&nbsp;fetch_bot&nbsp;function&nbsp;for&nbsp;that.</tt></dd></dl>

<dl><dt>async <a name="TopGG-post_stats"><strong>post_stats</strong></a>(self, stats: dict = None, *, fail_if_ratelimited: bool = True) -&gt; int</dt><dd><tt>Posts&nbsp;your&nbsp;bot's&nbsp;current&nbsp;statistics&nbsp;to&nbsp;top.gg<br>
&nbsp;<br>
:param&nbsp;stats:&nbsp;Use&nbsp;these&nbsp;stats&nbsp;instead&nbsp;of&nbsp;auto-generated&nbsp;ones.&nbsp;Not&nbsp;recommended.<br>
:param&nbsp;fail_if_ratelimited:&nbsp;Whether&nbsp;to&nbsp;raise&nbsp;an&nbsp;error&nbsp;if&nbsp;ratelimited&nbsp;or&nbsp;wait&nbsp;an&nbsp;hour<br>
:return:&nbsp;an&nbsp;integer&nbsp;of&nbsp;how&nbsp;many&nbsp;servers&nbsp;got&nbsp;posted.</tt></dd></dl>

<dl><dt>async <a name="TopGG-upvote_check"><strong>upvote_check</strong></a>(self, user_id: int, *, fail_if_ratelimited: bool = True) -&gt; bool</dt><dd><tt>Checks&nbsp;to&nbsp;see&nbsp;if&nbsp;the&nbsp;provided&nbsp;user&nbsp;has&nbsp;voted&nbsp;for&nbsp;your&nbsp;bot&nbsp;in&nbsp;the&nbsp;pas&nbsp;12&nbsp;hours.</tt></dd></dl>

<hr>
Data descriptors defined here:<br>
<dl><dt><strong>__dict__</strong></dt>
<dd><tt>dictionary&nbsp;for&nbsp;instance&nbsp;variables&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
</td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#55aa55">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Data</strong></big></font></td></tr>
    
<tr><td bgcolor="#55aa55"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><strong>List</strong> = typing.List<br>
<strong>Union</strong> = typing.Union</td></tr></table></div>

<i>Documentation automatically generated by pydoc. Use `python3 -m pydoc toppy.client.TopGG` to see it in the command-line.