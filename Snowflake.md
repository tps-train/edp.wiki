# What is Snowflake

Cloud based data warehouse/lake, which follows similarities to RDBMS.

Like Databricks, but a different storage and querying mechanism.

Snowflake follows RDBMS SQL DML CRUD commands;
- SELECT
- INSERT
- UPDATE
- DELETE

Snowflake also has schemas, which are the same as RDBMS schemas which is a grouping of tables, sometimes referred to as objects.

Like SQL RDBMS Snowflake has different table types;
- Permanent
  - Tables that store data that is essential to the system
- Temporary
  - Tables that need to be created ad-hoc to perform complex calculations or storing of derived data
  - Live for the connected session
- Transient
  - Like temporary but live until they are explicitly dropped
- External
  - Data copied in from another data source, but not part of the Snowflake storage

Snowflake has the ability to store scripts that it can run within the database.  In SQL RDBMS we call them Stored Procedures, in Snowflake they are written in JavaScript and called User Defined Functions (UDF).