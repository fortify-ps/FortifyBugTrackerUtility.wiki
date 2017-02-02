# General Usage
In order to run the utility, you will need to have a Java Runtime Environment installed. After unpacking the release zip file you can get usage information by running the following command:

`java -jar FoDBugTrackerUtility-1.1.jar --help`

The utility comes bundled with multiple sample configuration files for different use cases. Currently there are configuration files to submit issues to Jira (FoDToJira.xml) or to write vulnerability information to a CSV file (FoDToFile.xml).

A list of available process runner id’s that can be run is displayed if a valid configuration file is specified. A configuration file can be specified using the --configFile option, for example:

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToJira.xml --help`

A list of available options for a specific process runner id is displayed when including a process runner id on the command line, for example:

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToJira.xml fodToJiraGrouped --help`

