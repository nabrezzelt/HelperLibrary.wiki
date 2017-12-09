# Create and select instance
To create a new connection instance to a MySQL-Database you have to call
`MySQLDatabaseManager.CreateInstance();`.
The method will create a new `MySQLDatabaseManager`-Instance.

If you want to add a second instance, you have to choose a other name e. g. `auth` and pass this as argument to `CreateInstance();`

# Connect to database
After the correct selection of the instance, it's required to set connection string before opening the connection.


### Example:
Create a first instance for default DB-Connection:
```CSharp
MySQLDatabaseManager.CreateInstance();
_dbManagerDefault = MySQLDatabaseManager.GetInstance();

_dbManagerDefault.SetConnectionString("localhost", "root", "moritz12", "test-default");
_dbManagerDefault.Connect();
_dbManagerDefault.SQLQueryExecuted += OnSQLQueryExecuted;
```

Create a second instance for Auth-DB-Connection:
```CSharp
MySQLDatabaseManager.CreateInstance("Auth");
_dbManagerAuth = MySQLDatabaseManager.GetInstance("Auth");

_dbManagerAuth.SetConnectionString("localhost", "root", "moritz12", "test-auth");
_dbManagerAuth.Connect();
_dbManagerAuth.SQLQueryExecuted += OnSQLQueryExecuted;
```
