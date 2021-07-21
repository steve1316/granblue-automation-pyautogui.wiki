> Last updated July 21, 2021

## Instructions for Discord integration
0. Make sure the application is completely shut down for the following changes to take effect.
1. Follow the instructions of ["Creating a Bot Account" for discord.py](https://discordpy.readthedocs.io/en/stable/discord.html) to setup your own Bot Account. On step 7 where you acquire the token for your Bot Account, save that into the ```discord_token``` field inside the ```config.ini```. You do not need to do the "Inviting Your Bot" instructions.
2. Then follow these instructions to [get your user ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) and then save that into the ```user_id``` field inside the ```config.ini``` right under the ```discord_token``` field.
3. Finally, the bot is now ready to use your newly created Bot Account to private DM you status updates from the program including loot drops and exceptions encountered.

## Instructions for the Android version of Granblue Automation
Literally the same steps as above. Substitute the following for Android:
- ```config.ini``` -> ```config.yaml```
- ```discord_token``` -> ```discordToken```
- ```user_id``` -> ```userID```

In addition, if you do not see the 2 values in your ```config.yaml```, delete the file and restart the application to have a brand new, updated ```config.yaml``` to be generated.