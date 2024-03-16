Notifications are sent when the following happens:
- A game you've created or joined starts ends
- When it's your turn
- When someone @mentions your username in game chat (this does not apply to the public chatbox on the homepage)

Note: New accounts have notifications disabled by default. 

Two types of notification are supported: Email or Webhook. These can be configured on the [user settings page](https://18xx.games/profile).

![image](https://user-images.githubusercontent.com/1711810/122851881-975fe800-d2c4-11eb-99e2-f5ae18ef25e9.png)

Email notifications have several limitations (see below). If you run into these limitations, consider switching to Webhook notifications.

# Email Notifications

Email notifications are sent to the email address associated with your profile. Check your spam folder or allowlist `no-reply@18xx.games` if it seems like emails aren't arriving. 

Note: Emails at the following domains **will not** receive notifications, as Microsoft blocks our email sending service.
- msn.com
- hotmail.com
- outlook.com
- live.com
- passport.com

Email notifications are suppressed while the site is open on your computer. This behavior prevents the site from sending large amounts of emails during active games. If it seems like you're not receiving emails when you should be, check to see if the site is open in a background tab or on your phone.

Email notifications are also suppressed if they happen in a short time window after the previous notification.

Email notifications are not sent for "pinned" games (i.e. games where bugfixes have rendered the "old" game state unplayable).

# Browser Notifications

You can receive auditory and popup notifications in your browser when a game starts:

1. Install [the Distill browser extension](https://distill.io/docs/web-monitor/distill-chrome-extension)
1. Load `18xx.games` and click the Distill extension button, then the `+ Monitor parts of page` button to create a 'Monitor'
1. Use 'element selector' to choose the `Created` element of the game card, then click 'Save selections'. This will open the 'Watchlist' page
1. Set the `Interval` for your new Monitor to 5 or 10 seconds and click 'Save'
1. By default your browser will play a sound and generate a notification when the Monitor triggers
1. The extension will periodically open/close a browser tab in the background to refresh the 18xx.games home page until the Monitor triggers or is disabled.

This works because the `Created` timestamp element changes to `Updated` when the game starts

# Webhook Notifications

Webhook notifications can be delivered to any service that supports [webhooks](https://zapier.com/blog/what-are-webhooks/). This includes Slack, Discord, Telegram, and more.

## Slack Notifications 

The community-operated `18oggs.slack.com` supports pre-configured Slack notifications for its members

![image](https://user-images.githubusercontent.com/1711810/122852241-27059680-d2c5-11eb-892b-34aaf77402f5.png)

1. Join the 18oggs (18xx Online Global Games) Slack workspace via [invite link](https://join.slack.com/t/18oggs/shared_invite/zt-edobavk0-i4bH1FoRPt600WfEPMZ5gw)
1. [Find your Slack User ID](https://www.workast.com/help/articles/61000165203/) and enter it into the `Webhook User ID` field. It will start with a `U` and be in the form `U12345678`. This is **not** your username.
1. Your notifications will appear in the [`#18xxgamesnotifications` channel](https://18oggs.slack.com/archives/C02TZT08E81). This is a shared channel with other people's game notifications.
1. (optional) Configure Slack [to only notify when you are mentioned](https://slack.com/help/articles/360056534254-Manage-notifications-for-specific-channels-and-direct-messages) to make it easier to see your own notifications.

## Discord Notifications 

There is a community-operated Discord Server that supports pre-configured Discord notifications for its members. First [join the server](https://discord.gg/MCWD2jqGEy) and [follow the setup instructions](https://discord.com/channels/692794539169284186/742750919527104605/841718534940917831)

![117835166-c3a83380-b245-11eb-9187-8e49db5a7e63](https://user-images.githubusercontent.com/1711810/122858607-66d17b80-d2cf-11eb-9fb9-eed931ad6afb.png)

1. [Create your own server](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) or utilize an existing server where you have administrator privileges.

1. Obtain [the webhook URL for the Discord channel on the server where you want notifications to be sent](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) and enter it into the `Webhook URL` field
1. [Find your Discord User ID](https://support.playhive.com/discord-user-id/) and enter it into the `Webhook User ID` field. It will be an eighteen-digit number. This is **not** your username.
1. Your notifications will appear in the Discord channel configured above.

## Telegram Notifications

You can receive notifications in Telegram.

![telegram configuration](https://user-images.githubusercontent.com/576786/135817277-96d8d8a8-5103-4a11-89f1-72b8aeafacbf.png)

1. Open chat with [@Notify18xxGamesBot](https://t.me/Notify18xxGamesBot) in Telegram
2. Click "Start"
3. The bot will send you all the settings you need to enter on Profile page. It's important to copy & paste **Webhook URL** correctly.  Webhook User ID can be filled with any value as it's not used.  
4. Notifications will be sent to your Telegram by the bot

## Google Chat

You can send notifications to a given Space in Google Chat. 

Note: Space webhooks are only available to Google Workspace users.

1. Create a Space or use an existing one where you have Space Manager privileges.
1. [Create a Webhook](https://developers.google.com/chat/how-tos/webhooks#step_1_register_the_incoming_webhook) and copy the URL into the `Webhook URL` field.
1. Open https://get.google.com/albumarchive. A long number will be added to the end of the URL in the address bar. Copy that number into the `Webhook User ID` field
1. Your notifications will appear in the Space configured above.

## Custom Notifications

You can configure notifications to [any Slack workspace where you have admin privileges](https://api.slack.com/messaging/webhooks) by setting the `Webhook URL` and `Webhook User ID` fields to the appropriate values that Slack provides. Note that Slack only allows inbound webhooks to send messages to channels (not direct messages).

For developers, you can integrate with any server that accepts inbound webhooks by setting `Webhook URL` to the appropriate endpoint. The inbound webhook payload contains a JSON blob [under a top-level `text` field](https://github.com/tobymao/18xx/blob/master/lib/hooks.rb#L23) containing notification data.
