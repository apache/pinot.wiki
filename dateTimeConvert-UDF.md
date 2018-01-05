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
### Usages<br>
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
<br><br>
### Examples in action<br>
1) Convert epoch millis 1505898000000L (20170920T02:05:00 PDT) to epoch millis, with 15 minutes buckets, resulting in 1505898000000L (20170920T02:00:00 PDT)<br>
`
(1505898300000L, "1:MILLISECONDS:EPOCH", "1:MILLISECONDS:EPOCH", "15:MINUTES") = 1505898000000L
`
<br><br>
2) Convert epoch millis 1505902560000L (20170920T03:16:00 PDT) to epoch hours, , resulting in 418306L (20170920T03:00:00)<br>
`
(1505902560000L, "1:MILLISECONDS:EPOCH", "1:HOURS:EPOCH", "1:HOURS") = 418306L
`
<br><br>
3) Convert epoch 5 minutes 5019661L (20170920T02:05:00 PDT) to epoch millis, with 1 hour buckets, resulting in 1505898000000L (20170920T02:00:00 PDT)<br>
`
(5019661L, "5:MINUTES:EPOCH", "1:MILLISECONDS:EPOCH", "1:HOURS") = 1505898000000L
`
<br><br>
4) Convert epoch millis 1505898000000L (20170920T02:00:00 PDT) to epoch weeks, resulting in 2489L <br>
`
(1505898000000L, "1:MILLISECONDS:EPOCH", "1:WEEKS:EPOCH", "1:MILLISECONDS") = 2489L
`
<br><br>
5) Convert epoch millis 1505962800000L (20170920T20:00:00 PDT) to sdf yyyyMMdd, resulting in 20170921L (UTC timezone by default)<br>
`
(1505962800000L, "1:MILLISECONDS:EPOCH", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd", "1:DAYS") = 20170921L
`
<br><br>
6) Convert epoch millis 1505898000000L (20170920T02:00:00 PDT) to sdf yyyyMMdd in timezone America/Los_Angeles, resulting in 20170920<br>
`
(1505898000000L, "1:MILLISECONDS:EPOCH", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd tz(America/Los_Angeles)", "1:DAYS") = 20170920
`
<br><br>
7) Convert epoch millis 1505898000000L (20170920T02:00:00 PDT) to sdf yyyyMMddHh in timezone America/New_York, resulting in 2017092005<br>
`
(1505898000000L, "1:MILLISECONDS:EPOCH", "1:HOURS:SIMPLE_DATE_FORMAT:yyyyMMddHH tz(America/New_York)", "1:HOURS") = 2017092005
`
<br><br>
8) Convert sdf 20170920L (yyyyMMdd) to epoch millis, resulting in 1505865600000L (20190920 00:00 UTC)<br>
`
(20170920L, "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd", "1:MILLISECONDS:EPOCH", "1:DAYS") = 1505865600000L
`
<br><br>
9) Convert sdf 2017092013L (yyyyMMddHH East Coast US timezone) to epoch millis, resulting in 1505926800000L (20170920T13:00:00 Eastern)<br>
`
(2017092013L, "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMddHH tz(America/New_York)", "1:MILLISECONDS:EPOCH", "1:HOURS") = 1505926800000L 
`
<br><br>
10) Convert "2017092004 Asia/Kolkata" sdf yyyyMMddHH ZZZ to epoch millis, resulting in 1505858400000L (20170919T22:00:00 UTC)<br>
`
("2017092004 Asia/Kolkata", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMddHH ZZZ", "1:MILLISECONDS:EPOCH", "1:HOURS") = 1505858400000L
`
<br><br>
11) Convert "8/7/2017 1:00:00 AM" (sdf 'M/d/yyyy h:mm:ss a') to sdf yyyyMMdd, resulting in 20170807<br>
`
("8/7/2017 1:00:00 AM", "1:DAYS:SIMPLE_DATE_FORMAT:M/d/yyyy h:mm:ss a", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd", "1:MILLISECONDS") = 20170807 
`
<br><br>
12) Convert "20170920 America/New_York" (sdf yyyyMMddHH ZZZ) to sdf yyyyMMdd tz(America/Chicago), resulting in 20170919<br>
`
("20170920 America/New_York", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd ZZZ", "1:DAYS:SIMPLE_DATE_FORMAT:yyyyMMdd tz(America/Chicago)") = 20170919
`
<br><br>