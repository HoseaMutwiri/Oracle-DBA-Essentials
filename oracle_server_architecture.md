
---
ORACLE DATABASE SERVER ARCHITECTURE
---

## INTRODUCTION

An Oracle database instance can crash while the database itself remains completely intact. To some, this sounds like a contradiction but in reality, it is the core design principle of Oracle's architecture.

An Oracle server splits its work between In-memory layer (the Instance) and a permanent storage layer on disk (the Database). Even when the memory layer stops, your data stays safely preserved on disk.

In this article, we will break down the key processes, database files, and memory components that power this separation.


> [Note]
> For our case we will study a single instance oracle server architecture

A single instance oracle server architecture consist of one database instance and one database while multiple single-instance oracle server architecture consist of separate database instance for each database this makes it possible to install different oracle database versions in one server machine.

The figure below shows a oracle database server architecture.

![ORACLE SERVER ARCHITECTURE](ORACLEDATABASE.png)

---
PROCESSES
---

### 1. USER PROCESS

User process also called client process it is the process that requests interation with the oracle server.
The user processes communicates with the oracle server through a server process this correspondence can either be through:
1. Dedicated server connection -it is one-to-one correspondence between the user and server processes.
2. Shared Server - it is user processes -server processes correspondence in which more than one User process shares a server process.

### 2. Server Processes

Server processes also referred to us foreground processes are created to handle the connections to the database on behalf of the client programs and perform client programs work like parsing and running SQL statements, fetching and returning the results to the client programs.
When a user connects to an oracle server ,this is termed as a session(the user global area is the session memory)

A session starts when oracle server validates the user for connection and ends when the user logs out or connection terminated abnormally.

A user can have more than one concurrent session and the session connection limit is controlled by the DBA.

The listener is a database server process it receives client requests, establishes a connection to the database instance and hands over the client connection to the server process. The listener can run locally on the database server or run remotely.

### 3. BACKGROUND PROCESSES

Background processes are part of database instance they perform maintenance tasks required to operate the database and maximize performance for multiple users

```SQL
-- This query will display all background processes running to serve a database
SELECT PNAME
FROM V$PROCESS;
```
These processes will be discussed later under database instance components.

---
ORACLE INSTANCE
---
An Oracle instance consist of to sets of components `Memory structures` and `Background processes`

1. System Global Area(SGA) - 
2. Program Global Areas(PGAs)-
3. Background processes 

### 1. System Global Area (SGA)

It is a read/write memory area that stores information shared by all databases users and processes
The size of SGA can be established by DBA by assigning a value in the parameter file `SGA_MAX_SIZE`
The SGA is allocated when an oracle instance is started based on the specified value in the parameter file(`PFILE` OR `SPFILE`) 

````SQL
-- To check the memory allocated for the SGA run as sysdba and group in dba linux
SHOW SGA;
````
The SGA contains the following data structures;

1. Share pool- It caches various constructs that can be shared among users if a user executes a sql statement then oracle database accesses the shared pool 1st.
The shared pool consist of;

- Library Cache: stores executable SQL and PL/SQL code.
- Data Dictionary Cache: holds info about accessed database objects
- Server Result Cache: It contains the SQL query result cache and PL/SQL function result cache.

2. Database buffer cache - is the memory area that stores copies of data blocks reads from data files to optimize the I/O.
It consist of;
- Default pool it is the location where blocks are normally cached (default 8kb)
- Keep pool is intended for aged blocks out of default pool with an aim of retaining specified objects in memory
- Non default buffer pools are for tablespaces that use nonstandard block sizes.
3. Redo log buffer- It holds information about changes made to the database by data manipulation language, data definition language or internal operations. The redo entries are used for database recovery if needed.
4. Flashback buffer- is an optional component when enabled the background recovery writer process(RVWR) is also started which periodically copies modified blocks from buffer cache 
to the flashback buffer and sequentially writes flashback database data from the flashback buffer to the flashback database logs.
5. Database smart flash cache -lets one use flash devices to increase effective size of buffer cache without adding more memory
6. Database smart flash cache - is an optional memory extension of the database buffer cache for databases running on Solaris or oracle Linux, they reside in one or more flash disk devices hence more economical than additional main memory.
7. Large pool - it is an optional memory area intended to primarily relieves the memory burden placed on the Shared Pool(It is set with the LARGE_POOL_SIZE parameter)
8. I/O buffer area- buffers for Recovery Manager(RMAN) I/O slaves
9. In-memory area - is an optional component that enables objects to be stored as columnar format. This format enables faster scans, joins and aggregates hence fast reporting and DML performance.
10. Memoptimize pool - is an optional component that provides high performance and scalability for key based queries.
11. Shared I/O pool(SecureFile)-it is used for large input/output operation on SecureFile large objects(SecureFile is an large objects storage parameter that allows deduplication,encryption and compression and database-level access controls)
12. Streams pool - Stores buffered queue messages and provides memory for oracle streams capture processes.
13. Java pool-it stores session specific java code and data for the built-in oracle JVM(set with the `JAVA_POOL_SIZE` parameter that defaults to 24MB.)
14. Fixed SGA-is an internal housekeeping area containing general information about the state of the database and database instance and information communicated between processes.

