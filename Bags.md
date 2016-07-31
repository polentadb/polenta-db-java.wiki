A bag is a set of rows without primary key. It's not possible to delete data from a bag, only insert to and select from.

### Creating a bag

`CREATE BAG [BAG_NAME] ([FIELD_NAME FIELD_TYPE], [<FIELD_NAME FIELD_TYPE>], ...)`

Supported field types: STRING, INTEGER, DATE (FORMAT: MM/dd/yyyy), DOUBLE

At least one filed must be defined on a `CREATE BAG` statement.

Examples:

`CREATE BAG COMPANY (NAME STRING)`

`CREATE BAG POSITION (NAME STRING, SALARY DOUBLE)`

`CREATE BAG EMPLOYEE (ID INTEGER, NAME STRING, BIRTH DATE)`

### Inserting data into a bag

`INSERT INTO [BAG_NAME] ([FIELD_NAME], [<FIELD_NAME>], ...) VALUES ([VALUE], [<VALUE>], ...)`

### Selecting data from a bag

`SELECT [FIELD_NAME], [<FIELD_NAME>], ... FROM [BAG_NAME] <WHERE [FIELD_NAME = VALUE]> <ORDER BY [FIELD_NAME] ASC|DESC>`

Field names must be defined on select, "*" is not supported. WHERE and ORDER BY supports only one field.

### Selecting data from a bag

`DROP [BAG_NAME]`