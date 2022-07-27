## MySQL
* In MySQL, individual records are stored as ‘**rows**’ in a table.
* A ‘**table**’ is used to store rows (records) of similar type.
* MySQL as the name suggests uses Structured Query Language (SQL) for database access. The schema can not be changed. The inputs following the given schema are only entered.

## Mongo
* In MongoDB, each individual record is stored as ‘**documents**’.
* Documents belonging to a particular class or group as stored in a ‘**collection**’.
* MongoDB is what is called a [NoSQL database] This means that pre-defined structure for the incoming data. It has a dynamic schema.
* MongoDB was designed with high availability and scalability in mind, and includes out-of-the-box **replication** and **sharding**).

In mongo we put data into json format and in mySQL we put data in table format.

### Mongo

```
{"name":"John", "age":30, "car":null}
```

### MySql

| name | age | car |
| --- | --- | --- |
| John | 30 | null |

There are differences based on terminology between MongoDB and MySQL.

| Mysql | Mongo |
| --- | ----------- |
| Table | Collection |
| Row | Document |
| Column | Fields |
| Join | Linking |
