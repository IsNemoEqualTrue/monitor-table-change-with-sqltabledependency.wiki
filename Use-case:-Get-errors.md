In order to receive errors, add an handler for the OnError event:
```C#
var tableDependency = new SqlTableDependency<Product>(connectionString);
tableDependency.OnChanged += this.TableDependency_Changed;
tableDependency.OnError += this.TableDependency_OnError;
tableDependency.Start();
...
private void TableDependency_OnError(object sender, ErrorEventArgs e)
{
    throw e.Error;
}
```
The Error property in ErrorEventArgs contains the exception coming from TableDependency.