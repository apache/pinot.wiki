This document describes steps required for creating Pinot2_0 segments from standard formats like CSV/JSON.

## Step-by-step guide

1.  This process requires access to the pinot-admin tool.
    1.  This can be found within: _pinot-tools/target/pinot-tools-pkg/bin/pinot-admin.sh_  

2.  Data preparation:
    1.  Create a top level directory containing all the CSV/JSON files that need to be converted.
    2.  The file name extensions are expected to be the same as the format name (ie .csv, or .json), and are case insensitive.
    3.  Prepare a schema file describing the schema of the input data. This file needs to be in JSON format. An example is provided at the end of the article.
    4.  Specifically for CSV format, an optional csv config file can be provided (also in JSON format). The while is used to configure parameters like delimiter/header for CSV file etc.  
        A detailed description of this follows below.  

3.  Run the pinot-admin command to generate the segments. The command can be invoked as follows. Options within "[ ]" are optional. For -format, the default value is AVRO.

    <div class="code panel pdl" style="border-width: 1px;">

    <div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: java; gutter: false"><![CDATA[pinot-tools/target/pinot-tools-pkg/bin/pinot-admin.sh CreateSegment -dataDir &lt;input_data_dir&gt; [-format [CSV/JSON/AVRO]] [-recordReaderConfigFile &lt;csv_config_file&gt;] -resourceName &lt;resource_name&gt; -segmentName &lt;segment_name&gt; -schemaFile &lt;input_schema_file&gt; -outDir &lt;output_data_dir&gt; [-overwrite]]]></script></div>

    </div>

4.  CSV Reader config file: To configure various parameters for CSV a config file in JSON format can be provided. This file is optional, and when not provided, default values used for these parameters are described below.  

    1.  CsvFileFormat: Specifiy one of the following. Default is EXCEL.  

        1.  EXCEL
        2.  MYSQL
        3.  RFC4180
        4.  TDF
    2.  CsvHeader: If the input CSV file does not contain a header, it can be specified using this field. Note, if this is specified, then the input file is expected to not contain the header row, or else it will result in parse error. The columns in the header must be delimited by the same delimiter character as the rest of the CSV file.
    3.  CsvDelimiter: Use this to specify a delimiter character. The default value is ",".
    4.  CsvDateFormat: If there are columns that are in date format, and need to be converted into Epcoh (in milliSeconds), use this to specify the format. Default is "mm-dd-yyyy".
    5.  CsvDateColumns: If there are multiple date columns, use this to list those columns.

Below is a sample config file.
```
{
  "CsvFileFormat" : "EXCEL",
  "CsvHeader" : "col1,col2,col3,col4",
  "CsvDelimiter" : "\t",
  "CsvDateFormat" : "mm-dd-yy"
  "CsvDateColumns" : ["col1", "col2"]
}
```

5\. Sample JSON schema file:
```
{
  "fieldSpecMap" : {
    "SUPPKEY" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "SUPPKEY",
      "fieldType" : "DIMENSION",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : -2147483648
    },
    "SHIPMODE" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "SHIPMODE",
      "fieldType" : "DIMENSION",
      "dataType" : "STRING",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : "null"
    },
    "QUANTITY" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "QUANTITY",
      "fieldType" : "DIMENSION",
      "dataType" : "FLOAT",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : "-Infinity"
    },
    "COMMITDATE" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "COMMITDATE",
      "fieldType" : "DIMENSION",
      "dataType" : "LONG",
      "delimiter" : 0,
      "singleValueField" : true,
      "defaultNullValue" : "null"
    },
    "ORDERKEY" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "ORDERKEY",
      "fieldType" : "DIMENSION",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : -2147483648
    },
    "TAX" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "TAX",
      "fieldType" : "DIMENSION",
      "dataType" : "FLOAT",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : "-Infinity"
    },
    "DISCOUNT" : {
      "type" : "com.linkedin.pinot.common.data.DimensionFieldSpec",
      "name" : "DISCOUNT",
      "fieldType" : "DIMENSION",
      "dataType" : "FLOAT",
      "delimiter" : null,
      "singleValueField" : true,
      "defaultNullValue" : "-Infinity"
    }
  },
  "timeColumnName" : null,
  "dimensions" : [ "COMMENT", "COMMITDATE", "DISCOUNT", "EXTENDEDPRICE", "LINENUMBER", "LINESTATUS", "ORDERKEY", "PARTKEY", "QUANTITY", "RECEIPTDATE", "RETURNFLAG", "SHIPDATE", "SHIPINSTRUCT", "SHIPMODE", "SUPPKEY", "TAX" ],
  "metrics" : [ ],
  "schemaName" : null,
  "jsonschema" : null
}
```