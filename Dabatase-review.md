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

Make me a table that has the fields name, age and subject.

```
CREATE TABLE students (
  name VARCHAR(250) NOT NULL,
  age INTEGER,
  subject VARCHAR(250)
);
```

How would I prevent duplicate names in the above table definition?

```
CREATE TABLE students (
  name VARCHAR(250) NOT NULL PRIMARY KEY,
  age INTEGER,
  subject VARCHAR(250)
);
```

```
CREATE TABLE students (
  name VARCHAR(250) NOT NULL,
  age INTEGER,
  subject VARCHAR(250),
  PRIMARY KEY(name)
);
```

What's the difference between varchar and char?
varchar = Variable character length
char = fixed character length

Primary keys are normally associated to the item that is most likely to be searched and is the unique identity of the object.

ALTER allows us to modify table structure. DANGER = altering datatypes can lead to loss of data.

### DML/DDL

DDL = Data Definition Language (ACID) - all about creating and managing schemas
* What does that mean?
  * Create, Alter, Drop
  * Tables, Procedures, Functions, Database

DML = Data Manipulation Language (CRUD) - all about playing with data
  * INSERT, SELECT, UPDATE, DELETE
  * Operation on the data

Worth practicing SELECT statement to extract all data, e.g. using *.  Or specific columns using their names and comma separation.  As well as using the JOIN statement.

## Node

### What is node
* Run time (we're not in a browser) run JavaScript as a command line language.  Just like Python, Perl, BASH, Ruby.
  * Interpret our JS instruction into operating system (O/S) commands/actions

If node is the run time, node.js is?
* Environment or language that node is interpreting
* How do we know which version of the JS language node is using?
  ```
  node -v
  ```
* How do we know which version of the runtime is being used?
  Run node and then type in

  ```
  process.versions
  ```
  or
  ```
  process.versions.v8
  ```

* package.js
  * This gives us the dependencies of the modules
  * What command creates package.js?
    * node init
  * What else can we put into this file?
    * Metadata
    * Add command alias
      * npm run server
        * Runs the line called server with the various npm arguments

### Routes

We want to write API style servers that return JSON or other formats of data.
Also known as endpoint which are the URI from the URL.  e.g. /users

What's the package that allows me to specify routes?
* express

```
const app = require('express');
```

I want a route that gets information from /users:
```
app.get('/users', (request,response) => {
   res.send("Some output")
});
```
I want to be able to get users by their id:
```
app.get('/users/:id', (request,response) => {
   res.send("Some output "+req.params.id)
});
```
I want to get user by their name:
```
```
app.get('/users/:name', (request,response) => {
   res.send("Some output "+req.params.name)
});
```

If I have these 3 routes in my code in that order, which one of the parameter version will be used if I ask for name?
The route that is declared first wins - if the number of arguments is the same.  So :id route will be used for :name.

### Code coverage

What is code coverage used for?
* To check that our code is meeting our test criteria
* Where in our code do we find more issues/bugs
* Looking at metrics relating to how well our code is meeting the specification.

TDD = Test Driven Development
So to ideally perform this we need to have API contracts in place that tell us what our inputs and outputs are so that a Test Engineer can write the test scripts while you write your code.