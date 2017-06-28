**_This page has not yet been updated to reflect the changes between version 1.1 and 2.0_**

The FoDToFile.xml configuration file allows for submitting FoD vulnerabilities to a CSV file that can be used to import vulnerability information to some other system. With the default configuration, the following information from FoD will be written to the CSV file: id's, category, primary location, severity and deep link.

FoDToFile.xml defines only a single process runner:
* fodToFileNonGrouped: Write vulnerability data to file, using FoD client or user credentials

This process runner may require additional options, and may support optional options, as can be seen by running the following command:

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToFile.xml fodToFileNonGrouped--help`. 

In general, available command line options allow to specify the following:

* FoD connection properties (URL, credentials, proxy)
* FoD Release ID from which to load the vulnerabilities
* Output file name

As an example, the following command would connect to FoD at https://emea.hpfod.com/ (requesting FoD user credentials from the console), retrieve the vulnerabilities for release id 1000, and write the vulnerabilities to a file named FoDOutput.csv:

`java -jar FoDBugTrackerUtility-1.1.jar --configFile FoDToFile.xml fodToFileNonGrouped -FoDBaseUrl https://emea.hpfod.com/ -FoDReleaseId 1000 -OutputFile FoDOutput.csv`