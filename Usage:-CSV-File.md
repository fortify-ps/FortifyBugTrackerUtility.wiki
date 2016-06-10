The default FoDBugTrackerUtility configuration allows for submitting FoD vulnerabilities to a CSV file that can be used to import vulnerability information to some other system. With the default configuration, the following information from FoD will be written to the CSV file: id's, category, primary location, severity and deep link.

The following file-related process runners are available:

* fodUserCredentialsToFile: Write vulnerability data to file, using FoD user credentials
* fodClientCredentialsToFile: Write vulnerability data to file, using FoD client credentials

Each of these process runners may require additional options, and support optional options, as can be seen by running java -jar FoDBugTrackerUtility-1.0.jar <file-specific process runner id> --help. In general, available command line options allow to specify the following:

* FoD connection properties (URL, credentials, proxy)
* FoD Release ID from which to load the vulnerabilities
* Output file name

As an example, the following command would connect to FoD at https://emea.hpfod.com/ (requesting FoD user credentials from the console), retrieve the vulnerabilities for release id 1000, and write the vulnerabilities to a file named FoDOutput.csv:

`java -jar FoDBugTrackerUtility-1.0.jar fodUserCredentialsToFile -FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -OutputFile FoDOutput.csv`