In case our table has a name different from Model:
```SQL
CREATE SCHEMA [Transaction]
GO

CREATE TABLE [Transaction].[Items] (
    TransactionItemId uniqueidentifier NULL, 
    Description nvarchar(50) NOT NULL)
GO
```
We can use Code First Data Annotations to achieve mapping:
```SQL
    [Table("Items", Schema = "Transaction")]
    public class Item
    {
        public Guid TransactionItemId { get; set; }

        [Column("Description")]
        public string Desc { get; set; }
    }
```
In order to receive notifications containing record's values changed, inserted or deleted, the following code can be used:
```C#
    using(var tableDependency = new SqlTableDependency<Item>(_connectionString))
    {
        tableDependency.OnChanged += TableDependency_Changed;
        tableDependency.Start();

        Console.WriteLine("Waiting for receiving notifications...");
        Console.WriteLine("Press a key to stop");
        Console.ReadKey();
    }

    ...
    ...

    void TableDependency_Changed(object sender, RecordChangedEventArgs<Item> e)
    {
        if (e.ChangeType != ChangeType.None)
        {
            var changedEntity = e.Entity;
            Console.WriteLine("DML operation: " + e.ChangeType);
            Console.WriteLine("ID: " + changedEntity.TransactionItemId);
            Console.WriteLine("Description: " + changedEntity.Desc);
        }
    }
```
