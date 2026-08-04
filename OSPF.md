# OSPF (Open Shortest Path First)

- 표준 Link State 라우팅 프로토콜 (RFC 2328)
- Protocol 번호: **89**
- AD (Administrative Distance): **110**
- Metric: **Cost** (= 100Mbps / Interface Bandwidth)
- 알고리즘: **Dijkstra (SPF)**

---

## OSPF Area

- OSPF는 Area 단위로 네트워크를 분할
- **Area 0 (Backbone Area)**: 모든 Area가 반드시 Area 0에 연결되어야 함
- ABR (Area Border Router): 두 Area에 걸쳐 있는 라우터

---

## DR / BDR (Designated Router / Backup DR)

Multi-access 네트워크(Ethernet)에서 OSPF 인접성 최적화를 위해 선출

| 역할 | 설명 |
|------|------|
| DR | 모든 OSPF 정보를 수집 후 다른 라우터에 배포 |
| BDR | DR 장애 시 즉시 DR 역할 승계 |
| DROther | DR/BDR이 아닌 나머지 라우터 |

### DR 선출 기준 (우선순위 높은 순)

1. **OSPF Priority** (기본 1, 높을수록 유리, 0=선출 제외)
2. **Router-ID** (높을수록 유리)

### Router-ID 결정 순서

1. `router-id` 명령으로 수동 설정 (최우선)
2. Loopback Interface 중 가장 높은 IP
3. 활성화된 Interface 중 가장 높은 IP

---

## 기본 설정

```
Router(config)# router ospf [Process-ID]                     ! Process-ID는 로컬 식별자 (이웃 간 달라도 됨)
Router(config-router)# router-id [Router-ID]                 ! 수동 지정 시 재시작 없이 즉시 적용 (권장)
Router(config-router)# passive-interface default             ! 모든 인터페이스에서 Hello 비활성화 (보안)
Router(config-router)# no passive-interface [interface]      ! 이웃을 맺을 인터페이스만 개별 활성화
Router(config-router)# network [IP] [Wildcard] area [Area]  ! 해당 IP 범위의 인터페이스를 지정 Area에 포함
```

### 설정 예시

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1                ! 루프백 기반 고정 ID 권장 — 재부팅 후에도 유지
R1(config-router)# passive-interface default         ! LAN 포트 등 불필요한 인터페이스 보호
R1(config-router)# no passive-interface serial 1/0          ! WAN 연결 — OSPF 이웃 허용
R1(config-router)# no passive-interface fastethernet 0/0    ! 다른 라우터 연결 포트 허용
R1(config-router)# network 13.13.1.0 0.0.0.255 area 0      ! Wildcard는 서브넷 마스크와 반전값
R1(config-router)# network 13.13.9.0 0.0.0.255 area 0
R1(config-router)# network 150.1.13.0 0.0.0.255 area 0
```

---

## OSPF Cost 조정

```
Router(config-if)# ip ospf cost [값]
Router(config-if)# bandwidth [kbps]
```

### Cost = 100Mbps / Interface Bandwidth

| Interface | 기본 Cost |
|-----------|-----------|
| FastEthernet (100Mbps) | 1 |
| Ethernet (10Mbps) | 10 |
| T1 (1.544Mbps) | 64 |
| Serial (64kbps) | 1562 |

---

## OSPF 인증

```
Router(config-if)# ip ospf authentication
Router(config-if)# ip ospf authentication-key [비밀번호]
```

---

## IOS XE 최신 트렌드 — 고급 기능

> 출처: [Cisco IOS XE 17.x OSPF Configuration Guide](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iro-cfg-0.html)

### Fast Hello (서브초 수렴)

일반 Hello 10초 → Dead 40초 대신, 200ms 간격으로 헬로를 전송하여 링크 장애를 1초 이내 감지

```
interface GigabitEthernet 0/1
 ! dead-interval을 1초로 고정, hello를 1초 ÷ 5 = 200ms 간격으로 전송
 ip ospf dead-interval minimal hello-multiplier 5
```

> ⚠️ 양쪽 인터페이스에 동일하게 적용해야 neighbor 관계 유지됨

### TTL Security (보안 강화)

OSPF 패킷에 TTL=255를 설정하고, 수신 TTL이 임계값 미만이면 폐기 → 원격 스푸핑 공격 방어

```
interface GigabitEthernet 0/1
 ! hops 1 = 동일 세그먼트에서만 수신 허용 (TTL < 254 이면 폐기)
 ip ospf ttl-security hops 1
```

### Prefix Suppression (광고 최적화)

Transit 링크의 IP 주소를 LSA에 광고하지 않아 라우팅 테이블 크기 감소 및 보안 향상

```
! 프로세스 전체 적용
router ospf 1
 prefix-suppression              ! 모든 인터페이스의 Transit 링크 주소 광고 억제

! 인터페이스별 개별 적용
interface GigabitEthernet 0/1
 ip ospf prefix-suppression
```

### MD5 인증 (Authentication)

OSPF 패킷의 무결성 검증 — 동일 Area/이웃 간 동일한 키 필요

```
! 방법 1: 인터페이스별 적용 (세밀한 제어)
interface GigabitEthernet 0/1
 ip ospf message-digest-key 1 md5 CISCO_PASS   ! key-id 1, 패스워드 CISCO_PASS
 ip ospf authentication message-digest

! 방법 2: Area 전체 일괄 적용
router ospf 1
 area 0 authentication message-digest
interface GigabitEthernet 0/1
 ip ospf message-digest-key 1 md5 CISCO_PASS
```

> 출처: [OSPFv2 Cryptographic Authentication Guide](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iro-ospfv2-crypto-authen.html)

---

## 정보 확인 (검증 명령어)

```
! 인접 라우터 상태 — State가 FULL이어야 정상, 2WAY는 DROther 간 정상
R# show ip ospf neighbor

! LSDB 전체 목록 — Router/Network/Summary/External LSA 종류 및 갯수 확인
R# show ip ospf database

! OSPF로 학습한 경로만 필터링 — [110/X] 형식으로 Cost 확인 가능
R# show ip route ospf

! 인터페이스별 OSPF 상세 — Hello/Dead 타이머, DR/BDR 역할, Cost, MTU 확인
R# show ip ospf interface GigabitEthernet 0/1

! OSPF 프로세스 전반 정보 — Router-ID, SPF 횟수, Area 멤버십 확인
R# show ip ospf

! 라우팅 프로토콜 전체 요약 — 광고 네트워크, 타이머, 재분배 여부 확인
R# show ip protocol
```

| 명령어 | 주로 확인하는 것 |
|--------|----------------|
| `show ip ospf neighbor` | Full/2Way 상태, Dead Time 소진 여부 |
| `show ip ospf database` | LSA 종류 및 Seq. 번호 — 동기화 여부 |
| `show ip ospf interface` | DR/BDR 역할, Hello/Dead 타이머, Cost |
| `show ip route ospf` | 실제 라우팅 테이블 반영 여부 확인 |
| `show ip ospf` | SPF 재계산 횟수 — 불안정 여부 파악 |

---

## OSPF vs EIGRP 비교

| 항목 | OSPF | EIGRP |
|------|------|-------|
| 타입 | Link State | Advanced Distance Vector |
| 표준 | IEEE 표준 | CISCO 전용 |
| AD | 110 | 90 (Internal) |
| Metric | Cost | BW + Delay |
| 알고리즘 | Dijkstra | DUAL |
| Protocol 번호 | 89 | 88 |
