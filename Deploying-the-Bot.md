# Deploying the Bot

To deploy your own instance of the bot for your Discord server:

1. Clone the repo on the server that will be running the bot. 
2. Install the requirements using [Poetry](https://python-poetry.org/) (preferred way):

`poetry install`

Alternatively you can use pip:

`python3 -m pip install -r requirements`

3. Create a [bot token](https://www.writebots.com/discord-bot-token/) and add it along with your [guild ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) to wtcc_bot.py
4. Run the bot: `python3 wtcc_bot.py`

Keep in mind this repo will continue to be updated as needed so you'll want to keep an eye on it and update your bot as well.