# Source Code
To build the utility from source, clone all source code from the repository (or download the release source zip), navigate to the processrunner-bugtracker-root directory and run `mvn clean package`. This will build all necessary modules, and generate the following relevant files in the processrunner-bugtracker-root/processrunner-bugtracker/target directory:
- FoDBugTrackerUtility-1.0.jar: Runnable jar-file containing all relevant code and dependencies
- FoDBugTrackerUtility.xml: Default configuration file containing default configurations for all supported integrations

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

Adding support for new bug trackers
====
Given the generic architecture of the utility, it should be quite easy to add support for new bug trackers. In general, the following steps should be followed:
- Create a new Maven module named processrunner-bugtracker-[name] under processrunner-bugtracker-root. Use processrunner-bugtracker-root as the parent module.
- Add the module to pom.xml in processrunner-bugtracker-root, both as a module-element and in the dependencyManagement section
- Add the module as a dependency in the pom.xml in processrunner-bugtracker
- Implement the actual functionality for submitting issues by implementing one or more IProcessor implementations and supporting classes
- Add the bugtracker-specific configuration like default context(s) and process runner(s) to the FoDBugTrackerUtility.xml configuration file
