# Standard job entries

The list of standard job entries here is the same as the one in [here](http://wiki.pentaho.com/display/EAI/Pentaho+Data+Integration+Job+Entries).

| Name                                  | Category        | ID                                  | Executable | Editable | Comments | 
|---------------------------------------|-----------------|-------------------------------------|------------|----------|----------| 
| Abort job                             | Utility         | ABORT                               |            |          |          | 
| Add filenames to result               | File management | ADD\_RESULT\_FILENAMES                |            |          |          | 
| Amazon EMR Job Executor               | Big Data        | EMRJobExecutorPlugin                |            |          |          | 
| Amazon Hive Job Executor              | Big Data        | HiveJobExecutorPlugin               |            |          |          | 
| BulkLoad from Mysql into file         | Bulk loading    | MYSQL\_BULK\_FILE                     |            |          |          | 
| BulkLoad into MSSQL                   | Bulk loading    | MSSQL\_BULK\_LOAD                     |            |          |          | 
| BulkLoad into Mysql                   | Bulk loading    | MYSQL\_BULK\_LOAD                     |            |          |          | 
| Check Db connections                  | Conditions      | CHECK\_DB\_CONNECTIONS                |            |          |          | 
| Check files locked                    | Conditions      | CHECK\_FILES\_LOCKED                  |            |          |          | 
| Check if a folder is empty            | Conditions      | FOLDER\_IS\_EMPTY                     |            |          |          | 
| Check if connected to repository      | Repository      | CONNECTED\_TO\_REPOSITORY             |            |          |          | 
| Check if XML file is well formed      | XML             | XML\_WELL\_FORMED                     |            |          |          | 
| Check webservice availability         | Conditions      | WEBSERVICE\_AVAILABLE                |            |          |          | 
| Checks if files exist                 | Conditions      | FILES\_EXIST                         |            |          |          | 
| Columns exist in a table              | Conditions      | COLUMNS\_EXIST                       |            |          |          | 
| Compare folders                       | File management | FOLDERS\_COMPARE                     |            |          |          | 
| Convert file between Windows and Unix | File management | DOS\_UNIX\_CONVERTER                  |            |          |          | 
| Copy Files                            | File management | COPY\_FILES                          |            |          |          | 
| Copy or Move result filenames         | File management | COPY\_MOVE\_RESULT\_FILENAMES          |            |          |          | 
| Create a folder                       | File management | CREATE\_FOLDER                       |            |          |          | 
| Create file                           | File management | CREATE\_FILE                         |            |          |          | 
| Decrypt files with PGP                | File encryption | PGP\_DECRYPT\_FILES                   |            |          |          | 
| Delete file                           | File management | DELETE\_FILE                         |            |          |          | 
| Delete filenames from result          | File management | DELETE\_RESULT\_FILENAMES             |            |          |          | 
| Delete files                          | File management | DELETE\_FILES                        |            |          |          | 
| Delete folders                        | File management | DELETE\_FOLDERS                      |            |          |          | 
| Display Msgbox Info                   | Utility         | MSGBOX\_INFO                         |            |          |          | 
| DTD Validator                         | XML             | DTD\_VALIDATOR                       |            |          |          | 
| Dummy                                 | General         | DUMMY (internal: SPECIAL)           | Y           | N/A         |          | 
| Encrypt files with PGP                | File encryption | PGP\_ENCRYPT\_FILES                   |            |          |          | 
| Evaluate files metrics                | Conditions      | EVAL\_FILES\_METRICS                  |            |          |          | 
| Evaluate rows number in a table       | Conditions      | EVAL\_TABLE\_CONTENT                  |            |          |          | 
| Example plugin                        | General         | DummyJob                            |            |          |          | 
| Export repository to XML file         | Repository      | EXPORT\_REPOSITORY                   |            |          |          | 
| File Compare                          | File management | FILE\_COMPARE                        |            |          |          | 
| File Exists                           | Conditions      | FILE\_EXISTS                         |            |          |          | 
| FTP Delete                            | File transfer   | FTP\_DELETE                          |            |          |          | 
| Get a file with FTP                   | File transfer   | FTP                                 |            |          |          | 
| Get a file with FTPS                  | File transfer   | FTPS\_GET                            |            |          |          | 
| Get a file with SFTP                  | File transfer   | SFTP                                |            |          |          | 
| Get mails (POP3/IMAP)                 | Mail            | GET\_POP                             |            |          |          | 
| Hadoop Copy Files                     | Big Data        |                                     |            |          |          | 
| Hadoop job executor                   | Big Data        | HadoopJobExecutorPlugin             |            |          |          | 
| HL7 MLLP Acknowledge                  | Utility         |                                     |            |          |          | 
| HL7 MLLP Input                        | Utility         |                                     |            |          |          | 
| HTTP                                  | File management | HTTP                                |            |          |          | 
| JavaScript                            | Scripting       | EVAL                                |            |          |          | 
| Job                                   | General         | JOB                                 |            |          |          | 
| Mail                                  | Mail            | MAIL                                |            |          |          | 
| Mail validator                        | Mail            | JobCategory.Category.Mail\_VALIDATOR |            |          |          | 
| Move Files                            | File management | MOVE\_FILES                          |            |          |          | 
| MS Access Bulk Load                   | Bulk loading    | MS\_ACCESS\_BULK\_LOAD                 |            |          |          | 
| Oozie Job Executor                    | Big Data        |                                     |            |          |          | 
| Palo Cube Create                      | Palo            | PALO\_CUBE\_CREATE                    |            |          |          | 
| Palo Cube Delete                      | Palo            | PALO\_CUBE\_DELETE                    |            |          |          | 
| Pentaho MapReduce                     | Big Data        | HadoopTransJobExecutorPlugin        |            |          |          | 
| Pig Script Executor                   | Big Data        | HadoopPigScriptExecutorPlugin       |            |          |          | 
| Ping a host                           | Utility         | PING                                |            |          |          | 
| Put a file with FTP                   | File transfer   | FTP\_PUT                             |            |          |          | 
| Process result filenames              | File management | COPY\_MOVE\_RESULT\_FILENAMES          |            |          |          | 
| Put a file with SFTP                  | File transfer   | SFTPPUT                             |            |          |          | 
| Send information using Syslog         | Utility         | SYSLOG                              |            |          |          | 
| Send Nagios passive check             | Utility         | SEND\_NAGIOS\_PASSIVE\_CHECK           |            |          |          | 
| Send SNMP trap                        | Utility         | SNMP\_TRAP                           |            |          |          | 
| Set variables                         | General         | SET\_VARIABLES                       |            |          |          | 
| Shell                                 | Scripting       | SHELL                               |            |          |          | 
| Simple evaluation                     | Conditions      | SIMPLE\_EVAL                         |            |          |          | 
| SQL                                   | Scripting       | SQL                                 |            |          |          | 
| Sqoop Export                          | Big Data        | SqoopExport                         |            |          |          | 
| Sqoop Import                          | Big Data        | SqoopImport                         |            |          |          | 
| SSH2 Get                              | Deprecated      | SSH2\_GET                            |            |          |          | 
| SSH2 Put                              | Deprecated      | SSH2\_PUT                            |            |          |          | 
| Start                                 | General         | START (internal: SPECIAL)           | Y           | Y         |          | 
| Start a PDI Cluster on YARN           | Big Data        | StartYarnKettleCluster              |            |          |          | 
| Stop a PDI Cluster on YARN            | Big Data        | StopYarnKettleCluster               |            |          |          | 
| Success                               | General         | SUCCESS                             | Y           | Y         |          | 
| Table exists                          | Conditions      | TABLE\_EXISTS                        |            |          |          | 
| Talend Job Execution                  | Utility         | TALEND\_JOB\_EXEC                     |            |          |          | 
| Telnet a file                         | File transfer   | TELNET                              |            |          |          | 
| Transformation                        | General         | TRANS                               |            |          |          | 
| Truncate tables                       | Utility         | TRUNCATE\_TABLES                     |            |          |          | 
| Unzip file                            | File management | UNZIP                               |            |          |          | 
| Upload files to FTPS                  | File transfer   | FTPS\_PUT                            |            |          |          | 
| Verify file signature with PGP        | File encryption | PGP\_VERIFY\_FILES                    |            |          |          | 
| Wait for                              | Conditions      | DELAY                               |            |          |          | 
| Wait for file                         | File management | WAIT\_FOR\_FILE                       |            |          |          | 
| Wait for SQL                          | Utility         | WAIT\_FOR\_SQL                        |            |          |          | 
| Write to file                         | File management | WRITE\_TO\_FILE                       |            |          |          | 
| Write To Log                          | Utility         | WRITE\_TO\_LOG                        |            |          |          | 
| XSD Validator                         | XML             | XSD\_VALIDATOR                       |            |          |          | 
| XSL Transformation                    | XML             | XSLT                                |            |          |          | 
| Zip file                              | File management | ZIP\_FILE                            |            |          |          | 
