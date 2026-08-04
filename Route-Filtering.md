# 경로 필터링 (Route Filtering)

라우팅 업데이트에서 특정 네트워크를 허용하거나 차단하여 라우팅 테이블을 제어한다.

---

## 1. Distribute-list

ACL을 기반으로 라우팅 업데이트를 필터링

```
Router(config)# access-list [번호] permit/deny [네트워크] [Wildcard]
Router(config)# router eigrp/ospf/rip [AS/Process]
Router(config-router)# distribute-list [ACL번호] in/out [Interface]
```

### 예시

```
R1(config)# access-list 10 deny 10.10.10.0 0.0.0.255
R1(config)# access-list 10 permit any
!
R1(config)# router eigrp 100
R1(config-router)# distribute-list 10 in serial 1/0
```

- **in**: 수신하는 라우팅 업데이트에 필터 적용
- **out**: 송신하는 라우팅 업데이트에 필터 적용

---

## 2. Prefix-list

CIDR 기반으로 정밀하게 네트워크 범위를 지정하여 필터링

```
Router(config)# ip prefix-list [이름] seq [번호] permit/deny [prefix/len] [le/ge 옵션]
Router(config)# router eigrp/ospf/rip [AS/Process]
Router(config-router)# distribute-list prefix [이름] in/out [Interface]
```

### 옵션

| 옵션 | 의미 |
|------|------|
| `ge [길이]` | prefix 길이가 지정값 **이상**인 네트워크 매칭 |
| `le [길이]` | prefix 길이가 지정값 **이하**인 네트워크 매칭 |

### 예시

```
# 192.168.0.0/16 범위에서 /24 ~ /32인 네트워크만 허용
R1(config)# ip prefix-list FILTER seq 10 permit 192.168.0.0/16 ge 24 le 32
R1(config)# ip prefix-list FILTER seq 20 deny 0.0.0.0/0 le 32

R1(config)# router ospf 1
R1(config-router)# distribute-list prefix FILTER in
```

---

## 3. Route-map

조건(Match)에 따라 특정 동작(Set)을 실행하는 정책 기반 필터링
- 가장 유연하고 강력한 필터링 도구
- Redistribute, BGP Policy, PBR 등에서도 사용

```
Router(config)# route-map [이름] permit/deny [sequence]
Router(config-route-map)# match [조건]
Router(config-route-map)# set [동작]
```

### 예시: Redistribute 시 특정 네트워크만 배포

```
R1(config)# access-list 10 permit 10.10.10.0 0.0.0.255
!
R1(config)# route-map REDIST permit 10
R1(config-route-map)# match ip address 10
R1(config-route-map)# set metric 100
!
R1(config)# route-map REDIST deny 20
!
R1(config)# router ospf 1
R1(config-router)# redistribute eigrp 100 subnets route-map REDIST
```

---

## 필터링 도구 비교

| 도구 | 기반 | 유연성 | 주요 사용 |
|------|------|--------|-----------|
| Distribute-list | ACL | 낮음 | 단순 네트워크 필터 |
| Prefix-list | CIDR Prefix | 중간 | 정밀한 prefix 범위 필터 |
| Route-map | Match/Set | 높음 | 조건부 정책, Redistribute |

---

## 정보 확인

```
R# show ip prefix-list
R# show route-map
R# show ip protocols
```
