# DIFS 동적노드구성

- Operator 가 직접 노드를 구성함
  - Operator 가 모니터링을 통해 필요한 구역에 서버를 추가하는 구조

## config

- init 과 동시에 실행
- 추가할 노드의 형태와 range 에 대한 힌트를 포함
  - `type`: 추가할 노드의 형태 정의 (manager 또는 node)
    - manager: 최초 노드로서 manager 로 동작
    - node: 추가 노드로서 일반 node 로 동작
  - `from`: hash-range 를 split 할 노드 정보
    - left (option): hash-range 대상 노드 이름
    - right (option): hash-range 대상 노드 이름
    - left 와 right 모두 정의된 경우 추가 노드는 left 와 right 사이에 위치 (hash-range)

```
{
  "type": "manager or node",
  "from": {
    "left": "node_name",
    "right": "node_name"
  }
}

# manager 의 예)
{
  "type": "manager",
  "from": {
    "left": "",
    "right": ""
  }
}

# node 의 예)
{
  "type": "node",
  "from": {
    "left": "manager",
    "right": ""
  }
}
```

### _config Interest_ (command parameter)

- `ndn://{manager_name}/init`
  - type: manager/node
  - from_left (option): node_name
  - from_right (option): node_name
- command parameter 활용 방안에 대한 이슈 생성
  - config 파일을 활용하지 않고 command parameter 를 사용할 수 있음

## keyspace file

- manager 노드가 관리하는 DIFS 클러스터의 hash-range 파일
  - DIFS 각 노드의 hash-range 정보
  - init 의 from 정보를 기반으로 추가 노드의 hash-range 계산
- `keyspace file`
  - 버전을 name 으로 설정
  - DIFS 클러스터의 모든 노드는 동일 버전의 keyspace file 을 가지고 있으며 이를 활용하여 manifest 파일을 저장할 노드를 파악

```
{
  "keyspaces": [
    {
      "node": "node_name",
      "start": "start hash-range num",
      "end": "end hash-range num"
    },
    {
      "node": "node_name",
      "start": "start hash-range num",
      "end": "end hash-range num"
    }
  ]
}
```

### _keyspace Interest_

- version announce: `ndn://{node_name}/keyspace/ver/{version_num}`
  - version_num == keyspace_name
  - DIFS 클러스터의 모든 노드는 manager 노드로 부터 위 _Interest_ 를 받고 자신의 keyspace file 의 name 과 비교
  - 응답은 200OK
- fetch keyspace: `ndn://{manager_name}/keyspace/fetch/{version_num}`
  - DIFS 클러스터의 모든 노드는 version announce 관련 _Interest_ 를 통해 keyspace file 의 name 을 비교하고
  - name 이 다른 경우 manager 노드에게 해당 keyspace 파일을 요청
  - manager 노드는 해당 version 의 keyspace 파일로 응답

## keyspace split

- 일반 노드가 추가되면 manager 노드는 일반 노드의 config 정보 중 from 부분을 확인
- from 노드의 hash-range 를 50:50 으로 분할하고 추가된 노드에 50 에 해당하는 hash-range 를 부여함

```
대상 노드 (hash-range)
+----------------------------------------------+
|[][][][][][][][][][][]  [][][][][][][][][][][]|
+----------------------------------------------+

추가 노드 (hash-range)    대상 노드 (hash-rnage)
+----------------------++----------------------+
|[][][][][][][][][][][]||[][][][][][][][][][][]|
+----------------------++----------------------+


left             right
+-------------++---------+
|[][][] [][][]||[][] [][]|
+-------------++---------+

left     추가노드     right
+------++----------++----+
|[][][]||[][][][][]||[][]|
+------++----------++----+
```

## coordination

- manager 노드는 merge/split 대상 노드 상호간 name 을 알려줌
  - 데이터 제공/저장 노드들은 상호 name 을 알지 못함

### _coordination Interest_ (command parameter)

- `ndn://{(form and to)_node_name}/coordination`
  - method: merge/split
  - from_node: merge/split 데이터 제공 노드 name
  - to_node: merge/split 데이터 저장 노드 name

## manifestlist file

