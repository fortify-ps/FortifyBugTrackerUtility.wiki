# JIRA
The default FoDBugTrackerUtility configuration allows for submitting FoD vulnerabilities as JIRA issues. The following JIRA-related process runners are available:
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

Each of these process runners require some additional options, and support some optional options, as can be seen by running `java -jar FoDBugTrackerUtility-1.0.jar <JIRA-specific process runner id> --help`. In general, options include the following:
* FoD URL
* FoD user credentials or FoD client credentials
* JIRA URL
* JIRA user credentials
* FoD Release ID from which to load the vulnerabilities
* JIRA Project Key to which to submit the vulnerabilities
* JIRA Issue Type to use for submitting vulnerabilities

As an example, the following command would connect to FoD at http://emea.hpfod.com/ using user credentials (requesting credentials from the console), group the vulnerabilities, and submit them to JIRA at http://myjira/ (requesting JIRA credentials from the console): TODO
`java -jar FoDBugTrackerUtility-1.0.jar fodUserCredentialsToJiraGrouped `
