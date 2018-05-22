It is possible specify for which type of data manipulation operation (INSERT, UPDATE, DELETE) we want receive a notification.

Specify in constructor a DmlTriggerType enum value:
```C#
var tableDependency = new SqlTableDependency<Customer>(
    ConnectionString,
    tableName: TableName,
    notifyOn: DmlTriggerType.Insert);
```
In this example, we will get a notification **only** in case of INSERT.