## Database design

### Columns

- name: 데이터 패킷의 TLV 블록 name (BLOB PRIMARY KEY)
- data: 전체 TLV 포멧 데이터 패킷 (BLOB)
- parentName: name-1의 길이를 가진 name의 TLV 포멧 prefix. 예를들어 name이 /a/b/c 이면, pname은 /a/b 이다. root name /의 경우 pname은 NULL (BLOB)
- nChildren: 직계 자식 수를 의미한다. 예를들어 /a/b, /a/b/c, /a/b/d, /a/b/c/d 와 같은 row name이 있는 경우 /a/b의 자식 수는 2이고, /a/b/c의 자식 수는 1, /a/b/d와 /a/b/c/d의 자식 수는 0 (INTEGER)

name 및 pname을 이용하여 테이블은 prefix tree를 생성한다.