# dateTimeConvert UDF

The dateTimeConvert udf can be used to convert and bucket a datetime value, from one format to another. This udf only works in group by queries as of now:<br><br>
`
select sum(metric) from table group by dateTimeConvert(...)
`
<br><br><br>
**Syntax**
<br>
The syntax of dateTimeConvert udf is as follows:<br><br>
`
dateTimeConvert(columnName, inputFormat, outputFormat, outputGranularity)
`
<br><br>
where,<br>
**columnName** - name of the column which you want to convert and bucket<br>
**inputFormat** - format of the column columnName<br>
**outputFormat** - format of the result desired after conversion<br>
**outputGranularity** - the granularity in which to bucket the result<br>
<br><br>
**Format** is expressed as follows:<br><br>
`
<time size>:<time unit>:<time format>:<pattern>
`
<br><br>
where,<br>
**time size** - size of the time unit eg: 1, 10<br>
**time unit** - eg: HOURS, DAYS<br>
**time format** - EPOCH or SIMPLE_DATE_FORMAT<br>
**pattern** - this is defined in case of time format = SIMPLE_DATE_FORMAT. eg: yyyyMMdd. A specific timezone can be passed using tz(timezone). eg: yyyyMMdd tz(IST).<br>
**timezone** - can be expressed as long form tz(Asia/Kolkata), or short form tz(IST) or in terms of GMT tz(GMT+0530). If no timezone is provided, the default is UTC. <br>
**It is recommended to use long form timezone, as short forms are ambiguous with daylight savings (eg: PDT works during daylight savings, and PST otherwise)**
<br><br>
**Granularity** is expressed as follows:<br><br>
`
<time size>:<time unit>
`
<br>
<br><br>
Some example usages of the dateTimeConvert udf are:<br>
1) To convert a time column "Date", which is in hoursSinceEpoch, to daysSinceEpoch, and bucket it to 1 day granularity:<br><br>
`
dateTimeConvert(Date, '1:HOURS:EPOCH', '1:DAYS:EPOCH', '1:DAYS')
`
<br><br>
2) To convert a time column "Date", which is in millisSinceEpoch, to millisSinceEpoch, and bucket it to 15 minutes granularity:<br><br>
`
dateTimeConvert(Date, '1:MILLISECONDS:EPOCH', '1:MILLISECONDS:EPOCH', '15:MINUTES')
`
<br><br>
3) To convert a time column "Date", which is in hoursSinceEpoch, to simple date format yyyyMdd, and bucket it to 1 days granularity:<br><br>
`
dateTimeConvert(Date, '1:HOURS:EPOCH', '1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd', '1:DAYS')
`
<br><br>
4) To convert a time column "Date", which is in millisSinceEpoch, to 5 minutesSinceEpoch, and bucket it to 5 minutes granularity:<br><br>
`
dateTimeConvert(Date, '1:MILLISECONDS:EPOCH', '5:MINUTES:EPOCH', '5:MINUTES')
`
<br><br>
5) To convert a time column "Date", which is in simple date format yyyy/MM/dd, to weeksSinceEpoch, and bucket it to 1 weeks granularity:<br><br>
`
dateTimeConvert(Date, '1:DAYS:SIMPLE_DATE_FORMAT:yyyy/MM/dd', '1:WEEKS:EPOCH', '1:WEEKS')
`
<br><br>The outputFormat can accept time units like WEEKS, MONTHS, YEARS along with java TimeUnit
<br><br>
6) To convert a time column "Date", which is in millisSinceEpoch, to simple date format yyyyMdd in timezone PST,:<br><br>
`
dateTimeConvert(Date, '1:MILLISECONDS:EPOCH', '1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd tz(America/Los_Angeles)', '1:DAYS')
`
<br><br>
6) To convert a time column "Date", which is in simple date format yyyyMMddHH in timezone IST, to hoursSinceEpoch , and bucket it to 1 days granularity:<br><br>
`
dateTimeConvert(Date, '1:HOURS:SIMPLE_DATE_FORMAT:yyyyMMddHH tz(IST)', '1:HOURS:EPOCH', '1:HOURS')
`
