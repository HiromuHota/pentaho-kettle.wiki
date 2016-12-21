# Standard steps
The list of standard steps here is the same as the one in [here](http://wiki.pentaho.com/display/EAI/Pentaho+Data+Integration+Steps).

| Name                                   | Category       | ID                               | Executable | Editable | Comments | 
|----------------------------------------|----------------|----------------------------------|------------|----------|----------| 
| Abort                                  | Flow           | Abort                            |            |          |          | 
| Add a checksum                         | Transform      | CheckSum                         | Y           | Y         |          | 
| Add constants                          | Transform      | Constant                         |            |          |          | 
| Add sequence                           | Transform      | Sequence                         |            |          |          | 
| Add value fields changing sequence     | Transform      | FieldsChangeSequence             |            |          |          | 
| Add XML                                | Transform      | AddXML                           |            |          |          | 
| Aggregate Rows                         | Deprecated     |                                  |            |          |          | 
| Analytic Query                         | Statistics     | AnalyticQuery                    |            |          |          | 
| Append streams                         | Flow           | Append                           |            |          |          | 
| ARFF Output                            | Data Mining    | Arff Output                      |            |          |          | 
| Automatic Documentation Output         | Output         | AutoDoc                          |            |          |          | 
| Avro input                             | Input          | AvroInput                        |            |          |          | 
| Block this step until steps finish     | Flow           | BlockUntilStepsFinish            |            |          |          | 
| Blocking Step                          | Flow           | BlockingStep                     |            |          |          | 
| Calculator                             | Transform      | Calculator                       |            |          |          | 
| Call DB Procedure                      | Lookup         | DBProc                           |            |          |          | 
| Call Endpoint                          | BA Server      | CallEndpointStep                 |            |          |          | 
| Change file encoding                   | Utility        | ChangeFileEncoding               |            |          |          | 
| Cassandra input                        | Big Data       | CassandraInput                   |            |          |          | 
| Cassandra output                       | Big Data       | CassandraOutput                  |            |          |          | 
| Check if a column exists               | Lookup         | ColumnExists                     |            |          |          | 
| Check if file is locked                | Lookup         | FileLocked                       |            |          |          | 
| Check if webservice is available       | Lookup         | WebServiceAvailable              |            |          |          | 
| Clone row                              | Utility        | CloneRow                         |            |          |          | 
| Closure Generator                      | Transform      | ClosureGenerator                 |            |          |          | 
| Combination lookup/update              | Data Warehouse | CombinationLookup                |            |          |          | 
| Concat Fields                          | Transform      | ConcatFields                     |            |          |          | 
| Copy rows to result                    | Job            | RowsToResult                     |            |          |          | 
| CouchDB Input                          | Big Data       | CouchDbInput                     |            |          |          | 
| Credit card validator                  | Validation     | CreditCardValidator              |            |          |          | 
| CSV file input                         | Input          | CsvInput                         |            |          |          | 
| Data Grid                              | Input          | DataGrid                         |            |          |          | 
| Data Validator                         | Validation     | Validator                        |            |          |          | 
| Database join                          | Lookup         | DBJoin                           |            |          |          | 
| Database lookup                        | Lookup         | DBLookup                         |            |          |          | 
| De-serialize from file                 | Input          | CubeInput                        |            |          |          | 
| Delay row                              | Utility        | Delay                            |            |          |          | 
| Delete                                 | Output         | Delete                           |            |          |          | 
| Detect empty stream                    | Flow           | DetectEmptyStream                |            |          |          | 
| Dimension lookup/update                | Data Warehouse | DimensionLookup                  |            |          |          | 
| Dummy (do nothing)                     | Flow           | Dummy                            |            |          |          | 
| Dynamic SQL row                        | Lookup         | DynamicSQLRow                    |            |          |          | 
| Edi to XML                             | Utility        | TypeExitEdi2XmlStep              |            |          |          | 
| ElasticSearch Bulk Insert              | Bulk loading   | ElasticSearchBulk                |            |          |          | 
| Email messages input                   | Input          | MailInput                        |            |          |          | 
| ESRI Shapefile Reader                  | Input          | ShapeFileReader                  |            |          |          | 
| ETL Metadata Injection                 | Flow           | MetaInject                       |            |          |          | 
| Example plugin                         | Deprecated     |                                  |            |          |          | 
| Execute a process                      | Utility        | ExecProcess                      |            |          |          | 
| Execute row SQL script                 | Scripting      | ExecSQLRow                       |            |          |          | 
| Execute SQL script                     | Scripting      | ExecSQL                          |            |          |          | 
| File exists                            | Lookup         | FileExists                       |            |          |          | 
| Filter Rows                            | Flow           | FilterRows                       |            |          |          | 
| Fixed file input                       | Input          | FixedInput                       |            |          |          | 
| Formula                                | Scripting      | Formula                          |            |          |          | 
| Fuzzy match                            | Lookup         | FuzzyMatch                       |            |          |          | 
| Generate random credit card numbers    | Input          | RandomCCNumberGenerator          | Y           | Y         |          | 
| Generate random value                  | Input          | RandomValue                      |            |          |          | 
| Generate Rows                          | Input          | RowGenerator                     | Y           | Y         |          | 
| Get data from XML                      | Input          | getXMLData                       |            |          |          | 
| Get File Names                         | Input          | GetFileNames                     |            |          |          | 
| Get files from result                  | Job            | FilesFromResult                  |            |          |          | 
| Get Files Rows Count                   | Input          | GetFilesRowsCount                |            |          |          | 
| Get ID from slave server               | Transform      | GetSlaveSequence                 |            |          |          | 
| Get previous row fields                | Deprecated     |                                  |            |          |          | 
| Get repository names                   | Input          | GetRepositoryNames               |            |          |          | 
| Get rows from result                   | Job            | RowsFromResult                   |            |          |          | 
| Get Session Variables                  | BA Server      | GetSessionVariableStep           |            |          |          | 
| Get SubFolder names                    | Input          | GetSubFolders                    |            |          |          | 
| Get System Info                        | Input          | SystemInfo                       |            |          |          | 
| Get table names                        | Input          | GetTableNames                    |            |          |          | 
| Get Variables                          | Job            | GetVariable                      |            |          |          | 
| Google Analytics                       | Input          | TypeExitGoogleAnalyticsInputStep |            |          |          | 
| Google Docs Input                      | Input          |                                  |            |          |          | 
| [Greenplum Bulk Loader]                | Bulk loading   | GPBulkLoader                     |            |          |          | 
| Greenplum Load                         | Bulk loading   | GPLoad                           |            |          |          | 
| Group by                               | Statistics     | GroupBy                          |            |          |          | 
| GZIP CSV Input                         | Input          | ParallelGzipCsvInput             |            |          |          | 
| Hadoop File Input                      | Big Data       | HadoopFileInputPlugin            |            |          |          | 
| Hadoop File Output                     | Big Data       | HadoopFileOutputPlugin           |            |          |          | 
| HBase input                            | Big Data       | HbaseInput                       |            |          |          | 
| HBase output                           | Big Data       | HbaseOutput                      |            |          |          | 
| HBase Row Decoder                      | Big Data       | HBaseRowDecoder                  |            |          |          | 
| HL7 Input                              | Input          | HL7Input                         |            |          |          | 
| HTTP client                            | Lookup         | HTTP                             |            |          |          | 
| HTTP Post                              | Lookup         | HTTPPOST                         |            |          |          | 
| IBM Websphere MQ Consumer              | Input          | MQInput                          |            |          |          | 
| IBM Websphere MQ Producer              | Output         | MQOutput                         |            |          |          | 
| Identify last row in a stream          | Flow           | DetectLastRow                    |            |          |          | 
| If field value is null                 | Utility        | IfNull                           |            |          |          | 
| Infobright Loader                      | Bulk loading   | InfobrightOutput                 |            |          |          | 
| Ingres VectorWise Bulk Loader          | Bulk loading   | VectorWiseBulkLoader             |            |          |          | 
| Injector                               | Inline         | Injector                         |            |          |          | 
| Insert / Update                        | Output         | InsertUpdate                     |            |          |          | 
| Java Filter                            | Flow           | JavaFilter                       |            |          |          | 
| JMS Consumer                           | Input          | JmsInput                         |            |          |          | 
| JMS Producer                           | Output         | JmsOutput                        |            |          |          | 
| ?Job Executor                          | Flow           | JobExecutor                      |            |          |          | 
| Join Rows (cartesian product)          | Joins          | JoinRows                         |            |          |          | 
| JSON Input                             | Input          | JsonInput                        |            |          |          | 
| JSON output                            | Output         | JsonOutput                       |            |          |          | 
| Knowledge Flow                         | Data Mining    | KF                               |            |          |          | 
| LDAP Input                             | Input          | LDAPInput                        |            |          |          | 
| LDAP Output                            | Output         | LDAPOutput                       |            |          |          | 
| LDIF Input                             | Input          | LDIFInput                        |            |          |          | 
| Load file content in memory            | Input          | LoadFileInput                    |            |          |          | 
| LucidDB Bulk Loader                    | Deprecated     |                                  |            |          |          | 
| LucidDB Streaming Loader               | Bulk loading   | LucidDBStreamingLoader           |            |          |          | 
| Mail                                   | Utility        | Mail                             |            |          |          | 
| Mail Validator                         | Validation     | MailValidator                    |            |          |          | 
| Mapping (sub-transformation)           | Mapping        | Mapping                          |            |          |          | 
| Mapping input specification            | Mapping        | MappingInput                     |            |          |          | 
| Mapping output specification           | Mapping        | MappingOutput                    |            |          |          | 
| MapReduce Input                        | Big Data       | HadoopEnterPlugin                |            |          |          | 
| MapReduce Output                       | Big Data       | HadoopExitPlugin                 |            |          |          | 
| MaxMind GeoIP Lookup                   | Lookup         | MaxMindGeoIPLookup               |            |          |          | 
| Memory Group by                        | Statistics     | MemoryGroupBy                    |            |          |          | 
| Merge Join                             | Joins          | MergeJoin                        |            |          |          | 
| Merge Rows (diff)                      | Joins          | MergeRows                        |            |          |          | 
| Metadata structure of stream           | Utility        | StepMetastructure                |            |          |          | 
| Microsoft Access Input                 | Input          | AccessInput                      |            |          |          | 
| Microsoft Access Output                | Output         | AccessOutput                     |            |          |          | 
| Microsoft Excel Input                  | Input          | ExcelInput                       |            |          |          | 
| Microsoft Excel Output                 | Output         | ExcelOutput                      |            |          |          | 
| Microsoft Excel Writer                 | Output         | TypeExitExcelWriterStep          |            |          |          | 
| Modified Java Script Value             | Scripting      | ScriptValueMod                   |            |          |          | 
| Mondrian Input                         | Input          | MondrianInput                    |            |          |          | 
| MonetDB Agile Mart                     | Agile          |                                  |            |          |          | 
| MonetDB Bulk Loader                    | Bulk loading   | MonetDBBulkLoader                |            |          |          | 
| MongoDB Input                          | Big Data       | MongoDbInput                     |            |          |          | 
| MongoDB Output                         | Big Data       | MongoDbOutput                    |            |          |          | 
| Multiway Merge Join                    | Joins          | MultiwayMergeJoin                |            |          |          | 
| MySQL Bulk Loader                      | Bulk loading   | MySQLBulkLoader                  |            |          |          | 
| Null if...                             | Utility        | NullIf                           |            |          |          | 
| Number range                           | Transform      | NumberRange                      |            |          |          | 
| OLAP Input                             | Input          | OlapInput                        |            |          |          | 
| OpenERP Object Delete                  | Delete         | OpenERPObjectDelete              |            |          |          | 
| OpenERP Object Input                   | Input          | OpenERPObjectInput               |            |          |          | 
| OpenERP Object Output                  | Output         | OpenERPObjectOutputImport        |            |          |          | 
| Oracle Bulk Loader                     | Bulk loading   | OraBulkLoader                    |            |          |          | 
| Output steps metrics                   | Statistics     | StepsMetrics                     |            |          |          | 
| Palo Cell Input                        | Input          | PaloCellInput                    |            |          |          | 
| Palo Cell Output                       | Output         | PaloCellOutput                   |            |          |          | 
| Palo Dimension Input                   | Input          | PaloDimInput                     |            |          |          | 
| Palo Dimension Output                  | Output         | PaloDimOutput                    |            |          |          | 
| Pentaho Reporting Output               | Output         | PentahoReportingOutput           |            |          |          | 
| PostgreSQL Bulk Loader                 | Bulk loading   | PGBulkLoader                     |            |          |          | 
| Prioritize streams                     | Flow           | PrioritizeStreams                |            |          |          | 
| Process files                          | Utility        | ProcessFiles                     |            |          |          | 
| Properties Output                      | Output         | PropertyOutput                   |            |          |          | 
| Property Input                         | Input          | PropertyInput                    |            |          |          | 
| R script executor                      | Statistics     | RScriptExecutor                  |            |          |          | 
| Regex Evaluation                       | Scripting      | RegexEval                        |            |          |          | 
| Replace in string                      | Transform      | ReplaceString                    |            |          |          | 
| Reservoir Sampling                     | Statistics     | ReservoirSampling                |            |          |          | 
| REST Client                            | Lookup         | Rest                             |            |          |          | 
| Row denormaliser                       | Transform      | Denormaliser                     |            |          |          | 
| Row flattener                          | Transform      | Flattener                        |            |          |          | 
| Row Normaliser                         | Transform      | Normaliser                       |            |          |          | 
| RSS Input                              | Input          | RssInput                         |            |          |          | 
| RSS Output                             | Output         | RssOutput                        |            |          |          | 
| Rule Executor                          | Scripting      | RuleExecutor                     |            |          |          | 
| Rule Accumulator                       | Scripting      | RuleAccumulator                  |            |          |          | 
| Run SSH commands                       | Utility        | SSH                              |            |          |          | 
| S3 CSV Input                           | Input          | S3CSVINPUT                       |            |          |          | 
| S3 File Output                         | Output         | S3FileOutputPlugin               |            |          |          | 
| SAP HANA Bulk Loader                   | Bulk loading   | HanaBulkLoader                   |            |          |          | 
| Salesforce Delete                      | Output         | SalesforceDelete                 |            |          |          | 
| Salesforce Input                       | Input          | SalesforceInput                  |            |          |          | 
| Salesforce Insert                      | Output         | SalesforceInsert                 |            |          |          | 
| Salesforce Update                      | Output         | SalesforceUpdate                 |            |          |          | 
| Salesforce Upsert                      | Output         | SalesforceUpsert                 |            |          |          | 
| Sample rows                            | Statistics     | SampleRows                       |            |          |          | 
| SAP Input                              | Input          | SapInput                         |            |          |          | 
| SAS Input                              | Input          | SASInput                         |            |          |          | 
| Script                                 | Experimental   |                                  |            |          |          | 
| Secret key generator                   | Cryptography   | SecretKeyGenerator               |            |          |          | 
| Select values                          | Transform      | SelectValues                     | Y           | Y         |          | 
| Send message to Syslog                 | Utility        | SyslogMessage                    |            |          |          | 
| Serialize to file                      | Output         | CubeOutput                       |            |          |          | 
| Set field value                        | Transform      | SetValueField                    |            |          |          | 
| Set field value to a constant          | Transform      | SetValueConstant                 |            |          |          | 
| Set files in result                    | Job            | FilesToResult                    |            |          |          | 
| Set Session Variables                  | BA Server      | SetSessionVariableStep           |            |          |          | 
| Set Variables                          | Job            | SetVariable                      |            |          |          | 
| SFTP Put                               | Experimental   |                                  |            |          |          | 
| Simple Mapping                         | Mapping        | SimpleMapping                    |            |          |          | 
| Single Threader                        | Flow           | SingleThreader                   |            |          |          | 
| Socket reader                          | Inline         | SocketReader                     |            |          |          | 
| Socket writer                          | Inline         | SocketWriter                     |            |          |          | 
| Sort rows                              | Transform      | SortRows                         |            |          |          | 
| Sorted Merge                           | Joins          | SortedMerge                      |            |          |          | 
| Split field to rows                    | Transform      | SplitFieldToRows3                |            |          |          | 
| Split Fields                           | Transform      | FieldSplitter                    |            |          |          | 
| Splunk Input                           | Transform      | SplunkInput                      |            |          |          | 
| Splunk Output                          | Transform      | SplunkOutput                     |            |          |          | 
| SQL File Output                        | Output         | SQLFileOutput                    |            |          |          | 
| Stream lookup                          | Lookup         | StreamLookup                     |            |          |          | 
| SSTable Output                         | Big Data       | SSTableOutput                    |            |          |          | 
| Streaming XML Input                    | Deprecated     |                                  |            |          |          | 
| String operations                      | Transform      | StringOperations                 | Y           | Y         |          | 
| Strings cut                            | Transform      | StringCut                        |            |          |          | 
| Switch / Case                          | Flow           | SwitchCase                       |            |          |          | 
| Symmetric Cryptography                 | Cryptography   | SymmetricCryptoTrans             |            |          |          | 
| Synchronize after merge                | Output         | SynchronizeAfterMerge            |            |          |          | 
| Table Agile Mart                       | Agile          |                                  |            |          |          | 
| Table Compare                          | Utility        | TableCompare                     |            |          |          | 
| Table exists                           | Lookup         | TableExists                      |            |          |          | 
| Table input                            | Input          | TableInput                       | Y           | Y         | Tested with MySQL         | 
| Table output                           | Output         | TableOutput                      |            |          |          | 
| Teradata Fastload Bulk Loader          | Bulk loading   | TeraFast                         |            |          |          | 
| Teradata TPT Insert Upsert Bulk Loader | Bulk loading   | TeraDataBulkLoader               |            |          |          | 
| Text file input                        | Input          | TextFileInput                    |            |          |          | 
| Text file output                       | Output         | TextFileOutput                   |            |          |          | 
| Transformation Executor                | Flow           |                                  |            |          |          | 
| Unique rows                            | Transform      | Unique                           |            |          |          | 
| Unique rows (HashSet)                  | Transform      | UniqueRowsByHashSet              |            |          |          | 
| Univariate Statistics                  | Statistics     | UnivariateStats                  |            |          |          | 
| Update                                 | Output         | Update                           |            |          |          | 
| User Defined Java Class                | Scripting      | UserDefinedJavaClass             |            |          |          | 
| User Defined Java Expression           | Scripting      | Janino                           |            |          |          | 
| Value Mapper                           | Transform      | ValueMapper                      |            |          |          | 
| Vertica Bulk Loader                    | Bulk loading   | VerticaBulkLoader                |            |          |          | 
| Web services lookup                    | Lookup         | WebServiceLookup                 |            |          |          | 
| Knowledge Flow                         | Data Mining    | KF                               |            |          |          | 
| Write to log                           | Utility        | WriteToLog                       |            |          |          | 
| XBase input                            | Input          | XBaseInput                       |            |          |          | 
| XML Input Stream (StAX)                | Input          | XMLInputStream                   |            |          |          | 
| XML Input                              | Deprecated     |                                  |            |          |          | 
| XML Join                               | Joins          | XMLJoin                          |            |          |          | 
| XML Output                             | Output         | XMLOutput                        |            |          |          | 
| XSD Validator                          | Validation     | XSDValidator                     |            |          |          | 
| XSL Transformation                     | Transform      | XSLT                             |            |          |          | 
| Yaml Input                             | Input          | YamlInput                        |            |          |          | 
| Zip File                               | Utility        | ZipFile                          |            |          |          | 

# Non-standard steps

Non-standard steps include, but not limited to, those in the marketplace.

| Name                                   | Category       | ID                               | Executable | Editable | Comments | 
|----------------------------------------|----------------|----------------------------------|------------|----------|----------| 
| MQTT Subscriber                                  | Input           | MQTTSubscriberMeta                            | Y           | Y         |          | 
| MQTT Publisher                                  | Output           | MQTTPublisherMeta                            | Y           | Y         |          | 