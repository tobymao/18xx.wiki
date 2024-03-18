Notifications are sent when any of the following happens:
- When a game you've a member of starts or ends
- When it's your turn
- When your username is @-mentioned in your game's chat (Note: This does not apply to the homepage chatbox)

Notifications can be configured at account creation time or at your [user settings page](https://18xx.games/profile).

You can receive notifications via Webhook (Discord, Slack, Telegram) or via Email.

![image](https://github.com/tobymao/18xx/assets/1711810/07ce3f28-9ec3-4a94-910d-0967013db34e)

# Webhook Notifications (Preferred)

Email notifications are quite expensive to send, so using one of the below (free) community-supported Webhook notifications is recommended.

Webhook notifications can be delivered to Discord, Slack, Telegram, or any service that supports [webhooks](https://zapier.com/blog/what-are-webhooks/).

## Discord Notifications 

There is a community-operated Discord Server that supports pre-configured Discord notifications for its members. First [join the server](https://discord.gg/MCWD2jqGEy) and [follow the setup instructions](https://discord.com/channels/692794539169284186/742750919527104605/841718534940917831)

![117835166-c3a83380-b245-11eb-9187-8e49db5a7e63](https://user-images.githubusercontent.com/1711810/122858607-66d17b80-d2cf-11eb-9fb9-eed931ad6afb.png)

1. [Create your own server](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) or utilize an existing server where you have administrator privileges.

1. Obtain [the webhook URL for the Discord channel on the server where you want notifications to be sent](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) and enter it into the `Webhook URL` field
1. [Find your Discord User ID](https://support.playhive.com/discord-user-id/) and enter it into the `Webhook User ID` field. It will be an eighteen-digit number. This is **not** your username.
1. Your notifications will appear in the Discord channel configured above.

## Slack Notifications 

The community-operated `18oggs.slack.com` supports pre-configured Slack notifications for its members

![image](https://user-images.githubusercontent.com/1711810/122852241-27059680-d2c5-11eb-892b-34aaf77402f5.png)

1. Join the 18oggs (18xx Online Global Games) Slack workspace via [invite link](https://join.slack.com/t/18oggs/shared_invite/zt-edobavk0-i4bH1FoRPt600WfEPMZ5gw)
1. [Find your Slack User ID](https://www.workast.com/help/articles/61000165203/) and enter it into the `Webhook User ID` field. It will start with a `U` and be in the form `U12345678`. This is **not** your username.
1. Your notifications will appear in the [`#18xxgamesnotifications` channel](https://18oggs.slack.com/archives/C02TZT08E81). This is a shared channel with other people's game notifications.
1. (optional) Configure Slack [to only notify when you are @-mentioned](https://slack.com/help/articles/360056534254-Manage-notifications-for-specific-channels-and-direct-messages) to make it easier to see your own notifications.

Alternatively, you can configure notifications for [any Slack workspace where you have admin privileges](https://api.slack.com/messaging/webhooks) by setting the `Webhook URL` and `Webhook User ID` fields to the appropriate values. 

Note: Slack restricts webhooks to only send messages to channels (not as direct messages to you).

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

## Custom Webhook Notifications

You can integrate with any server that accepts inbound webhooks by setting `Webhook URL` to the appropriate endpoint. The inbound webhook payload contains a JSON blob [under a top-level `text` field](https://github.com/tobymao/18xx/blob/master/lib/hooks.rb#L23) containing notification data.

# Email Notifications

To reduce the cost of running the site, Webhook notifications are preferable. 

Turn notifications can only be sent to the email address associated with your profile.

Emails notifications will not be sent when:
- The site 18xx.games is open on your computer
- They occur very shortly after the previous notification
- The game is "pinned" (i.e. bugfixes have deprecated the game state).

If you're not receiving emails when you should be, first check to see if the site is open in a background tab or on your phone.

Add `no-reply@18xx.games` to [your Contacts list](https://support.google.com/contacts/answer/1069522?sjid=4728878451556792651-NC) to reduce the likelihood of them being filtered as spam.

## Caveats

Note: Email addresses for the following domains **will not** receive email notifications, as Microsoft blocks our email sending service.
- msn.com
- hotmail.com
- outlook.com
- live.com
- passport.com

# Browser Notifications (Chrome-specific)

You can receive auditory and popup notifications in your browser when a game starts:

1. Install [the Distill browser extension](https://distill.io/docs/web-monitor/distill-chrome-extension)
1. Load `18xx.games` and click the Distill extension button, then the `+ Monitor parts of page` button to create a 'Monitor'
1. Use 'element selector' to choose the `Created` element of the game card, then click 'Save selections'. This will open the 'Watchlist' page
1. Set the `Interval` for your new Monitor to 5 or 10 seconds and click 'Save'
1. By default your browser will play a sound and generate a notification when the Monitor triggers
1. The extension will periodically open/close a browser tab in the background to refresh the 18xx.games home page until the Monitor triggers or is disabled.

This works because the `Created` timestamp element changes to `Updated` when the game starts

You can also create a Monitor alert for your turn by selecting the page header, as the header changes color (e.g. orange) on your turn.