---
tags:
  - Sqlite
  - format
  - DB-file
  - db-file
  - db
  - file
---
### 1. The Big picture: the .db File is a 1-Based Array of Pages
An SQLite `.db`file is split into fixed-size chunks called **Pages** (default pagesize=4096 bytes).
To read Page P (P >= 1), the file byte offset is simple:

> File offset = (P - 1 ) * PageSize

![](BigPic.excalidraw)

How does SQLite know which page belongs to which table? 
It always start at Page 1. 
* The first 100 bytes of Page 1 are the Database File Header(page size, chagne counter, freelist pointer, etc).
* Starting at Byte 100 of Page 1 is the root B-Tree page of the built-in system catalog table: `sqlite_schema`. 
* Every Row in sqlite_schema has 5 columns:  `(type, name, tbl_name, rootpage, sql)`
* When you open a database, SQLite scans sqlite_schema starting at Page 1. if it sees: `("table", "users", "users", 2, "create table users(id INT, name TEXT)")`, it records in memory that table `users` starts at root page 2.

### 2. inside a Single B-Tree Page (Slotted-Page Layout)

![](./Single-B-tree-page.excalidraw)



### 3. How a B+Tree Routes Your From Root to Leaf Page 

![](./Interior-page.excalidraw)



| Serial Type   | Meaning                              | Byte-Length-In-Body                  |
| ------------- | ------------------------------------ | ------------------------------------ |
| 0             | NULL                                 | 0 bytes                              |
| 1             | 8-bit signed int                     | 1 bytes                              |
| 2             | 16-bit big-engian int                | 2 bytes                              |
| 4             | 32-bit big-engian int                | 4 bytes                              |
| 6             | 64-bit big-engdian int               | 8 bytes                              |
| 7             | 64-bit IEEE float                    | 8 bytes                              |
| 8             | Integer constant 0(schema format4+)  | 0 bytes(value is encoed in the type) |
| 9             | integer constant 1(scheme format 4+) | 0 bytes(value is encoed in the type) |
| N>=12 (even)  | BLOB                                 | (N-12)/2 bytes                       |
| N >= 13 (odd) | TEXT  string (no null terminator)    | (N-13)/2 bytes                       |

```txt
## syppose we have CREATE TABLE users(id INT, NAME TEXT, ACTIVE INT) and insert: rowid=75, id=15, name="Alice" (5 bytes), active=1

Cell header: 
	09           <---- Payload size, varint = 9 bytes total payload
	48           <---- RowId key(varint)  = 0x48 (75)
PayLoad (9 bytes):
	Record Header:
	04            <---- Header length = 4 bytes (including this byte)
	01            <---- Serial Type Col 0 (id)   1 (1 byte integer)
	17  <---- Serial Type Col 1 (name) 0x17=23 -> TEXT of length (23-12)/2=5 bytes
	09            <---- Serial Type Col 2(active): 9(Integer constant 1, 0 byte in body)
	Record Body:
	48            <---- Col 0: id bytes: 0x48=75
	41 6c 69 63 65 <---- Col 1: name: ASCII: "Alice"
	(0 byte)      <---- Col 2: active: bytes: None.Serial Type 9 already means integer 1.
```




### 4. how sqlite_schema manage multiple tables more than 1 page



### 5. for the User table, if rootpage 2 is full, how to extend it ?


### 6. if payload bigger than 1 page, how to organize it ?


### 7. how sqlite knows the transaction finished or not? 
#### 7.1 Rollback Journal Model
The Core rule : A "Hot Journal" = An unfinished Transaction.
In default Rollback Journal Model, the `.db` file itself is modified in-place before the transaction finishes, while the original unmodified pages are save in `<db>-journal`.

* How SQLite marks a transaction as FINISHED
  In sqlite3PagerCommitPhaseTwo(), after all modified pages have been written and fsynced to the .db file, SQLite operate `<db>-journal` file in a single atmoic OS operation depending on "PrAGMA journal_model".
	1. `DELETE`: (default) delete `<db>-journal` from the filesystem.
	2. `Truncate`: Truncate "db-journal" to 0 bytes.
	3. `Persis`:  Overwrites the first 12 bytes of "db-journal" with 0x00.
* How SQLite detects a CRASH on restart
	When the process starts and runs a query, sqlite3PagerSharedLock calls hasHotJournal and checks 3 conditions:
	 1) Does db-journal exists on disk? 
	 2) Is NO other live process currently holding a RESERVED (write) lock on .db ?  (if another process holds `RESERVED_LOCK`, that transaction is still actively running right now, not a crash.)
	 3) Is the first byte of db-journal no-zero, and do bytes 0...7 match the 8-byte Magic Signature aJournalMagic ?
 
```C
static const unsigned char aJournalMagic[] = {
	0xd9, 0xd5,0x05, 0xf9, 0x20, 0xa1, 0x63, 0xd7
};
```
The layout of the `db-journal` file :

