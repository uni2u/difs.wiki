## Repo protocol

Repo protocol은 NDN 영구 저장(persistent storage) 노드에 대한 운영 프로세스를 의미한다. NDN repository 작업에는 NDN repo node에 데이터 오브젝트를 읽고, 삽입하고, 삭제하는 작업을 포함하고 있다.

Repo protocol은 저장소 관리 프로토콜을 포함한 운영, 제어를 위한 [Repo Protocol Specification](https://github.com/uni2u/difs/wiki/Repo-Protocol-Specification)을 준수한다:

## repo-ng

repo-ng(repo-new generation)는 Repo Protocol을 준수하는 NDN persistent In-network storage의 구현이다. [ndn-cxx](https://named-data.net/doc/ndn-cxx/current/doxygen/annotated.html)를 NDN 클라이언트 라이브러리로 사용하고 sqlite3을 기본 데이터 저장소로 사용한다.

### platform and library

- [C++11](http://en.cppreference.com/w/), [code style guidelines](http://redmine.named-data.net/projects/nfd/wiki/CodeStyle)
- [Boost >=1.48.0](http://www.boost.org/doc/libs/1_48_0/), we use [a limited set of Boost libraries](http://redmine.named-data.net/projects/nfd/wiki/Boost)
- [Boost Unit Test Framework](http://www.boost.org/doc/libs/1_48_0/libs/test/doc/html/index.html), more information on [unit testing](http://redmine.named-data.net/projects/nfd/wiki/UnitTesting)
- [ndn-cxx](https://github.com/named-data/ndn-cxx), Extended version of NDN C++ client library
- [waf build system](https://code.google.com/p/waf/)
- [sqlite3](http://sqlite.org/)

### specific design

- [Database design](https://github.com/uni2u/difs/wiki/Database-design)
- [Software Structure](https://github.com/uni2u/difs/wiki/Software-Structure)
- [Tools](https://github.com/uni2u/difs/wiki/Tools)

### current supported functions

프로토콜의 대부분은 repo-ng를 통해 지원한다. 현재 버전에서 지원되지 않는 사양은 다음과 같다.

- 'delete command'에서, RepoCommandParameter의 EndBlockId가 null인 경우 repo는 StartBlockId의 모든 세그먼트 데이터에 응답 할 수 없다
- 'delete state check command'
- 명령 유효성 검증(command validation) 및 액세스 제어(access control)에 대한 신뢰 모델(trust model)은 설계되지 않았다

### user experience

- [repo-ng cheatsheet 2014](http://www.lists.cs.ucla.edu/pipermail/ndn-interest/attachments/20171202/84b3fec8/attachment-0001.pdf)