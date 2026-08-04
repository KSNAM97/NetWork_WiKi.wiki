# Inter-VLAN 라우팅

서로 다른 VLAN 간의 통신을 위해 Router가 필요하다.

---

## 방법 1: Sub-interface (Router on a Stick)

물리적 Interface 하나를 **다수의 논리적 Sub-interface**로 분할하여 사용

```
           Fa0/0 (Trunk)
R1 ─────────────────────── SW1
                              ├── VLAN 10 (192.168.10.x)
                              ├── VLAN 20 (192.168.20.x)
                              └── VLAN 30 (192.168.30.x)
```

### Router 설정

```
R1(config)# interface fastethernet 0/0
R1(config-if)# no shutdown
!
R1(config)# interface fastethernet 0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.254 255.255.255.0
!
R1(config)# interface fastethernet 0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.254 255.255.255.0
!
R1(config)# interface fastethernet 0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 192.168.30.254 255.255.255.0
```

### Switch 설정 (Router 연결 포트를 Trunk로)

```
SW1(config)# interface fastethernet 0/24
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
```

### 확인

```
R1# show ip route
C    192.168.10.0/24 is directly connected, FastEthernet0/0.10
C    192.168.20.0/24 is directly connected, FastEthernet0/0.20
C    192.168.30.0/24 is directly connected, FastEthernet0/0.30
```

---

## 방법 2: 물리적 Interface 분리

각 VLAN마다 Router의 별도 물리 Interface를 연결하는 방식
- 링크 수 = VLAN 수만큼 필요 → **비효율적**
- Sub-interface 방식이 일반적으로 선호됨

```
R1(config)# interface fastethernet 0/0
R1(config-if)# no shutdown
R1(config-if)# ip address 192.168.10.254 255.255.255.0
!
R1(config)# interface fastethernet 0/1
R1(config-if)# no shutdown
R1(config-if)# ip address 192.168.20.254 255.255.255.0
```

```
SW1(config)# interface fastethernet 0/22
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
!
SW1(config)# interface fastethernet 0/23
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
```

---

> 💡 **Multi-Layer Switch**를 사용하면 Router 없이 스위치 자체에서 Inter-VLAN 라우팅 가능 → [Multi-Layer Switch](Multi-Layer-Switch) 참고