- from 노드와 추가/삭제 노드 사이에 주고받는 file
- 추가/삭제 노드는 from 노드가 어떤 manifest 를 가지고 있는지 알 수 없기 때문
- from 노드는 추가/삭제 데이터를 저장할 노드에게 제공할 manifest 만 추려 manifestlist 생성

```
{
  "manifests": [
    {
      "key": "manifest_name"
    },
    {
      "key": "manifest_name"
    }
  ]
}
```

### _manifestlist Interest_

- `ndn://{from_node_name}/manifestlist`
  - 추가/삭제로 인해 데이터를 split/merge 할 노드에게 자신이 관리중인 manifest 리스트를 제공
    - 데이터 저장 노드들은 어떤 manifest 를 저장하여야 하는지 알 수 없음
    - 데이터 제공 노드는 자신의 manifest 리스트를 생성
    - 데이터 저장 노드는 coordination _Interest_ 의 parameter 로 확인한 from_node 정보 조합
      - `ndn://{데이터 제공 노드 name}/manifestlist`
    - 데이터 저장 노드는 manifest 정보를 조합하여 실제 manifest 요청
      - `ndn://{데이터 제공 노드 name}/{manifest_name}`

## complete

- merge/split 동작이 완료됨을 manager 노드에 보고

### _complete Interest_ (command parameter)

- `ndn://{manager_node}/complete`
  - method: merge/split
  - from_node: merge/split 데이터 제공 노드 name
  - to_node: merge/split 데이터 저장 노드 name

## available

- manager 노드는 complete Interest 를 받음으로 노드 추가/삭제로 변경된 keyspace 준비가 완료됨을 체크
- DIFS 클러스터의 모든 노드에게 변경된 keyspace 를 사용할 것을 지시
  - keyspace 를 미리 받은 내용으로 동작하는 경우 오류 발생 가능성이 높음
    - 데이터 저장 노드가 동작을 완료하기 전 다른 노드로 부터 데이터 요청을 받는 경우
      - 업데이트된 keyspace 로 인해 추가/삭제된 노드가 manifest 를 제공하여야 하는데
        - '/rollin' 요청 -> name 해쉬 -> 요청받은 노드의 keyspace 확인 -> 추가/삭제 데이터 저장노드가 keyspace 에 위치함 확인 -> 추가/삭제 데이터 저장 노드에게 manifest 요청
      - 데이터 merge/split 이 완료되기 이전이기 때문에 manifest 를 제공하지 못하는 경우 발생 
        - 추가/삭제 데이터 저장 노드에서 '/rollin' 에 대한 manifest 를 찾을 수 없음

### _available Interest_

- `ndn://{node_name}/available`

---

## init flow

- 최초 operator 는 node 의 config 에 다음과 같이 명시
  - type: manager
- node type 이 manager 인 node 생성
  - 하나의 node 이기 때문에 전체 hash-range 를 가짐
  - keyspace file 생성 (version: 01, name: 01)
- operator 가 필요에 의해 node 하나 추가
  - 추가 node 의 config
    - type: node
    - from: manager_node_name
- operator 가 추가한 노드 실행
  - config 에 의해 manager node 와 연결
- manager node
  - from node 의 hash-range 정보 확인
  - from node 의 hash-range 분할 (50:50)
  - 추가한 노드에 50, from node 에 나머지 50 에 해당하는 keyspace file 생성
  - 새로 생성한 keyspace file (version: 02, name: 02)

```
+---------+                         +---------+
|NEW node |                         |  added  |
|(manager)|                         |  node   |
+---------+                         +---------+
     |                                   |
     |--+                                |
     |  |                                |
   check config                          |
   type:manager                          |
     |  |                                |
     |--+                                |
     |                                   |
     |--+                                |
     |  |                                |
  Assignment of an hash range            |
  create keyspace file 01                |
     |  |                                |
     |--+                                |--+
     |                                   |  |
     |                                set config
     |                                type: node
     |                                from: manager_node
     |                                   |  |
     |                                   |--+
     |                                   |
     |<---------Interest (init)----------|
     |---------------200OK-------------->|
     |                                   |
     |--+                                |
     |  |                                |
  Assignment of an hash range            |
  create keyspace file 02                |
     |  |                                |
     |--+                                |
     |                                   |
```

## add flow

