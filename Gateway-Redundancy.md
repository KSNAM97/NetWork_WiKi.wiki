# Gateway 이중화

기본 게이트웨이의 장애 시 자동으로 다른 라우터가 역할을 승계하는 기술

---

## FHRP (First Hop Redundancy Protocol)

| 프로토콜 | 표준 | 가상 MAC | Hello/Dead | 특징 |
|----------|------|---------|-----------|------|
| **HSRP** | CISCO | `0000.0c07.acXX` | 3초/10초 | 가장 많이 사용 |
| **VRRP** | IEEE | `0000.5e00.01XX` | 1초/3초 | 표준, preempt 기본 활성 |
| **GLBP** | CISCO | 여러 가상 MAC | - | 진정한 로드밸런싱 |

---

## HSRP (Hot Standby Router Protocol)

### 동작 원리

```
          가상 IP: 200.20.2.254
          가상 MAC: 0000.0c07.ac01
               │
    ┌──────────┴──────────┐
    │                     │
  G/W1 (Active)        G/W2 (Standby)
  Priority 150         Priority 100
  200.20.2.251         200.20.2.252
```

- **Hello-interval**: 3초 / **Dead-interval**: 10초
- **Multicast**: 224.0.0.2 / **UDP 포트**: 1985
- 우선순위가 높은 라우터가 **Active** 선출

### 기본 설정

```
# G/W1 (Primary)
interface fastethernet 0/1
 standby 1 ip 200.20.2.254      ← 가상 IP
 standby 1 priority 150         ← 높을수록 Active 우선 (기본 100)
 standby 1 timer 1 3            ← Hello 1초, Hold 3초
!

# G/W2 (Backup)
interface fastethernet 0/1
 standby 1 ip 200.20.2.254
 standby 1 priority 100
 standby 1 timer 1 3
```

### Preempt (선점권)

장애 복구 후 우선순위가 높은 라우터가 **자동으로 Active 권한을 되찾는 기능**

```
interface fastethernet 0/1
 standby 1 preempt delay minimum 60    ← 복구 후 60초 뒤 Active 재취득
```

> ⚠️ `preempt`를 설정하지 않으면 복구 후에도 G/W2가 Active를 유지

### Interface Tracking (WAN 구간 장애 감지)

HSRP는 기본적으로 **내부 LAN** 구간 장애만 감지한다.  
`track` 기능으로 WAN 구간 장애 발생 시에도 Gateway 전환 가능

```
# 방법 1: 직접 Interface 추적
interface fastethernet 0/1
 standby 1 track serial 1/0.12 100    ← WAN 장애 시 Priority 100 차감

# 방법 2: Track Object 사용
track 10 interface serial 1/0.12 line-protocol
!
interface fastethernet 0/1
 standby 1 track 10 decrement 100
```

WAN 장애 시 G/W1의 Priority: 150 - 100 = **50** → G/W2(100)가 Active 승계

### 확인

```
G/W1# show standby brief
Interface  Grp  Pri  P  State    Active          Standby         Virtual IP
Fa0/1      1    150  P  Active   local           200.20.2.252    200.20.2.254

G/W2# show standby brief
Interface  Grp  Pri  P  State    Active          Standby         Virtual IP
Fa0/1      1    100     Standby  200.20.2.251    local           200.20.2.254

G/W1# show standby all
FastEthernet0/1 - Group 1
  State is Active
  Virtual IP address is 200.20.2.254
  Active virtual MAC address is 0000.0c07.ac01
  Hello time 1 sec, hold time 3 sec
  Priority 150 (configured 150)
    Track interface Serial1/0.12 state Up decrement 100
```

---

## HSRP 이중화 + 로드밸런싱 (Dual Group)

두 개의 HSRP 그룹으로 각 G/W가 서로의 Primary/Backup 역할을 교차 수행

```
         Group 1 Virtual IP: 200.20.2.254    ← PC1 그룹의 게이트웨이
         Group 2 Virtual IP: 200.20.2.253    ← PC2 그룹의 게이트웨이

G/W1: Group 1 Active, Group 2 Standby
G/W2: Group 1 Standby, Group 2 Active
```

```
# G/W1
interface fastethernet 0/1
 standby 1 ip 200.20.2.254
 standby 1 priority 150
 standby 1 timer 1 3
 standby 1 preempt delay minimum 60
 standby 1 track serial 1/0.12 100
 standby 2 ip 200.20.2.253
 standby 2 priority 100
 standby 2 timer 1 3
 standby 2 preempt

# G/W2
interface fastethernet 0/1
 standby 1 ip 200.20.2.254
 standby 1 priority 100
 standby 1 timer 1 3
 standby 1 preempt
 standby 2 ip 200.20.2.253
 standby 2 priority 150
 standby 2 timer 1 3
 standby 2 preempt delay minimum 60
 standby 2 track serial 1/0.23 100
```

---

## VRRP (Virtual Router Redundancy Protocol)

HSRP를 표준화한 프로토콜 — 기본 동작 방식은 HSRP와 유사

| 항목 | HSRP | VRRP |
|------|------|------|
| 표준 | CISCO | IEEE |
| 용어 | Active/Standby | Master/Backup |
| Preempt 기본값 | 비활성 | **활성** |
| 가상 MAC | 0000.0c07.acXX | 0000.5e00.01XX |

### 기본 설정

```
# G/W1 (Master)
interface fastethernet 0/1
 vrrp 1 ip 200.20.2.254
 vrrp 1 priority 150
 vrrp 1 preempt delay minimum 60

# G/W2 (Backup)
interface fastethernet 0/1
 vrrp 1 ip 200.20.2.254
 vrrp 1 priority 100
```

### Track을 이용한 WAN 장애 감지

```
track 10 interface serial 1/0.12 line-protocol
!
interface fastethernet 0/1
 vrrp 1 ip 200.20.2.254
 vrrp 1 priority 150
 vrrp 1 preempt delay minimum 60
 vrrp 1 track 10 decrement 100
```

### 확인

```
G/W1# show vrrp brief
Interface  Grp  Pri  Time  Own  Pre  State   Master addr     Group addr
Fa0/1      1    150  3531       Y    Master  200.20.2.251    200.20.2.254

G/W1# show vrrp all
FastEthernet0/1 - Group 1
  State is Master
  Virtual IP address is 200.20.2.254
  Virtual MAC address is 0000.5e00.0101
  Priority is 150
  Preemption enabled, delay min 60 secs
  Track object 10 state Up decrement 100
```

---

## GLBP (Gateway Load Balancing Protocol)

- CISCO 전용
- **AVG (Active Virtual Gateway)**: 가상 IP 소유, MAC 할당 관리
- **AVF (Active Virtual Forwarder)**: 실제 트래픽을 포워딩하는 라우터
- 여러 AVF가 서로 다른 가상 MAC을 사용하여 **진정한 로드밸런싱** 실현

```
R1(config)# interface fastethernet 0/0
R1(config-if)# glbp 1 ip 192.168.10.254
R1(config-if)# glbp 1 priority 110
R1(config-if)# glbp 1 preempt
R1(config-if)# glbp 1 load-balancing round-robin
```

### GLBP 로드밸런싱 방식

| 방식 | 설명 |
|------|------|
| round-robin | 순차적으로 AVF에 MAC 할당 (기본값) |
| weighted | AVF 가중치에 따라 비율 조정 |
| host-dependent | 호스트 MAC 기반 고정 할당 |

---

## 정보 확인

```
R# show standby
R# show standby brief
R# show vrrp
R# show vrrp brief
R# show glbp
R# show glbp brief
R# show track
```
