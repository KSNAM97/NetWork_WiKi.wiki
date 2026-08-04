# VPN (Virtual Private Network)

공용 네트워크(인터넷)를 통해 **암호화된 전용 통신 채널**을 구성하는 기술

---

## GRE Tunnel

- **Generic Routing Encapsulation**
- IP 패킷을 캡슐화하여 논리적 터널 구성
- **암호화 없음** — 단순 캡슐화
- Multicast, 브로드캐스트 지원 → 라우팅 프로토콜 전달 가능

```
R1(config)# interface tunnel 0
R1(config-if)# ip address 172.16.0.1 255.255.255.252
R1(config-if)# tunnel source fastethernet 0/0
R1(config-if)# tunnel destination [R2 공인 IP]
R1(config-if)# tunnel mode gre ip
```

---

## IPsec

- 데이터 **암호화 + 인증** 제공
- GRE보다 보안성 높음
- Multicast 미지원 (라우팅 프로토콜 직접 불가)

### 주요 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| ISAKMP/IKE | 키 교환 및 SA(Security Association) 협상 |
| ESP | 암호화 + 인증 |
| AH | 인증만 (암호화 없음) |

### 설정 예시

```
# ISAKMP Policy (Phase 1)
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes
R1(config-isakmp)# hash sha
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 2
!
R1(config)# crypto isakmp key [비밀키] address [Peer IP]

# Transform Set (Phase 2)
R1(config)# crypto ipsec transform-set TSET esp-aes esp-sha-hmac

# Crypto Map
R1(config)# crypto map CMAP 10 ipsec-isakmp
R1(config-crypto-map)# set peer [Peer IP]
R1(config-crypto-map)# set transform-set TSET
R1(config-crypto-map)# match address 101
!
R1(config)# interface fastethernet 0/0
R1(config-if)# crypto map CMAP
```

---

## GRE over IPsec

- GRE 터널에 IPsec 암호화 적용
- Multicast 지원 (GRE) + 암호화 (IPsec)
- 라우팅 프로토콜 실행 가능하면서 보안 확보

```
구성 순서:
1. GRE Tunnel Interface 구성
2. IPsec 설정 (ISAKMP + Transform Set + Crypto Map)
3. Crypto Map을 물리 Interface에 적용
4. Tunnel Interface에서 라우팅 프로토콜 실행
```

---

## DMVPN (Dynamic Multipoint VPN)

- Hub-and-Spoke 구조에서 **Spoke 간 직접 통신** 가능
- 동적으로 터널을 생성하여 확장성 우수

### 주요 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **mGRE** | Multipoint GRE — 하나의 터널 인터페이스로 다중 피어 지원 |
| **NHRP** | Next Hop Resolution Protocol — IP ↔ NBMA 주소 매핑 |
| **IPsec** | 암호화 (선택적) |

### Hub 설정

```
R-HUB(config)# interface tunnel 0
R-HUB(config-if)# ip address 10.0.0.1 255.255.255.0
R-HUB(config-if)# tunnel source fastethernet 0/0
R-HUB(config-if)# tunnel mode gre multipoint
R-HUB(config-if)# ip nhrp network-id 1
R-HUB(config-if)# ip nhrp map multicast dynamic
```

### Spoke 설정

```
R-SPOKE(config)# interface tunnel 0
R-SPOKE(config-if)# ip address 10.0.0.2 255.255.255.0
R-SPOKE(config-if)# tunnel source fastethernet 0/0
R-SPOKE(config-if)# tunnel mode gre multipoint
R-SPOKE(config-if)# ip nhrp network-id 1
R-SPOKE(config-if)# ip nhrp nhs [Hub 터널 IP]
R-SPOKE(config-if)# ip nhrp map [Hub 터널 IP] [Hub NBMA IP]
R-SPOKE(config-if)# ip nhrp map multicast [Hub NBMA IP]
```

---

## VPN 종류 비교

| 종류 | 암호화 | Multicast | 확장성 | 특징 |
|------|--------|-----------|--------|------|
| GRE | X | O | 보통 | 단순 캡슐화 |
| IPsec | O | X | 보통 | 높은 보안 |
| GRE+IPsec | O | O | 보통 | 보안 + 라우팅 |
| DMVPN | O | O | 우수 | 동적 Spoke 간 통신 |

---

## 정보 확인

```
R# show crypto isakmp sa
R# show crypto ipsec sa
R# show interface tunnel 0
R# show ip nhrp
```
