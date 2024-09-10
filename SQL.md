Certainly! Here’s an updated version of the documentation incorporating how a user can use the `MSSQL` class as part of the `flowbyte` package.

---

# MSSQL Database Handler Documentation

This documentation provides an overview of the `MSSQL` class within the `flowbyte` package. This class is used for interacting with Microsoft SQL Server databases and is designed to facilitate common database operations such as connecting, querying, and updating data.

## Table of Contents

- [Class Definitions](#class-definitions)
- [Methods](#methods)
  - [Initialization](#initialization)
  - [Database Management](#database-management)
  - [Connection Management](#connection-management)
  - [Data Operations](#data-operations)
  - [Updating Data](#updating-data)
  - [Updating from Table](#updating-from-table)
- [Usage with Flowbyte](#usage-with-flowbyte)
- [Dependencies](#dependencies)

## Class Definitions

### `SQL`

**Base class** for SQL connections.

#### Attributes

- `host` (str): Hostname of the SQL server.
- `database` (str, optional): Name of the database.
- `username` (str): Username for authentication.
- `password` (str): Password for authentication.
- `save_progress` (bool): Flag to indicate if progress should be saved.

### `MSSQL(SQL)`

**Subclass** of `SQL` that specifically handles Microsoft SQL Server.

#### Attributes

- `driver` (str): ODBC driver to use for the connection.
- `connection_type` (str): Type of connection, either "pyodbc" or "sqlalchemy".
- `connection` (object, optional): The connection object.

## Methods

### Initialization

#### `__init__(self, connection_type, host, database, username, password, driver, save_progress=False)`

Initializes the `MSSQL` class with connection details.

**Parameters:**

- `connection_type` (str): Type of connection ("pyodbc" or "sqlalchemy").
- `host` (str): Hostname of the SQL server.
- `database` (str): Name of the database.
- `username` (str): Username for authentication.
- `password` (str): Password for authentication.
- `driver` (str): ODBC driver to use.
- `save_progress` (bool, optional): Flag to indicate if progress should be saved.

### Database Management

#### `create_database(self)`

Creates a new database.

**Remarks:**

- Ensure the `connection` attribute is valid and connected before calling this method.

#### `schema_exists(self, schema_name)`

Checks if a schema exists in the database.

**Parameters:**

- `schema_name` (str): The name of the schema to check.

**Returns:**

- `bool`: `True` if schema exists, `False` otherwise.

#### `create_schema(self, schema_name)`

Creates a new schema in the database.

**Parameters:**

- `schema_name` (str): The name of the schema to create.

### Connection Management

#### `connect(self)`

Establishes a connection to the database using provided credentials.

**Remarks:**

- Depending on `connection_type`, it uses either `pyodbc` or `sqlalchemy` to establish the connection.

#### `disconnect(self)`

Closes the connection to the database.

### Data Operations

#### `get_data(self, query, chunksize=10000, category_columns=None, bool_columns=None, float_columns=None, progress_callback=None, task=None, flowbyte_sql=None, *args, **kwargs)`

Fetches data from the database in chunks and converts specified columns to different data types.

**Parameters:**

- `query` (str): SQL query to execute.
- `chunksize` (int, optional): Number of rows per chunk (default: 10000).
- `category_columns` (list, optional): List of columns to convert to category dtype.
- `bool_columns` (list, optional): List of columns to convert to boolean dtype.
- `float_columns` (list, optional): List of columns to convert to float dtype.
- `progress_callback` (function, optional): Function to call for reporting progress.
- `task` (TaskModel, optional): Task model object for tracking progress.
- `flowbyte_sql` (optional): Additional argument for saving progress.

**Returns:**

- `DataFrame`: Concatenated pandas DataFrame with fetched data.

#### `insert_data(self, schema: str, table_name: str, insert_records: pd.DataFrame, chunksize=10000)`

Inserts data into a specified table.

**Parameters:**

- `schema` (str): Schema name.
- `table_name` (str): Table name.
- `insert_records` (pd.DataFrame): DataFrame containing data to insert.
- `chunksize` (int, optional): Number of rows per chunk (default: 10000).

### Updating Data

#### `update_data(self, schema_name, table_name, update_records, keys)`

Updates records in a specified table based on provided keys.

**Parameters:**

- `schema_name` (str): Schema name of the table.
- `table_name` (str): Table name to update.
- `update_records` (list of dict): Records to update.
- `keys` (list of str): Keys to identify records for update.

**Remarks:**

- Updates records in batches to handle large datasets efficiently.

#### `update_from_table(self, df, target_table, source_table, key_columns)`

Updates records in a target table from a source table based on provided keys.

**Parameters:**

- `df` (pd.DataFrame): DataFrame containing data for updating.
- `target_table` (str): Target table name.
- `source_table` (str): Source table name.
- `key_columns` (list of str): Columns used as keys for updating records.

**Remarks:**

- Assumes column names in the DataFrame match those in the target and source tables.

## Usage with Flowbyte

To use the `MSSQL` class as part of the `flowbyte` package, follow these steps:

1. **Install the `flowbyte` package** if you haven't already. You can typically do this via pip:
   ```bash
   pip install flowbyte
   ```

2. **Import the `MSSQL` class from the `flowbyte` package**:
   ```python
   from flowbyte import sql
   ```

3. **Create an instance of the `MSSQL` class** with your database connection details:
   ```python
   mssql_connection = sql.MSSQL(
       connection_type="sqlalchemy",
       host="your_host",
       database="your_database",
       username="your_username",
       password="your_password",
       driver="your_odbc_driver"
   )
   ```

4. **Connect to the database**:
   ```python
   mssql_connection.connect()
   ```

5. **Perform database operations**. For example, to fetch data:
   ```python
   df = mssql_connection.get_data(
       query="SELECT * FROM your_table",
       chunksize=5000,
       category_columns=["category_column"],
       bool_columns=["boolean_column"],
       float_columns=["float_column"]
   )
   ```

6. **Insert data into a table**:
   ```python
   mssql_connection.insert_data(
       schema="your_schema",
       table_name="your_table",
       insert_records=df
   )
   ```

7. **Update records**:
   ```python
   mssql_connection.update_data(
       schema_name="your_schema",
       table_name="your_table",
       update_records=[{"id": 1, "value": "new_value"}],
       keys=["id"]
   )
   ```

8. **Disconnect from the database**:
   ```python
   mssql_connection.disconnect()
   ```

## Dependencies

- **`pyodbc`**: Required for ODBC connections.
- **`sqlalchemy`**: Required for SQLAlchemy connections.
- **`pyarrow`**: Required for handling Apache Arrow data.
- **`pandas`**: Required for DataFrame operations.
- **`numpy`**: Required for numerical operations.
- **`datetime`**: Required for date and time operations.

Ensure these libraries are installed in your environment to utilize the `MSSQL` class effectively.

---

This updated documentation provides a comprehensive guide on how to integrate the `MSSQL` class with the `flowbyte` package and perform various database operations.