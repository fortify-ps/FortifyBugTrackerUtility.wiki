**_This page has not yet been updated to reflect the changes between version 1.1 and 2.0_**

# Source Code
To build the utility from source, clone all source code from the repository (or download the release source zip), navigate to the processrunner-bugtracker-root directory and run `mvn clean package`. This will build all necessary modules, and generate the following relevant files in the processrunner-bugtracker-root/processrunner-bugtracker/target directory:
- FoDBugTrackerUtility-1.1.jar: Runnable jar-file containing all relevant code and dependencies
- FoDToJira.xml: Default configuration file containing default configurations for submitting vulnerabilities to Jira, and managing Jira issue state
- FoDToFile.xml: Default configuration file containing default configurations for writing vulnerabilities to a CSV file
- FoDToArcher.xml: Not yet functional default configuration file containing default configurations for submitting vulnerabilities to RSA Archer

Module overview
====
- fortify-util: Contains various utility modules. This includes utility modules for working with Fortify products, as well as generic utility modules that are used by other modules. These modules can be re-used for other types of projects if necessary.
- processrunner: Contains the generic process runner architecture, allowing to run arbitrary processes. This module can be re-used for other types of projects if necessary.
- processrunner-bugtracker-root: Contains various modules that actually implement the functionality as described on this page. This includes:
  - processrunner-bugtracker: Combines all functionality from the other modules, and builds a shaded jar-file and sample configuration files.
  - processrunner-bugtracker-common: Common functionality that is used by multiple other modules.
  - processrunner-bugtracker-file: Functionality for submitting vulnerability information to a file.
  - processrunner-bugtracker-fod: Functionality for retrieving vulnerability information from FoD.
  - processrunner-bugtracker-jira: Functionality for submitting issues to JIRA.
  - processrunner-bugtracker-archer: Functionality for submitting vulnerabilities to RSA Archer (not yet functional).

Adding support for new bug trackers
====
Given the generic architecture of the utility, it should be quite easy to add support for new bug trackers. In general, the following steps should be followed:
- Create a new Maven module named processrunner-bugtracker-[name] under processrunner-bugtracker-root. Use processrunner-bugtracker-root as the parent module.
- Add the module to pom.xml in processrunner-bugtracker-root, both as a module-element and in the dependencyManagement section
- Add the module as a dependency in the pom.xml in processrunner-bugtracker
- Implement the actual functionality for submitting issues by implementing one or more IProcessor implementations and supporting classes
- Add bugtracker-specific configuration files to the processrunner-config folder in the processrunner-bugtracker project. Usually you will need to add two configuration files. Please see the existing configuration files for examples.
  - processrunner-config/components/connection/[name]ConnectionConfig.xml, containing the beans for managing connections to the bug tracker.
  - processrunner-config/FoDTo[name].xml, which imports FoDConnectionConfig.xml, FoDInputConfig.xml and [name]ConnectionConfig.xml, and then defines the necessary processor and process-runner beans for submitting vulnerabilities to the bug tracker, and optionally managing issue state.
