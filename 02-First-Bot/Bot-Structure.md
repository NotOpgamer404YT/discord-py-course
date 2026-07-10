# Your First Bot

```python
import discord
from discord.ext import commands

intents = discord.Intents.default()
bot = commands.Bot(command_prefix="!", intents=intents)

@bot.command()
async def ping(ctx):
    await ctx.send("Pong!")

bot.run("TOKEN")
```

Run:
```bash
python bot.py
```
