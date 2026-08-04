# VTP (VLAN Trunking Protocol)

- CISCO 전용 프로토콜
- Trunk 링크를 통해 **VLAN 정보를 자동으로 공유**하는 프로토콜
- VLAN 설정을 한 곳(Server)에서 관리하여 일관성 유지

---

## VTP 모드

| 모드 | VLAN 생성/삭제 | 광고 수신 | 광고 전달 | 저장 |
|------|---------------|-----------|-----------|------|
| **Server** | O | O | O | O (NVRAM) |
| **Client** | X | O | O | X |
| **Transparent** | O (로컬만) | O (무시) | O | O (로컬만) |

---

## 기본 설정

```
SW(config)# vtp mode [server | client | transparent]
SW(config)# vtp domain [도메인명]
SW(config)# vtp password [비밀번호]
SW(config)# vtp version [1 | 2 | 3]
```

---

## VTP Revision 번호

- VLAN 변경 시마다 **Revision 번호 +1 증가**
- 스위치들은 더 높은 Revision 번호를 가진 스위치의 VLAN 정보를 적용
- ⚠️ **높은 Revision 번호의 스위치를 네트워크에 추가 시 기존 VLAN 정보 덮어씌워짐**

### Revision 번호 초기화

```
SW(config)# vtp mode transparent
SW(config)# vtp mode server       ← 다시 Server로 변경 시 Revision 0으로 초기화
```

---

## VTP Pruning

- Trunk 링크를 통해 불필요한 VLAN 트래픽을 차단하여 **대역폭 절약**
- Server에서 활성화 시 전체 도메인에 적용

```
SW(config)# vtp pruning
```

---

## 설정 예시

```
# VTP Server (SW1)
SW1(config)# vtp mode server
SW1(config)# vtp domain CISCO_LAB
SW1(config)# vtp password cisco123
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config)# vlan 20
SW1(config-vlan)# name ENGINEER

# VTP Client (SW2, SW3)
SW2(config)# vtp mode client
SW2(config)# vtp domain CISCO_LAB
SW2(config)# vtp password cisco123
```

SW1에서 VLAN을 추가/삭제하면 SW2, SW3에도 자동으로 반영됨

---

## 정보 확인

```
SW# show vtp status
SW# show vtp counters
SW# show vlan brief
```
