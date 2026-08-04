# EIGRP (Enhanced Interior Gateway Routing Protocol)

- CISCO 전용 고급 Distance Vector 라우팅 프로토콜
- Protocol 번호: **88**
- AD (Administrative Distance): Internal **90**, External **170**
- Metric: Bandwidth + Delay (기본값)

---

## 기본 설정

```
Router(config)# router eigrp [AS번호]             ! AS번호는 동일 도메인 내 라우터 전체 동일해야 함
Router(config-router)# no auto-summary            ! 클래스풀 자동 요약 비활성화 (VLSM 환경 필수)
Router(config-router)# passive-interface default  ! 모든 인터페이스에서 Hello 송신 차단
Router(config-router)# no passive-interface [if]  ! 이웃을 맺을 인터페이스만 개별 활성화
Router(config-router)# network [IP] [Wildcard]    ! 광고할 네트워크 (0.0.0.0 wildcard = 호스트 정확 매칭)
```

### 설정 예시

```
R1(config)# router eigrp 100
R1(config-router)# no auto-summary               ! VLSM 지원을 위해 반드시 비활성화
R1(config-router)# passive-interface default      ! 기본적으로 모든 포트 비활성 → 불필요한 Hello 차단
R1(config-router)# no passive-interface serial 1/0       ! WAN 연결 포트만 이웃 허용
R1(config-router)# no passive-interface fastethernet 0/0 ! LAN측 다른 라우터 연결 포트 허용
R1(config-router)# network 13.13.1.1 0.0.0.0    ! 호스트 IP 정확 지정 (해당 인터페이스만 광고)
R1(config-router)# network 150.1.13.1 0.0.0.0
```

> `passive-interface default` → 모든 인터페이스에서 EIGRP 업데이트 비활성화  
> `no passive-interface [if]` → 해당 인터페이스만 업데이트 활성화

---

## IOS XE 최신 트렌드 — Named Mode

> IOS XE 16.x 이상에서 권장하는 방식. Wide Metrics, IPv6 동시 지원, VRF Lite 등 신기능은 Named Mode에서만 사용 가능.
>
> 출처: [Cisco IOS XE 17.x EIGRP Configuration Guide](https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/200156-Configure-EIGRP-Named-Mode.html)

### Classic Mode vs Named Mode

| 항목 | Classic Mode | Named Mode |
|------|-------------|------------|
| 프로세스 생성 | `router eigrp [AS]` | `router eigrp [NAME]` |
| 주소 패밀리 | IPv4 기본, IPv6 별도 | address-family로 통합 |
| Wide Metrics | 미지원 | 지원 (64bit) |
| IPv6 VRF | 미지원 | 지원 |
| 신규 기능 | 추가 없음 | 지속 업데이트 |

### Named Mode 설정

```
! EIGRP Named Mode — IOS XE 16.x+ 권장 방식
router eigrp CORP_NET               ! 인스턴스 이름 (AS번호 아님)
 !
 address-family ipv4 unicast autonomous-system 1   ! IPv4 주소 패밀리 + AS번호 지정
  eigrp router-id 1.1.1.1           ! Router-ID 명시 (루프백 기반 권장)
  network 10.0.0.0 0.255.255.255    ! 광고할 네트워크
  passive-interface default         ! 모든 인터페이스 수신 전용
  no passive-interface Gi0/1        ! EIGRP 이웃을 맺을 인터페이스만 활성화
  !
  af-interface GigabitEthernet0/1
   summary-address 10.10.0.0 255.255.0.0   ! Named Mode 요약 경로
  exit-af-interface
  !
  topology base
   redistribute connected           ! 직접 연결 경로 재분배
  exit-af-topology
  !
  eigrp stub connected summary      ! Stub 라우터 설정
  no shutdown                       ! 프로세스 활성화 (필수)
 exit-address-family
 !
 address-family ipv6 unicast autonomous-system 1   ! IPv6도 동일 인스턴스로 관리
  eigrp router-id 1.1.1.1
  no shutdown
 exit-address-family
```

### Named Mode 확인

```
R# show eigrp address-family ipv4 neighbors
R# show eigrp address-family ipv4 topology
R# show eigrp address-family ipv4 interfaces
```

---

## 정보 확인

```
R# show ip eigrp neighbor      ← 인접 라우터 확인
R# show ip eigrp topology      ← Topology Table 확인
R# show ip route eigrp         ← EIGRP 경로만 확인
R# show ip protocol            ← 라우팅 프로토콜 정보
```