![](./db-journal.excalidraw)

Step-by-Step Timeline of a Transaction (Journal_mode=delete)
1. During INSERT/UPDATE/DELETE before commit, No fsync yet.
    1) When a page is about to be modified, pager_write opens db-journal , writes the original unmodified page to db-journal, and marks the page dirty in the in-memory page cache.
    2) the .db file on disk is not touched yet, and db-journal is not fsync on every page write - unless the dirty pages exceed cache capacity and trigger a cache spill in pagerStress, which forces an early journal fsync and write evicted dirty pages into .db mid-transaction.
2. Commit phase 1 -- journal -fsync, the .db write  + fsync
	1) SQLite increments the change counter on page 1, accquires an EXCLUSIVE lcok on .db , and calls syncJournal.
		1) `fsync` #1 (journal data): syncJournal fsync db-journal so all original page records hit disk while the header's record count (nRec) is still 0.(on Unix, unixSync also fsync the parent directory fd once so the new db-journal directory entry is durable)
		2) fsync #2(Journal header `nRec`) -- only in `full/extra`:  syncJournal writes the true nRec count into the journal header and fsync db-journal again.
	2) Now that rollback journal is safely on disk. SQLite modifies .db in-place by writing all dirty pages  via pager_write_pagelist.
	3) sync #3(Database file): sqlite3PagerSync fsync .db.
	4) if power fails right now,  .db if partially or fully modified, db-journal still exists on disk as a hot journal, and the next process to open .db will replay db-journal to roll .db back to its pre-transaction state.

3. Commit Phase 2 -- the commit point.
	1)  SQLite delete db-journal (or truncate/zero its header) and releases locks. Deleting/invaliding db-journal is what commits the transaction.

Why does default mode fsync Journal twice ?
* if SQLite wrote both the journal pages and nRec in the header and call fsync only once, a disk/OS that reorders writes would flush the updated nRec sector to disk before the journal page sectors, and then lose power.
* On reboot, hot-journal recevery would read nRec, believe those journal records are valid and overwrite  .db with uninitialized garbage from db-journal  -- corrupting the database. 
* Syncing the journal pages first (fsync #1), write nRec and fsync again. prevents this.  

#### 7.2 WAL Model
In WAL mode, the db-wal file is NOT delete on commit -- it stays on disk and holds a sequence of Frames from many transactions. So when SQLite restarts after a crash and reads db-wal , how does it know which frames in db-wal belong to commited transactions, and which frames at the tail belong to a crashed , unfinished transaction ?

**The Exact Special Sign in WAL: nTruncate!=0 in the 24 bytes Frame Header.** 

Every page writes to db-wal is prefixed by a 24-byte frame header encoded by walEncodeFrame and verified by walDecodeFrame.

![](./db-wal.excalidraw)


WAL File Header (32 bytes)

| Byte offset | Size | Field                  | Description                                                                                            |
| ----------- | ---- | ---------------------- | ------------------------------------------------------------------------------------------------------ |
| 0...3       | 4B   | Magic number           | 0x377f0682 .                                                                                           |
| 4...7       | 4B   | Frame version          |                                                                                                        |
| 8...11      | 4B   | Page size              | Database page size in bytes(power of 2 between 512 and 65536.  e.g.: 4096)                             |
| 12...15     | 4B   | Checkpoint seq (nCkpt) | Start at 0 and increments each time the WAL is reset/restarted from frame1                             |
| 16...19     | 4B   | Salt-1                 | Ramdom 32bit integer initialized when the WAL is created, then incremented by +1 on every WAL restart. |
| 20...23     | 4B   | Salt-2                 | Random 32-bit integer re-randomized on every WAL restart                                               |
| 24...27     | 4B   | Checksum-1 (s0)        | first 32-bit word of the checksum over bytes 0..23 of this WAL header                                  |
| 28...31     | 4B   | Checksum-2(s1)         | second 32-bit word of the checksum over bytes 0..23 of this WAL header                                 |



WAL Frame Format (24 byte + page_size)

| Byte Offset         | Size     | Field             | Description                                                                 |
| ------------------- | -------- | ----------------- | --------------------------------------------------------------------------- |
| 0..3                | 4B       | Page number       |                                                                             |
| 4...7               | 4B       | DB size on Commit | this is the total size of the .db file on the pages after the commit        |
| 8...11              | 4B       | salt-1            | copied from byte 16...19 of the current WAL header                          |
| 12..15              | 4B       | salt-2            | copied from byte 20...23 of the current WAL header                          |
| 16...19             | 4B       | Checksum-1        | Cumulative rolling checksum s0 up through the end of this frame's page data |
| 20...23             | 4B       | Checksum-2        | Cumulative rolling checksum s1 up through the end of this frame's page data |
| 24..(24+pagesize-1) | pagesize | Page Data         | Full new content of page pgno.                                              |



