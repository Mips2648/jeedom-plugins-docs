---
layout: default
title: Roku Documentation
lang: en_US
pluginId: emulatedRoku
---

# Overview

The **Emulated Roku** plugin makes Jeedom appear on the local network as one or more virtual Roku devices. Each Jeedom device corresponds to an emulated device and has its own network port. Commands received from the remote control or a compatible client are relayed to Jeedom as events.

In particular, devices can serve as targets for applications or systems capable of discovering and controlling a Roku device on the local network. The plugin reports the received keystrokes; it does not convert information commands into Jeedom action commands.

# Requirements and Compatibility

| Component | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) & Trixie (13)   |
| Jeedom    | >= 4.6 |

The Jeedom server and client devices must be able to communicate over the local network. Device discovery also depends on the network configuration and firewall settings: the necessary local traffic and network broadcasts must not be blocked.

# Installation

1. From the Jeedom Market, install the **Emulated Roku** plugin, then enable it.
2. On the plugin's configuration page, start installing the dependencies and wait until their status shows **OK**. The plugin installs its Python environment and the necessary libraries.
3. Make sure the plugin daemon is running.
4. Create a device by following the steps below.

After an update, if dependencies are reported as missing or incorrect, reinstall them from the plugin's configuration page.

# Creating a device

1. Open **Plugins > Multimedia > Emulated Roku** and click **Add**.
2. Enter a descriptive name for the device. You can also set its parent object, categories, visibility, and activation status.
3. Check the **Port** field. Upon creation, the plugin automatically assigns the first available port starting at `8060`. You can change it to any port between `1024` and `65535`, provided it is not already in use on your system.
4. Register the device. If it is enabled and the daemon is running, the associated virtual Roku server is started.

Each device uses a separate port. To create multiple ports, simply add a device. Disabling a device stops its server; deleting it also stops the corresponding server.

# Commands and Events

Commands are created automatically when you register a device. These are **Info** commands named after the button pressed. They can be used as triggers or conditions in Jeedom scenarios.

The available commands cover the following categories:

| Family | Backlit buttons |
| --- | --- |
| Navigation | Home, up, down, left, right, select, back |
| Play | Play/Pause, Rewind, Fast Forward, Instant Replay |
| Search and Information | Search, Enter, Clear, Information |
| Remote Control | Find the Remote Control |
| Volume and Power | Volume Up, Volume Down, Mute, Off |
| Channels and Inputs | Next Channel, Previous Channel, Tuner, HDMI 1–4, AV |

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
