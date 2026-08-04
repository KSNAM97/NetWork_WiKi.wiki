# Switch 동작원리

스위치는 프레임을 수신할 때 5가지 동작을 수행한다.

---

## Flooding

- 스위치가 **목적지 MAC Address를 모를 때** 수행하는 동작
- 프레임이 들어온 포트를 **제외한 나머지 모든 포트**로 프레임을 전송
- Flooding 대상:
  - **Unknown Unicast Frame** — MAC Table에 없는 유니캐스트
  - **Multicast Frame** — 멀티캐스트 프레임
  - **Broadcast Frame** — 브로드캐스트 프레임

## Learning

- 프레임을 수신했을 때 **출발지 MAC Address를 학습**하는 과정
- Source MAC Address와 수신 포트 번호를 **MAC Address Table에 기록**

## Forwarding

- 목적지 MAC Address를 **알고 있을 때** 해당 포트로만 프레임을 전송
- MAC Address Table에 목적지가 있으면 해당 포트로만 전달

## Filtering

- 스위치가 프레임을 전달하지 않고 **차단**하는 동작
- 출발지와 목적지가 **같은 포트 방향**에 있을 때 발생
- 굳이 다른 포트로 보낼 필요가 없으므로 차단

## Aging

- MAC Address Table에 학습된 정보가 **일정 시간 사용되지 않으면 자동 삭제**
- 장비 이동이나 포트 변경에 대응하기 위한 기능
- **Cisco 스위치 기본 Aging Time: 300초 (5분)**

---

## MAC Address Table 흐름

```
프레임 수신
    │
    ├─ Source MAC 학습 (Learning) → MAC Table에 기록
    │
    └─ Destination MAC 조회
           │
           ├─ Table에 있음 → 해당 포트로 Forwarding
           │                  (출발지 = 목적지 포트? → Filtering)
           │
           └─ Table에 없음 → 전체 포트로 Flooding
```

### 확인 명령어

```
Switch# show mac address-table
```
