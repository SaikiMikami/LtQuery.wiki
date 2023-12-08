## Check SQL

```csharp
var sqlBuilder = _serviceProvider.GetRequiredService<ISqlBuilder>;

// create query
var query = Lt.Query<Blog>().OrderBy(_ => _.Id).Take(20).ToImmutable();

// get SQL
var sql = sqlBuilder.CreateSelectSql(query);
```
