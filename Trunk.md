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

## IOS XE 16.x / 17.x 트렌드 — Trunk 고급 설정

> 출처: [Cisco IOS XE 17.13 VLAN Trunk Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/vlan/b_1713_vlan_9300_cg/configuring_vlan_trunks.html)

### Allowed VLAN 정밀 제어

기본 Trunk는 VLAN 1~1005 모두 허용 → 불필요한 VLAN 트래픽 차단 권장

```
! VLAN 전체 허용 후 필요한 것만 추가 (덮어쓰지 않아 안전)
SW(config-if)# switchport trunk allowed vlan 10,20,30

! 기존 허용 목록에 추가
SW(config-if)# switchport trunk allowed vlan add 40,50

! 허용 목록에서 특정 VLAN 제거
SW(config-if)# switchport trunk allowed vlan remove 5-10,12

! 현재 허용 목록 확인
SW# show interface fa0/24 trunk
```

### DTP 비활성화 (보안 권장)

DTP(Dynamic Trunking Protocol) 자동 협상을 차단하여 스위치 스푸핑 공격 방어

```
SW(config-if)# switchport mode trunk
SW(config-if)# switchport nonegotiate    ! DTP 프레임 전송 중단 — 비시스코 장비 연결 시에도 필요
```

### VLAN 1 최소화 (STP 보안)

Native VLAN 1은 기본값이라 VLAN Hopping 공격 대상 → 미사용 트렁크에서 제거

```
SW(config-if)# switchport trunk allowed vlan remove 1    ! VLAN 1 트래픽 차단
SW(config-if)# switchport trunk native vlan 999          ! 미사용 VLAN을 Native로 지정
```

### VTP Pruning (대역폭 최적화)

불필요한 Trunk에 멀티캐스트·브로드캐스트가 전달되지 않도록 자동 가지치기

```
SW(config)# vtp pruning    ! VTP Server에서 활성화하면 도메인 전체 적용
```

---

## 정보 확인 (검증 명령어)

```
! Trunk 포트 목록, Encapsulation, Native VLAN, 허용 VLAN 목록 확인
SW# show interface trunk

! 특정 포트의 Trunk 상세 — 허용/Active/Forwarding VLAN 구분하여 확인
SW# show interface fa0/24 trunk

! DTP 협상 상태 확인 — Mode, Encapsulation, Status 확인
SW# show dtp interface fa0/24
```

| 명령어 | 주로 확인하는 것 |
|--------|----------------|
| `show interface trunk` | Trunk 포트 전체 목록 및 허용 VLAN |
| `show interface X trunk` | 해당 포트의 Active/Forwarding VLAN 필터링 결과 |
| `show dtp interface X` | DTP 비활성화(`nonegotiate`) 적용 여부 |
