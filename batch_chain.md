## batch chain

### hash chain light-weight per-packet authentication
- batch hash chain
  - 이것은 패킷 수신시 provenance 를 보장하는 기본 모드
  - provider 는 hash chain signature 를 생성하기 전에 전체 시퀀스를 가짐 (모든 파일을 구성하고 있음)

#### batch-chain generation example

```
 provider       /test/data/1   /test/data/2   /test/data/3   /test/data/4       consumer
+--------+      +----------+   +----------+   +----------+   +----------+      +--------+
|provider|   +-->segnature1|--->segnature2|--->segnature3|   |segnature4|--+   |consumer|
+--------+   |  +----------+   +----------+   +----------+   +----------+  |   +--------+
             +-------------------------------------------------------------+
```

#### batch-chain verification example

```
 provider       /test/data/4   /test/data/3   /test/data/2   /test/data/1       consumer
+--------+      +----------+   +----------+   +----------+   +----------+      +--------+
|provider|   +--|segnature4|   |segnature3<---|segnature2<---|segnature1<--+   |consumer|
+--------+   |  +----------+   +----------+   +----------+   +----------+  |   +--------+
             +-------------------------------------------------------------+
```

### balke3

|value|reference|description|
|:---|:---|:---|
|0|DigestSha256|Integrity protection using SHA-256 digest|
|1|SignatureSha256WithRsa|Integrity and provenance protection using RSA signature over a SHA-256 digest|
|3|SignatureSha256WithEcdsa|Integrity and provenance protection using an ECDSA signature over a SHA-256 digest|
|4|SignatureHmacWithSha256|Integrity and provenance protection using SHA256 hash-based message authentication codes|
|_**5**_|_**SignatureSha256WithHashChain**_|_Integrity and provenance protection using RSA signature over a Hash-Chain digest_|
|_**6**_|_**DigestBlake3**_|_Integrity protection using Blake3 digest_|
|_**7**_|_**SignatureBlake3WithHashChain**_|_Integrity and provenance protection using Blake3 signature over a Hash-Chain digest_|
|2,5-200||reserved for future assignments|
|>200||unassigned|

- BLAKE-3 is compatible with SHA-256
  - https://github.com/BLAKE3-team/BLAKE3
  - https://github.com/BLAKE3-team/BLAKE3/tree/master/c
  - BLAKE3 is based on an optimized instance of the established hash function BLAKE2 and on the original Bao tree mode. The specifications and design rationale are available in the BLAKE3 paper. The default output size is 256 bits. The current version of Bao implements verified streaming with BLAKE3.


### implementation

- https://named-data.net/doc/NDN-packet-spec/current/signature.html
- ndn-cxx HashChain
- ndn-cxx/ndn-cxx/security/
  - Along with signature-sha256-with-ecds
  - Digest-sha256
  - Digest-blake3
  - Signature-hash-chain-with-blake3 
- Validation-policy and key-chain:
  - Make changes to validate hash chain
  - Make changes to validate Blake3 
