# Automate actions when Azure groups change using Azure automations

## Summary

There are circumstances where you want an action to happen on a device managed by Jamf Pro when a group changes in Azure. For example, a user is added or removed from a group and you want to force an inventory update or, in that example, put the device in lost mode.

Using technologies available in Azure and Jamf Pro API we can have automations to list the groups used in Jamf Pro and act if these groups are modified.

This document will detail the various elements and tasks needed to implement this feature.

The document will also reference two PowerShell scripts needed for this task.

![Demo](https://github.com/laurentpertois/JNUC1067/blob/main/Images/Demo.gif)

## Table of content

- [1. App Registration](https://github.com/laurentpertois/JNUC1067/wiki/1.-App-Registration)
- [2. Resource Groups](https://github.com/laurentpertois/JNUC1067/wiki/2.-Resource-Groups)
- [3. Log Analytics workspaces](https://github.com/laurentpertois/JNUC1067/wiki/3.-Log-Analytics-workspaces)
- [4. Send Audit Logs to the Log Analytics workspace](https://github.com/laurentpertois/JNUC1067/wiki/4.-Send-Audit-Logs-to-the-Log-Analytics-workspace)
- [5. Action group](https://github.com/laurentpertois/JNUC1067/wiki/5.-Action-group)
- [6. Alert rule](https://github.com/laurentpertois/JNUC1067/wiki/6.-Alert-rule)
- [7. Key Vault](https://github.com/laurentpertois/JNUC1067/wiki/7.-Key-Vault)
- [8. Send commands to the device using the action group](https://github.com/laurentpertois/JNUC1067/wiki/8.-Send-command-to-the-device-using-the-action-group)