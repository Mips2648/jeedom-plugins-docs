---
layout: default
title: VMC (Zehnder/Storkair) Change Log
lang: en_US
pluginId: vmczehnder
---

# Change log

## 2027-01-01

- New widget for the dashboard, views, and designs: current speed and speed selection, automatic mode, boost, and selection of active fans (with a control box), airflow diagram showing heat exchanger efficiency, fans, connection status, and filter status. Hidden commands do not appear here.
- Added the ability to connect a CCEase or ComfoSense device to the Raspberry Pi using a second adapter, so it can be used alongside Jeedom (see documentation)
- Added the *Enclosure Temperature* command, if an enclosure is configured
- Add commands for automatic or manual mode, boost, and selection of active fans (supply and exhaust, supply only, or exhaust only), along with their status, if a control box is connected to the Pi (see documentation)
- Automatic time setting for the CCEase unit's clock
- Serial ports are now identified by the USB port used on the Pi, which does not change after a reboot, unlike the `/dev/ttyUSB...` ports. Existing devices are automatically updated when the service is updated.
- The plugin detects when a new version of the service is available and displays this information in the message center, on the health page, and on the device page
- Simplified device page: one button to install or update the service, another to apply the configuration and restart it
- You must update the service using the **Update Service** button to take advantage of this version
- The *Connected* command now takes the CMV into account: it changes to 0 if the CMV is no longer responding to the service, and both the device page and the health page indicate this
- Without a control box connected to the Pi, changes in speed and comfort temperature are processed and displayed much more quickly
- The service is stopped and uninstalled from the Pi when the device is removed or the plugin is uninstalled
- Fixed an issue where the service might fail to reconnect to MQTT after a prolonged broker outage
- After an MQTT outage, the service publishes the current values rather than all values from the outage period
- The configured serial port is no longer lost when saving the device if the adapter is not detected
- The device page waits for a response from the service before displaying the new values after reloading the configuration or resetting the filter counter
- The service update now removes files from previous versions from the pi
- More useful service log: changes (speed, comfort temperature, summer bypass mode, filters, etc.) are logged regardless of their source, along with shutdowns, errors, and a summary every 6 hours. The plugin's *debug* level also applies to the service after clicking **Apply Configuration & Restart**
- Minor corrections
- The plugin's configuration page is now restricted to administrators
- Debian 12 required
- Debian 13 supported
- Dependency update

## 2026-06-12

- Implementation of a new deployment workflow for documentation

## 2026-05-12

- Dependency update
- Jeedom v4.5 required

## 2025-04-18

- Fixed an issue with the service reconfiguration that was not working in certain cases
- Customize the MQTT client ID to the format "zehnder2mqtt-[random ID]" to make monitoring easier

## 2024-12-25

- Dependency update
- Icon update
- Jeedom v4.4 required

## 2024-09-16

- Dependency update
- Translation of the plugin into English, German, Spanish, Italian, and Portuguese
- Debian 11 or later required

## 2024-06-01

- Remote Service Compatibility with Debian 12
- Dependency update

## 2023-10-03

- Fixed a potential issue during the installation of dependencies
- Fixed a potential issue when connecting to the MQTT broker without a username and password

## 2023-09-30

- Complete rewrite of the plugin, which now uses MQTT for communication between Jeedom and the remote Raspberry Pi connected to the mechanical ventilation system
- Update to the device list page
- Improvements to password fields
- Dependency Management Update v4.2
- Jeedom v4.4 compatibility

> **Important**
>
> The plugin and the remote daemon require at least Debian Buster to run, including the remote Pi connected to the VMC.
>
> The plugin requires a working installation of the "MQTT Manager (MQTT2)" plugin. If this plugin is not yet installed on your system, it will be installed automatically with the update, but you will need to complete its configuration (see the *MQTT Manager* documentation).

## 2022-10-17

- Update to the commands interface for Jeedom v4.3

## 2021-02-06

- New layout for the list of items
- Improvements to the layout of the device configuration and commands

## 2020-06-18

- Fixed a bug related to the daemon installation
- Redesign of the configuration pages in preparation for future updates to allow users to modify the VMC settings

## 2020-01-29

- Improved connection with the remote daemon
- Fixed the error message that appears when a connection error occurs

## 2019-08-03

- Updates in preparation for support of Jeedom v4 and PHP 7.3
- Use a plugin-specific daemon instead of the generic daemon to avoid side effects with other plugins

## 2019-03-19

- Add the configured delay (visible in the configuration tab of your VMC)
- Addition of usage counters (available as info commands and visible in the configuration tab of your CMV)
- Added an action to reset the filter counter (in the configuration tab of your CMV)
- Added the filterError command (binary) indicating that the filters need to be cleaned or replaced
- Adapting the device screen layout to match Jeedom v3.3

## 2019-03-15

- Added support for local dependencies
- Synchronization with the mechanical ventilation system every minute instead of every 5 minutes
- Improvements to daemon management
- Added retrieval of logs from the remote daemon (every 5 minutes)
- Added automatic updates for the remote daemon after updating the plugin
- Added SOCAT support on the remote Raspberry Pi (to connect the CCEase/comfoSense module)

## 2019-03-02

- Reducing CPU usage by the remote daemon

## 2019-02-25

First stable release

# Documentation

[See the documentation]({{site.baseurl}}/{{page.pluginId}})
