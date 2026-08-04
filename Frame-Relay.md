# Frame Relay

- WAN 구간에서 사용되는 패킷 교환 기술
- **DLCI (Data Link Connection Identifier)**: Frame Relay에서 VC(Virtual Circuit)를 식별하는 번호
- **LMI (Local Management Interface)**: Router와 Frame Relay 스위치 간 상태 정보 교환 프로토콜

---

## 주요 개념

| 용어 | 설명 |
|------|------|
| DLCI | 논리적 회선 식별자 (로컬 의미) |
| PVC | Permanent Virtual Circuit — 고정된 가상 회선 |
| SVC | Switched Virtual Circuit — 동적 가상 회선 |
| LMI | Router ↔ FR 스위치 간 상태 교환 |
| FECN | Forward Explicit Congestion Notification |
| BECN | Backward Explicit Congestion Notification |

---

## Sub-interface 방식

### Point-to-Point (P2P)

- 각 Sub-interface가 하나의 PVC에 대응
- Split-horizon 문제 없음
- IP 주소 블록 낭비 있음

```
R1(config)# interface serial 1/0
R1(config-if)# no shutdown
R1(config-if)# encapsulation frame-relay
!
R1(config)# interface serial 1/0.123 point-to-point
R1(config-subif)# ip address 10.1.12.1 255.255.255.252
R1(config-subif)# frame-relay interface-dlci 102
```

### Multipoint

- 하나의 Sub-interface에 복수 PVC 연결
- Split-horizon 문제 발생 가능
- IP 주소 절약 가능

```
R1(config)# interface serial 1/0.123 multipoint
R1(config-subif)# ip address 10.1.123.1 255.255.255.0
R1(config-subif)# frame-relay map ip 10.1.123.2 102 broadcast
R1(config-subif)# frame-relay map ip 10.1.123.3 103 broadcast
```

---

## Split-horizon 문제

Hub-and-Spoke 구조에서 Multipoint 구성 시 발생
- Hub가 Spoke1에서 받은 라우팅 정보를 같은 Interface의 Spoke2로 전달 불가

**해결책**
```
R(config-if)# no ip split-horizon eigrp 100
```

---

## 정보 확인

```
R# show frame-relay pvc
R# show frame-relay map
R# show frame-relay lmi
R# show interface serial 1/0
```
