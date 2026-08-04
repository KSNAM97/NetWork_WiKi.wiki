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

## 실습 예시

### Extended ACL — 복합 조건 차단

```
# R4의 Telnet, R5의 HTTP, 특정 네트워크 ICMP 차단
R2(config)# access-list 101 deny tcp host 150.1.13.4 13.13.12.0 0.0.0.255 eq 23
R2(config)# access-list 101 deny tcp host 150.3.13.5 13.13.12.0 0.0.0.255 eq 80
R2(config)# access-list 101 deny icmp 13.13.11.0 0.0.0.255 13.13.12.0 0.0.0.255
R2(config)# access-list 101 permit ip any any
!
R2(config)# interface serial 1/0.123
R2(config-if)# ip access-group 101 in
```

### log-input 옵션 — 차단 시 수신 인터페이스와 로그 출력

```
R2(config)# access-list 101 deny tcp host 150.1.13.4 13.13.12.0 0.0.0.255 eq 23 log-input
R2(config)# access-list 101 deny icmp 13.13.11.0 0.0.0.255 13.13.12.0 0.0.0.255 log-input
R2(config)# access-list 101 permit ip any any
```

로그 출력 예시:
```
%SEC-6-IPACCESSLOGP: list 101 denied tcp 150.1.13.4(16795) (Serial1/0.123) -> 13.13.12.2(23), 1 packet
```

### ACL 삭제

```
# Numbered ACL
R(config)# no access-list 101
R(config-if)# no ip access-group 101 in

# Named ACL
R(config)# no ip access-list extended ACL
R(config-if)# no ip access-group ACL in
```

---

## ACL 규칙

1. **순서대로 처리** — 위에서 아래로, 첫 번째 일치 항목에서 처리 종료
2. **암묵적 Deny** — ACL 마지막에 `deny any`가 자동 추가
3. **새 항목은 끝에 추가** — 번호 ACL은 중간 삽입 불가 (Named ACL은 가능)

---

## Time-range ACL

ACL이 **특정 날짜/시간에만 동작**하도록 제한하는 기능

### Periodic (반복 시간대)

```
R(config)# time-range WORK_TIME
R(config-time-range)# periodic weekdays 08:00 to 18:00
R(config-time-range)# periodic weekend 10:00 to 16:00
!
R(config)# access-list 101 permit tcp any host 10.10.10.1 eq 23 time-range WORK_TIME
R(config)# access-list 101 permit tcp any host 10.10.10.1 eq 80 time-range WORK_TIME
```

요일 키워드: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`, `weekdays`, `weekend`, `daily`

### Absolute (특정 기간)

```
R(config)# time-range PROJECT_PERIOD
R(config-time-range)# absolute start 09:30 01 July 2026 end 18:30 29 August 2026
!
R(config)# access-list 103 permit tcp any host 10.10.10.1 eq 23 time-range PROJECT_PERIOD
```

### 확인

```
R# show access-lists
    20 permit tcp any host 13.13.4.4 eq telnet time-range WORK_TIME (active)     ← 시간 범위 안
    20 permit tcp any host 13.13.4.4 eq telnet time-range WORK_TIME (inactive)   ← 시간 범위 밖

R# show time-range
```

---

## IOS XE 최신 트렌드 — Object-Group ACL

> 출처: [Cisco IOS XE 17.x Object Groups for ACLs](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec_zbf_ogacl-xe.html)  
> 개별 ACE 대신 그룹으로 관리 → 설정 간소화, NVRAM 절약, 가독성 향상

### Network Object Group (IP 주소 그룹화)

```
! 서버 그룹 정의
object-group network SERVERS
 host 10.10.10.1                     ! 단일 호스트
 host 10.10.10.2
 192.168.20.0 255.255.255.0          ! 서브넷 범위

! 클라이언트 그룹 정의
object-group network CLIENTS
 192.168.10.0 255.255.255.0
```

### Service Object Group (포트 그룹화)

```
! 웹 서비스 포트 그룹 정의
object-group service WEB_PORTS
 tcp destination eq 80               ! HTTP
 tcp destination eq 443              ! HTTPS
```

### Object-Group 기반 ACL 적용

```
ip access-list extended ALLOW_WEB
 ! CLIENTS 그룹에서 SERVERS 그룹으로의 WEB_PORTS 트래픽 허용
 permit tcp object-group CLIENTS object-group SERVERS object-group WEB_PORTS
 deny ip any any log

interface GigabitEthernet 0/1
 ip access-group ALLOW_WEB in
```

> 기존 방식 대비: CLIENTS(1개 네트워크) × SERVERS(3개 호스트) × WEB_PORTS(2개 포트) = 6줄 → **1줄**로 축약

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

## 정보 확인 (검증 명령어)

```
! 모든 ACL 항목 + 각 항목별 매칭된 패킷 수 — 0이면 트래픽이 통과하지 않은 것
R# show access-lists

! IP ACL만 필터링 — show access-lists와 동일하나 non-IP ACL 제외
R# show ip access-lists

! 인터페이스에 어떤 ACL이 적용됐는지 (in/out 방향 포함)
R# show interface fa0/0

! 인터페이스별 ACL 적용 현황 요약 — 모든 인터페이스를 한번에 확인
R# show ip interface brief | include ACL
R# show ip interface fa0/0     ← Inbound/Outbound access list 항목 확인

! Time-range 현재 상태 확인 — Active/Inactive 여부
R# show time-range

! Object-group 내용 확인 (IOS XE)
R# show object-group
```

| 명령어 | 주로 확인하는 것 |
|--------|----------------|
| `show access-lists` | 각 ACE별 hit 횟수 — 차단/허용 확인 |
| `show ip interface fa0/0` | 해당 포트에 ACL이 in/out 방향으로 적용됐는지 |
| `show time-range` | 시간 기반 ACL의 현재 active/inactive 상태 |
| `show object-group` | Object-Group에 포함된 IP/포트 목록 확인 |
