Notifications are sent when any of the following happens:

* When a game you've a member of starts or ends
* When it's your turn
* When your username is @-mentioned in your game's chat (_Note:_ This does not apply to the homepage chatbox)

Notifications can be configured at account creation time or at your [user settings page](https://18xx.games/profile).

You can receive notifications via:

* [Webhook](#webhook-notifications-preferred)
  * [Discord](#discord-notifications)
  * [Slack](#slack-notifications)
  * [Telegram](#telegram-notifications)
  * [Google Chat](#google-chat)
  * [Ntfy](#ntfy)
  * [Custom webhook notifications](#custom-webhook-notifications)
* [Email](#email-notifications)
* [Browser notifications](#browser-notifications-chrome-specific)

## Webhook Notifications (Preferred)

Emails are unreliable and expensive to send, so configuring Webhooks is recommended.

![image](https://github.com/tobymao/18xx/assets/1711810/07ce3f28-9ec3-4a94-910d-0967013db34e)

Webhook notifications are delivered immediately to Discord, Slack, Telegram, or any service that supports [webhooks](https://zapier.com/blog/what-are-webhooks/). You can configure those services to notify you via push notification, email or any other supported method on their end.

### Discord Notifications 

The easiest way to configure Discord notifications is to choose <kbd><samp>Discord: 18xx Online Friends</samp></kbd> in your Webhook configuration, then [join that server](https://discord.gg/MCWD2jqGEy) and [follow their setup instructions](https://discord.com/channels/692794539169284186/742750919527104605/841718534940917831) (also reproduced below) to enable notifications.
This is an unofficial server and not controlled by 18xx.Games.

![image](https://github.com/tobymao/18xx/assets/1711810/c88ba05e-db5a-4e3a-84a8-465a0ac5eab7)

1. [Find your Discord User ID](https://support.playhive.com/discord-user-id/) and enter it into the <samp>Webhook User ID</samp> field. It will be an eighteen-digit number. This is **not** your username.
2. Save your user settings using the button at the bottom.
3. Your notifications will appear in the shared [`⁠🤖-misc-18xxgames-notifications` channel](https://discord.com/channels/692794539169284186/747222914419523644) with an @-mention to your Discord username.

Check your [notification settings](https://support.discord.com/hc/en-us/articles/215253258-Notifications-Settings-101) if you aren't receiving them, especially if you've changed your settings from Discord's defaults.

You can also [enable notifications emails from Discord](https://support.discord.com/hc/en-us/articles/4408820335767-How-can-I-manage-my-email-notifications-settings) (Enable <samp>Communication Emails</samp> under Settings). Note: Clicking the <samp>Unsubscribe</samp> link on a Discord notification email will **permanently** disable all emails from Discord which [cannot be undone](https://superuser.com/a/1423882).

(optional) To integrate with your [own server](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) instead, set a <kbd><samp>Custom</samp></kbd> Webhook in your [user settings page](https://18xx.games/profile), [enable Webhooks on your server](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) and set the <samp>Webhook URL</samp> and <samp>Webhook User ID</samp> fields to the appropriate values.

### Slack Notifications 

The easiest way to configure Slack notifications is to choose <kbd><samp>Slack: 18xx Online Global Games</samp></kbd> in your Webhook configuration, [join that server](https://join.slack.com/t/18oggs/shared_invite/zt-edobavk0-i4bH1FoRPt600WfEPMZ5gw) then follow the below instructions to enable notifications.
This is an unofficial server and not controlled by 18xx.Games.

![image](https://github.com/tobymao/18xx/assets/1711810/f85c0354-a7c9-4145-abcb-036047e02e2c)

1. [Find your Slack User ID](https://www.workast.com/help/articles/61000165203/) and enter it into the <samp>Webhook User ID</samp> field. It will start with a `U` and be in the form `U12345678`. This is **not** your username.
2. Save your user settings using the button at the bottom.
3. Your notifications will appear in the [`#18xxgamesnotifications` channel](https://18oggs.slack.com/archives/C02TZT08E81) with an @-mention to your Discord username.

You may wish to [to only be notified when you are @-mentioned](https://slack.com/help/articles/360056534254-Manage-notifications-for-specific-channels-and-direct-messages).

_Note:_ Slack restricts webhooks to only send messages to a channel (not as direct messages to you).

_(optional)_ To integrate with your [own server](https://slack.com/help/articles/206845317-Create-a-Slack-workspace) instead, set a <kbd><samp>Custom</samp></kbd> Webhook in your [user settings page](https://18xx.games/profile), [enable Webhooks on your instance](https://api.slack.com/messaging/webhooks) and set the <samp>Webhook URL</samp> and <samp>Webhook User ID</samp> fields to the appropriate values.

### Telegram Notifications

You can receive notifications in Telegram.

![telegram configuration](https://user-images.githubusercontent.com/576786/135817277-96d8d8a8-5103-4a11-89f1-72b8aeafacbf.png)

1. Open chat with [@Notify18xxGamesBot](https://t.me/Notify18xxGamesBot) in Telegram
2. Press <kbd><samp>Start</samp></kbd>
3. The bot will send you all the settings you need to enter on Profile page. It's important to copy & paste <samp>**Webhook URL**</samp> correctly.  <samp>Webhook User ID</samp> can be filled with any value as it's not used.  
4. Notifications will be sent to your Telegram by the bot

### Google Chat

You can send notifications to a given Space in Google Chat. 

Note: Space webhooks are only available to Google Workspace users.

1. Create a Space or use an existing one where you have Space Manager privileges.
2. [Create a Webhook](https://developers.google.com/chat/how-tos/webhooks#step_1_register_the_incoming_webhook) and copy the URL into the <samp>Webhook URL</samp> field.
3. ~~Open https://get.google.com/albumarchive. A long number will be added to the end of the URL in the address bar. Copy that number into the <samp>Webhook User ID</samp> field~~ **No longer work after 2023 due to Album Archive closing - please review.**
4. Your notifications will appear in the Space configured above.

### Ntfy

[Ntfy](https://ntfy.sh/) is an open source app that shows Webhook notifications on your Android or Apple phone.

1. Open the app on your phone
1. Click the **+** icon in the bottom right
1. In the **Subscribe to Topic** option type a unique identifier e.g. _bobisplaying18xx_.
1. Open your 18xx.games profile in a browser
1. In **Turn/Message Notifications** select _Webhook_
1. In **Webhook** select _Custom_
1. In **Webhook URL** type _https://ntfy.sh/bobisplaying18xx_
1. In **Webhook User ID** can be filled with anything as it is not used.
1. Check **Send test notification**
1. Click **Save Changes** at the bottom of the page

You should receive a test notification.

## Custom Webhook Notifications

Set a <kbd><samp>Custom</samp></kbd> Webhook in your settings and integrate with any service that accepts inbound webhooks by setting <samp>Webhook URL</samp> to the appropriate endpoint.

This is an advanced usecase. For technical details on the Webhook JSON payload please refer to [this file](https://github.com/tobymao/18xx/blob/master/lib/hooks.rb#L23).

## Email Notifications

To reduce the cost of running the site, Webhook notifications are preferable. 

Turn notifications can only be sent to the email address associated with your profile.

Emails notifications will not be sent when:

* The site 18xx.Games is open on your computer
* They occur very shortly after the previous notification
* The game is "pinned" (i.e. bugfixes have deprecated the game state).

If you're not receiving emails when you should be, first check to see if the site is open in a background tab or on your phone.

Add `no-reply@18xx.games` to [your Contacts list](https://support.google.com/contacts/answer/1069522?sjid=4728878451556792651-NC) to reduce the likelihood of them being filtered as spam.

### Caveats

Note: Email addresses for the following domains **will not** receive email notifications, as Microsoft blocks our email sending service.

* `msn.com`
* `hotmail.com`
* `outlook.com`
* `live.com`
* `passport.com`

## Browser Notifications (Chrome-specific)

You can receive auditory and popup notifications in your browser when a game starts:

1. Install [the Distill browser extension](https://distill.io/docs/web-monitor/distill-chrome-extension)
2. Load [18xx.games](https://18xx.games/) and click the Distill extension button, then the <kbd><samp>+ Monitor parts of page</samp></kbd> button to create a 'Monitor'
3. Use 'element selector' to choose the <samp>Created</samp> element of the game card, then click <kbd><samp>Save selections</samp></kbd>. This will open the <samp>Watchlist</samp> page
4. Set the <samp>Interval</samp> for your new Monitor to 5 or 10 seconds and click <kbd><samp>Save</samp></kbd>
5. By default your browser will play a sound and generate a notification when the Monitor triggers
6. The extension will periodically open/close a browser tab in the background to refresh the 18xx.Games home page until the Monitor triggers or is disabled.

This works because the <samp>Created</samp> timestamp element changes to <samp>Updated</samp> when the game starts

You can also create a Monitor alert for your turn by selecting the page header, as the header changes color (e.g. orange) on your turn.