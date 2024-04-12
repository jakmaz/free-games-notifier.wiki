This guide provides step-by-step instructions on how to set up Discord webhooks and subscribe to Ntfy topics for receiving notifications from the Free Games Notifier.

### How to Create a Discord Webhook

1. **Choose a Discord Server**: You need to be the administrator of the server or have the appropriate permissions to create webhooks.
2. **Open Server Settings**:
   - Navigate to the server where you want to create the webhook.
   - Click on the server name in the top-left corner to open the dropdown menu.
   - Select "Server Settings".
3. **Access the Webhooks Page**:
   - Click on "Integrations" in the left-hand menu.
   - Go to the "Webhooks" section and click the "Create Webhook" button.
4. **Set Up the Webhook**:
   - Choose a channel where the notifications will be sent.
   - Customize the name and avatar of the webhook if desired.
   - Click the "Copy Webhook URL" button to save your webhook URL.
5. **Use in Configuration**:
   - Use the webhook url you have chosen in your `config/default.yaml` file under the Discord settings.
   - Store your webhook URL securely and do not share it publicly, as it allows posting messages to your Discord channel.

### How to Subscribe to an Ntfy Topic

1. **Visit the Ntfy Website or download the Ntfy App**: Open your web browser and navigate to the official Ntfy website (typically `https://ntfy.sh/`).
2. **Choose a Topic**:
   - Decide on a unique topic name that you will use for your notifications, such as "free-games".
3. **Publish a Test Message** (Optional):
   - To test if your topic is working, you can publish a test message directly from the Ntfy website. Enter your chosen topic in the field provided and click "Publish".
4. **Use in Configuration**:
   - Use the topic name you have chosen in your `config/default.yaml` file under the Ntfy settings.
   - If authentication is required, obtain a token from Ntfy and include it in your configuration.

### Configuration Example

Here’s how you might set up the `config/default.yaml` with the new webhook and topic:

```yaml
mainConfiguration:
  notificationChannels:
    - Ntfy
    - Discord

settings:
  channelSettings:
    Ntfy:
      topic: free-games
      token: secretToken # Optional, only if you need authentication
    Discord:
      webhookUrl: https://discord.com/api/webhooks/...
```