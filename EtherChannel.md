# EtherChannel

여러 물리적 링크를 **하나의 논리적 링크**로 묶어 대역폭 확장 및 이중화를 제공

---

## 개념

- 최대 **8개** 물리 포트를 하나의 논리 채널로 구성
- STP는 EtherChannel을 **단일 링크**로 인식 → 블로킹 없이 모든 링크 사용
- 링크 장애 시 자동으로 다른 링크로 트래픽 분산 → **이중화**

---

## 협상 프로토콜

### LACP (Link Aggregation Control Protocol)

- **IEEE 802.3ad** 표준
- 멀티 벤더 환경에서 사용 가능

| 모드 | 동작 |
|------|------|
| **active** | LACP 메시지 능동적 송신 |
| **passive** | LACP 메시지 수신 시만 응답 |

> active-active 또는 active-passive 조합으로 EtherChannel 구성 가능  
> passive-passive는 불가

### PAgP (Port Aggregation Protocol)

- **CISCO 전용**

| 모드 | 동작 |
|------|------|
| **desirable** | PAgP 메시지 능동적 송신 |
| **auto** | PAgP 메시지 수신 시만 응답 |

> desirable-desirable 또는 desirable-auto 조합 가능  
> auto-auto는 불가

### On Mode

- 협상 없이 강제로 EtherChannel 구성
- 상대방도 반드시 `on` 모드여야 함

---

## 설정

### LACP

```
SW1(config)# interface range fastethernet 0/1 - 2
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# channel-group 1 mode active
!
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
```

### PAgP

```
SW1(config)# interface range fastethernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode desirable
```

### On Mode

```
SW1(config)# interface range fastethernet 0/1 - 2
SW1(config-if-range)# channel-group 1 mode on
```

---

## 로드 밸런싱 방식

```
SW(config)# port-channel load-balance [방식]
```

| 방식 | 기준 |
|------|------|
| src-mac | 출발지 MAC |
| dst-mac | 목적지 MAC |
| src-dst-mac | 출발지+목적지 MAC |
| src-ip | 출발지 IP |
| dst-ip | 목적지 IP |
| src-dst-ip | 출발지+목적지 IP |

---

## EtherChannel 요구 사항

같은 EtherChannel에 묶이는 모든 포트는 동일해야 함:
- 속도 (Speed)
- 듀플렉스 (Duplex)
- VLAN / Trunk 설정
- STP 설정

---

## 정보 확인

```
SW# show etherchannel summary
SW# show etherchannel port-channel
SW# show interface port-channel 1
SW# show lacp neighbor
SW# show pagp neighbor
```
