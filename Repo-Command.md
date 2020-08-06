## Repo Command

repo의 insertion, deletion 등의 명령은 'Signed Interest' 형식으로 인코딩된다.

```
/<repo-prefix>/<command-verb>/................./.........................................
                              \______  _______/ \__________________  ___________________/
                                     \/                            \/
                             RepoCommandParameter   Signed Interest additional components
```

repo 'command interest'의 시멘틱은 다음과 같다:

- \<repo-prefix>: listening 하고 있는 특정 repo prefix
- \<command-verb>: command의 name
- \<RepoCommandParameter>: repo command의 parameter

아래 컴포넌트는 access control을 위한 signed interest의 컴포넌트이다:

- \<timestamp>
- \<random-value>
- \<SignatureInfo>
- \<SignatureValue>

예를 들어 repo-prefix 가 '/ucla/ca/repo' 인 경우 command는 다음과 같이 정의된다.

```
/ucla/cs/repo/<command verb>/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>
```

### RepoCommandParameter

```
RepoCommandParameter ::= REPOCOMMANDPARAMETER-TYPE TLV-LENGTH
                           Name?
                           StartBlockId?
                           EndBlockId?
                           ProcessId?
                           InterestLifetime?
                           ForwardingHint?


Name                  ::= NAME-TYPE TLV-LENGTH NameComponent*
NameComponent         ::= NAME-COMPONENT-TYPE TLV-LENGTH BYTE+

StartBlockId          ::= STARTBLOCKID-TYPE TLV-LENGTH
                           NonNegativeInteger

EndBlockId            ::= ENDBLOCKID-TYPE TLV-LENGTH
                           NonNegativeInteger

ProcessId             ::= PROCESSID-TYPE TLV-LENGTH
                           NonNegativeInteger

InterestLifetime      ::= INTEREST-LIFETIME-TYPE TLV-LENGTH
                           NonNegativeInteger

ForwardingHint        ::= FORWARDING-HINT-TYPE TLV-LENGTH
                           Delegation+
```

#### StartBlockId, EndBlockId

StartBlockId와 EndBlockId는 세그먼트 데이터를 처리하는데 사용된다. StartBlockId는 첫번째 세그먼트 번호를 의미하고 EndBlockId는 마지막 세그먼트 번호를 의미한다. Repo는 StartBlockId와 EndBlockId 사이의 ID를 가진 세그먼트 데이터를 처리한다. StartBlockId가 없으면 repo 프로세스의 첫번째 세그먼트 ID는 0이다. EndBlockId가 없는 시나리오는 Repo Insertion Command 섹션 및 Repo Deletion Command 섹션에서 설명한다.

#### Conflict of Selectors and StartBlockId, EndBlockId

repo는 RepoCommandParameter에 StartBlockId와 EndBlockId를 동시에 사용하는 명령을 처리할 수 없다. RepoCommandParameter에 동시 포함을 선택한 경우 repo는 command interest를 무시하고 '405' 오류코드를 리턴한다.

#### ProcessId

ProcessId는 삽입 및 삭제 check command에서 특정 삽입 및 삭제 프로세스를 나타내는데 사용된다. ProcessId는 삽입과 삭제 command의 응답으로 가지고 온다.

#### InterestLifetime

InterestLifetime은 interest에 대한 데이터 응답간 최대 대기 시간을 의미한다. InterestLifetime 이후에 데이터가 수신되지 않으면 interest 시간이 초과된다. InterestLifetime은 선택사항이며 지정하지 않는 경우 기본값으로 설정된다.

#### ForwardingHint

ForwardingHint 요소에는 링크 오브젝트 섹션에 정의된 name 위임(delegation) 목록이 포함되어 있다. 각 위임은 위임 경로를 따라 interest를 전달하여 요청된 데이터 패킷을 검색할 수 있음을 의미한다. ForwardingHint가 포함된 interest의 forwarding logic 세부 사항은 별도의 문서로 정의된다.

### Repo Command Response

Repo command response는 repo command interest의 응답인 데이터 패킷이다. 응답에는 명령 프로세스 및 기타 정보의 상태를 나타내는 상태 코드가 포함된다. RepoCommandResponse라고 하는 TLV-인코딩 블록은 데이터 패킷의 내부 콘텐츠로 인코딩된다.

```
RepoCommandResponse   ::= INSERTSTATUS-TYPE TLV-LENGTH
                            ProcessId?
                            StatusCode
                            StartBlockId?
                            EndBlockId?
                            InsertNum?
                            DeleteNum?

ProcessId             ::= PROCESSID-TYPE TLV-LENGTH
                            NonNegativeInteger 

StatusCode            ::= STATUSCODE-TYPE TLV-LENGTH
                            NonNegativeInteger    

StartBlockId          ::= STARTBLOCKID-TYPE TLV-LENGTH
                            NonNegativeInteger

EndBlockId            ::= ENDBLOCKID-TYPE TLV-LENGTH
                            NonNegativeInteger

InsertNum             ::= INSERTNUM-TYPE TLV-LENGTH
                            NonNegativeInteger

DeleteNum             ::= DELETENUM-TYPE TLV-LENGTH
                            NonNegativeInteger
```

#### Name

Name은 repo command의 \<RepoCommandParameter>에 있는 name을 의미한다.

#### ProcessId

ProcessId는 repo가 command process의 숫자를 나타내기 위해 난수(random number)로 생성된다. 클라이언트는 ProcessId를 사용하여 특정 명령의 상태(status)를 확인할 수 있다.

#### StatusCode

StatusCode는 repo command process의 상태를 나타낸다. 삽입 및 삭제 명령의 상태 코드는 삽입 및 삭제 wiki에 설명한다.

#### StartBlockId, EndBlockId

StartBlockId 및 EndBlockId는 RepoCommandParameter와 동일하다. RepoCommandParameter에있는 항목 중 하나가 없으면 repo는 현재 알려진 ID로 설정한다. 예를 들어 RepoCommandParameter에 StartBlockId가 없으면 응답으로 StartBlockId를 0으로 설정한다. RepoCommandParameter에 EndBlockId가 없으면 Repo가 데이터 패킷에서 FinalBlockId를 얻을 때까지 EndBlockId가 null로 설정된다. 반환 된 데이터 패킷의 FinalBlockId가 EndBlockId보다 작은 경우 EndBlockId는 FinalBlockId로 설정된다.

#### InsertNum, DeleteNum

InsertNum은 insertion status check 명령에 대한 응답으로 repo에 성공적으로 삽입된 데이터 패킷 수를 나타낸다. DeleteNum은 deletion command 및 deletion check command에 대한 응답으로 사용된다. DeleteNum은 repo에서 성공적으로 삭제된 데이터 패킷 수를 나타낸다.

### Repo TLV Type Encoding Number

|Type|Number|
|:---|:---|
|RepoCommandParameter|201|
|StartBlockId|204|
|EndBlockId|205|
|ProcessId|206|
|RepoCommandResponse|207|
|StatusCode|208|
|InsertNum|209|
|DeleteNum|210|
|InterestLifetime|214|

### Repo Trust Model

repo trust model은 PKI와 같이 repo 서비스를 실행하는 사람에 따라 다르다. repo는 자체 검증 정책을 지정할 수 있고, 데이터 소비자는 자체 신뢰 앵커를 지정할 수 있다.