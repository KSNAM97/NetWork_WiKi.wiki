# IP Header

Layer 3 Protocol. Local → Remote 네트워크 통신 시 사용.

---

## IP Header 구조

| 필드 | 크기 | 설명 |
|------|------|------|
| Version | 4bit | IP 버전 (IPv4 / IPv6) |
| Header Length | 4bit | IP Header 크기 (가변형) |
| Type-Of-Service | 8bit | QoS 우선순위 (IP Precedence, DSCP, ECN) |
| Total Length | 16bit | IP Header + Data 합산 크기 |
| Identification | 16bit | 단편화된 조각을 구분하는 식별자 |
| Flag | 3bit | 단편화 제어 |
| Fragmentation Offset | 13bit | 단편화 조각의 원본 위치 |
| TTL | 8bit | Loop 방지용 Hop 수 제한 |
| Protocol | 8bit | 상위 Protocol 식별 |
| Header Checksum | 16bit | IP Header 오류 검출 (재전송 X) |
| Source IP Address | 32bit | 출발지 IP 주소 |
| Destination IP Address | 32bit | 목적지 IP 주소 |

---

## 주요 필드 상세

### Type-Of-Service (ToS)

- **IP Precedence**: 앞 3bit — 8단계 우선순위
- **DSCP**: 6bit — 64단계 우선순위 (더 세분화된 QoS)
- **ECN**: 마지막 2bit — 버퍼 부족/처리 불가 시 사용

### Flag (3bit)

```
0  DF  MF
│   │   └─ More Fragment: 1=뒤에 단편화 데이터 있음, 0=마지막 조각
│   └───── Don't Fragment: 1=단편화 금지, 0=단편화 허용
└───────── 예약 (항상 0)
```

### Protocol 번호

| Protocol | 번호 |
|----------|------|
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |
| EIGRP | 88 |
| OSPF | 89 |

---

## MTU와 단편화

- **MTU (Maximum Transmission Unit)**: 장비가 한 번에 전송 가능한 최대 크기 (기본 **1500 Byte**)
- 전송할 데이터가 MTU를 초과하면 → **단편화(Fragmentation)** 실시
- 수신 측은 `Identification` + `Fragmentation Offset`으로 조각을 원본으로 재조립

---

## ARP (Address Resolution Protocol)

- **Layer 3 주소(IP)**를 사용하여 **Layer 2 주소(MAC)**를 학습하는 Protocol
- 상대방 IP는 알지만 MAC Address를 모를 때 사용

```
Host# show arp
```

---

## 통신 흐름 예시 (PC → Web Server)

```
PC → DNS Server (UDP/53)
  SA MAC: PC    DA MAC: GW
  SA IP: PC     DA IP: DNS Server

DNS Server → PC (응답)
  SA IP: DNS    DA IP: PC
  DNS 응답: www.naver.com = 223.130.200.236

PC → Web Server (TCP 3-way Handshake)
  SYN  → SA Port: 57787  DA Port: 443  seq=0
  SYN-ACK ← seq=0  ack=1
  ACK  → seq=1  ack=1
```
