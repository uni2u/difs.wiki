## Repo Protocol Specification

Repo는 콘텐츠를 보호하고 보유중인 콘텐츠를 요청하는 interest에 응답한다. Repo는 어떤 노드든 존재할 수 있고 어떤 노드의 응용이 데이터 저장 요구가 있는 경우 권장된다. NDN repo protocol은 repo에서 데이터 오브젝트의 읽기, 삽입, 삭제를 포함한 repo 운영의 사양(specification)이라 할 수 있다.

Repo semantic은 NDN의 name과 basic common semantic 끝에 서명이 추가된 [Signed Interest](https://redmine.named-data.net/projects/ndn-cxx/wiki/SignedInterest)를 기반으로 한다.

데이터 오브젝트의 insert, delete 등의 repo operation command는 'command interest'로 전송된다. 'command interest'는 insert, delete, access control를 위한 'command interest'로 서명된 interest를 의미한다. repo는 데이터 오브젝트로 command에 응답한다.

repo protocol은 'Data packet retrieval' 및 'Data packet management' 두 섹션으로 분류될 수 있다. Repo-ng는 insert, delete를 위한 서로 다른 방식의 repo 관리 프로토콜을 구현한다.

### Repo Management Protocols

- [Repo Command](https://github.com/uni2u/difs/wiki/Repo-Command): repo에서 데이터를 삽입하거나 삭제할 수 있는 명령의 요청(request) 및 응답(response) 포멧과 이러한 명령의 서명과 인증 방법 정의
- [Basic Repo Insertion Protocol](https://github.com/uni2u/difs/wiki/Basic-Repo-Insertion-Protocol): 단일(single) 또는 모음(collection)으로 구성된 데이터 패킷의 삽입 형식 정의. repo-ng는 기본 프로토콜 외에도 아래와 같이 다른 삽입(insert) 프로토콜을 구현하고 있다. 
  - [Watched Prefix Insertion Protocol](https://github.com/uni2u/difs/wiki/Watched-Prefix-Insertion-Protocol): 지속적으로 생성된 데이터를 삽입하기 위한 프로토콜 정의
  - [Tcp Bulk Insert Repo Insertion Protocol](https://github.com/uni2u/difs/wiki/Tcp-Bulk-Insert-Repo-Insertion-Protocol): 데이터 패킷을 대량으로 삽입하는 간단한 TCP 기반 프로토콜 정의
- [Repo Deletion Protocol](https://github.com/uni2u/difs/wiki/Repo-Deletion-Protocol): 특정 prefix를 사용하여 단일 또는 모음 형태의 데이터 패킷의 삭제 포멧 정의

### Data packet retrieval from repo

Repo는 데이터 오브젝트의 prefix를 NFD에 등록하여 해당 prefix에 대해 데이터로 응답한다.

standard interest를 사용하여 repo에서 콘텐츠를 가지고 온다. repo는 interest의 name이 NFD에 등록된 prefix와 일치하는 경우 응답한다. repo의 콘텐츠가 interest와 일치하면 데이터 오브젝트로 응답한다. interest가 일치하지 않으면 응답하지 않는다.

프로토콜은 다음과 같이 동작한다.

- 일치하는 데이터 오브젝트가 있는 경우

```
Requester                     Repo
    |                           |
    |                           |
    |         Interest          |
 t1 |-------------------------->|
    |                           |
    |        Data Object        |
 t2 |<==========================|
    |                           |
    |                           |
    |                           |
```
- 일치하는 데이터 오브젝트가 없는 경우

```
Requester                     Repo
    |                           |
    |                           |
    |         Interest          |
 t1 |-------------------------->|
    |                           |
    |                           |
    |                           |
```

repo에 freshness를 위한 솔루션은 정의되지 않았기 때문에 생산자(producer)는 repo에 무엇인가 저장할 때 freshness를 관리하여야 한다. 즉, 더 이상 사용되지 않는 콘텐츠는 명시적으로 삭제하는 등의 방법으로 관리하여야 한다.

repo에서 콘텐츠를 가지고 오거나 repo로 repo command를 핸들링 할 때 'MustBeFresh selector'를 무시한다.