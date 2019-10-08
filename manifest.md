## manifest

### What is manifest

#### 정의

우선 [draft-irtf-icnrg-terminology-01](https://tools.ietf.org/html/draft-irtf-icnrg-terminology-01) 및 [File-Like ICN Collection (FLIC) draft-irtf-icnrg-flic-01](https://tools.ietf.org/html/draft-irtf-icnrg-flic-01) 에 정의된 내용을 살펴보면 다음과 같다.

> *Manifest*:
>
>  A type of Data packet that contains Full Name Links to one or more
>  Data Packets.  Manifests group collections of related Data packets
>  under a single Name.  This has the additional benefit of
>  amortizing the signature verification cost for each Data packet
>  referenced by the inner Links.  Manifests typically contain
>  additional metadata, e.g., the size (in bytes) of each linked Data
>  packet and the cryptographic hash digest of all Data contained in
>  the linked Data packets.

- manifest 는
  - 하나 이상의 데이터 패킷에 대한 전체 이름 링크를 포함하는 데이터 패킷 유형
  - 단일 이름으로 관련 데이터 패킷의 모음을 그룹화
    - 내부 링크에서 참조하는 각 데이터 패킷에 대한 서명 검증 비용을 줄이는 이점
  - 일반적으로 연결된 각 데이터 패킷의 크기 (바이트) 및 연결된 데이터 패킷에 포함 된 모든 데이터의 암호화 해시 다이제스트와 같은 추가 메타 데이터 포함

### Why manifest

현재 manifest 성능 및 활용성을 볼 수 있는 논문인 [Preventing information leakage in NDN with name and flow filters](https://hal.univ-lorraine.fr/tel-02094910/document) 을 참조할 수 있다.

### use case

이러한 장점을 실제 구체화하기 위하여 여러 서비스 및 시스템에서 manifest 를 채용하는 방법들이 소개되고 있다. 몇가지를 살펴보면 다음과 같다.

- [embedded manifest](https://named-data.net/wp-content/uploads/2014/09/ndn-tr-25-manifest-embedding.pdf)
  - NDN 에서 데이터의 무결성과 원천성을 보장하기 위하여 모든 데이터 패킷마다 signature 를 생성하고 적용하여야 함
  - 이는 매우 비효율적인 방법으로 특히 콘텐츠 크기가 매우 큰 경우 나뉘어진 수 많은 segment 마다 signature 를 적용해야 함
  - manifest 를 적용하면 데이터의 해시값이 포함된 manifest 만 signature 를 적용하고
  - 데이터가 전송될 때 해시값을 다이제스트로 함께 전송하면 다이제스트와 manifest 의 값을 비교하여 무결성과 원천성을 보장할 수 있음

- [NDNizing Existing Applications: Research Issues and Experiences](https://conferences.sigcomm.org/acm-icn/2018/proceedings/icn18-final54.pdf)
  - 기존 name prefix 또는 name 과 같은 하나의 네임 스페이스에 대한 정보를 포함하는 컨텐트 객체 또는 작은 컨텐트 객체 모음
  - manifest 가 검색되면 응용 프로그램은 보다 정확한 name prefix 또는 name 을 알고 더 넓은 네임 스페이스에서 검색을 실행하지 않음
  - 이 메커니즘은 이름 검색 범위를 manifest 검색 줄임
  - manifest 는 동기화 제어를 달성하기 위해 더 많은 정보를 포함하도록 확장 가능