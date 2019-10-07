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


- manifest file example
  - This file is first packet
  - The response of a request from consumer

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