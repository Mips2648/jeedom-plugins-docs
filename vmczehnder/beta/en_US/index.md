---
layout: default
title: VMC Documentation (Zehnder/Storkair)
lang: en_US
pluginId: vmczehnder
---

# Description

Plugin that allows you to interface a Zehnder mechanical ventilation system—also known as Storkair, ComfoAir, or Wernig—via the serial port (RS232) used by CCEase/ComfoSense.
The following models should be compatible, but not all of them have been tested:

- ComfoAir 180, 200, SL 330, 350
- ComfoD 250/350/450/550
- WHR 920/930/950/960

# Supported Versions

| Component | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) & Trixie (13)   |
| Jeedom    | >= 4.5                      |

# Hardware Installation

## Prerequisites

You'll need a Raspberry Pi or any other system running Debian ([see supported versions](#supported-versions)).
If your Jeedom is located near the mechanical ventilation system, you can use it, but I recommend separating the two functions.
The rest of this documentation assumes that you have a Raspberry Pi, other than Jeedom.

You need to set up your Raspberry Pi, connect it to the network with a static IP address, and enable SSH.
This Raspberry Pi will host a daemon that will handle the connection between the CMV (via its serial interface; see below) and the plugin (via MQTT). The SSH connection is used to install and configure the remote daemon.

This plugin requires a working installation of the "MQTT Manager (MQTT2)" plugin. If this plugin is not already installed on your system, it will be installed automatically, but you will need to complete its configuration (see the *MQTT Manager* documentation).

At this point, it is recommended that you update your Pi (apt-get update, apt-get upgrade) to speed up the installation of the daemon later (see below).

> **Important**
>
> sudo must be installed on the machine connected to the CMV; the user account used by the plugin must be a member of the sudoers group and have the permission to run a sudo command without being prompted for a password.

## Connecting the mechanical ventilation system

The plugin will communicate with the VMC via the RS232 interface. On the VMC, this interface is available:

- either via a terminal block (4-wire) to which the CCEase may be connected if you have one,
- either a DB9 port,
- which is sometimes an RJ45 port.

![Serial interface image](../images/connectorBoard_picture.jpg "Interface série")

![Serial Interface Diagram](../images/connectorBoard_schema.png "Schéma interface série")

You'll need to connect this interface to the Raspberry Pi.
DB9-to-USB adapters are available; this is the simplest solution if your VMC has a DB9 port.

![DB9-USB adapter](../images/db9_usb_adaptor.jpg "Adaptateur db9-usb")

If there is no DB9 port, there are also terminal block-to-DB9 adapters available that allow you to connect a DB9-to-USB adapter; you can then connect the wires to the terminal block on the CMV or to the RJ45 port.

![Terminal Block Adapter_DB9](../images/bornier_db9_adaptor.jpg "Adaptateur bornier_db9")

## Connecting a CCEase or ComfoSense unit (optional)

The mechanical ventilation system often has only one RS232 port: if the Pi is using it, the wall-mounted control box can no longer be connected to it. In this case, you can connect the control box to the Pi using a second USB-to-RS232 adapter: the daemon then relays communication between the control box and the mechanical ventilation system, and both can be used simultaneously with Jeedom.

- Only the communication wires and the enclosure's ground wire connect to the adapter. The enclosure's 12V power supply remains connected to the VMC, **never to the USB adapter**.
- The device only works if the daemon is running: it displays a connection error if the service or the Pi is stopped. After restarting the service, it may take about 20 seconds to reconnect.
- The clock on a CCEase is automatically set by the daemon, including during the transition to daylight saving time or standard time.

# Installing the plugin

> **Tip**
>
> To use the plugin, you must download, install, and activate it just like any other Jeedom plugin.

No additional configuration is required here.

# Device setup

## Creating the device in your Jeedom

- Go to the device configuration page via the "Plugins" menu, then "Comfort" and "VMC (Zehnder/Storkair)";
- Click "Add" and enter a name;
- You'll be taken to the device configuration page. Configure the usual Jeedom options there, and don't forget to **enable** your new device.

The *Equipment* tab then contains three sections, to be filled out in the following order:

1. *Connecting to the pi*: SSH login information;
2. *Pi serial ports*: the adapters to which the VMC and, if applicable, the enclosure are connected;
3. *On-the-fly service*: the daemon's status and version, along with buttons to install and configure it.

## Connecting to the Pi (SSH configuration)

In the *Connection to Pi* section, enter:

- *IP address*: the one for the Raspberry Pi that was previously installed and connected to the VMC;
- *SSH port*: only if it is different from the default port (22);
- *User*: only if it is not "pi";
- *Password*: this user's password.

> **Important**
>
> The configured user must be in the sudoers group and have the right to use sudo without re-entering the password.

Next, **back up** your equipment before moving on to the next step.

## Installation & Configuration of the Daemon

### Initial installation

After saving the configuration, the drop-down lists in the *Pi Serial Ports* section should contain the USB adapters detected on the Pi, for example, *USB 1.3 Port - ttyUSB0 (FT232R USB UART)*. If this is not the case:

- Check your login information: IP address, username, password;
- Make sure the USB adapter is properly connected to the Pi;
- Click the **Refresh Port List** button.

Next, select the ports:

- *VMC serial port*: the adapter port connected to the VMC;
- *Control box serial port*: The port on the adapter connected to the CCEase or ComfoSense control box. Leave it set to *None* if you do not have a control box connected to the Pi.

