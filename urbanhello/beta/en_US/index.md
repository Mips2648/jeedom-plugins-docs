---
layout: default
title: UrbanHello Documentation - Remi
lang: en_US
pluginId: urbanhello
---

# Description

Plugin for integrating UrbanHello Remi smart alarm clocks

# Supported Versions

| Component | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) & Trixie (13)   |
| Jeedom    | >= 4.6 |

# Installation

To use the plugin, you must download, install, and activate it just like any other Jeedom plugin.

# Plugin configuration

Enter your UrbanHello account credentials, then start the daemon. The daemon creates a device via Remi and receives updates in real time via WebSocket. If the connection is lost, it automatically attempts to reconnect.

Periodic synchronization every 15 minutes remains active, even when the WebSocket is running: it retrieves the complete status of the devices, detects any Remi devices added to the account, and ensures data is synced in the event of an outage.

# Change log

[View the changelog](./changelog)

# Support

If you're having a problem, start by reading the latest threads related to the plugin on [community]({{site.forum}}/tag/plugin-{{page.pluginId}}).

If you still can't find an answer to your question, feel free to create a new thread—and don't forget to include the plugin tag ([plugin-{{page.pluginId}}]({{site.forum}}/tag/plugin-{{page.pluginId}})).

At a minimum, you must provide:

- a screenshot of the Jeedom Health page
- a screenshot of the plugin's settings page
- All available plugin logs at the *INFO* level, pasted into `Preformatted Text` (use the `</>` button on the community), no files!
- Depending on the situation, a screenshot of the error encountered, a screenshot of the problematic configuration...
