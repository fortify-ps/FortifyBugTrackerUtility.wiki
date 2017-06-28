**_This page has not yet been updated to reflect the changes between version 1.1 and 2.0_**

# JIRA
The FoDToJira.xml configuration file allows for submitting FoD vulnerabilities as JIRA issues. With the default configuration, the following fields will be submitted to JIRA: `summary`, `description`, `priority` and `labels`, containing information like FoD vulnerability id, vulnerability status, category, primary location, line number, deep link and severity. The fields and field contents can be changed in the configuration file.

FoDToJira.xml defines the following process runners:
* fodToJiraGrouped:
      Submit vulnerabilities from FoD to JIRA, grouping them by vulnerability category and filename. Multiple vulnerabilities with the same category and filename will be submitted as a single Jira issue.
* fodToJiraNonGrouped:
      Submit vulnerabilities from FoD to JIRA without grouping. Each vulnerability will be submitted as a separate Jira issue.
* fodToJiraUpdateBugTrackerState:
      Update Jira issue state based on current FoD vulnerability state. This will retrieve all FoD vulnerabilities for which a Jira issue has been previously submitted, and update the corresponding Jira issues with updated FoD vulnerability state. This can update the Jira issue description (for example with updated line number and vulnerability open/closed status), automatically close open Jira issues if all corresponding FoD vulnerabilities are closed, and re-open closed Jira issues if any of the corresponding FoD vulnerabilities are still open, or re-introduced.

Each of these process runners require some additional options, and support some optional options, as can be seen by running the following command:

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToJira.xml <JIRA-specific process runner id> --help` 

In general, available command line options allow to specify the following:
* FoD connection properties (URL, credentials, proxy)
* FoD Release ID from which to load the vulnerabilities
* JIRA connection properties (URL, credentials, proxy)
* JIRA Project Key to which to submit the vulnerabilities
* JIRA Issue Type to use for submitting vulnerabilities

As an example, the following command would connect to FoD at https://emea.hpfod.com/ (requesting FoD credentials from the console), retrieve the vulnerabilities for release id 1000, group the vulnerabilities by category and filename, and submit them to JIRA project PRJ at https://myjira/ (requesting JIRA credentials from the console):

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToJira.xml fodToJiraGrouped -FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -JiraBaseUrl https://myjira/ -JiraProjectKey PRJ`

The following example would connect to FoD at https://emea.hpfod.com/ (requesting FoD credentials from the console), retrieve the vulnerabilities for release id 1000 for which a Jira issue has been previously submitted, and then update the corresponding Jira issue state at https://myjira/ (requesting Jira credentials from the console):

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToJira.xml fodToJiraUpdateBugTrackerState-FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -JiraBaseUrl https://myjira/`