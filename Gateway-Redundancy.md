# Gateway 이중화

기본 게이트웨이의 장애 시 자동으로 다른 라우터가 역할을 승계하는 기술

---

## FHRP (First Hop Redundancy Protocol)

| 프로토콜 | 표준 | 가상 IP | 로드밸런싱 | 특징 |
|----------|------|---------|-----------|------|
| **HSRP** | CISCO | 별도 설정 | 제한적 | 가장 많이 사용 |
| **VRRP** | IEEE | Master IP 사용 가능 | 제한적 | 표준 프로토콜 |
| **GLBP** | CISCO | 별도 설정 | O | 진정한 로드밸런싱 |

---

## HSRP (Hot Standby Router Protocol)

- CISCO 전용
- Active/Standby 구조
- **가상 MAC**: `0000.0c07.acXX` (XX = HSRP 그룹 번호)

### 동작 원리

```
          가상 IP: 192.168.10.254
               │
    ┌──────────┴──────────┐
    │                     │
  R1 (Active)           R2 (Standby)
192.168.10.1           192.168.10.2
```

- PC는 가상 IP를 게이트웨이로 사용
- Active 라우터 장애 → Standby가 자동으로 Active 역할 승계

### 설정

```
R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# standby 1 ip 192.168.10.254      ← 가상 IP 설정
R1(config-if)# standby 1 priority 110           ← 높을수록 Active 우선 (기본 100)
R1(config-if)# standby 1 preempt                ← 우선순위 높은 라우터가 복구 시 Active 재취득
R1(config-if)# standby 1 timers 1 3             ← Hello 1초, Hold 3초
```

```
R2(config)# interface fastethernet 0/0
R2(config-if)# ip address 192.168.10.2 255.255.255.0
R2(config-if)# standby 1 ip 192.168.10.254
R2(config-if)# standby 1 priority 90
R2(config-if)# standby 1 preempt
```

### HSRP Interface Tracking

업링크 인터페이스 장애 시 Priority 자동 감소

```
R1(config-if)# standby 1 track fastethernet 0/1 20
```
- Fa0/1 장애 시 R1의 Priority가 20 감소 → R2가 Active 승계

---

## VRRP (Virtual Router Redundancy Protocol)

- IEEE 802.3 표준
- HSRP와 유사하지만 **Master IP를 가상 IP로 사용 가능**
- **가상 MAC**: `0000.5e00.01XX` (XX = VRRP 그룹 번호)

```
R1(config)# interface fastethernet 0/0
R1(config-if)# vrrp 1 ip 192.168.10.254
R1(config-if)# vrrp 1 priority 110
R1(config-if)# vrrp 1 preempt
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
R1(config-if)# glbp 1 load-balancing round-robin    ← 로드밸런싱 방식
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
```
