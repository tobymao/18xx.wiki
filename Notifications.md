# Email Notifications

By default you will receive an email to the address associated with your profile when a game starts or ends, and when it's your turn. Check your spam folder or allowlist `no-reply@18xx.games` if it seems like emails aren't arriving. 

Email notifications are suppressed while the site is open on your computer. This behavior prevents the site from sending large amounts of emails during active games. If it seems like you're not receiving emails when you should be, check to see if the site is open in a background tab or on your phone.

Note: Emails at the following domains **will not** receive notifications, as Microsoft blocks our email sending service.
- msn.com
- hotmail.com
- outlook.com
- live.com
- passport.com


You can disable email notifications in the [user settings page](https://18xx.games/profile).

You will always receive an email notification when your game ends, even if notifications are disabled.
(this behavior is subject to change)

![image](https://user-images.githubusercontent.com/1711810/122851881-975fe800-d2c4-11eb-99e2-f5ae18ef25e9.png)

# Configuring Webhooks (advanced)

You can configure notifications to a Slack workspace or Discord server [via webhooks](https://zapier.com/blog/what-are-webhooks/).

## 18xx Games Slack Notifications 

As a convenience, `18xxgames.slack.com` is provided as a pre-configured option for Slack notifications.

![image](https://user-images.githubusercontent.com/1711810/122852241-27059680-d2c5-11eb-892b-34aaf77402f5.png)

1. Join the 18xxgames Slack workspace via [invite link](https://join.slack.com/t/18xxgames/shared_invite/zt-8ksy028m-CSZC~G5QtiFv60_jdqqulQ)
1. [Find your Slack User ID](https://www.workast.com/help/articles/61000165203/) and enter it into the `Webhook User ID` field. It will start with a `U` and be in the form `U12345678`. This is **not** your username.
1. Your notifications will appear in the [`#18xxgamesnotifications` channel](https://app.slack.com/client/T67762LUR/C01LMTNJEP5). This is a shared channel with other people's game notifications.
1. (optional) Configure Slack [to only notify when you are mentioned](https://slack.com/help/articles/360056534254-Manage-notifications-for-specific-channels-and-direct-messages) to make it easier to see your own notifications.

## Discord Notifications 

You can send notifications to a given channel on a Discord server.

![117835166-c3a83380-b245-11eb-9187-8e49db5a7e63](https://user-images.githubusercontent.com/1711810/122858607-66d17b80-d2cf-11eb-9fb9-eed931ad6afb.png)

1. [Create your own server](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) or utilize an existing server where you have administrator privileges.

1. Obtain [the webhook URL for the Discord channel on the server where you want notifications to be sent](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) and enter it into the `Webhook URL` field
1. [Find your Discord User ID](https://support.playhive.com/discord-user-id/) and enter it into the `Webhook User ID` field. It will be an eighteen-digit number. This is **not** your username.
1. Your notifications will appear in the Discord channel configured above.

## Custom Notifications

You can configure notifications to [any Slack workspace where you have admin privileges](https://api.slack.com/messaging/webhooks) by setting the `Webhook URL` and `Webhook User ID` fields to the appropriate values that Slack provides. Note that Slack only allows inbound webhooks to send messages to channels (not direct messages).

For developers, you can integrate with any server that accepts inbound webhooks by setting `Webhook URL` to the appropriate endpoint. The inbound webhook payload contains a JSON blob [under a top-level `text` field](https://github.com/tobymao/18xx/blob/master/lib/hooks.rb#L23) containing notification data.