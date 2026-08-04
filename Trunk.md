# Trunk

## 개념

- Switch 간 연결 시 Access Mode는 VLAN 수만큼 링크가 필요 → 비효율적
- **Trunk Mode**: 하나의 링크로 다수의 VLAN 트래픽을 전달

---

## Trunk 방식

| 방식 | 설명 |
|------|------|
| **IEEE 802.1Q** | IEEE 표준 Trunk, Native VLAN 지원 |
| **ISL** | CISCO 전용 Trunk 프로토콜, Native VLAN 미지원 |

> CISCO 2950 이하 장비는 ISL을 지원하지 않으며 `dot1q`만 사용 가능

---

## 설정

### IEEE 802.1Q

```
SW(config)# interface fastethernet 0/24
SW(config-if)# switchport trunk encapsulation dot1q
SW(config-if)# switchport mode trunk
```

### ISL

```
SW(config)# interface fastethernet 0/24
SW(config-if)# switchport trunk encapsulation isl
SW(config-if)# switchport mode trunk
```

### 2950 이하 (ISL 미지원)

```
SW(config)# interface fastethernet 0/24
SW(config-if)# switchport mode trunk
```

---

## IEEE 802.1Q Tagging

Access Mode와 달리 Trunk Mode에서는 Ethernet Frame에 **4Byte Tag**가 추가된다.

**Access Mode Ethernet Header**

```
| Dst MAC | Src MAC | Type | Data |
```

**Trunk Mode Ethernet Header (802.1Q)**

```
| Dst MAC | Src MAC | Tagging(4B) | Type | Data |
```

**4Byte (32bit) 구성**

| 필드 | 크기 | 설명 |
|------|------|------|
| EtherType | 16bit | `0x8100` — 802.1Q임을 표기 |
| Priority | 3bit | QoS 우선순위 (8단계) |
| CFI | 1bit | 0=Ethernet, 1=Token-ring |
| VLAN-ID | 12bit | VLAN 번호 (0~4095) |

---

## Native VLAN

- **802.1Q**: VLAN 태그가 없는 트래픽을 **Native VLAN(기본 VLAN 1)**으로 처리
- **ISL**: 태그가 없는 트래픽을 자신의 것이 아닌 것으로 간주하여 **Drop**

### Native VLAN 변경

```
SW(config-if)# switchport trunk native vlan 10
```

---

## 정보 확인

```
Switch# show interface trunk
Switch# show interface fa0/24 trunk
```
