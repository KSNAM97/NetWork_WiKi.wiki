# ACL (Access Control List)

네트워크 트래픽을 필터링하여 허용 또는 차단하는 기능

---

## Standard ACL

- **출발지 IP 주소**만을 기준으로 필터링
- ACL 번호: **1 ~ 99**, 1300 ~ 1999

```
Router(config)# access-list [1-99] permit/deny [Source-IP] [Wildcard]
Router(config-if)# ip access-group [ACL번호] in/out
```

### 예시

```
R1(config)# access-list 10 deny 192.168.10.0 0.0.0.255
R1(config)# access-list 10 permit any
!
R1(config)# interface fastethernet 0/0
R1(config-if)# ip access-group 10 in
```

> ⚠️ Standard ACL은 목적지에 **최대한 가깝게** 적용 (출발지 정보만 있어 범위 최소화 필요)

---

## Extended ACL

- **출발지 IP, 목적지 IP, Protocol, Port** 번호를 기준으로 필터링
- ACL 번호: **100 ~ 199**, 2000 ~ 2699

```
Router(config)# access-list [100-199] permit/deny [Protocol] [Src-IP] [Wildcard] [Dst-IP] [Wildcard] [eq Port]
Router(config-if)# ip access-group [ACL번호] in/out
```

### 예시

```
R1(config)# access-list 101 deny tcp 192.168.10.0 0.0.0.255 host 10.10.10.1 eq 80
R1(config)# access-list 101 deny tcp 192.168.10.0 0.0.0.255 host 10.10.10.1 eq 443
R1(config)# access-list 101 permit ip any any
!
R1(config)# interface fastethernet 0/0
R1(config-if)# ip access-group 101 in
```

> ✅ Extended ACL은 출발지에 **최대한 가깝게** 적용 (불필요한 트래픽을 초기에 차단)

---

## Named ACL

ACL 번호 대신 이름을 사용하는 방식 — 가독성 및 수정 용이

```
R1(config)# ip access-list standard BLOCK_HOST
R1(config-std-nacl)# deny 192.168.10.1
R1(config-std-nacl)# permit any
!
R1(config)# ip access-list extended ALLOW_WEB
R1(config-ext-nacl)# permit tcp any any eq 80
R1(config-ext-nacl)# permit tcp any any eq 443
R1(config-ext-nacl)# deny ip any any
```

---

## ACL 규칙

1. **순서대로 처리** — 위에서 아래로, 첫 번째 일치 항목에서 처리 종료
2. **암묵적 Deny** — ACL 마지막에 `deny any`가 자동 추가
3. **새 항목은 끝에 추가** — 번호 ACL은 중간 삽입 불가 (Named ACL은 가능)

---

## TCP Intercept

SYN Flooding(DoS 공격) 방어 기능

```
R1(config)# access-list 101 permit tcp any host 10.10.10.1
!
R1(config)# ip tcp intercept list 101
R1(config)# ip tcp intercept mode [intercept | watch]
```

| 모드 | 설명 |
|------|------|
| **intercept** | Router가 3-way Handshake를 대신 처리 후 서버에 연결 |
| **watch** | 연결을 감시하다 임계값 초과 시 차단 |

---

## 정보 확인

```
R# show access-lists
R# show ip access-lists
R# show interface fa0/0        ← 적용된 ACL 확인
```
