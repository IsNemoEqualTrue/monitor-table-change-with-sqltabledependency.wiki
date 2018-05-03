When model has properties with different name from table's column, we can use ModelToTableMapper<T> for mapping:

Assuming a database table as:
```SQL
CREATE TABLE [Customers] (
	[Id] [int] IDENTITY(1, 1) NOT NULL,
	[First Name] [varchar](50) NULL,
	[Last Name] [varchar](50) NULL)
```
Assuming a C# model as:
```C#
    public class Customer
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public string Surname { get; set; }
    }
```

In order to receive notifications containing record's values changed, inserted or deleted, the following code can be used:
```C#
var tableName = "Customers";

var mapper = new ModelToTableMapper<Customer>();
mapper.AddMapping(c => c.Name, "First Name");
mapper.AddMapping(c => c.Surname, "Last Name");

var tableDependency = new SqlTableDependency<Customer>(
    connectionString, 
    tableName: tableName, 
    mapper: mapper);

tableDependency.OnChanged += TableDependency_Changed;
tableDependency.Start();
```

This setting override Code First Data Annotations. 