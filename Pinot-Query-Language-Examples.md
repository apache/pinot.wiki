The Pinot Query Language is very similar to standard SQL:
```sql
SELECT COUNT(*) FROM mytable
```

Usual aggregation functions, grouping and ordering are supported:
```sql
SELECT MIN(foo), MAX(foo), SUM(foo), AVG(foo) FROM mytable GROUP BY bar, baz TOP 50
```

Filtering is as well:
```sql
SELECT COUNT(*) FROM mytable WHERE foo = '-1' AND bar BETWEEN 1 AND 20 OR 
(baz < 42 AND quux IN ('hello', 'goodbye') AND quuux NOT IN (42, 69))
```

Selection also works:
```sql
SELECT foo, bar WHERE quux < 5 ORDER BY foo LIMIT 50
```