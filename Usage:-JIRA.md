# JIRA
The default FoDBugTrackerUtility configuration allows for submitting FoD vulnerabilities as JIRA issues. By default, the following fields will be submitted to JIRA:
* summary: `FoD Detected ${category} at ${primaryLocationFull}`
* description: `Category: ${category} at ${primaryLocationFull}`
* priority.name: `${{'Critical':'Highest','High':'High','Medium':'Medium','Low':'Low'}.get(severityString)}`
* labels: `${{'FoD'}}`

You can modify the fields and field contents in the configuration file.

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
* FoD URL
* FoD user credentials or FoD client credentials
* JIRA URL
* JIRA user credentials
* FoD Release ID from which to load the vulnerabilities
* JIRA Project Key to which to submit the vulnerabilities
* JIRA Issue Type to use for submitting vulnerabilities

As an example, the following command would connect to FoD at https://emea.hpfod.com/ (requesting FoD user credentials from the console), retrieve the vulnerabilities for release id 1000, group the vulnerabilities, and submit them to JIRA project PRJ at https://myjira/ (requesting JIRA credentials from the console):
`java -jar FoDBugTrackerUtility-1.0.jar fodUserCredentialsToJiraGrouped -FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -JiraBaseUrl https://myjira/ -JiraProjectKey PRJ`
