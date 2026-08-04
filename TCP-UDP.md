# TCP · UDP

## TCP (Transmission Control Protocol)

- **연결 지향** 프로토콜 — 통신 전 3-way Handshake로 연결 수립
- **신뢰성** 보장 — 재전송, 순서 제어, 흐름 제어
- Protocol 번호: **6**
- 주요 사용: HTTP(80), HTTPS(443), SSH(22), Telnet(23), FTP(21)

### 3-way Handshake

```
Client                          Server
  │──── SYN (seq=0) ──────────────►│
  │◄─── SYN-ACK (seq=0, ack=1) ───│
  │──── ACK (seq=1, ack=1) ───────►│
  │           연결 수립             │
```

| 단계 | 방향 | 플래그 | seq | ack |
|------|------|--------|-----|-----|
| 1 | Client → Server | SYN | 0 | - |
| 2 | Server → Client | SYN, ACK | 0 | 1 |
| 3 | Client → Server | ACK | 1 | 1 |

---

## UDP (User Datagram Protocol)

- **비연결 지향** 프로토콜 — 연결 수립 없이 데이터 전송
- **신뢰성 없음** — 재전송 없음, 속도 우선
- Protocol 번호: **17**
- 주요 사용: DNS(53), DHCP(67/68), SNMP(161), NTP(123)

---

## 헤더 비교

| 항목 | TCP | UDP |
|------|-----|-----|
| 연결 | 연결 지향 | 비연결 지향 |
| 신뢰성 | 높음 (재전송) | 없음 |
| 속도 | 상대적으로 느림 | 빠름 |
| 헤더 크기 | 20byte (최소) | 8byte |
| 오버헤드 | 높음 | 낮음 |

---

## 패킷 흐름 예시

```
PC (10.1.62.112) ──→ DNS Server (168.126.63.1)

Ethernet  | SA: PC_MAC        DA: GW_MAC
IP        | SA: 10.1.62.112   DA: 168.126.63.1
UDP       | SA: 64489         DA: 53 (DNS)
DNS       | Query: www.naver.com

DNS Server ──→ PC

Ethernet  | SA: GW_MAC        DA: PC_MAC
IP        | SA: 168.126.63.1  DA: 10.1.62.112
UDP       | SA: 53            DA: 64489
DNS       | Response: 223.130.200.236
```
