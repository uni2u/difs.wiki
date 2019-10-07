## Introduce

### DIFS (Data Infra File System)

> NDN based Object Storage 를 목표로 함

- segments are stored on file storage
- content is retrieved through key-value storage which file storage has been stored
- '_DIFS = DIFS file storage + DIFS Key/Value storage_'

#### DIFS File Storage

- store segments (segment = data chunk)

```
                                                          + contents
                                                            - manifest
                                                            - segment01
                                                            - segment02
                                                            - ...
                                                            - segmentXX
  (source)        (source)        (source)               (source)
      |               |               |                      |
      R ------------- R ------------- R -------------------- R
      |               |               |                      |
      |               |               |                      |
(/storage01)    (/storage02)    (/storage03)    ...    (/storageXX)
                                                         + stored segments
                                                           - manifest
                                                           - segment01
                                                           - segment02
                                                           - ...
                                                           - segmentXX
                                                         + contents_name hashing
                                                           - find key-value store
                                                           - create key-value request
```

- Producer (데이터 제공자 || 생산자)
  - 데이터 생산자는 해당 데이터에 대한 정보를 담은 manifest 파일을 생성함
    - manifest 파일에는 제공할 데이터에 대한 정보 포함
    - manifest 파일은 요청 interest 에 대한 첫번째 데이터로 제공됨
- file storage (파일 저장소)
  - 데이터 생산자는 데이터 저장 능력이 없는 것으로 가정함
  - 네트워크에 데이터 저장 요청
    - `$ndnputfile <command> repo-prefix ndn-name  filename`
    - ~~repo-prefix~~: 해당 command 를 받은 DIFS 에서 처리하기 때문
  - DIFS 모듈은 데이터 저장 요청을 처리함
    - 생산자에게 interest 전송: /network/producer/content-name
    - 생산자로 부터 manifest 파일 제공 받음
    - manifest 파일 확인: segment 숫자 확인
    - 생산자에게 interest 전송: /network/producer/content-name/#segmentNum

```json
{
  "info": {
    "name": "content_name",
    "hash": "hash_value",
    "version_info": "integer",
    "segment": "integer"
  }
}
```

- Consumer interest 처리
  - consumer 로 부터 interest 요청 받음
    - `$ndngetfile <command> ndn-name`
  - 요청받은 DIFS 내부 확인
    - ndn-name 에 해당하는 데이터가 있는지 확인
    - 일치하는 데이터가 있으면 해당하는 manifest 를 consumer 에게 응답
  - 일치하지 않는 경우
    - ndn-name 해싱 결과를 담당하는 KV storage 에 consumer 요청 재전송
      - interest: /KV storage/fetch/hash-result
  - KV storage
    - hash-result 에 해당하는 data (manifest) 응답
  - KV storage 로 요청을 보낸 DIFS 는 응답받은 manifest 를 consumer 에게 재전송  

#### DIFS Key-Value Storage

KeyValue Storage 는 최초 consumer 의 interest 요청을 받은 DIFS file system 에서 interest 에 대한 데이터가 없는 경우 활용된다. 즉, 최초 interest 를 받은 storage 에 데이터가 없는 경우 DIFS 에서 데이터를 제공할 수 있는 storage 의 위치를 consumer 에게 제공하는 것이다.

이를 위하여 DIFS 는 ndn-name (또는 content_name) 을 hashing 하게 되는데 이 hashing 결과를 통해 해당 범위 (range) 를 담당하는 KeyValue Storage 를 찾을 수 있다. 이렇게 검색된 KeyValue Storage 에는 ndn-name 에 대한 데이터로 manifest 파일을 제공하며 manifest 파일에는 해당 ndn-name 에 대한 데이터 정보 및 제공 가능한 file storage 리스트가 존재한다.

```
      R ------------- R ------------- R -------------------- R
      |               |               |                      |
      |               |               |                      |
(/storage01)    (/storage02)    (/storage03)    ...    (/storageXX)
                  + selected key-value storage
                    - create key-value table
                    - key: contents_name hashing
                    - value: who stored this segments
                  + create manifest
                    - contents_info
                    - servers
                    - segments
```

- Consumer (소비자 || 요청자)
  - consumer 로 부터 interest 요청을 받음
    - `$ndngetfile <command> ndn-name`
- Consumer interest 를 받은 DIFS file system
  - 요청받은 DIFS 내부 확인
    - ndn-name 에 해당하는 데이터가 있는지 확인
    - 일치하는 데이터가 있으면 해당하는 manifest 를 consumer 에게 응답
  - 일치하지 않는 경우
    - ndn-name 해싱 결과를 담당하는 KV storage 에 consumer 요청 재전송
    - interest: /KV storage/fetch/hash-result
- KeyValue storage
  - hash-result 에 해당하는 data (manifest) 응답
  - KV storage 로 요청을 보낸 DIFS 는 응답받은 manifest 를 consumer 에게 재전송

``` json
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