# Multi-Layer Switch (MLS)

Layer 3 기능을 탑재한 스위치로, **Router 없이 VLAN 간 라우팅** 가능

---

## 개념

- L2 Switch + Router 기능을 하나의 장비에서 처리
- **SVI (Switched Virtual Interface)**: VLAN에 가상 IP를 할당하여 게이트웨이로 사용

---

## SVI를 이용한 Inter-VLAN 라우팅

```
MLS(config)# ip routing                      ← L3 라우팅 활성화 (필수)
!
MLS(config)# vlan 10
MLS(config)# vlan 20
MLS(config)# vlan 30
!
MLS(config)# interface vlan 10
MLS(config-if)# ip address 192.168.10.254 255.255.255.0
MLS(config-if)# no shutdown
!
MLS(config)# interface vlan 20
MLS(config-if)# ip address 192.168.20.254 255.255.255.0
MLS(config-if)# no shutdown
!
MLS(config)# interface vlan 30
MLS(config-if)# ip address 192.168.30.254 255.255.255.0
MLS(config-if)# no shutdown
```

---

## Routed Port

물리적 스위치 포트를 L3 포트(Router 인터페이스처럼)로 사용

```
MLS(config)# interface fastethernet 0/24
MLS(config-if)# no switchport          ← L2 기능 해제 → L3 포트로 전환
MLS(config-if)# ip address 10.10.10.1 255.255.255.252
MLS(config-if)# no shutdown
```

---

## 외부 Router 연결

MLS에서 SVI로 Inter-VLAN을 처리하고, 외부 네트워크는 Router와 연결

```
MLS(config)# ip routing
!
# Uplink 포트를 Routed Port로 설정
MLS(config)# interface fastethernet 0/24
MLS(config-if)# no switchport
MLS(config-if)# ip address 10.10.10.2 255.255.255.252
!
# 기본 경로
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
MLS# show ip route
MLS# show interface vlan 10
MLS# show ip interface brief
MLS# show running-config | include ip routing
```
