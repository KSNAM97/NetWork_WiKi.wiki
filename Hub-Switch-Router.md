# Hub · Switch · Router

## Hub

- **Layer 1** 대표 장비
- 동일 네트워크 내 장비 간 통신에 사용
- 전기적인 신호를 증폭하여 데이터를 Forwarding
- **Collision Domain을 공유**하는 장비

## Switch

- **Layer 2** 대표 장비
- 동일 네트워크 내 장비 간 통신에 사용
- Ethernet Header에 포함된 **MAC Address**(16진수, 48bit)를 사용해 통신
- 프레임 수신 시 Destination MAC을 MAC Address Table에서 조회해 Forwarding
- **Collision Domain을 분할**, Broadcast Domain을 공유
- Cisco IOS에 의존하는 **하드웨어 기반** 장비

## Router

- **Layer 3** 대표 장비
- 다른 네트워크로의 통신에 사용
- IP Header에 포함된 **IP Address**(10진수, 32bit)를 사용해 데이터 전송
- 프레임 수신 시 Destination IP를 Routing Table에서 조회해 Forwarding
- **Broadcast Domain을 분할**하는 장비
- Cisco IOS에 의존하는 **소프트웨어 기반** 장비

---

## 장비 비교

| 구분 | Layer | 주소 | Collision Domain | Broadcast Domain |
|------|-------|------|-----------------|-----------------|
| Hub | L1 | - | 공유 | 공유 |
| Switch | L2 | MAC | 분할 | 공유 |
| Router | L3 | IP | 분할 | 분할 |
