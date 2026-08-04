# Switchport Mode

## Access Mode

- 하나의 Switchport로 **하나의 VLAN만** 사용하여 통신
- PC, Server 등 **단말 장비**가 연결되는 포트
- VLAN을 지원하지 않는 장비가 연결되는 포트

```
SW(config)# interface fastethernet 0/1
SW(config-if)# switchport mode access
SW(config-if)# switchport access vlan 10
```

---

## Trunk Mode

- 하나의 Switchport로 **복수 개의 VLAN**을 사용하여 통신
- Switch, IP Phone 등 VLAN을 지원하는 장비가 연결되는 포트

```
SW(config)# interface fastethernet 0/24
SW(config-if)# switchport trunk encapsulation dot1q
SW(config-if)# switchport mode trunk
```

---

## Dynamic Mode (DTP)

DTP(Dynamic Trunking Protocol) 메시지를 사용하여 Switch 간 협상으로 Trunk 구성

| 모드 | 동작 |
|------|------|
| `desirable` | DTP 메시지 **송수신** — 적극적으로 Trunk 협상 |
| `auto` | DTP 메시지 **수신만** — 상대방이 desirable일 때만 Trunk |

```
SW(config)# interface fastethernet 0/1
SW(config-if)# switchport mode dynamic desirable
```

### Dynamic 모드 협상 결과

|  | trunk | desirable | auto | access |
|--|-------|-----------|------|--------|
| **trunk** | Trunk | Trunk | Trunk | X |
| **desirable** | Trunk | Trunk | Trunk | X |
| **auto** | Trunk | Trunk | Access | Access |
| **access** | X | X | Access | Access |

---

## Range Command

동일한 설정을 여러 Interface에 한 번에 적용

```
SW(config)# interface range fa0/1 - 8
SW(config-if-range)# switchport mode access
SW(config-if-range)# switchport access vlan 10

SW(config)# interface range fa0/13, fa0/15, fa0/17, fa0/19
SW(config-if-range)# switchport mode access
SW(config-if-range)# switchport access vlan 20
```

---

## 정보 확인

```
Switch# show vlan brief
Switch# show interface trunk
Switch# show interface fa0/1 switchport
```
