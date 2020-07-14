
#### balke3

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