---

## 주소 요약 (Summary)

라우팅 테이블 축소 및 SIA 예방 목적

```
R3(config)# interface fastethernet 0/0
R3(config-if)# ip summary-address eigrp 100 13.13.0.0 255.255.0.0
```

### Default Route 배포

```
R3(config)# interface fastethernet 0/0
R3(config-if)# ip summary-address eigrp 100 0.0.0.0 0.0.0.0
```

---

## Offset-list

특정 네트워크의 Metric 값을 **증가**시켜 경로를 변경

> ⚠️ Offset-list는 Metric 증가만 가능 (감소 불가)

```
R1(config)# access-list 1 permit 13.13.14.0 0.0.0.255
R1(config)# router eigrp 100
R1(config-router)# offset-list 1 in 600000 serial 1/1
```

- **in**: 수신 방향으로 들어오는 업데이트에 적용
- **out**: 송신 방향으로 나가는 업데이트에 적용

---

## Hello / Hold Interval

| 구간 | Hello | Hold |
|------|-------|------|
| LAN (Ethernet/FastEthernet) | 5초 | 15초 |
| WAN (PPP/HDLC/F-R P2P) | 5초 | 15초 |
| WAN (F-R Multipoint/NBMA) | 60초 | 180초 |

```
R(config-if)# ip hello-interval eigrp 100 5
R(config-if)# ip hold-time eigrp 100 15
```

---

## SIA (Stuck In Active)

EIGRP 경로 장애 시 Query-Reply 과정에서 Reply를 받지 못해 경로 계산이 완료되지 않는 현상

### EIGRP 경로 상태

| 상태 | 설명 |
|------|------|
| **Passive** | 정상 상태 — 경로가 안정적으로 계산된 상태 |
| **Active** | 장애 상태 — Successor 없어 Query를 전송하며 경로 탐색 중 |

### SIA 발생 과정

1. Successor 경로 장애 감지
2. Feasible Successor 없음 → Active 상태로 전환
3. Neighbor에게 Query 전송
4. **180초(기본)** 내 Reply 미수신 → SIA 판단
5. Reply 미수신 Neighbor와 인접성 해제

### SIA 원인

- 저속 WAN / 네트워크 혼잡
- 높은 패킷 손실
- Router CPU/메모리 과부하
- 과도한 Query 확산 (대규모 네트워크)

### SIA 해결 방법

**1. Active Timer 조정**
```
Router(config-router)# timers active-time 10
```

**2. EIGRP Stub** (Spoke Router에 설정)
```
Router(config-router)# eigrp stub
```
- Stub Router로는 Query를 전송하지 않음

**3. 주소 요약**
- 요약된 네트워크는 상세 경로 정보가 없으므로 Query 대신 즉시 Reply 반환

---

## CIDR & 자동 요약

- **CIDR**: 클래스 기반이 아닌 서브넷 마스크 기반 라우팅
- **no auto-summary**: 자동 요약 비활성화 (권장)
- 자동 요약 시 서로 다른 클래스 간 통신에서 문제 발생 가능

---

## 정보 확인 (검증 명령어)

```
! 이웃 라우터 목록 확인 — Uptime, Queue, SRTT, RTO 포함
R# show ip eigrp neighbors

! 라우팅 테이블의 EIGRP 항목 확인 — Successor / Feasible Distance 확인
R# show ip eigrp topology

! Active 상태의 경로 확인 — SIA 발생 여부 파악
R# show ip eigrp topology active

! 인터페이스별 Hello/Dead 타이머 및 AS번호 확인
R# show ip eigrp interfaces

! 트래픽 카운터 — Hello/Update/Query/Reply 수신·전송 패킷 수
R# show ip eigrp traffic

! Named Mode 사용 시 (IOS XE 16.x+)
R# show eigrp address-family ipv4 neighbors
R# show eigrp address-family ipv4 topology
R# show eigrp address-family ipv4 interfaces
```

| 명령어 | 주로 확인하는 것 |
|--------|----------------|
| `show ip eigrp neighbors` | 이웃 성립 여부, Hold time 소진 여부 |
| `show ip eigrp topology` | Successor / FS 존재 여부, FD·AD 값 |
| `show ip eigrp topology active` | SIA 발생 여부 및 미응답 이웃 파악 |
| `show ip eigrp interfaces` | 인터페이스별 Hello 타이머 적용 확인 |
| `show ip route eigrp` | 실제 라우팅 테이블에 반영된 EIGRP 경로 |
