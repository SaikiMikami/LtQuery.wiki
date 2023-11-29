LtQuery is a ORM focus on Easy-to-use and high performance. 

LtQuery does not accept the input of SQL which is a string.
Instead, give a tiny query object.

## How to Use

```csharp
class BlogService
{
    readonly ILtConnection _connection;
    public BlogService(ILtConnection connection)
    {
        _connection = connection;
    }

    // create query
    static readonly Query<Blog> _query = Lt.Query<Blog>()
        .Include(_ => _.Posts).Where(_ => _.UserId == Lt.Arg<int>("UserId"))
        .OrderByDescending(_ => _.Date).Take(20).ToImmutable();

    public IEnumerable<Blog> GetNewBlogs(int userId)
    {
        // execute query
        return _connection.Select(_query, new { UserId = userId });
    }
}
```

Write the parameter like `Lt.Arg<int>("UserId")` and pass it as an anonymous type when executing the query.
Query caching is easy; just store it in a field.
Since weak references are used internally, if it is not hold, deleted cache when running GC.

LtQuery requires entity configuration to be defined in advance like EF Core.

```csharp
class ModelConfiguration : IModelConfiguration
{
    public void Configure(IModelBuilder modelBuilder)
    {
        modelBuilder.Entity<User>(b =>
        {
            b.HasProperty(_ => _.Id, true);
            b.HasProperty(_ => _.Name);
            b.HasProperty(_ => _.Email);
        });
        modelBuilder.Entity<Blog>(b =>
        {
            b.HasProperty(_ => _.Id, true);
            b.HasProperty(_ => _.Title);
            b.HasReference(_ => _.UserId, _ => _.User, _ => _.Posts);
            b.HasProperty(_ => _.DateTime);
            b.HasProperty(_ => _.Content);
        });
        modelBuilder.Entity<Post>(b =>
        {
            b.HasProperty(_ => _.Id, true);
            b.HasReference(_ => _.BlogId, _ => _.Blog, _ => _.Posts);
            b.HasProperty(_ => _.DateTime);
            b.HasProperty(_ => _.Content);
        });
    }
}
```
In the current version, the order of call method must match the order of constructor arguments.

Next is the entity implementation.

```csharp
public class Blog
{
    public int Id { get; private set; }
    public string Title { get; private set; }
    public int UserId { get; private set; }
    public DateTime DateTime { get; private set; }
    public string Content { get; private set; }

    // navigations
    public User User { get; set; } = default!;
    public List<Post> Posts { get; } = new();

    public Blog(int id, string title, int categoryId, int userId, DateTime dateTime, string content)
    {
        Id = id;
        Title = title;
        CategoryId = categoryId;
        UserId = userId;
        DateTime = dateTime;
        Content = content;
    }
}
```
This method injects parameters in the constructor.

Next is setup.

```csharp
var collection = new ServiceCollection();
collection.AddLtQuerySqlServer(new ModelConfiguration(), _ => new SqlConnection(/*ConnectionString*/);
var provider = collection.BuildServiceProvider();

using(var scope = provider.CreateScope())
{
	// get ILtConnection
	var connection = scope.ServiceProvider.GetRequiredService<ILtConnection>();
    :
    :
}
```

Require a DI container(`Microsoft.Extensions.DependencyInjection`).
`ILtConnection` creates from a connection pool..


## Write

```csharp
class BlogService
{
    readonly ILtConnection _connection;
    public BlogService(ILtConnection connection)
    {
        _connection = connection;
    }

    // Patterns that not using UnitsOfWork
    public void AddBlog(Blog blog)
    {
        _connection.Add(blog); // execute immediately
    }

    // Patterns that using UnitsOfWork
    public void AddBlog2(Blog blog)
    {
        using (var unitOfWork = _connection.CreateUnitOfWork())
        {
            unitOfWork.Add(blog);

            unitOfWork.Commit();  // execute all at once
        }
    }
}
```
`_connection.Add()` executes the query immediately.
Use this if you want to manage transactions yourself.
`unitOfWork.Add()` is the standard way to write.
Executes all the queries accumulated during `unitOfWork.Commit()`.
Similar to EF Core, entities added with `Add()` are given an ID.

## Install

Case using SQL Server.

```powershell
dotnet add package LtQuery.SqlServer
```

Case using MySQL/MariaDB.

```powershell
dotnet add package LtQuery.MySql
```

Case using SQLite.

```powershell
dotnet add package LtQuery.Sqlite
```

## License

`LtQuery` is licensed under the [MIT License](LICENSE).