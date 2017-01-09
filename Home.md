# This Wiki is being retired in favor of the new site at <https://tfsaggregator.github.io/>
> **Do not update**, it is left here to avoid breaking links

## ![Logo](https://github.com/tfsaggregator/tfsaggregator/wiki/tfsaggregator.png) TFS Aggregator

## See table of contents for all topics =>

This server side plugin, for TFS 2013 update 2 up to TFS 2017 RTM, enables running custom script when Work Items change,
allowing dynamic calculation of field values in TFS and more. (For example: Dev work + Test Work = Total Work).

> TFS Server API changed frequently in the past: TFS Aggregator contains specific checks for the TFS version. TFS Aggregator binaries will work only with a specific TFS version.

# Changelog

## What's new in v2.2
 * Support for TFS 2017
 * Macro snippets and Functions for Rules and make code more modular
 * Ability to specify server URL
 * Support for multiple workitem Ids in Console application (issue [#178](https://github.com/tfsaggregator/tfsaggregator/issues/178))
 * Ability to Send email from Rules
 * Migrated CI build from AppVeyor to VSTS
 * Use of GitVersion to manage [Semantic Versioning](http://semver.org/)
 

## What's new in v2.1.1
 * Fixes important bug causing very high CPU usage (see [#160](https://github.com/tfsaggregator/tfsaggregator/issues/160)).

## What's new in v2.1

 * Support for TFS 2015.2, TFS 2015.2.1 and TFS 2015.3
 * Extended logging in debug version
 * Ability to override base Uri of the aggregator
 * Improvements in the setup
 * Adds `PreviousRevision`/`NextRevision` properties to Work Items to navigate history
 * Adds `Uri` field to Work Items
 * Removed policyscope on Workitem template GUID and revision (didn't work anyway)

## What's new in v2

 * A 'real' Scripting language (C#, VB, Powershell)
 * Scoping allows select which rules apply to which Team Project
 * Enhanced filtering to trigger rules when conditions are met
 * Console application to quickly test new rules
 * Richer logging
 * Test harness and modularity to ease adding new features
 * Create new Work Items and Links using rules
 * and more...

## Example Uses

 - Update the state of a Bug, PBI (or any parent) to "In Progress" when a child gets moved to "In Progress"
 - Update the state of a Bug, PBI (or any parent) to "Done" when all children get moved to "Done" or "Removed"
 - Update the "Work Remaining" on a Bug, PBI, etc with the sum of all the Task's "Work Remaining".
 - Update the "Work Remaining" on a Sprint with the sum of all the "Work Remaining" of its grandchildren (i.e. tasks of the PBIs and Bugs in the Sprint).
 - Sum up totals on a single work item (i.e. Dev Estimate + Test Estimate = Total Estimate)
 - Create new work items
 - Create new work item links

## Setup & install

The latest [Install](https://github.com/tfsaggregator/tfsaggregator/releases) package contains A fully automated setup. 

A manual installation after building from source follows the following process:

 1. Download and extract the binaries from the latest release
 2. Create a file named `TFSAggregator2.ServerPlugin.policies` (or rename one of the existing samples to get started) and change the example settings to your actual settings. [Syntax Example](https://github.com/tfsaggregator/tfsaggregator/wiki/Policy-Syntax). 
 3. Test your policy using the command line tool.
 4. Copy `TFSAggregator2.ServerPlugin.dll`, `TFSAggregator2.Core.dll` and `TFSAggregator2.ServerPlugin.policies` to the plugin location on the Application Tier of your TFS Servers

That is all. TFS will detect that a file was copied in and will load it in.

We ship with an MSI installer which will automatically detect your TFS server folder.

> WARNING When upgrading your TFS server you should uninstall the TFS Aggregator prior to the upgrade and then run the new installer when your server upgrade has completed.


## Betas
You can pick development binaries directly from VSTS, asking access to the team, see [CI build](Continuous-Integration) for details.


## Troubleshooting
Is it not working? Here is the troubleshooting and how to get help page: [TFS Aggregator Troubleshooting](Troubleshooting)


## Migrating from v2.x
No action required.


## Migrating from v1
If you used TFS Aggregator in the past, [here](Upgrade-from-v1) are the instructions on switching from older versions.

If you're looking for the latest version of V1 (including a large number of fixes and security updates), you can still find it [here](https://github.com/tfsaggregator/tfsaggregator/tree/8ae990810f580c161247a6f6f4720d9b72d98288). 

**Note**: we won't provide any further support on this old version. But if you have a large investment in the old-style rules, it may provide you a better, stabler version until you're ready to move to V2. 

**Note**: You can run both V1 and V2 side-by-side on the same TFS system, you will have to be extra careful not to create infinite loops though.

## Build and customize
We used Visual Studio Community Edition 2015 Update 2 to develop this version.
Compiling requires a number of TFS assemblies that cannot be redistributed. 

You can find the complete list in these files:

 - 2013 Update 2 and later: `References/2013/PLACEHOLDER.txt`
 - 2015 RTM: `References/2015/PLACEHOLDER.txt`
 - 2015 Update 1: `References/2015.1/PLACEHOLDER.txt`
 - 2015 Update 2 or 3: `References/2015.2/PLACEHOLDER.txt`
 - 2017 RTM: `References/2017/PLACEHOLDER.txt`

If you have TFS installed on your development machine, the assemblies for that version will be loaded automatically from the installation folder.

More information on customizing and the internal design of TFS Aggregator is [here](Developer-Info).