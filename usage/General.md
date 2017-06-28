# General Usage
In order to run the utility, you will need to have a Java Runtime Environment installed. After unpacking the release zip file you can get usage information by running the following command:

`java -jar FortifyBugTrackerUtility-2.0.jar --help`

The utility comes bundled with multiple sample configuration files for different use cases. Currently there are configuration files to submit issues from either FoD or SSC to Jira, CSV File, ALM Octane, RSA Archer, and TFS/Visual Studio Online.

A list of available process runner id’s that can be run is displayed if a valid configuration file is specified. A configuration file can be specified using the --configFile option, for example:

`java -jar FortifyBugTrackerUtility-2.0.jar --configFile FoDToJira.xml --help`

A list of available options for a specific process runner id is displayed when including a process runner id on the command line, for example:

`java -jar FortifyBugTrackerUtility-2.0.jar --configFile FoDToJira.xml submitVulnerabilities --help`

