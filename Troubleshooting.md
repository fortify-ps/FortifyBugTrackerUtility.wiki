# Troubleshooting

This page describes some troubleshooting tips.

* java.lang.OutOfMemoryError: When issue grouping is used, the utility must keep all FoD vulnerabilities (that are not filtered out by filter settings) in memory. In theory, this can result in out of memory errors if even after filtering a very large number of vulnerabilities remain to be processed. To solve any out of memory errors, the following approaches can be tried:
  * Increase the amount of available memory by adding the java `-Xmx<size>` option, for example `java -Xmx4G -jar ...`
  * Add/update filtering settings in the configuration file to match a lower number of vulnerabilities