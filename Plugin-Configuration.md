**If you haven't completed the [basic plugin installation](https://github.com/jstN0body/TwitchIntegration/wiki/Basic-Plugin-Installation) do that first!**

Open the `config.yml` file in the TwitchIntegration folder within your server's plugins folder. In here there are a lot of comments to teach you how to configure the plugin, but here's a quick rundown:

*  `channel:` This is your channel name e.g. `twitch.tv/channel` -> `channel`

*  `oauth:` This will be used to connect to your twitch account, don't share with anyone unless you trust them. There's a link in the `config.yml` for where you can get yours.

*  `channelid:` This is a unique number that identifies channels, you can get the id of anyone by using the website linked in the config.

*  `bitsfor*:` These are just the amounts of bits for the different actions.

* `world and netherworld:` These are the folders for your world and your nether world, check your `server.properties` for something called `level-name` put its value as `world:` and its value followed by `_nether` for `netherworld:`

*  `channelpoints:` These are the titles of the channel point rewards that correspond to the actions, you can change them to what you want and they will work as long as you have a channel point reward with the name on your Twitch channel.

*  `followerlist:` This is a path to the `TwitchIntegration` folder in your plugins folder just go to the folder, copy the path and paste it here.