# Table of Contents
  * [About](#About)
  * [Command Line Options](#commandLineOptions)
  * [How to Use](#HowToUse)
  * [Sample XML Config file](#SampleXML)
  
## About
1. The hdfs-cleanup tool can be used to cleanup HDFS directories based on retentions.
2. The tool support both non-kerberized and kerberized ( security enabled ) HDFS clusters.
3. For kerberized HDFS clusters, a headless keytab is needed to run the tool.
4. Support regex/directory file match to override retention
5. Support exclude file/directory name matching to exclude certain files/directories from deletion.
6. By default, only the immediate files/directories under the specified HDFS PATH are looked for deletion. eg, if the hdfs path is configured as /tmp, the tool will list the immediate files/directories ( like /tmp/1, /tmp/2 etc) and delete based on retention.
7. Directory lookupLevel can be specified to delete files from child directories under the configured path ( Similar maxdepth in linux find command). Suppose you want to delete the files only under /tmp/<username/, you can specify the lookupLevel = 2. A common usage is to cleanup .staging directories under /user/<username> ( /user/<username>/.staging/).

## Command Line Options

