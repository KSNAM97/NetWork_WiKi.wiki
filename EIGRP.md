# EIGRP (Enhanced Interior Gateway Routing Protocol)

- CISCO 전용 고급 Distance Vector 라우팅 프로토콜
- Protocol 번호: **88**
- AD (Administrative Distance): Internal **90**, External **170**
- Metric: Bandwidth + Delay (기본값)

---

## 기본 설정

```
Router(config)# router eigrp [AS번호]
Router(config-router)# no auto-summary
Router(config-router)# passive-interface default
Router(config-router)# no passive-interface [업데이트 필요 Interface]
Router(config-router)# network [IP] [Wildcard-mask]
```

### 설정 예시

```
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface serial 1/0
R1(config-router)# no passive-interface fastethernet 0/0
R1(config-router)# network 13.13.1.1 0.0.0.0
R1(config-router)# network 150.1.13.1 0.0.0.0
```

> `passive-interface default` → 모든 인터페이스에서 EIGRP 업데이트 비활성화  
> `no passive-interface [if]` → 해당 인터페이스만 업데이트 활성화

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
