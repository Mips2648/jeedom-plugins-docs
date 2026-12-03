---
layout: default
title: Presence Management Documentation
lang: en_US
pluginId: presencemngt
---

# Description

The **Presence Management** plugin allows you to determine the presence of a person or object based on multiple Jeedom conditions. Each device represents an independent presence and provides three commands: the number of true conditions, immediate presence, and confirmed presence.

"Immediate presence" is used for actions that can be triggered as soon as a signal is detected, such as turning on a light. "Confirmed presence" applies the configured thresholds and mandatory conditions; it is suitable for actions that require greater certainty.

# Supported Versions

| Component | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) & Trixie (13)   |
| Jeedom    | >= 4.6 |

# Installation

Download and install the plugin from the Jeedom Market, then enable it.

# Usage

## Create a device

From the plugin page, click **Add**, give the device a name, and enable it. You can also assign it a parent object, a category, and a description, just like with other Jeedom devices.

A device must be enabled for its commands to be recalculated when changes are made to the commands used in its conditions.

## Define the conditions

In the **Presence Condition Management** section, add one line per condition. Enter a Jeedom expression in the **Present if** field; use the selection button to insert an information command.

Each line has two options:

- **Active**: Includes the condition in the calculation. An inactive condition is ignored.
- **Required**: If this condition is false, the confirmed presence is considered absent, regardless of how many other conditions are true.

A true active condition contributes 1 to the number of true conditions. It is sufficient to activate the **Presence** command, even if another condition marked as required is not met. A required condition therefore has no effect on immediate presence.

Devices are recalculated when the commands referenced in their expressions change. You can also configure automatic device updates if you want periodic refreshes.

## Set thresholds

- **Confirmed Presence Threshold**: the minimum number of true conditions required to confirm presence. The default value is `2`.
- **Absence Threshold**: If the number of true conditions is less than or equal to this threshold, the confirmed presence status changes to absent. The default value is `0`.

The confirmed presence threshold must be greater than zero. The absence threshold must be positive or zero and strictly less than the confirmed presence threshold.

When the number of true conditions falls between the two thresholds, the **Presence Confirmed** command retains its previous state. If any required condition is false, the number used for the confirmation calculation is reset to zero; the number displayed by **True Conditions**, however, remains the actual count of active true conditions.

## Commands Created

| Name | Type | Function |
| --- | --- | --- |
| True conditions | Numeric | Number of active conditions evaluated as true, without applying the veto of required conditions. |
| Presence | Binary | True as soon as at least one active condition is true. |
| Presence Confirmed | Binary | Status determined by thresholds and required conditions. |

These commands can be used in Jeedom scenarios. For example, **Presence** can trigger reactive lighting, while **Confirmed Presence** can serve as a condition for a more sensitive action.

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
