# Table of Contents
  * [About](##About)
  * [Command Line Options](#commandLineOptions)
  * [How to Use](#HowToUse)
  * [Sample XML Config file](#SampleXML)
  * [Sample XML Config file to cleanup "/user/<username>/.staging" directory](#SampleUserStagingXML)
  
# About
1. The hdfs-cleanup tool can be used to cleanup HDFS directories based on retentions.
2. The tool support both non-kerberized and kerberized ( security enabled ) HDFS clusters.
3. For kerberized HDFS clusters, a headless keytab is needed to run the tool.
4. Support regex/directory file match to override retention
5. Support exclude file/directory name matching to exclude certain files/directories from deletion.
6. By default, only the immediate files/directories under the specified HDFS PATH are looked for deletion. eg, if the hdfs path is configured as /tmp, the tool will list the immediate files/directories ( like /tmp/1, /tmp/2 etc) and delete based on retention.
7. Directory lookupLevel can be specified to delete files from child directories under the configured path. Suppose you want to delete the files/directories under /tmp/<username>/ dir, you can specify the lookupLevel = 2. A common usage is to cleanup .staging directories under /user/<username> ( /user/<username>/.staging/).
8. Always use --dryrun option to run the script in DRY-RUN mode and verify the result before enabling it in production.
9. Can configure multiple directories in the same XML configuration file

## Command Line Options
```
$ hadoop jar target/hdfscleanup-0.0.1-SNAPSHOT-job.jar --help
usage: hadoop jar grid-ops-tools.*.jar
              org.apache.tools.hdfscleanup.HdfsCleanup
 -config <configFile>   The XML configuration file
 -d,--dryrun            Dry Run Mode
 -h,--help              Print the help message
 -k,--keytab <arg>      User keytab location
 -u,--user <arg>        Kerberos user principle (eg:
                        hdfs@GRID.LINKEDIIN.COM )
```
### How to Use
1. Create a XML configuration file
```
$ cat ~hdfscleanupconfig.xml
<properties>
    <settings>
    <dirPath>
<!-- The HDFS path to run cleanup. This is a mandatory field -->
	<path>/tmp</path>
<!-- The directory LookupLevel. This is a mandatory field. The default value is 1 -->
        <lookupLevel>1</lookupLevel>
<!-- The number of files to delete in a single batch. This is a mandatory field. The default value is 10 -->
        <delBatchsize>10</delBatchsize>
<!-- The default FILE retention in hours. This is a mandatory field-->
        <defaultFileRetention>
            <retention>72</retention>
        </defaultFileRetention>
<!-- The default Directory retention in hours. This is a mandatory field -->
        <defaultDirRetention>
            <retention>168</retention>
        </defaultDirRetention>
<!-- Retention for empty FILES in hours. This is a mandatory field -->
        <fileRetentionIfEmpty>
            <retention>24</retention>
        </fileRetentionIfEmpty>
<!-- Retention for empty Directories in hours. This is a mandatory field -->
        <dirRetentionIfEmpty>
            <retention>24</retention>
        </dirRetentionIfEmpty>
<!-- Regex to match Directories for deletion. This is an optional field. Doesn't support FILES match -->
        <regex>
            <pattern>^vold-build-and-push-[0-9].*</pattern>
            <retention>24</retention>
        </regex>
        <regex>
            <pattern>^crunch-[0-9].*</pattern>
            <retention>24</retention>
        </regex>
<!-- Specific files/directory matching patterns to exclude from deleting . This is an optional field-->
        <exclude>
           <pattern>^hive.*</pattern>
        </exclude>
        <exclude>
           <pattern>^test.*</pattern>
        </exclude>
    </dirPath>

    </settings>
</properties>
```

2. And run the command in DRY-RUN mode as
```
hadoop jar hdfscleanup-0.0.1-SNAPSHOT-job.jar -config ~/hdfscleanupconfig.xml -dryrun
```
3. If the cluster is Kerberized, use this command instead
```

hadoop jar hdfscleanup-0.0.1-SNAPSHOT.jar org.apache.tools.hdfscleanup.HdfsCleanup --config ~tmpcleanupconfig.xml --user user@GRID.LINKEDIN.COM --keytab /export/home/user/user.headless.keytab --dryrun
```

##Sample XML Config file to cleanup "/user/<username>/.staging

```
<properties>
  <settings>
    <dirPath>
<!-- The directory to cleanup -->
        <path>/usr/</path>
<!-- Directory look up level. Setting lookupLevel to 2 will look for files/directories under /user/<username>/.
     Setting it to 3 will look for files/directories further under /user/<username>/<dir>/ . The default value is 1 -->
        <lookupLevel>3</lookupLevel>
<!-- The default FILE retention in hours. This is a mandatory field-->
        <defaultFileRetention>
            <retention>168</retention>
        </defaultFileRetention>
<!-- The default Directory retention in hours. This is a mandatory field -->
        <defaultDirRetention>
            <retention>168</retention>
        </defaultDirRetention>
<!-- Retention for empty FILES in hours. This is a mandatory field -->
        <fileRetentionIfEmpty>
            <retention>168</retention>
        </fileRetentionIfEmpty>
<!-- Retention for empty Directories in hours. This is a mandatory field -->
        <dirRetentionIfEmpty>
            <retention>168</retention>
        </dirRetentionIfEmpty>
    </dirPath>

  </settings>
</properties>```