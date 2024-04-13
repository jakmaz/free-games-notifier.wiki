This document provides a detailed explanation of how to configure the Free Games Notifier. By adjusting the `config/default.yaml` file, users can customize the platforms to monitor and the methods of receiving notifications.

### Main Configuration

```yaml
mainConfiguration:
  platforms:
    - Steam
  notificationChannels:
    - Ntfy
    - Discord
```

#### Platforms
- **Supported Platforms**: Specify which gaming platforms to monitor for free game alerts.
  - Currently, only **Steam** is supported.
  - More platforms can be added as they are implemented.

#### Notification Channels
- **Supported Notification Channels**: Designate the channels through which you want to receive notifications.
  - **Ntfy**
  - **Discord**
  - For each channel listed here, corresponding settings must be provided in the channel settings section below.

### Notification Channel Settings

```yaml
settings:
  channelSettings:
    Ntfy:
      topic: free-games
      token: secretToken # optional
    Discord:
      webhookUrl: https://discord.com/api/webhooks/... # your webhook URL
```

- **Ntfy**:
  - `topic`: The Ntfy topic name where notifications will be published.
  - `token`: (Optional) Your Ntfy app token, required if authentication is necessary.
- **Discord**:
  - `webhookUrl`: Your specific Discord webhook URL. This URL should be kept secure and not shared publicly.

#### Note:
- Ensure that you configure settings for each notification channel you enable in the main configuration.
- For **detailed instructions on setting up notification channels** such as Discord and Ntfy, please refer to our [Notification Setup Guide](/docs/NOTIFICATION_SETUP.md).


### Platform Settings

```yaml
settings:
  platformSettings:
    Steam:
      types: [games, dlcs]
      schedule:
        interval: 3600 # seconds between checks
        # OR
        cron: "0 * * * *" # cron expression for scheduling
```

- **Steam**:
  - `types`: Specify the types of content you wish to monitor on Steam. Available types include:
    - `games`: Standard games.
    - `dlcs`: Downloadable content.
    - `demos`: Game demos.
    - `soundtracks`: Related soundtracks.
    - `playtests`: Early access and beta tests.
    - `videos`: Related videos.
    - `mods`: Modifications by the community.
    - `hardware`: Related gaming hardware.
    - `bundles`: Packages including games and/or other content.
  - `schedule`: Define how frequently to check for updates.
    - `interval`: Specify the interval in seconds between checks.
    - `cron`: Alternatively, use a [cron expression](https://crontab.cronhub.io) for more precise scheduling.

#### Note:
- If no specific settings are provided for a platform, default settings will be used.

### Tips for Effective Configuration

1. **Backup**: Always back up your configuration file before implementing significant changes.
2. **Incremental Testing**: Implement and test changes incrementally to ensure each component functions as expected.
3. **Security**: Maintain the security of sensitive data such as tokens and webhook URLs. Avoid sharing your configuration file publicly.