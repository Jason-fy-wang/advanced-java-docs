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

