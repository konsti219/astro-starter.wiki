This guide will show you how to add Discord integration to a locally hosted or remote server.
You will get join/leave messages in a discord channel, so you can know from Discord who is online.

This how it will look

(insert picture)

**Note: You must have already done the initial setup with astro-starter.**

## Making a webhook

1. Open discord and go to the edit page for the channel where you want the messages to be sent to
2. Click on Integrations, then Webhooks
3. Click `new Webhook`
4. Call it `Astro Starter` and click `Copy Webhook URL`

## Configuration

5. Stop the tool with the shutdown button in the web interface
6. Open `starter.json` in the same text editor that you used for the initial setup
7. There should already be a field `"discordWebhook": ""`
8. Inside the empty quotes paste the URL you copied
9. Save the file

-   Now start the tool like described in the guide you followed for the initial setup.
