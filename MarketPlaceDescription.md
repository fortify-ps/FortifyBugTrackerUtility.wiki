FortifyBugTrackerUtility allows for automated submission of vulnerability information from both Fortify on Demand (FoD) and Fortify Software Security Center (SSC) to bug tracking systems like Atlassian JIRA, ALM Octane and Microsoft Azure DevOps (formerly TFS/VSTS), and other external systems like RSA Archer or CSV file. 

The utility is fully configurable through an XML configuration file, specifying details like:
- Vulnerability selection criteria, for example submitting only vulnerabilities audited as 'Exploitable'
- Vulnerability grouping criteria, for example submitting a single ticket for all XSS vulnerabilities in a single JSP file
- Fields to be submitted to the bug tracker
- State management, specifying how to close or re-open bug tracker issues based on SSC/FoD vulnerability state

Some advantages compared to the native bug tracker functionality included with FoD/SSC:
- Fully automated workflow; the utility can be run on a scheduled basis or as part of build jobs
- Fully configurable; many scenarios can be supported without requiring any code changes
- Open source, allowing for easily adding support for other systems
- May support external systems that are not (yet) supported by FoD/SSC
- Supports submitting a single vulnerability to multiple external systems
- For FoD: Allows for submitting issues to on-premise bug trackers without requiring a direct connection between FoD and the on-premise bug tracker

For detailed usage and configuration instructions, please refer to the documentation included with the distribution zip file.

This utility was developed by Fortify Professional Services in collaboration with the customer community. The plugin is provided as-is and is not supported through the regular Fortify support channels. If you require assistance with deployment, bug fixes or enhancements, we encourage you to reach out to your Fortify Professional Services representative, or send an email to fortify-plugins-request@microfocus.com.

The Fortify SonarQube plugin allows for importing Fortify scan results into SonarQube. This includes the following features:

* Load vulnerability data from Fortify SSC and display each vulnerability as a SonarQube violation
* Load various metrics and other meta-data from Fortify SSC, like issue counts and artifact status.
* Metrics are shown on the custom Fortify dashboard in SonarQube, and can be used to define Quality Gates.

This plugin was developed by Fortify Professional Services in collaboration with the customer community. The plugin is provided as-is and is not supported through the regular Fortify support channels. If you require assistance with deployment, bug fixes or enhancements, we encourage you to reach out to your Fortify Professional Services representative, or send an email to fortify-plugins-request@microfocus.com.

* Source code: https://github.com/fortify-ps/FortifyBugTrackerUtility
* Releases: https://github.com/fortify-ps/FortifyBugTrackerUtility/releases
* More information: https://github.com/fortify-ps/FortifyBugTrackerUtility/blob/master/README.md