- 가정) init 관련 프로세스 종료
- manager node 는 추가 노드의 from 확인
  - from 노드의 hash-range 를 나눔 (50:50)
  - 추가 노드에게 50, from 노드에게 나머지 50에 해당하는 hash-range 설정
  - keyspace 파일 생성 후 version_num 으로 naming
  - DIFS 클러스터 모든 노드에게 keyspace version 확인 Interest 전송
    - `ndn://{node_name}/keyspace/ver/{version_num}`
- keyspace version Interest 를 받은 각 노드는 200OK, 404NOK 등의 응답을 manager 노드로 전송
- 각 노드는 자신이 가지고 있는 keyspace name (version num) 과 비교 후
- manager 노드에게 keyspace 파일 요청 Interest 를 전송
  - `ndn://{manager_name}/keyspace/fetch/{version_num}`
- manager 노드는 각 노드로 부터 받은 keyspace fetch Interest 에 대하여 keyspace 파일로 응답
- 최신 keyspace 파일을 받은 노드는 자신의 keysapce 범위 확인
- manager node
  - split 대상 노드들에게 coordination Interest 를 전송
  - `ndn://{(form and to)_node_name}/coordination`
- from node
  - 자신의 keyspace 가 나누어짐을 확인
  - 자신의 keyspace 에 해당하지 않는 manifest 의 이름을 모아 manifestlist file 생성
- to node (added node)
  - coordination Interest 의 파라미터 정보를 통해 from 노드에게 manifestlist 요청 Interest 전송
  - `ndn://{from_node_name}/manifestlist`
    - (from 노드는 자신이 관리하지 않을 manifest 파일이 담긴 manifestlist 응답)
  - from 노드로 부터 전달받은 manifestlist 파일을 확인하고 각 manifest 파일 요청
    - `ndn://{from_node_name}/{manifest_name}`
  - 모든 파일을 from 노드로 부터 전송받을 후 manager 노드로 완료 Interest 전송
    - `ndn://{manager_node}/complete`
- manager 노드는 완료 메시지를 확인하고 모든 노드에게 새로운 keyspace 동작 Interest 전송
  - `ndn://{node_name}/available`
- DIFS 클러스터의 모든 노드는 새로운 keyspace 를 기반으로 동작

```
+---------+                         +---------+                         +---------+                         +---------+
|  added  |                         | manager |                         | difs    |                         | difs    |
|   node  |                         |  node   |                         | node01  |                         | node02  |
+---------+                         +---------+                         +---------+                         +---------+
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<--Interest (check keyspace ver)---|                                   |                                   |
     |---------------200OK-------------->|                                   |                                   |
     |                                   |---Interest (check keyspace ver)-->|                                   |
     |                                   |---------------------Interest (check keyspace ver)-------------------->|
     |                                   |<--------------200OK---------------|                                   |
     |                                   |<--------------------------------200OK---------------------------------|
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |-----Interest (fetch keyspace)---->|                                   |                                   |
     |<-------Data (keyspace file)-------|                                   |                                   |
     |                                   |<----Interest (fetch keyspace)-----|                                   |
     |                                   |<----------------------Interest (fetch keyspace)-----------------------|
     |                                   |--------Data (keyspace file)------>|                                   |
     |                                   |--------------------------Data (keyspace file)------------------------>|
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<-----Interest (coordination)------|                                   |                                   |
     |---------------200OK-------------->|------Interest (coordination)----->|                                   |
     |                                   |<--------------200OK---------------|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |------------------------Interest (manifestlist)----------------------->|                                   |
     |<--------------------Data (manifestlist file)--------------------------|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |--------------------------Interest (manifest)------------------------->|                                   |
     |<----------------------Data (manifest file)----------------------------|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |--------Interest (complete)------->|                                   |                                   |
     |<--------------200OK---------------|                                   |                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |                                   |--------Interest (available)------>|                                   |
     |<-------Interest (available)-------|-------------------------Interest (available)------------------------->|
     |---------------200OK-------------->|<--------------200OK---------------|                                   |
     |                                   |<--------------------------------200OK---------------------------------|
     |                                   |                                   |                                   |
```

## leave flow

- 가정) operator 는 삭제 노드가 가지고 있는 data 를 삭제함 (ndndelfile)
  - 이후 manager 노드에게 해당 노드를 leave 하도록 명령 (예: `ndndelnode {node_name}`)
