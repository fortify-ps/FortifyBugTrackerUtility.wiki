# JIRA
The default FoDBugTrackerUtility configuration allows for submitting FoD vulnerabilities as JIRA issues. With the default configuration, the following fields will be submitted to JIRA: `summary`, `description`, `priority` and `labels`, containing information like FoD vulnerability id, category, primary location, line number, deep link and severity. The fields and field contents can be changed in the configuration file.

The following JIRA-related process runners are available:
* fodUserCredentialsToJiraGrouped:
      Submit grouped vulnerabilities to JIRA, using FoD user credentials
* fodUserCredentialsToJiraNonGrouped:
      Submit non-grouped vulnerabilities to JIRA, using FoD user credentials
* fodClientCredentialsToJiraGrouped:
      Submit grouped vulnerabilities to JIRA, using FoD client credentials
* fodClientCredentialsToJiraNonGrouped:
      Submit non-grouped vulnerabilities to JIRA, using FoD client credentials

The main distinction between these process runners are:
* Whether to submit each individual FoD vulnerability as a single JIRA issue, or to group together multiple FoD vulnerabilities into a single JIRA issue (based on vulnerability category and primary location).
* Whether to use FoD client credentials or FoD user credentials.

Each of these process runners require some additional options, and support some optional options, as can be seen by running `java -jar FoDBugTrackerUtility-1.0.jar <JIRA-specific process runner id> --help`. In general, available command line options allow to specify the following:
* FoD connection properties (URL, credentials, proxy)
* FoD Release ID from which to load the vulnerabilities
* JIRA connection properties (URL, credentials, proxy)
* JIRA Project Key to which to submit the vulnerabilities
* JIRA Issue Type to use for submitting vulnerabilities

As an example, the following command would connect to FoD at https://emea.hpfod.com/ (requesting FoD user credentials from the console), retrieve the vulnerabilities for release id 1000, group the vulnerabilities, and submit them to JIRA project PRJ at https://myjira/ (requesting JIRA credentials from the console):

`java -jar FoDBugTrackerUtility-1.0.jar fodUserCredentialsToJiraGrouped -FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -JiraBaseUrl https://myjira/ -JiraProjectKey PRJ`
