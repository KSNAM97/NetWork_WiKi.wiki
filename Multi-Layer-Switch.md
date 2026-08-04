# Multi-Layer Switch (MLS)

Layer 3 기능을 탑재한 스위치로, **Router 없이 VLAN 간 라우팅** 가능

---

## 개념

- L2 Switch + Router 기능을 하나의 장비에서 처리
- **SVI (Switched Virtual Interface)**: VLAN에 가상 IP를 할당하여 게이트웨이로 사용
- **Routed Interface**: 물리 포트를 `no switchport`로 L3 포트로 전환하여 IP 직접 할당

---

## Routed Interface

물리 포트 자체에 IP를 할당하는 방식 — VLAN에 소속되지 않음

```
SW1(config)# ip routing
!
SW1(config)# interface loopback 0
SW1(config-if)# ip address 13.13.10.1 255.255.255.0
!
SW1(config)# interface fastethernet 0/1
SW1(config-if)# no switchport          ← L2 기능 해제 → L3 포트로 전환
SW1(config-if)# ip address 13.13.1.254 255.255.255.0
!
SW1(config)# interface fastethernet 0/24
SW1(config-if)# no switchport
SW1(config-if)# ip address 13.13.12.1 255.255.255.0
```

### 확인

```
SW1# show ip route
     13.0.0.0/24 is subnetted, 3 subnets
C       13.13.1.0 is directly connected, FastEthernet0/1
C       13.13.10.0 is directly connected, Loopback0
C       13.13.12.0 is directly connected, FastEthernet0/24
```

---

## SVI (Switched Virtual Interface)

VLAN에 가상 IP를 할당하여 **게이트웨이** 또는 **스위치 관리 IP**로 사용

### SVI 용도

1. **Switch 관리용 IP** — Telnet, SSH, Ping 등 원격 관리 접속
2. **VLAN의 Default Gateway** — MLS에서 VLAN 간 라우팅 수행

### SVI 설정

```
SW1(config)# ip routing
!
SW1(config)# interface vlan 11
SW1(config-if)# ip address 13.13.11.1 255.255.255.0
!
SW1(config)# interface vlan 12
SW1(config-if)# ip address 13.13.12.1 255.255.255.0
```

> ⚠️ `ip routing`을 반드시 먼저 활성화해야 SVI 간 라우팅이 가능하다

### SVI + VTP + OSPF 통합 구성 예시

```
# SW1 — VTP Server, OSPF 참여
SW1(config)# ip routing
!
SW1(config)# vtp mode server
SW1(config)# vtp domain SOL
SW1(config)# vtp password Sol1234
!
SW1(config)# vlan 11
SW1(config)# vlan 12
!
SW1(config)# interface fastethernet 0/24
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
!
SW1(config)# interface range fa0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 11
!
SW1(config)# interface vlan 11
SW1(config-if)# ip address 13.13.11.1 255.255.255.0
!
SW1(config)# interface vlan 12
SW1(config-if)# ip address 13.13.12.1 255.255.255.0
!
SW1(config)# interface loopback 0
SW1(config-if)# ip address 13.13.1.1 255.255.255.0
!
SW1(config)# router ospf 1
SW1(config-router)# router-id 1.1.1.1
SW1(config-router)# passive-interface default
SW1(config-router)# no passive-interface vlan 12
SW1(config-router)# network 13.13.1.0 0.0.0.255 area 0
SW1(config-router)# network 13.13.11.0 0.0.0.255 area 0
SW1(config-router)# network 13.13.12.0 0.0.0.255 area 0
```

### OSPF 인접성 확인

```
SW1# show ip ospf neighbor
Neighbor ID     Pri   State       Dead Time   Address       Interface
2.2.2.2           1   FULL/BDR    00:00:33    13.13.12.2    Vlan12

SW1# show ip route
C    13.13.1.0/24 is directly connected, Loopback0
C    13.13.11.0/24 is directly connected, Vlan11
C    13.13.12.0/24 is directly connected, Vlan12
O    13.13.13.0/24 [110/2] via 13.13.12.2, Vlan12
O    13.13.14.0/24 [110/3] via 13.13.12.2, Vlan12
```

---

## 외부 Router 연결 (Uplink)

MLS에서 SVI로 Inter-VLAN 처리, 외부 네트워크는 Routed Port로 Router에 연결

```
MLS(config)# ip routing
!
MLS(config)# interface fastethernet 0/24
MLS(config-if)# no switchport
MLS(config-if)# ip address 10.10.10.2 255.255.255.252
!
MLS(config)# ip route 0.0.0.0 0.0.0.0 10.10.10.1
```

---

## Sub-interface 방식과 비교

| 구분 | Router on a Stick | Multi-Layer Switch |
|------|-------------------|-------------------|
| 장비 | Router + Switch | MLS 단독 |
| 성능 | 소프트웨어 처리 | 하드웨어 처리 (빠름) |
| 비용 | 저렴 | 높음 |
| 링크 | Trunk 1개 | SVI 사용 |
| 확장성 | 제한적 | 우수 |

---

## 정보 확인

```
MLS# show ip routing
MLS# show ip route
MLS# show interface vlan 10
MLS# show ip interface brief
MLS# show vtp status
```
