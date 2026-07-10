# What is discord.py?

discord.py is an asynchronous Python library for building Discord bots.

## Installation

```bash
pip install -U discord.py
```

## First Example

```python
import discord
from discord.ext import commands

intents = discord.Intents.default()

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user}")

bot.run("TOKEN")
```

## Exercise
Create your own bot and print its username when it starts.