### 2. Program Global Area (PGA)

It is a non-shared memory region that contains data and control information exclusively for the use by server and background processes

it contains;

- SQL work areas/sort area: used by functions that order data eg order by and group by
- Session memory -it is allocated for session variables eg logon information
- Private SQL area - Holds information about a parsed SQL statement.
- Stack Space - is memory allocated to hold session variables and arrays
- Hash area -is used to perform hash joins of tables.
- Bitmap merge area - creates types of operations. 

### 3. BACKGROUND PROCESSES

Background processes are part of database instance they perform maintenance tasks required to operate the database and maximize performance for multiple users

```SQL
SELECT PNAME FROM V$PROCESS;
```
#### MANDATORY BACKGROUND PROCESSES

1. Process Monitor process(PMON)-periodically scans all processes to find any that have died abnormally and responsible for coordinating cleanup performed by cleanup main process(CLMN) and the cleanup slave process slaves(CLnn)
2. Listener registration process(LREG) -it notifies the listeners about instances,services,handlers and endpoints
3. Database writer process(DBWn)- Primarily writes data blocks to disk.(a dba can configure up to 20DBWn processes by specifying`DB_WRITER_PROCESSES` variable in the parameter file) to improve the write performance
4. System monitor process(SMON)- It does system level clean up and responsible for instance recovery
5. Log writer process(LGWR)-writes redo log entries sequentially into a redo log file.(LGWR writes before DBWn)
6. Checkpoint process(CKPT)-starts a checkpoint request to database writer process(at least after every 3sec ) on completion of individual checkpoint it updates data file headers and control files to record the most recent checkpoint.
7. Recoverer process(RECO)- resolves distributed transactions that are pending that are pending because of a network or system failure in a distributed database

#### OPTIONAL PROCESSES

1. Archiver processes(ARCn)-exist when the database is in ARCHIVELOG mode and automatic archiving is enabled .ARCn automatically archives online redo log files.
2. Job Queue coordinator process(CJQ0)-it selects jobs that need to be run from the data dictionary and spawns job queues slave processes to run the jobs
3. Recovery writer process(RVWR)- it is used to flash back an entire database provided there are required flashback logs.
4. Flashback data archive process(FBDA)- it provides the ability to track and store transactional changes to a table over its lifetime.
5. space management process(SMCO) - it a process that schedules space management tasks

#### Slave processes

1. Dispatcher process(Dnnn)
2. Shared server Process(Snnn)
3. Cleanup slave process slaves(CLnn)


---
ORACLE DATABASE
---
An Oracle database is a collection of physical files stored in HDD or SSD this files include

1. Control files - it is a required file that stores metadata about the data files and online redo log files (it is recommendend to have several control files in a database for high availability)
2. Parameter files -it is a required file that define how the database instance is configured.
3. Online redo log files - stores changes to the database as they occur they are used for data recovery.
4. Backup files - it is an optional file used for database recovery.
5. Archived redo log files -they are optional files containing an ongoing history of the data changes generated by database instance.
6. Password file - it enables `SYSDBA,SYSOPER,SYSBACKUP,SYSDG,SYSKM,SYSRAC,SYSASM` ROLES to connect remotely to the database.
7. Wallets - its a secure container that stores authentication and signing credentials.
8. Flashback logs - it enables one to return a database to its state at a time in recent past

---
ACKNOWLEDGEMENT
---

The author has relied on the following sources:

1. [Oracle Architecture - Explained In Detailed - Administration I](https://blog.unisoftindia.org/2014/12/oracle-architecture-explained-in.html)
2. [Oracle Database 19c Technical Architecture](https://www.oracle.com/webfolder/technetwork/tutorials/architecture-diagrams/19/pdf/db-19c-architecture.pdf)
3. [Oracle Database Architecture, A Story About Files, Engines, and Growth](https://medium.com/@ahbari.mohammed/oracle-database-architecture-a-story-about-files-engines-and-growth-b856a073a1d3)