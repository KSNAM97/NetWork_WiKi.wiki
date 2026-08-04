# Redistribute (재분배)

서로 다른 라우팅 프로토콜 간에 라우팅 정보를 교환하는 기능

---

## 개념

- 서로 다른 라우팅 프로토콜이 공존하는 환경에서 필요
- Redistribute를 설정한 라우터가 **경계 라우터(ASBR)** 역할

```
EIGRP 도메인 ──────────── ASBR ──────────── OSPF 도메인
                     (Redistribute)
```

---

## 기본 설정

### EIGRP → OSPF 재분배

```
R(config)# router ospf 1
R(config-router)# redistribute eigrp 100 subnets metric 100
```

### OSPF → EIGRP 재분배

```
R(config)# router eigrp 100
R(config-router)# redistribute ospf 1 metric 10000 100 255 1 1500
```

> EIGRP 재분배 시 metric 값 지정 필수: `[bandwidth] [delay] [reliability] [load] [MTU]`

### Connected 네트워크 재분배

```
R(config)# router ospf 1
R(config-router)# redistribute connected subnets
```

### Static 경로 재분배

```
R(config)# router ospf 1
R(config-router)# redistribute static subnets
```

---

## Route-map을 활용한 필터링 재분배

특정 네트워크만 선택적으로 재분배

```
R(config)# access-list 10 permit 192.168.10.0 0.0.0.255
R(config)# access-list 10 permit 192.168.20.0 0.0.0.255
!
R(config)# route-map EIGRP_TO_OSPF permit 10
R(config-route-map)# match ip address 10
R(config-route-map)# set metric 50
!
R(config)# route-map EIGRP_TO_OSPF deny 20
!
R(config)# router ospf 1
R(config-router)# redistribute eigrp 100 subnets route-map EIGRP_TO_OSPF
```

---

## Metric 설정

### Default Metric 설정

```
R(config)# router ospf 1
R(config-router)# default-metric 100
```

### 재분배 시 직접 Metric 지정

```
R(config-router)# redistribute eigrp 100 subnets metric 200
```

---

## 양방향 재분배 시 루프 주의

양방향 재분배 시 **라우팅 루프** 발생 가능

**해결 방법**
- Route-map + Tag를 사용하여 이미 재분배된 경로 식별 후 차단

```
R(config)# route-map OSPF_TO_EIGRP deny 10
R(config-route-map)# match tag 100          ← EIGRP에서 온 경로 차단

R(config)# route-map OSPF_TO_EIGRP permit 20
R(config-route-map)# set tag 200

R(config)# route-map EIGRP_TO_OSPF deny 10
R(config-route-map)# match tag 200          ← OSPF에서 온 경로 차단

R(config)# route-map EIGRP_TO_OSPF permit 20
R(config-route-map)# set tag 100
```

---

## 정보 확인

```
R# show ip route
R# show ip route ospf
R# show ip route eigrp
R# show ip protocols
```
