# Configuration
FortifyBugTrackerUtility comes bundled with various sample configuration files; each integration (combination of source and target system) uses its own configuration file. In many cases these sample configuration files can be used as-is, as many configuration options can be specified/overridden via the command line. In some cases you may want to update the sample configuration file however. For example:
* You want to provide custom mappings between FoD releases or SSC application versions to bug tracker project names
* If your bug tracker requires a different set of fields to be submitted than what is provided in the default configuration file (for example if the bug tracker defines additional required fields), you will need to add those fields to the default configuration file.
* If you want different field values to be submitted to the bug tracker (for example to include vulnerability details and recommendations to the issue description), this can be done by updating field values in the default configuration file.
* To reduce the number of required command line options, you may want to add various default values in the default configuration file, like proxy settings, FoD/SSC and bug tracker URL, and credentials.

The sample configuration files contain extensive comments and examples to allow you to make the necessary modifications. Please see the sample configuration files included in the distribution for more details.

