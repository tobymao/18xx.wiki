We support Email and Slack/Discord notifications. If you want another service added please let us know in the 18xx games Slack. You can enable notifications in the [user settings page](https://18xx.games/profile).

No matter what you choose, you will receive an email notification at the end of each game.

## None

If you choose None, you will get no notifications.

## Email

If you choose Email, you will only receive email notifications. These will not be sent if you have an active web browser tab open on the site (even if it's open on a device you are not currently using). This prevents people from getting hundreds of email notifications when playing live games or actively taking turns.

## Webhook

If you choose Webhook, you will receive notifications by either Slack or Discord. A webhook is a mechanism where the 18xx.games server sends messages to another server to notify it of something. In this case, when it is your turn, the 18xx.games server will tell a Discord or Slack server that something happened and notify you _(how does it notify you?)_

If you choose 18xx Slack your notifications will appear in the channel #18xxgamesnotifications on the [18xx Slack server](https://join.slack.com/t/18xxgames/shared_invite/zt-8ksy028m-CSZC~G5QtiFv60_jdqqulQ).

If you choose Custom, you can add a custom webhook URL to have notifications sent to a different Slack or Discord server. _Where do you find/create the custom webhook URL?_ It is possible to setup your own private [Discord server](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks). _Presumably it is also possible to setup your own private Slack server?_

You also need to enter your user id which is not your display name. **DO NOT PUT IN YOUR DISPLAY NAME!** Slack User IDs look like U67A______. Discord User IDs look like 63713_________. For more info on how to get a Slack User Id check [here](https://www.workast.com/help/articles/61000165203/). For more info on how to get a Discord User Id check [here](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-). 

Webhooks can only go to channels and not PM's so they are noisy. You can choose to mute a channel for all notifications except direct tags. _<---- What does this mean, in non-technical language?_

Here is an example of a custom webhook that sends notifications to a Discord server:

![example inputs for Discord webhooks](https://user-images.githubusercontent.com/13439722/117835166-c3a83380-b245-11eb-9187-8e49db5a7e63.png)