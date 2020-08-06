## Tools

repo tools는 command line을 사용하여 repo의 동작을 지시한다.

### ndnputfile

ndnputfile Tool은 데이터를 repo에 insert 하는 데 사용된다.

```
$ndnputfile <command> repo-prefix  ndn-name  filename
```

- repo-prefix: listening 하고 있는 특정 repo prefix
- ndn-name: repo-ng에 정의한 콘텐츠의 service name
- filename: producer가 제공하는 데이터 name을 포함한 prefix

지금까지 지원되는 \<command> 목록은 다음과 같다:

```
 $ndnputfile -h
      -u: unversioned: do not add a version component
      -s: single: do not add version or segment component, implies -u
      -D: use DigestSha256 signing method instead of SignatureSha256WithRsa
      -i: specify identity used for signing Data
      -I: specify identity used for signing commands
      -x: FreshnessPeriod in milliseconds
      -l: InterestLifetime in milliseconds for each command
      -w: timeout in milliseconds for whole process (default unlimited)
      -v: be verbose
```

- '-u'
  - ndn-name 뒤에 버전 번호를 수동으로 추가하려면 '-u'를 지정
  - 없는 경우 ndnputfile은 현재 시간에 따라 버전 번호를 자동으로 추가
  - 아래의 예에서 두 경우 모두 실제 ndn-name은 '/example/data/1/%FD%00%00%01G%F0%C8%AD-'

```
$ndnputfile -u /example/repo/1  /example/data/1/%FD%00%00%01G%F0%C8%AD-  test.txt
$ndnputfile /example/repo/1  /example/data/1/ test.txt
```

- 's'
  - 정확히 하나의 데이터를 사용하여 파일을 저장하려면 '-s'를 지정
  - 이렇게 하면 모든 콘텐츠가 하나의 데이터 패킷에 저장되고 세그먼트 번호가 추가되지 않음
  - 없는 경우 파일 콘텐츠가 여러 개의 세그먼트 데이터로 분리됨
  - 파일이 커서 하나의 데이터 패킷에 저장할 수 없는 경우에는 '-s'를 지정하지 않아야 함
  - 이러한 방식으로 ndnputfile은 자동으로 데이터 내용을 분리하고 세그먼트 번호를 사용하여 서로 다른 세그먼트를 식별
  - 아래의 예에서 '-s'를 사용한 실제 ndn-name은 '/example/data/1/%FD%00%00%01G%F0%C8%AD-'
  - 아래의 예에서 '-s'를 사용하지 않는 경우 데이터는 분할되고 세그먼트 번호는 0부터 시작
    - 실제 ndn-name은 /example/data/1/%FD%00%00%01G%F0%C8%AD-/%00%00 일 수 있음
    - 데이터가 크지 않아 세그먼트 데이터를 사용할 수 없는 경우에 '-s'를 지정하지 않으면 실제 ndn-name은 세그먼트 번호 '/%00%00'이 포함된 세그먼트 하나만 생성
```
$ndnputfile -s /example/repo/1  /example/data/1/  test.txt
$ndnputfile /example/repo/1 /example/data/1/ test.jpg
```

- '-D'
  - 데이터 패킷과 command interest의 서명 방법을 지정하기 위해 '-D'를 사용하여 DigestSha256으로 지정
```
$ndnputfile -D /example/repo/1  /example/data/1/  test.txt
```

- '-I' or '-i'
  - '-I' 또는 '-i'를 사용하여 command interest 또는 데이터에 서명할 ID를 지정
```
$ndnputfile -I /ndn/test/alice /example/repo/1  /example/data/1  test.txt
$ndnputfile -i /ndn/test/bob /example/repo/1  /example/data/1  test.txt
```

- '-x'
  - '-x'를 사용하여 데이터 freshness 시간 지정
  - 시간은 밀리초 단위로 측정
```
$ndnputfile -x 4000 /ndn/test/alice /example/repo/1  /example/data/1  test.txt
```

- '-l'
  - '-l'을 사용하여 interest life time 지정 (제한 시간)
```
$ndnputfile -l 1000 /ndn/test/alice /example/repo/1  /example/data/1  test.txt
```

- '-w'
  - 전체 insert process의 시간 지정 (제한 시간)
    - 시간이 지나면 process 종료

- '-v'
  - '-v'를 사용하여 로그 정보 인쇄

### ndngetfile

ndngetfile Tool은 repo에서 데이터를 fetch 하는 데 사용된다.

```
$ndngetfile <command> ndn-name
```

지금까지 지원되는 \<command> 목록은 다음과 같다:

```
$ndngetfile -h
     -v: be verbose
     -s: only get single data packet
     -u: versioned: ndn-name contains version component.if -u is not specified, this command will return the rightmost child for the prefix
     -l: InterestLifetime in milliseconds
     -w: timeout in milliseconds for whole process (default unlimited)
     -o: write to local file name instead of stdout
```

- '-s'
  - '-s'가 지정되면 하나의 데이터만 얻음
  - 데이터가 ndnputfile '-s'에 의해 insert 된 경우에만 사용
    - 그렇지 않은 경우 오류 발생
  - 세그먼트 번호가 없는 단일 데이터만 해당됨
  - 예) 반환된 데이터는 '/example/data/1/%FD%00%00%01G%F0%C8%AD-'만 될 수 있음
  - 예) data name이 '/example/data/1/%FD%00%00%01G%F0%C8%AD-/%00%00'인 데이터는 가져올 수 없음 (/%00%00 이라는 세그먼트 번호가 있기 때문)
  - '-s'가 지정되지 않은 경우, ndngetfile은 동일한 prefix의 모든 데이터 세그먼트를 가져오기를 시도함
```
$ndngetfile -s /example/data/1
```

- '-u'
  - ndn-name 다음에 버전 번호를 수동으로 추가
  - '-u'를 지정하여 특정 버전의 데이터를 선택
  - '-u'를 지정하지 않으면 최신 버전 번호(가장 오른쪽 하위)가 있는 데이터를 가져옴
```
$ndngetfile -u /example/data/1/%FD%00%00%01G%F0%C8%AD-
```

- '-o'
  - '-o'를 지정하여 로컬 파일에 쓰도록 선택
  - 그렇지 않으면 ndngetfile은 stdout을 사용
  - 아래 예에서 결과는 result.txt에 쓰게됨
```
$ndngetfile -o result.txt /example/data/1
```

- '-w', '-l', '-v'
  - ndnputfile과 유사