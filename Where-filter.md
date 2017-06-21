Notification's filter condition based on record value can be achieve using the ways showed below.

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/hBwGTTfTs3g/0.jpg)](http://www.youtube.com/watch?v=hBwGTTfTs3g)

## Using SqlTableDependencyFilter
Let's assume a C# model as:
```C#
public class Category
{
        public int Id { get; set; }
        public string Code { get; set; }
        public decimal Price { get; set; }
}
```
Install NuGet package:

[![IMAGE ALT TEXT HERE](https://github.com/christiandelbianco/monitor-table-change-with-sqltabledependency/blob/master/NuGetPackageFilter.png)](https://www.nuget.org/packages/SqlTableDependencyFilter/)

After that, prepare your linq expression to filter data:
```C#
SqlTableDependency<Category> tableDependency = null;

Expression<Func<Category, bool>> filterExpression = p => p.Id == par1;

try
{
    tableDependency = new SqlTableDependency<Category>(
        ConnectionString, 
        filter: filterExpression);

    tableDependency.OnChanged += TableDependency_Changed;
    tableDependency.Start();

    Console.ReadKey();
}
finally
{
    tableDependency?.Dispose();
}
```

## Code your ITableDependencyFilter's implementation
Translate methos must return a valid T-SQL where condition.
```C#
public class CustomSqlTableDependencyFilter : ITableDependencyFilter
{
        private readonly int _id;

        public CustomSqlTableDependencyFilter(int id)
        {
            _id = id;
        }

        public string Translate()
        {
            return "[Id] = " + _id;
        }
}
```

Then assign your ITableDependencyFilter's implementation to SqlTableDependency's filter contructor property. The following code will produce a WHERE condition as Id >= 2 that will be added to the SqlTableDependency database table trigger:
```C#
SqlTableDependency<Category> tableDependency = null;

ITableDependencyFilter filterExpression = new CustomSqlTableDependencyFilter(2);

try
{
    tableDependency = new SqlTableDependency<Category>(
        ConnectionString, 
        filter: filterExpression);

    tableDependency.OnChanged += TableDependency_Changed;
    tableDependency.Start();

    Console.ReadKey();
}
finally
{
    tableDependency?.Dispose();
}
```
