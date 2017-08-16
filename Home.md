# FortifyBugTrackerUtility

FortifyBugTrackerUtility allows for submitting vulnerabilities from either Fortify on Demand (FoD) or Software Security Center (SSC) to various bug trackers and other external systems. The following tables list the currently supported functionalities.

| Source System | Remarks |
| ------------- | ------- |
| SSC           | Submitted issue link can be stored as a native SSC bug tracker link or as an SSC custom tag value |
|               | Storing as a native SSC bug tracker link requires the 'Add Existing Bugs' bug tracker integration to be configured for the application version |
|               | Current bug tracker issue state can be stored as an SSC custom tag value |
|               | Application versions can be automatically mapped to bug tracker projects based on application version attributes |
|               | Application versions to be processed can be automatically determined based on application version attributes and other criteria |
| FoD           | Submitted issue link can be stored in the FoD bugLink field, or as vulnerability comments |
|               | Does not support showing additional information about the current state of submitted issues |
|               | FoD only supports custom attributes at application level, not release level. As such automated mapping to bug tracker projects and automated processing of releases is more limited | 


| Target System | From FoD | From SSC | Grouping | State Management | Remarks |
| ------------- | -------- | -------- |--------- | ---------------- | ------- |
| RSA Archer    | Yes      | Yes      | No       | No               | Currently only supports text and value list field types |
| CSV File      | Yes      | Yes      | No       | No               | By default, a separate output file is written for each application version/release. All relevant vulnerabilities are exported on each run, overwriting any existing files |
| Atlassian Jira | Yes     | Yes      | Yes      | Yes              | |
| ALM Octane     | Yes     | Yes      | Yes      | Yes              | State transition comments are not yet supported |
| Microsoft TFS  | Yes     | Yes      | Yes      | Yes              | Additional state transitions may need to be configured |
| SSC Bug Trackers | No    | Yes      | Yes      | Performed by SSC | Sample configuration for SSC TFS bug tracker included, other SSC bug trackers require corresponding configuration files to be added |

Binary releases can be downloaded from https://github.com/HPFOD/FoDBugTrackerUtility/releases. More information on configuration, usage and source code can be found on other pages in this Wiki; see the pages listed on the right side. Note that not all Wiki pages have yet been updated for the new 3.0 release.




