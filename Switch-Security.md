# Switch 보안

---

## Port Security

특정 포트에 **허용되는 MAC Address를 제한**하여 무단 접속 방지

### 설정

```
SW(config)# interface fastethernet 0/1
SW(config-if)# switchport mode access
SW(config-if)# switchport port-security                              ← Port Security 활성화
SW(config-if)# switchport port-security maximum [최대 MAC 수]       ← 기본값 1
SW(config-if)# switchport port-security mac-address [MAC]           ← 정적 MAC 등록
SW(config-if)# switchport port-security mac-address sticky          ← 동적 학습 후 자동 저장
SW(config-if)# switchport port-security violation [모드]
```

### Violation 모드

| 모드 | 동작 | 카운터 | 포트 상태 |
|------|------|--------|-----------|
| **protect** | 위반 트래픽만 차단 | X | 유지 |
| **restrict** | 위반 트래픽 차단 + 로그 | O | 유지 |
| **shutdown** | 포트 비활성화 (err-disable) | O | err-disable |

> 기본값: **shutdown**

### err-disable 복구

```
SW(config-if)# shutdown
SW(config-if)# no shutdown
```

또는 자동 복구 설정:
```
SW(config)# errdisable recovery cause psecure-violation
SW(config)# errdisable recovery interval 300
```

---

## DHCP Snooping

비인가 DHCP 서버의 응답을 차단하여 **DHCP 스푸핑 공격 방지**

```
SW(config)# ip dhcp snooping
SW(config)# ip dhcp snooping vlan 10,20

# 신뢰할 수 있는 포트 (DHCP 서버 방향)
SW(config-if)# ip dhcp snooping trust

# 신뢰할 수 없는 포트 (기본값) — Rate 제한 적용
SW(config-if)# ip dhcp snooping limit rate 10
```

| 포트 타입 | 설명 |
|-----------|------|
| **Trusted** | DHCP 서버/업링크 포트 — 모든 DHCP 메시지 허용 |
| **Untrusted** | 엔드 디바이스 포트 — DHCP Offer/ACK 차단 |

---

## Dynamic ARP Inspection (DAI)

ARP 스푸핑 공격을 방지 — **DHCP Snooping 바인딩 테이블** 기반 ARP 검증

```
SW(config)# ip arp inspection vlan 10,20

# 신뢰할 수 있는 포트
SW(config-if)# ip arp inspection trust
```

---

## IP Source Guard

패킷의 **출발지 IP를 DHCP Snooping 바인딩 테이블**로 검증 — IP 스푸핑 방지

```
SW(config-if)# ip verify source
SW(config-if)# ip verify source port-security     ← MAC도 함께 검증
```

---

## 802.1X (포트 기반 인증)

- **AAA 서버(RADIUS)**를 통한 포트 접속 인증
- 인증 전까지 트래픽 차단

```
SW(config)# aaa new-model
SW(config)# aaa authentication dot1x default group radius
SW(config)# dot1x system-auth-control
!
SW(config-if)# dot1x port-control auto
```

---

## 정보 확인

```
SW# show port-security
SW# show port-security address
SW# show port-security interface fa0/1
SW# show ip dhcp snooping
SW# show ip dhcp snooping binding
SW# show ip arp inspection
```
