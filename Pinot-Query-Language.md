# Similar to SQL
The Pinot Query Language (PQL) is very similar to standard SQL:
```sql
SELECT COUNT(*) FROM mytable
```

## PQL supports the following operations
### Aggregation
```sql
SELECT COUNT(*), MAX(foo), SUM(bar) FROM mytable
```
### Grouping on aggregation
```sql
SELECT MIN(foo), MAX(foo), SUM(foo), AVG(foo) FROM mytable
  GROUP BY bar, baz
  TOP 50
```
### Filtering
```sql
SELECT COUNT(*) FROM mytable
  WHERE foo = 'foo'
  AND bar BETWEEN 1 AND 20
  OR (baz < 42 AND quux IN ('hello', 'goodbye') AND quuux NOT IN (42, 69))
```
### Selection (projection)
```sql
SELECT * FROM mytable
  WHERE quux < 5
  LIMIT 50
```
### Ordering on selection
```sql
SELECT foo, bar FROM mytable
  WHERE baz > 20
  ORDER BY bar DESC
  LIMIT 100
```
### Pagination on selection
Note: results might not be consistent if column ordered by has same value in multiple rows.
```sql
SELECT foo, bar FROM mytable
  WHERE baz > 20
  ORDER BY bar DESC
  LIMIT 50, 100
```

# Differences with SQL

## `JOIN` is not supported
There's no `JOIN` in PQL.

## Grouping
### Use `TOP` instead of `LIMIT` for truncation
`LIMIT n` has no effect in grouping queries, should use `TOP n` instead. If no `TOP n` defined, PQL will use `TOP 10` as default truncation setting.
### No need to select the columns to group by with
The following two queries are both supported in PQL, where the non-aggregate columns are ignored.
```sql
SELECT MIN(foo), MAX(foo), SUM(foo), AVG(foo) FROM mytable
  GROUP BY bar, baz
  TOP 50
SELECT bar, baz, MIN(foo), MAX(foo), SUM(foo), AVG(foo) FROM mytable
  GROUP BY bar, baz
  TOP 50
```
### Always order by the aggregated value
The results will always order by the aggregated value itself.
### Results equivalent to grouping on each aggregation
The results for query:
```sql
SELECT MIN(foo), MAX(foo) FROM mytable
  GROUP BY bar
  TOP 50
```
will be the same as the combining results from the following queries:
```sql
SELECT MIN(foo) FROM mytable
  GROUP BY bar
  TOP 50
SELECT MAX(foo) FROM mytable
  GROUP BY bar
  TOP 50
```
where we don't put the results for the same group together.

# PQL Specification

## SELECT
The select statement is as follows
```sql
SELECT <outputColumn> (, outputColumn)*
  FROM <tableName>
  (WHERE ... | GROUP BY ... | ORDER BY ... | TOP ... | LIMIT ...)*
```
`outputColumn` can be `*` to project all columns, columns (`foo`, `bar`, `baz`) or aggregation functions (`MIN(foo)`, `MAX(bar)`, `AVG(baz)`).
### Supported aggregations on single-value columns
* `COUNT`
* `MIN`
* `MAX`
* `SUM`
* `AVG`
* `MINMAXRANGE`
* `DISTINCTCOUNT`
* `DISTINCTCOUNTHLL`
* `FASTHLL`
* `PERCENTILE[0-100]`: e.g. `PERCENTILE5`, `PERCENTILE50`, `PERCENTILE99`, etc.
* `PERCENTILEEST[0-100]`: e.g. `PERCENTILEEST5`, `PERCENTILEEST50`, `PERCENTILEEST99`, etc.
### Supported aggregations on multi-value columns
* `COUNTMV`
* `MINMV`
* `MAXMV`
* `SUMMV`
* `AVGMV`
* `MINMAXRANGEMV`
* `DISTINCTCOUNTMV`
* `DISTINCTCOUNTHLLMV`
* `FASTHLLMV`
* `PERCENTILE[0-100]MV`: e.g. `PERCENTILE5MV`, `PERCENTILE50MV`, `PERCENTILE99MV`, etc.
* `PERCENTILEEST[0-100]MV`: e.g. `PERCENTILEEST5MV`, `PERCENTILEEST50MV`, `PERCENTILEEST99MV`, etc.
### WHERE
Supported predicates are comparisons with a constant using the standard SQL operators (`=`, `<`, `<=`, `>`, `>=`, `<>`, '!=') , range comparisons using `BETWEEN` (`foo BETWEEN 42 AND 69`), set membership (`foo IN (1, 2, 4, 8)`) and exclusion (`foo NOT IN (1, 2, 4, 8)`).
### GROUP BY
The `GROUP BY` clause groups aggregation results by a list of columns.
### ORDER BY
The `ORDER BY` clause orders selection results by a list of columns. PQL supports ordering `DESC` or `ASC`.
### TOP
The `TOP n` clause causes the _n_ largest group results to be returned. If not specified, the top 10 groups are returned.
### LIMIT
The `LIMIT n` clause causes the selection results to contain at most _n_ results.
The `LIMIT a, b` clause paginate the selection results from the _a_ th results and return at most _b_ results.