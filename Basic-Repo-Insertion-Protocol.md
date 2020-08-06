## Basic Repo Insertion Protocol

Basic repo insertion protocol은 [Repo Command](https://github.com/uni2u/difs/wiki/Repo-Command)를 사용한다.

Repo insertion command는 repo가 콘텐츠를 검색하고 저장하도록 요청한다. 이 command interest는 signed interest이며 repo에 의해 정의된 access control policy로 검증된다. interest 가 검증(validate)되고 data name이 repo에 존재하지 않는 경우 repo는 'OK' 상태가 포함된 데이터 오브젝트로 응답하고 삽입할 데이터를 가져오기 위해 interest를 전송한다.

세그먼트 데이터 삽입도 insertion protocol에서 지원한다. 세그먼트 정보는 RepoCommandParameter에 정의된다. 콘텐츠가 세그먼트로 만들어지면 최종 세그먼트 ID가 블록에 인코딩 된다.

Forwarding hint는 대규모 NDN 네트워크에서 이동성을 지원하는 스키마이다. repo는 insertion protocol을 통한 Forwarding hint를 지원한다. interest를 라우팅 할 수 없는 경우, 소비자는 목적지에 대한 정보를 포함하는 링크 오브젝트를 포함한 interest를 전송한다. interest가 소비자 리전(region)의 edge에 도달되면 라우터는 위임 정보 중에서 링크 오브젝트를 선택한다. 중간 라우터는 이 위임을 통해 interest를 전달한다. interest가 생산자 리전의 edge에  도달하면 라우터는 original name을 통해 interest를 전달한다.

### Basic Operations

#### Insert data

- Repo Command의 \<command-verb>: insert

name 시멘틱은 Repo Command를 따르며 'insert'로 정의한다. 예를들어 \<repo-prefix>가 '/ucla/cs/repo'라면 다음과 같다:

```
/ucla/cs/repo/insert/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>
```

#### Insertion status check

- Repo Command의 \<command-verb>: insert check

insertion progress가 진행되는 동안 요청자(requester)는 insertion progress를 확인하기 위해 'insert check' command를 보낼 수 있다. insert check command도 signed interest 형식을 사용한다. insert check command의 의미는 다음과 같다:

```
/ucla/cs/repo/insert check/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>
```

### Formats

#### RepoCommandParameter

insertion과 insertion check command의 RepoCommandParameter는 Repo Command 섹션의 항목을 따른다. Name, StartBlockId, EndBlockId 가 insertion에 사용된다. Name, ProcessId는 insertion check command에 사용된다.

insertion command에서 Name은 repo가 가져올 데이터의 name 또는 prefix를 나타낸다. StartBlockId 또는 EndBlockId가 설정된 경우 repo는 StartBlockId와 EndBlockId 사이의 세그먼트 데이터를 검색한다.

insertion check command에서 Name은 repo가 가져올 데이터의 name 또는 prefix를 나타낸다. ProcessId는 RepoCommandResponse에 의해 설정되며 지정된 프로세스를 나타낸다.

#### Insertion status response

insert status data object는 insert 및 insert check command에 대한 데이터 오브젝트일 수 있다. Repo Command 섹션의 응답(response) 형식을 따른다.

StatusCode는 insertion 상태를 나타낸다. InsertNum은 repo에 interest를 통해 저장된 데이터 수를 나타낸다. StartBlockId 및 EndBlockId는 insert 완료된 데이터의 시작 및 끝 ID를 의미한다. InsertNum은 insert 완료된 데이터 세그먼트 수를 나타낸다. ProcessId는 repo에 의해 랜덤번호로 생성된 프로세스의 ID를 나타낸다.

insert command의 경우 status code는 아래 정의에 따라 설정되고 StartBlockId 및 EndBlockId는 insert command에 따라 설정된다. RepoCommandParameter에 StartBlockId가 없으면 0으로 설정하며 EndBlockId가 없으면 EndBlockId는 설정되지 않는다.

insert check command의 경우 status code는 아래 정의에 따라 설정되고 StartBlockId 및 EndBlockId는 repo가 사용하는 StartBlockId 및 EndBlockId에 따라 설정된다. InsertNum은 insertion progress에 따라 설정된다. ProcessId는 확인 된 프로세스의 ID에 따라 설정된다. EndBlockId가 결정되지 않은 경우 EndBlockId는 응답으로 설정되지 않는다.

StatusCode Definition:

|StatusCode|Description|
|:---|:---|
|100|The command is OK. can start to fetch the data|
|200|All the data has been inserted|
|300|This insertion is in progress|
|401|This insertion command or insertion check command is invalidated|
|403|Malformed Command|
|404|No such this insertion is in progress|
|405|EndBlockId Missing Timeout|

#### EndBlockId Missing Timeout

StartBlockId는 있지만 EndBlockId가 없고 데이터 패킷에 FinalBlockId가 포함되지 않은 경우 repo는 계속해서 데이터를 가져온다. repo가 무한하게 데이터를 요청하는 문제를 해소하기 위해 EndBlockId missing timeout을 설정한다. Repo는 StartBlockId가 있지만 EndBlockId가 없으면 타이머를 시작한다. 시간 초과가 발생하면 repo는 데이터 가져오기(fetching)를 중지하고 insert process를 종료한다. insert process가 진행중에 insert check command가 도착하면 타이머의 시간은 0으로 설정된다. FinalBlockId가 포함된 데이터 패킷이 도착하면 시간 초과 타이머가 해제된다.

### Protocol Process

1. command 인증(authorize)을 시작한다: 인증이 성공하면 3단계로 이동
2. 인증 실패인 경우 authorization failure에 대한 응답을 보내고 프로세스 종료 (StatusCode: 401)
3. StartBlockId 및 EndBlockId가 모두 없는 경우 7단계로 이동
4. StartBlockId와 EndBlockId가 모두 있고 StartBlockId가 EndBlockId보다 작거나 같으면 7단계로 이동
5. StartBlockId가 EndBlockId보다 큰 경우 malformed command 응답을 보내고 프로세스 종료 (StatusCode: 403)
6. 인증 완료 대기
7. 인증 실패인 경우 2단계로 이동
8. 인증이 성공하면 insert progress를 나타내는 응답을 보냄 (StatusCode: 200)
9. StartBlockId 또는 EndBlockId가 있으면 16단계로 이동
10. insert command에서 name 검색 시작 (name: producer의 prefix 포함)
11. 검색 완료 대기
12. 검색이 실패하면 26단계로 이동
13. 검색된 데이터 패킷 저장
14. insert process 끝
15. StartBlockId가 누락된 경우 StartBlockId를 0으로 설정, EndBlockId가 누락된 경우 데이터 패킷에 FinalBlockId가 없으면 EndBlockId가 누락되어 저장소가 무한루프를 돌면서 데이터를 요청하기 때문에 EndBlockId Misiing Timeout 타이머를 시작
16. Name에 StartBlockId 추가
17. Name 검색 시작 (StartBlockId가 포함된 Name)
18. 검색 완료 대기
19. 검색이 실패하면 26단계로 이동
20. 검색된 데이터 패킷 저장
21. 검색된 데이터 패킷에 FinalBlockId가 포함되어 있고 FinalBlockId가 EndBlockId보다 작거나 EndBlockId가 없는 경우 EndBlockId를 FinalBlockId로 설정
22. Name의 마지막 구성 요소가 EndBlockId보다 크거나 같으면 마지막 데이터 오브젝트를 의미하기 때문에 insert process 끝
23. 마지막 데이터 오브젝트가 아닌 경우 Name의 마지막 구성 요소 증가
24. 17 단계로 이동
25. 2번에 걸쳐 검색하여 2번 모두 실패하는 경우 프로세스 중단, 성공하는 경우 21 단계로 이동
26. 2번에 걸쳐 검색하여 2번 모두 실패하는 경우 프로세스 중단, 성공하는 경우 14 단계로 이동

EndBlockId Missing Timeout 타이머가 시작되면 repo는 17~26단계 동안 이 타이머를 모니터링하며 시간 초과시 즉시 insert command 중단

#### Repo insert check command progress

1. insert status command 승인, 실패: 2 단계로, 성공: 3 단계로 이동
2. 승인 실패의 경우 authorization failure 응답을 보내고 프로세스 중단 (StatusCode: 401)
3. data name으로 insert progress check
4. status code가 있는 경우 코드를 응답으로 보내고 프로세스 중단 (StatusCode: 404)
5. insertion status check 진행 및 insertion progress status 응답. EndBlockId Missing Timeout 타이머가 실행 중인 경우 타이머를 0으로 설정. 문제가 발생하는 경우 프로세스 중단 (StatusCode: 300)

```
Requester                     Repo                          Data producer
    |                           |                                 |
    |                           |                                 |
  +---+  Insert command       +---+                               |
  |   | --------------------> |   |                               |
  +---+                       |   |                               |
    |                         |   |                               |
  +---+   Confirm start       |   |                               |
  |   | <==================== |   |                               |
  +---+   Reject command      +---+                               |
    |     (with status code)    |                                 |
    |                         +---+     Interest for Data       +---+
    |                         |   | --------------------------> |   |
    |                         +---+                             |   |
    |                           |                               |   |
    |                         +---+       Data segment          |   |
    |                         |   | <========================== |   |
    |                         +---+                             +---+
    |                           |                                 |
    |                           ~                                 ~
    |                           ~                                 ~
    |                           |                                 |
    |                         +---+     Interest for Data       +---+
    |                         |   | --------------------------> |   |
    |                         +---+                             |   |
    |                           |                               |   |
    |                         +---+       Data segment          |   |
    |                         |   | <========================== |   |
    |                         +---+                             +---+
    |                           |                                 |
    |                           |                                 |
    |                           ~                                 ~
    |                           ~                                 ~
    |                           |                                 |
    |                           |                                 |
    |                           |                                 |
  +---+   Status interest     +---+                               |
  |   | --------------------> |   |                               |
  +---+                       |   |                               |
    |                         |   |                               |
  +---+    Status response    |   |                               |
  |   | <==================== |   |                               |
  +---+                       +---+                               |
    |                           |                                 |
    |                           |                                 |
```