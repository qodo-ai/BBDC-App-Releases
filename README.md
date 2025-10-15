# Qodo Bitbucket Data Center Plugin

Connect your Bitbucket Data Center instance with Qodo's AI-powered code review and analysis tools.

## Features

- **End Point URL Configuration** - Configure your Qodo server URL and secret key
- **Event Relay System** - Forwards Bitbucket events to your Qodo server
- **Connection Testing** - Validate server connectivity with built-in testing tools
- **Repository Management** - Flexible include/exclude repository configurations

## Events Relayed to Qodo Server

The plugin automatically forwards the following Bitbucket events to your configured Qodo endpoint:

- **Pull Request Opened** - When a new pull request is created
- **Pull Request Merged** - When a pull request is successfully merged
- **Pull Request Pushed** - When commits are pushed to a pull request branch
- **Pull Request Comment Created** - When comments are added to pull requests


## Compatibility

### Version 3.x.x
- **Bitbucket Data Center**: 9.0.0+

### Version 2.x.x
- **Bitbucket Data Center**: 8.x.x

## Installation

1. Download the appropriate JAR file from the [Releases](../../releases) page:
   - **Version 3.x.x** for Bitbucket Data Center 9.0.0+
   - **Version 2.x.x** for Bitbucket Data Center 8.x.x
2. Upload the plugin to your Bitbucket Data Center instance via **Administration > Apps > Manage apps**
3. Configure the plugin settings in **Administration > Apps > Qodo**

## Configuration

1. Navigate to **Administration > Apps > Qodo**
2. Enter your Qodo server URL and secret key
3. Test the connection using the "Test Connection" button
4. Configure which repositories to integrate (All, Include specific, or Exclude specific)
