## Software Structure

### Major Modules

- Database Handle: read, insert, update, delete를 포함한 데이터베이스 관련 작업을 처리하기 위한 기본 인터페이스. 이 모듈은 storage-handle 디렉토리에 위치함
- Command Echo: 각 echo 모듈은 서로 다른 기능의 interest를 개별적으로 처리함. read-echo는 read를 지원하고, write-echo는 insert 및 insert progress check, delete-echo는 delete 및 delete progress check를 지원
- Helpers: repo command parameter, response, repo TLV formats을 정의함
- Server: repo를 시작하는 process는 config file 읽기, 데이터베이스 시작, prefix 등록 및 repo의 주요 기능 포함한 정의
- Test: unit test

### Module Relation Graph

```
+------------------------------+
|         Repo Server          |
+------------------------------+
              ||
              || contains
              \/
+------------------------------+
|  Interest and Command Echo   | 
|  Read, Insert and Delete     |
+------------------------------+
              ||
              || uses 
              \/ 
+------------------------------+
|       Database Handle        |
+------------------------------+

```