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
Router(config)# router ospf [Process-ID]
Router(config-router)# router-id [Router-ID]
Router(config-router)# passive-interface default
Router(config-router)# no passive-interface [업데이트 Interface]
Router(config-router)# network [IP] [Wildcard] area [Area번호]
```

### 설정 예시

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface serial 1/0
R1(config-router)# no passive-interface fastethernet 0/0
R1(config-router)# network 13.13.1.0 0.0.0.255 area 0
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

## 정보 확인

```
R# show ip ospf neighbor           ← 인접 라우터 확인
R# show ip ospf database           ← LSDB 확인
R# show ip route ospf              ← OSPF 경로만 확인
R# show ip ospf interface [if]     ← Interface OSPF 정보
R# show ip protocol                ← 라우팅 프로토콜 정보
```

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
