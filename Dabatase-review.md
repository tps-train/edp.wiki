# Database review document

## MongoDB

### Mongo vs Postgres (RDBMS)

* Mongo
  * Document based storage
    * Key value pair storage
  * Also referred to as NoSQL, Large Data
  * Storage is dynamic
    * Can add or ignore columns without needing to change underlying structure
      ```
      { name: "Steve Shilling", age: 21 }
      { name: "Christine Thomson", age: 19, subject: "Gen AI and ML" }
      { Name: "Grace Dwyer" }
      ```
  * Case sensitive attribute/field names
  * Controlled by the Developer
  * Field names only need to be quoted if nested e.g. "people.hobbies"

### Command syntax and layout

  * Select a database in MongoDB?
    * use mydb
  * I want to find Christine in the data and the collection is called people.
    ```
    db.people.find( { name: "Christine Thomson" } )
    ```
  * Command syntax:
    * db.CollectionName.command( { document info to process } )
  * Other commands (CRUD)
    * What does CRUD mean?
      * Create - Read - Update - Delete
    * Read - find, findOne
    * Create - insertOne, insertMany
    * Update - updateOne, updateMany
    * Delete - deleteOne, deleteMany
  * ACID (RDBMS)
    * A = Atomicity
      * All actions must happen as one action
      * I have 3 tables that I need to insert into all 3 tables to ensure my transaction is valid (Transaction)
    * C = Consistency
      * Is the data that i'm view valid and relevant
      * Related to how you perform your transactions - how and what data do you allow them to see.
    * I = Isolation
      * Different locking mechanisms (lock table, lock a row/record, lock field/column)
    * D = Durability
      * Replication - and how our data is written to the database
    * Why do we use ACID
      * Database design

### Mongo layout and structure

* Database (RDBMS - Schema/Database)
  * Collections (RDBMS - Table)
    * Documents (RDBMS - Record/Row)
      * field/attribute/property (RDBMS - field/column)

## RDBMS

### Structure and layout

* Database Server (software that is running on a particular port)
  * Schema (also referred to as Database)
    * Tables (define the data to store, define the relationships)
      * Columns (names and data types and constraints assigned)

RDBMS (SQL) databases are much stricter than NoSQL database.

### Tables and RI



### DML/DDL

## Random stuff


## Node

### What is node

### Node versions

### Routes



### Code coverage