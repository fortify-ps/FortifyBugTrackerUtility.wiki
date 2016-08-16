# General Usage
In order to run the utility, you will need to have a Java Runtime Environment installed. After unpacking the release zip file (or building from source), you can get usage information by running the following command:
`java -showversion -jar FoDBugTrackerUtility-1.0.jar --help`

This command will show you a list of available command line options. Assuming the default FoDBugTrackerUtility.xml configuration file can be found in the same directory as the jar-file, this command will also show you the list of available process runners together with a short description. 

Each process runner implements a specific use case, for example for submitting FoD vulnerabilities to JIRA or for submitting FoD vulnerabilities to a file. Each process runner may require a different set of command line options. The list of required and optional options can be shown by running the following command:
`java -showversion -jar FoDBugTrackerUtility-1.0.jar <processRunnerId> --help`

For more information on available command line options, for example to specify a different configuration file location or to enable logging, please see the command output.



