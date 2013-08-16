### buildmonetdb

**builmonetdb** dump the database to one schema (properties tables) for MonetDB and write the data in two scripts: `commands.sql` and `commands2.sql`. These scripts must be executed in MonetDB. 

For example, you want to dump the database `dataDB` to monetdb schema. So, execute:

`buildmonetdb dataDB triples strings`

**Note:** *triples* and *strings* was generated with the `rdf3xdump` tool. The explanation of its use later.

### buildpostgresql

**buildpostgresql** dump the database to one schema (triples table) for PostgreSQL and write the data in three scripts: `commands.sql`, `facts.sql` and `strings.sql`. The script `commands.sql`, only this, must be executed in PostgreSQL. 

For example, you want to dump the database `dataDB` to postgres schema. So, execute:

`buildpostgresql dataDB triples strings schema_name`

Where *schema_name* is the name for a schema in postgres what you want.

**Note:** *triples* and *strings* was generated with the `rdf3xdump` tool. The explanation of its use later.

### *rdf3xdump*

With **rdf3xdump** you can dump the database in two raws files. 

For example, you want to dump the database `dataBD` in the files: `triples` and `strings`. So, you must to execute:

`rdf3xdump dataDB --raw > triples 2> strings`