# Automate actions when Azure groups change using Azure automations

## Summary

There are circumstances where you want an action to happen on a device managed by Jamf Pro when a group changes in Azure. For example, a user is added or removed from a group and you want to force an inventory update or, in that example, put the device in lost mode.

Using technologies available in Azure and Jamf Pro API we can have automations to list the groups used in Jamf Pro and act if these groups are modified.

This document will detail the various elements and tasks needed to implement this feature.

The document will also reference two PowerShell scripts needed for this task.

