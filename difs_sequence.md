## Sequence

### [insert]

- producer send interest to DIFS storage
  - using repo-ng command
  - interest: `/repo/{insert}/a.com/izone.mp4` or `$ndnputfile <command> ndn-name filename`
  - producer: create data and manifest
  - create info (like manifest) file

```
{
  "info": {
    "name": "content_name",
    "hash": "hash_value",
    "version_info": "integer",
    "segment": "integer"
  }
}
```

- DIFS file storage
  - each storage have a name (/storage01)
  - store segments
    - ex) /storage01/#1 -> stored segment prefix

```
+----------+                                +------------+
| producer |                                | /storage01 |
+----------+                                +------------+
      |                                            |
      |---+                                        |
      |   |                                        |
      | create info (manifest)                     |
      |   name: /a.com/izone.mp4                   |
      |   hash: hashing result (/a.com/izone.mp4)  |
      |   version: version num                     |
      |   segment: total num                       |
      |   |                                        |
      |<--+                                        |
      |                                            |
      |  interest: /repo/{insert}/a.com/izone.mp4  |
      |------------------------------------------->|
      |                                            |
      |               state: 200 OK                |
      |<-------------------------------------------|
      |                                            |
      |         interest: /a.com/izone.mp4         |
      |<-------------------------------------------|
      |      response data: manifest               |
      |------------------------------------------->|
      |                                            |---+
      |                                            |   |
      |                                            | check manifest
      |                                            |   |
      |                                            |<--+
      |       interest: /a.com/izone.mp4/#01       |
      |<-------------------------------------------|
      |          response data: segment#01         |
      |------------------------------------------->|
      |                                            |
      ~                                            ~
      |  interest: /repo/{watch}/{check}/a.com/izone.mp4
      |------------------------------------------->|
      |               state: 200 OK                |
      |<-------------------------------------------|
      ~                                            ~
      |       interest: /a.com/izone.mp4/#end      |
      |<-------------------------------------------|
      |          response data: segment#end        |
      |------------------------------------------->|
      |                                            |
```

### [search key-value storage]

- stored DIFS file storage find DIFS K/V storage
- each DIFS storage has its own hash value range
- DIFS file storage that stores data, hashes content names
  - compare with storage hash value range and content name hash result
- DIFS file storage send interest to DIFS K/V storage
  - interest: /{find storage}/{create}/{table}/a.com/izone.mp4
  - DIFS command: new command
- DIFS K/V storage
  - create K/V table
  - send interest to data storage
    - interest: /{data storage}/{info}/a.com/izone.mp4
    - response: producer created info file
    - DIFS command: new command
  - create manifest file
    - store info: who stored data (/storage01/contents)
    - segments info: segment start/end number
    - you can see: manifest file example (SECTION: DIFS Key-Value Storage)

```
{
  "info": {
    "name": "content_name",
    "hash": "hash_value",
    "version_info": "integer"
  },
  "storages": [
    {
      "storage_name": "storage prefix",
      "segment": {
        "start_num": "integer",
        "end_num": "integer"
      }
    },
    {
      "storage_name": "storage prefix",
      "segment": {
        "start_num": "integer",
        "end_num": "integer"
      }
    }
  ]
}
```

  - insert K/V
    - Key: hashing result (/a.com/izone.mp4)
    - Value: manifest file

```
+------------+                              +------------+
| /storage01 |                              | /storage04 |
+------------+                              +------------+
      |                                            |
  +---|                                            |
  |   |                                            |
hashing: /a.com/izone.mp4                          |
  |   |                                            |
  +-->|                                            |
      |                                            |
  +---|                                            |
  |   |                                            |
find K/V store: compare hashing result with the storage range
  |   |                                            |
  +-->|                                            |
      |                                            |
      |  interest: /storage04/{create}/{table}/a.com/izone.mp4
      |------------------------------------------->|
      |                                            |---+
      |                                            |   |
      |                                  create Key/Value Table
      |                                            |   |
      |                                            |<--+
      |                   200 OK                   |
      |<-------------------------------------------|
      |                                            |
      |  interest: /storage01/a.com/izone.mp4      |
      |<-------------------------------------------|
      |            response data: manifest         |
      |------------------------------------------->|
      |  interest: /storage01/a.com/izone.mp4/#01  |
      |<-------------------------------------------|
      |            response data: segment          |
      |------------------------------------------->|
      |                                            |
      ~                                            ~
      |                                            |---+
      |                                            |   |
      |                             create manifest file
      |                     store info: who stored data (/storage01/contents)
      |                     segments info: segment start/end number
      |                                            |   |
      |                                            |<--+
      |                                            |
      ~                                            ~
      |                                            |---+
      |                                            |   |
      |                                 insert Key/Value
      |                     Key: hashing result (/a.com/izone.mp4)
      |                     Value: manifest file (already created)
      |                                            |   |
      |                                            |<--+
      |                                            |
```

### [get]

- consumer send interest to DIFS storage
  - interest: /a.com/izone.mp4
  - based repo-ng command
- requested DIFS storage hashes the content name
  - hashing: content name (/a.com/izone.mp4)
  - find DIFS K/V storage: hashing result (who has hash range)
  - send interest to K/V storage
    - interest: /{find storage name}/{fetch}/{hashing result}
    - DIFS command: new command
    - response: manifest (Key: hashing result, Value: manifest)
  - delivers manifest files to consumer
- consumer received manifest file
  - who stored data (rename prefix)
  - number of segments
- consumer send interest to DIFS file storage
  - interest: /storage01/contents/a.com/izone.mp4/#01
    
```
+----------+     +------------+     +------------+     +------------+
| consumer |     | /storage02 |     | /storage04 |     | /storage01 |
|          |     |            |     | K/VStorage |     |File Storage|
+----------+     +------------+     +------------+     +------------+
     |                  |                  |                  |
intestst: /a.com/izone.mp4                 |                  |
     |----------------->|                  |                  |
     |                  |---+              |                  |
     |                  |   |              |                  |
     |       hasing: /a.com/izone.mp4      |                  |
     |                  |   |              |                  |
     |                  |<--+              |                  |
     |                  |                  |                  |
     |    interest: /{find storage}/{fetch}/{hashing result}  |
     |                  |----------------->|                  |
     |                  |                  |                  |
     |           response: manifest (key: hashing result)     |
     |                  |<-----------------|                  |
    response: manifest (delivery)          |                  |
     |<-----------------|                  |                  |
     |                  |                  |                  |
     ~                  ~                  ~                  ~
     |                  |                  |                  |
 +---|                  |                  |                  |
 |   |                  |                  |                  |
receive manifest file                                         |
  know who stored data (rename prefix)                        |
  know number of segment                                      |
 |   |                  |                  |                  |
 +-->|                  |                  |                  |
     |                  |                  |                  |
     ~                  ~                  ~                  ~
     |                  |                  |                  |
interest: /storage01/contents/a.com/izone.mp4/#01             |
     |------------------------------------------------------->|
     |                response data: segment#01               |
     |<-------------------------------------------------------|
     |                  |                  |                  |
     ~                  ~                  ~                  ~
     |                  |                  |                  |
interest: /storage01/contents/a.com/izone.mp4/#end            |
     |------------------------------------------------------->|
     |                response data: segment#end              |
     |<-------------------------------------------------------|
     |                  |                  |                  |
```

#### [delete]

- producer send interest to DIFS storage
  - interest: /repo/{delete}/a.com/izone.mp4
  - DIFS command: new command
  - based repo-ng command