> **Tip**
>
> The registered port corresponds to the Pi's USB port: always keep each adapter plugged into the same port. If you have two adapters and aren't sure which one to choose, unplug the one from the case and then click **Refresh Port List**: the one that remains in the list is the one for the VMC.

**Save** the equipment, then, in the *Service on the Pi* block, click the **Install Service** button. This may take some time; you'll receive regular progress notifications.

The installation will:

- Copy the necessary files to the Pi (via SSH);
- Install the dependencies;
- Start the service.

If everything goes smoothly, the service begins sending information from the CMV, and its *Status* changes to *OK*.

### Service Update

A plugin update may include a new version of the service installed on the Raspberry Pi. In this case, the plugin will notify you in the message center and on the health page, and the device page will display the available version. Then click **Update Service**.

If the service is already up to date, the same button changes to **Reinstall the service**.

The `/dev/ttyUSB...` ports configured with a previous version of the plugin are automatically replaced by the corresponding USB port during this update.

### Configuration Change

If you change which serial port to use, you must resend the configuration after saving the device settings. To do this, click the **Apply Configuration & Restart** button. This button can also be used to simply restart the service.

## Removing Equipment

When you remove the hardware or uninstall the plugin, the service is stopped and uninstalled from the Raspberry Pi, along with its Python environment. Only system packages installed via apt (python3, pip, etc.) are retained, as other applications may use them.

If the Pi is unreachable at that time, the device will still be removed. You can then uninstall the service using these commands, which should be run on the Pi:

```bash
sudo systemctl disable --now zehnder2mqtt.service
sudo rm -f /etc/systemd/system/zehnder2mqtt.service
sudo systemctl daemon-reload
sudo rm -rf /opt/zehnder2mqtt
```

# Setting Up the Mechanical Ventilation System

The *Configuration* tab displays information retrieved from the mechanical ventilation system:

- usage counters, with a button to reset the filter counter;
- the supply and exhaust airflow rates for each fan speed;
- the various timers (bathroom light switch, range hood, boost, filter warning).

The model and versions of the VMC are displayed in the *Information* section of the *Equipment* tab.

This information is updated automatically each time the service starts. Therefore, it is normally not necessary to use the **Reload Configuration** button on the *Equipment* tab. If you do use it, the new values will appear after a few seconds.

# Commands

All created commands can, of course, be found in the *Orders* tab.
You'll find a button there to recreate any missing commands on your device. There's no risk involved in taking this action; an existing command will never be replaced or overwritten.

In addition to information displays (current fan speed, measured temperatures, etc.), which are updated automatically, there are:

- A command for each fan speed (0-off, 1-slow, 2-medium, 3-fast) to set the corresponding fan speed.
You can use these commands in your scenarios, for example, to lower the fan speed when you're away, on vacation, or at night, or to increase it when humidity rises in the bathroom and/or kitchen (via separate sensors).
- A command to set the comfort temperature, accepting a value between 12°C and 28°C. The comfort temperature determines whether or not the CMV system will use the bypass (to cool the house in case of overheating; see the CMV manual). It is not recommended to change this value frequently; the CMV system will handle the management once the temperature is set, and this temperature is likely already set correctly in your system.

The *Connected* command indicates whether the remote daemon is running **and** whether the CMV is responding to it. It changes to 0 if the service or the Pi is stopped, or if the CMV has not responded for about a minute (cable disconnected, wrong serial port, etc.).

If a CCEase or ComfoSense unit is connected to the pi, the *Unit Temperature* command returns the room temperature transmitted by the unit. If it is consistently too high or too low, you can correct it in the command’s advanced settings using a calculation formula (for example, `#value# - 4`).

## Auto mode, boost mode, and active fans

These commands are created only if a remote control is connected to the Pi. The VMC has no commands for these settings: the service simulates pressing the buttons on the remote control, then checks the result based on what the VMC displays.

- *Auto Mode* and *Manual Mode*: In automatic mode, the CMV follows the schedule set on the CCEase control unit. With a ComfoSense, the control unit manages this mode: these two commands and their status do not function.
- *Boost On* and *Boost Off*: ventilation at the highest speed for a limited time. This duration is set in the CMV (parameter P27 on the control unit) and displayed in the *Configuration* tab of the device.
- *Supply and exhaust*, *Supply only*, and *Exhaust only*: selection of active fans. This setting remains active until the next change. With a single fan, heat recovery is no longer available.

A change may take a few seconds. It is not carried out if the device is displaying anything other than its main screen (menu, temperature, error, etc.): the service log indicates this.

> **Attention**
>
> *Exhaust-only* mode creates negative pressure in the home. If a stove or fireplace draws air from the room, smoke and carbon monoxide can be drawn into the home. The CMV system also briefly switches to this mode when transitioning to *Supply-only* mode, and may remain in this mode if the transition fails.

# Efficiency

The plugin calculates the efficiency of the mechanical ventilation system using the fresh air efficiency formula: ηt = (Supply Air Temperature – Fresh Air Temperature) / (Exhaust Air Temperature – Fresh Air Temperature)

The result provides an indication of how dirty your filters are: dirty filters will reduce the efficiency of the mechanical ventilation system.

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

# Do you like the plugin?

While it makes your daily life easier, a small donation helps keep the project going.

[![Sponsor Mips2648](https://img.shields.io/badge/Sponsor-Mips2648-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/Mips2648)
