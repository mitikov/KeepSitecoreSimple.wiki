### Agenda

![database_size](https://user-images.githubusercontent.com/14172414/30413128-e88a6fec-994e-11e7-9e86-5ebc1e8c2d12.jpg)

### Approach uno - SQL Server Management Studio report

[MSSQL Management studio](https://docs.microsoft.com/en-us/sql/ssms/sql-server-management-studio-ssms) ships with a set of well-crafted reports that are accessible via right-click on the database in 'Object Explorer'.

The one we'll use is called 'Disk Usage By Table' and provides the number of rows for each table in the database:

![locate_report](https://user-images.githubusercontent.com/14172414/30413541-4809f5bc-9951-11e7-8efb-da3152bc450b.png)

![disk_uage_by_table_report_looks_like](https://user-images.githubusercontent.com/14172414/30414424-27a804c6-9956-11e7-9724-24107c494826.png)

`Right click` -> `Export` command allows to save it in either Excel or PDF format - very handy.

You can refresh it to get the fresh data in one click.

### Approach dos - direct SQL query

The information about user tables is stored in a few system views:

* [sys.tables](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-tables-transact-sql) - stores table name, and internal table id
* [sys.partitions](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-partitions-transact-sql) - stores number of rows
* [sys.indexes](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) - glue to join all the needed data
* [sys.allocation_units](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-allocation-units-transact-sql) - information about information sizes.

[The resulting query](https://github.com/mitikov/KeepSitecoreSimple/files/1301894/Disk_Usage_by_table.txt) combines views and produces following output (red part - useful always, green part - useful once in a lifetime):

![custom_query_output](https://user-images.githubusercontent.com/14172414/30415042-cb1e6cf6-9958-11e7-852c-3d07bfa9a23f.png)

### Checking actual database files

SQL Server studio -> right-click on the database -> Properties -> Files shall show files metadata:

![database_files_size](https://user-images.githubusercontent.com/14172414/30415259-e26f261a-9959-11e7-9047-00bd725bcaf2.png)

## Database data and Transaction log

### Data files
Since file operations are expensive, and space allocation on file system is slow, database tries to expand by large chunks and tends not to return the non-used space. 

Removing large batch of data should not make your database file smaller unless [AutoShrink is on](https://thomaslarock.com/2009/03/when-to-use-auto-shrink/)

### Transaction log

[Transaction log](https://docs.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server) - stores history of data changes for various purposes (replication, rolling back).

The volume of information written to log depends on the [Recovery model](https://docs.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server) used.

## Conclusion

Database size is a combination of:
1. Actual data
1. Reserved space to improve the I/O operations
1. The transactional log - recent data changes; volume of data varies by [Recovery model](https://docs.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server)

Removing large volume of data will unlikely lead to shrinking of the database file.