- manager node 는 삭제 노드의 node_name 확인
  - 삭제될 노드의 from 정보를 확인하고
  - 삭제 노드의 hash-range 를 from 노드의 hash-range 에 포함
  - keyspace 파일 생성 후 version_num 으로 naming
  - DIFS 클러스터 모든 노드에게 keyspace version 확인 Interest 전송
    - `ndn://{node_name}/keyspace/ver/{version_num}`
- keyspace version Interest 를 받은 각 노드는 200OK, 404NOK 등의 응답을 manager 노드로 전송
- 각 노드는 자신이 가지고 있는 keyspace name (version num) 과 비교 후
- manager 노드에게 keyspace 파일 요청 Interest 를 전송
  - `ndn://{manager_name}/keyspace/fetch/{version_num}`
- manager 노드는 각 노드로 부터 받은 keyspace fetch Interest 에 대하여 keyspace 파일로 응답
- 최신 keyspace 파일을 받은 노드는 자신의 keysapce 범위 확인
- manager node
  - merge 대상 노드들에게 coordination Interest 를 전송
  - `ndn://{(form and to)_node_name}/coordination`
- from node (leave node)
  - 자신의 keyspace 가 merge 됨을 확인
  - 자신의 keyspace 에 해당하는 모든 manifest 의 이름을 모아 manifestlist file 생성 
- to node
  - 자신의 keyspace 가 merge 됨을 확인
  - coordination Interest 의 파라미터 정보를 통해 from 노드에게 manifestlist 요청 Interest 전송
  - `ndn://{from_node_name}/manifestlist`
    - (from 노드는 자신의 모든 manifest 파일이 담긴 manifestlist 응답)
  - from 노드로 부터 전달받은 manifestlist 파일을 확인하고 각 manifest 파일 요청
    - `ndn://{from_node_name}/{manifest_name}`
  - 모든 파일을 from 노드로 부터 전송받을 후 manager 노드로 완료 Interest 전송
    - `ndn://{manager_node}/complete`
- manager 노드는 완료 메시지를 확인하고 모든 노드에게 새로운 keyspace 동작 Interest 전송
  - `ndn://{node_name}/available`
- DIFS 클러스터의 모든 노드는 새로운 keyspace 를 기반으로 동작

```
+---------+                         +---------+                         +---------+                         +---------+
| leaved  |                         | manager |                         | difs    |                         | difs    |
|   node  |                         |  node   |                         | node01  |                         | node02  |
+---------+                         +---------+                         +---------+                         +---------+
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<--Interest (check keyspace ver)---|                                   |                                   |
     |---------------200OK-------------->|                                   |                                   |
     |                                   |---Interest (check keyspace ver)-->|                                   |
     |                                   |---------------------Interest (check keyspace ver)-------------------->|
     |                                   |<--------------200OK---------------|                                   |
     |                                   |<--------------------------------200OK---------------------------------|
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |-----Interest (fetch keyspace)---->|                                   |                                   |
     |<-------Data (keyspace file)-------|                                   |                                   |
     |                                   |<----Interest (fetch keyspace)-----|                                   |
     |                                   |<-----------------------Interest (fetch keyspace)----------------------|
     |                                   |--------Data (keyspace file)------>|                                   |
     |                                   |--------------------------Data (keyspace file)------------------------>|
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<-----Interest (coordination)------|                                   |                                   |
     |---------------200OK-------------->|------Interest (coordination)----->|                                   |
     |                                   |<--------------200OK---------------|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<-----------------------Interest (manifestlist)------------------------|                                   |
     |---------------------Data (manifestlist file)------------------------->|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |<-------------------------Interest (manifest)--------------------------|                                   |
     |-----------------------Data (manifest file)--------------------------->|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |                                   |<-------Interest (complete)--------|                                   |
     |                                   |---------------200OK-------------->|                                   |
     |                                   |                                   |                                   |
     |                                   |                                   |                                   |
     |                                   |--------Interest (available)------>|                                   |
     |                                   |-------------------------Interest (available)------------------------->|
     |                                   |<--------------200OK---------------|                                   |
     |                                   |<--------------------------------200OK---------------------------------|
     |                                   |                                   |                                   |
```