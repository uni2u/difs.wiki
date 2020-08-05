## Repo Protocol Specification

Repo는 콘텐츠를 보호하고 보유중인 콘텐츠를 요청하는 interest에 응답한다. Repo는 어떤 노드든 존재할 수 있고 어떤 노드의 응용이 데이터 저장 요구가 있는 경우 권장된다. NDN repo protocol은 repo에서 데이터 오브젝트의 읽기, 삽입, 삭제를 포함한 repo 운영의 사양(specification)이라 할 수 있다.

Repo semantic은 NDN의 name과 basic common semantic 끝에 서명이 추가된 [Signed Interest](https://redmine.named-data.net/projects/ndn-cxx/wiki/SignedInterest)를 기반으로 한다.

데이터 오브젝트의 insert, delete 등의 repo operation command는 'command interest'로 전송된다. 'command interest'는 insert, delete, access control를 위한 'command interest'로 서명된 interest를 의미한다. repo는 데이터 오브젝트로 command에 응답한다.

repo protocol은 'Data packet retrieval'/'Data packet management' 두 섹션으로 분류될 수 있다. Repo-ng는 insert/delete를 위한 서로 다른 방식의 repo 관리 프로토콜을 구현한다.

### Repo Management Protocols

- [Repo Command]
- [Basic Repo Insertion Protocol]
  - [Watched Prefix Insertion Protocol]
  - [Tcp Bulk Insert Repo Insertion Protocol]
- [Repo Deletion Protocol]