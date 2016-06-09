# Configuration
The FoDBugTrackerUtility requires a configuration file that describes the available process runners (use cases). The configuration file usually contains the following items:
* FoD and bug tracker connection configuration (URL's, credentials, proxy)
* One or more Processor definitions that define the processes that can be run
* One or more ProcessRunner configurations that define a specific configuration for a Processor

FoDBugTrackerUtility comes with a default configuration file that defines default configurations for all available use cases. In many cases this default configuration file can be used as-is, as many configuration options can be specified/overridden via the command line. In some cases you may want to update the default configuration file however. For example:
* Proxy configuration can currently not be defined via the command line. If the use of a proxy server is required to access either FoD or the bug tracker, the proxy configuration in the default configuration file will need to be updated.
* If your bug tracker requires a different set of fields to be submitted than what is provided in the default configuration file (for example if the bug tracker defines additional required fields), you will need to add those fields to the default configuration file.
* If you want different field values to be submitted to the bug tracker (for example to include vulnerability details and recommendations to the issue description), this can be done by updating field values in the default configuration file.
* To reduce the number of required command line options, you may want to add/update various default values in the default configuration file, like FoD and bug tracker URL and credentials.

The default configuration file contains extensive comments and examples to allow you to make the necessary modifications. Please see the default configuration file included in the distribution, or at https://github.com/ryancblack/FoDBugTrackerUtility/blob/master/processrunner-bugtracker-root/processrunner-bugtracker/processrunner-config/FoDBugTrackerUtility.xml (note that this version may not necessarily correspond to the version that you are currently using). 

