# branch_01 `show running-config` 해설

AXGATE 방화벽(aos v2.1-x86, 2.5-r24888) **branch_01** 장비의 running-config를 블록별로 나누어, 각 명령이 무엇을 설정하고 무엇을 확인할 때 보는지 정리했습니다.

> ⚠️ 원본 설정에 있던 관리자 비밀번호 해시와 D-Cube(VPN) 사전공유키는 이 문서에서 `<마스킹>`으로 가렸습니다. 원문을 외부에 공유했다면 키/비밀번호 변경을 권장합니다.

---

## 0. 한눈에 보는 구성 요약

| 항목 | 내용 |
|---|---|
| 역할 | 지사(Branch) 방화벽 – 센터와 D-Cube(IPsec 기반) VPN 이중화 |
| 내부망 | eth0-1 `172.16.200.21/24` (zone: trust) |
| 외부망 | eth0-2 `20.1.1.21/24` (zone: untrust), 기본 게이트웨이 `20.1.1.254` |
| HA 링크 | eth0-5 `1.1.1.1/30` (상대 장비 `1.1.1.2`) |
| 관리용(추정) | eth0-0 `192.168.1.1/24` (zone 미지정) |
| VPN 터널 | dcb1 → 센터 `10.10.10.31` (주), dcb2 → 센터 `10.10.10.32` (백업) |
| 센터망 | `192.168.2.0/24` (zone: vpn) |
| HA 방식 | Active-Standby, cluster 10, VIP `172.16.200.23` |

트래픽 흐름:

```
지사 PC(172.16.200.0/24) ─ eth0-1[trust] ─ branch_01 ─ dcb1/dcb2[vpn] ═(D-Cube over eth0-2[untrust])═ 센터(10.10.10.31/32) ─ 192.168.2.0/24
```

---

## 1. 기본 시스템 설정

| 명령 | 의미 / 확인 포인트 |
|---|---|
| `aos v2.1-x86(2.5-r24888)` | OS 버전·빌드. 펌웨어 버전 확인용 (설정 명령 아님) |
| `hostname branch_01` | 장비 이름 (프롬프트에 표시) |
| `username change password duration 60` | 관리자 비밀번호 변경 주기 60일 |
| `username axroot privilege 15 password 5 <마스킹>` | 관리자 계정 `axroot`, 최고 권한(15), 암호화 타입 5(해시)로 저장 |
| `banner motd "비인가자 접근 금지"` | 로그인 시 표시되는 경고 문구 (보안 점검 항목) |
| `clock timezone KST 9` | 시간대 KST(UTC+9). 로그 시간 정합성 확인 |
| `healthcheck threshold 600` | 시스템 헬스체크 임계값 |
| `arp max-entries 8192` | ARP 테이블 최대 항목 수 |
| `ipv6 neighbor max-entries 1024` | IPv6 Neighbor 테이블 최대 항목 수 |
| `ip igmp max-memberships 20` | IGMP 멀티캐스트 그룹 가입 최대 수 |
| `ip domain-lookup timeout 1 retry 1` | DNS 조회 타임아웃 1초, 재시도 1회 |
| `ddns update-period 600` | DDNS 갱신 주기 600초 |
| `statistics log at 01:00:00` | 매일 01시에 통계 로그 생성 |
| `report option top count 10` / `language html korean` | 리포트 Top-N 10개, HTML·한국어 출력 |
| `application http option url-cache 10000` | HTTP URL 캐시 엔트리 수 |

---

## 2. 설정 동기화 (HA 장비 간 Config Sync)

HA 이중화된 두 장비 사이에서 어떤 설정을 자동으로 맞출지 정의합니다.

| 명령 | 의미 |
|---|---|
| `config sync 10 224.10.10.10 source eth0-5` | 동기화 그룹 10, 멀티캐스트 주소 `224.10.10.10`, HA 포트 eth0-5로 전송 |
| `config sync auto` / `config sync manual` | 자동 동기화 사용 (manual 동기화도 허용) |
| `config sync group ip service time target` | 객체(IP/서비스/시간/대상 그룹) 동기화 |
| `config sync signature` / `parameters` / `aip` / `arp-sniff` | 시그니처, 보안 파라미터, AIP, ARP 스니핑 설정 동기화 |
| `config sync policy userauth security nat` | 사용자인증·보안정책·NAT 정책 동기화 |
| `config sync admin network` | 관리자·네트워크 설정 동기화 |
| `config sync l2-tunnel` | L2 터널 설정 동기화 |
| `config full-sync exclude ha / hostname / full-sync / sync / vrrp` | **전체 동기화 시 제외 항목** – 장비마다 달라야 하는 HA·호스트명·VRRP·동기화 설정 자체는 덮어쓰지 않음 |

> 확인 포인트: 양쪽 장비의 정책이 같은지 볼 때, 그리고 hostname/HA 설정이 덮어써지지 않는지 볼 때 이 블록을 봅니다.

---

## 3. 보안 존 (Security Zone)

```
security zone dmz / trust / untrust / vpn / any
```

- 방화벽 정책은 **존 → 존** 단위로 적용됩니다.
- 이 장비에서 실제로 쓰이는 존: `trust`(내부), `untrust`(외부), `vpn`(터널). `dmz`는 정의만 되어 있음.

---

## 4. 로깅 (logging)

| 명령 | 의미 |
|---|---|
| `console kernel off` | 콘솔에 커널 메시지 출력 안 함 |
| `memory system severity informational` | 시스템 로그를 informational 이상 저장 |
| `memory audit / session / application / ipsec / anti-ddos / ips / anti-spam / anti-virus / sslvpn / userauth` | 각 기능별 로그를 메모리에 저장 |
| `file option size 50 alert 7 purge 5` | 로그 파일 크기 50(MB), 7단계에서 경고, 5단계 분량 삭제(공간 확보) |

> 확인 포인트: 장애/트래픽 차단 원인 분석 시 `session`, `ipsec` 로그가 남는지 확인.

---

## 5. 인터페이스

| 인터페이스 | 설정 | 용도 |
|---|---|---|
| `lo` | 127.0.0.1/8 | 루프백 |
| `eth0-0` | 192.168.1.1/24, up, **zone 없음** | 관리용(기본 관리 포트로 추정) |
| `eth0-1` | 172.16.200.21/24, trust, "내부망" | 내부 LAN |
| `eth0-2` | 20.1.1.21/24, untrust, "외부망" | 인터넷/WAN, VPN 출발지 |
| `eth0-3`, `eth0-4`, `eth1-0~3` | shutdown | 미사용 |
| `eth0-5` | 1.1.1.1/30, "HA" | HA 하트비트·설정 동기화 전용 |
| `bond0` | balance-rr, miimon 1, shutdown | 링크 묶음(미사용) |

> `show interface` 등으로 실제 링크 상태(up/down)와 비교할 때 이 블록을 봅니다.

---

## 6. D-Cube VPN 터널 (dcb1 / dcb2)

AXGATE 전용 VPN 터널 인터페이스입니다. 두 개 모두 eth0-2(외부)를 출발지로 하고, 센터 장비 두 대에 각각 붙습니다.

| 명령 | dcb1 | dcb2 | 의미 |
|---|---|---|---|
| `mtu` | 1426 | 1426 | 터널 헤더(암호화 오버헤드)만큼 MTU 축소 |
| `dcube heartbeat interval 1000 threshold 3` | 동일 | 동일 | 1초마다 Keepalive, 3회 실패 시 터널 다운 판정 |
| `dcube queue transmit 1024 out-of-order 128` | 동일 | 동일 | 송신 큐 / 순서 뒤바뀐 패킷 버퍼 크기 |
| `dcube proto udp port` | 4501 | 4502 | 터널 캡슐화 UDP 포트 |
| `dcube reorder tcp-data udp-small udp-big` | 동일 | 동일 | 패킷 재정렬 대상 |
| `dcube load-balancing rr` | 동일 | 동일 | 라운드로빈 부하분산 |
| `dcube transform encrypt` | 동일 | 동일 | 암호화 사용 |
| `dcube destination` | 10.10.10.31 | 10.10.10.32 | **상대(센터) 터널 IP** |
| `dcube key` | `<마스킹>` | `<마스킹>` | 사전공유키 – 양단이 같아야 함 |
| `dcube cseq-ignore` | 동일 | 동일 | 시퀀스 검사 무시 |
| `dcube ike aes256 sha256 ipsec aes256 sha256` | 동일 | 동일 | IKE/IPsec 암호화 AES-256, 무결성 SHA-256 |
| `dcube source eth0-2` | 동일 | 동일 | 터널 출발 인터페이스 |
| `ip address` | 100.0.1.1/24 | 100.0.2.1/24 | 터널 내부 IP |
| `security-zone vpn` | 동일 | 동일 | 터널 트래픽은 vpn 존 |

> 확인 포인트: 터널 안 올라올 때 → destination·key·포트·암호 알고리즘이 센터와 일치하는지, untrust↔untrust 정책(아래 9절)이 열려 있는지 확인.

---

## 7. 라우팅

```
ip route 0.0.0.0/0 20.1.1.254             # 기본 경로 → 외부 게이트웨이
ip route 192.168.2.0/24 100.0.1.254       # 센터망 → dcb1 (주 경로, AD 기본값)
ip route 192.168.2.0/24 100.0.2.254 100   # 센터망 → dcb2 (백업 경로, AD 100 = Floating static)
```

- 평소에는 dcb1로, dcb1이 다운되면 거리값 100인 dcb2 경로가 활성화되는 **이중화 구조**입니다.
- 확인: `show ip route` 에서 192.168.2.0/24가 어느 next-hop으로 잡혀 있는지.

---

## 8. 보안 파라미터 (security parameters)

| 명령 | 의미 |
|---|---|
| `no offloading` | 하드웨어 세션 오프로딩 미사용 |
| `control-no3way-timeout` | 3-way handshake 미완료 세션 타임아웃 제어 |
| `session-timeout generic 1800 / icmp 10 / tcp 3600 / udp 60` | 프로토콜별 세션 유지 시간(초) |
| `state-timeout tcp syn-sent 120 … reset 3` | TCP 상태별 타임아웃 (SYN, FIN, TIME-WAIT 등) |
| `session-limit 1000002` | 최대 동시 세션 수 |
| `top-statistics update-time 10 / topn-count 10` | Top 통계 10초 갱신, 상위 10개 |
| `qos priority queue …` | QoS 우선순위 큐 길이·복구시간·호스트 유지시간 |
| `nat entry-limit 3000` | NAT 엔트리 최대 수 |
| `reference update-time 600` | 참조 정보 갱신 주기 |
| `security signature timeout connection 10 transaction 60` / `retry connection 3` / `code 20` | 시그니처 업데이트 서버 연결 타임아웃·재시도 |

> 확인 포인트: "세션이 일정 시간 뒤 끊긴다" 같은 이슈는 여기 타임아웃 값을 봅니다.

---

## 9. 주소 객체 (IP group)

| 존 | 객체명 | 주소 | 의미 |
|---|---|---|---|
| trust | `Branch_Network대역_172.16.200.0/24` | 172.16.200.0/24 | 지사 내부망 |
| untrust | `Branch_VPN_01` | 20.1.1.21/32 | 지사 1번 장비 외부 IP |
| untrust | `Branch_VPN_02` | 20.1.1.22/32 | 지사 2번(HA 상대) 외부 IP |
| untrust | `Center_VPN_01` | 10.10.10.31/32 | 센터 1번 VPN 장비 |
| untrust | `Center_VPN_02` | 10.10.10.32/32 | 센터 2번 VPN 장비 |
| vpn | `Center_Network대역_192.168.2.0/24` | 192.168.2.0/24 | 센터 내부망 |

---

## 10. 서비스 객체 (service group)

포트/프로토콜 정의 목록입니다. 대부분 기본 제공 객체이며, 현재 정책에서는 **사용되지 않습니다**(정책에 service 지정 없음 = 전체 허용).

주요 항목:

| 객체 | 프로토콜/포트 | 비고 |
|---|---|---|
| `dcube(default)` | ESP, UDP 7900 | D-Cube 기본 포트 |
| `http` / `https` / `www` | TCP 80 / 443 / 80+443 | |
| `dns` | TCP/UDP 53 | |
| `ssh` / `telnet` | TCP 22 / 23 | |
| `ike` | UDP 500 | IPsec IKE |
| `fodms` | UDP 7200 | HA 포트(7200)와 동일 |
| `snapp` | TCP 2333 | vty telnet 포트와 동일 번호 |
| `mindprintf` | TCP 8033 | vty http 포트와 동일 번호 |
| `ntp` / `snmp` / `snmptrap` / `syslog` | UDP 123 / 161 / 162 / 514 | |
| `ms-sql`, `mysql`, `oracle` | 1433·1434 / 3306 / 1521 | DB |

> 참고(실제 표준과 다른 정의): `pptp`는 원래 **TCP** 1723, `netbios-ssn`은 **TCP** 139, `dhcpv6-server`는 **UDP** 547, `radius-auth/account`는 보통 **UDP** 1812/1813 입니다. 이 객체들을 정책에 쓸 일이 있으면 프로토콜을 확인하세요.

---

## 11. 비밀번호 정책 / 사용자 인증

| 명령 | 의미 |
|---|---|
| `password policy admin length 9 16` | 관리자 비밀번호 9~16자 |
| `character-count upper 1 lower 1 digit 1 special 1` | 대·소문자·숫자·특수문자 각 1개 이상 |
| `impossible sequential-count asc 3 same 3 qwerty-right 3` | 연속 3자(abc, aaa, qwe) 금지 |
| `impossible contain-word id password 6` | ID·"password" 단어 포함 금지 |
| `password policy user length 9 16 / english 1 digit 1 special 1` | 일반 사용자 정책 |
| `userauth factor ip` | 사용자 인증을 IP 기준으로 식별 |
| `userauth expire-timeout 8 connection-timeout 5` | 인증 만료 8(시간), 무통신 5(분) |
| `userauth max-connections 1` | 계정당 동시 접속 1개 |

---

## 12. 방화벽 정책 (ip security policy)

`security policy index 4` → 다음 정책 ID 기준값.

| ID | From → To | 출발지 | 목적지 | 옵션 | 의미 |
|---|---|---|---|---|---|
| 2 | trust → vpn | 지사망 172.16.200.0/24 | 센터망 192.168.2.0/24 | tcp-mss 1300, log | 지사 → 센터 업무 트래픽 허용 |
| 3 | vpn → trust | 센터망 192.168.2.0/24 | 지사망 172.16.200.0/24 | tcp-mss 1300, log | 센터 → 지사 트래픽 허용 |
| 1 | untrust → untrust | Branch_VPN_01/02 | Center_VPN_01/02 | log | **VPN 터널 자체**(지사→센터) 허용 |
| 4 | untrust → untrust | Center_VPN_01/02 | Branch_VPN_01/02 | log | **VPN 터널 자체**(센터→지사) 허용 |

- `tcp-mss 1300` : 터널 MTU(1426)보다 작게 TCP MSS를 조정해 단편화/세션 끊김 방지.
- `action pass log` : 허용 + 로그 기록.
- 서비스 지정이 없으므로 **해당 대역 간 모든 포트 허용** 상태.

> 확인 포인트: 통신 안 될 때 → ① 터널 정책(1,4)으로 터널이 올라오는지 → ② 업무 정책(2,3)에 출발지/목적지 대역이 맞는지.

---

## 13. HA (이중화)

```
vrrp vmac disable                 # VRRP 가상 MAC 미사용 (실제 MAC 사용)

ha cluster 10                     # ← 이 장비(branch_01)
 ip 1.1.1.1 port 7200 eth0-5 direct backup 172.16.200.21 eth0-1
 router virtual-ip 1 172.16.200.23/24 eth0-1
 preempt-mode true
 priority 1

ha cluster 20                     # ← 상대 장비 정보
 ip 1.1.1.2 port 7200 eth0-5 direct backup 172.16.200.22 eth0-1
 router virtual-ip 1 4.4.4.4/24 eth0-1
 preempt-mode true
 priority 200

ha profile
 ha-cluster 10
 mode router active-standby master
 health-check 1000 threshold 3
 circuit-failover eth0-1 eth0-2
 enable
```

| 명령 | 의미 |
|---|---|
| `ip 1.1.1.1 port 7200 eth0-5 direct` | HA 통신 주소·포트(7200)·인터페이스, 직결 |
| `backup 172.16.200.21 eth0-1` | HA 링크 장애 시 내부망으로 하트비트 우회 |
| `router virtual-ip 1 172.16.200.23/24 eth0-1` | 내부 사용자들의 게이트웨이가 될 **VIP** |
| `preempt-mode true` | 우선순위 높은 장비가 복구되면 Master를 되찾음 |
| `priority` | 우선순위 값 |
| `mode router active-standby master` | 라우터 모드 Active-Standby, 이 장비는 Master 역할 |
| `health-check 1000 threshold 3` | 1초 간격, 3회 실패 시 Failover |
| `circuit-failover eth0-1 eth0-2` | 내부·외부 포트 중 하나라도 다운되면 Failover |

> ⚠️ 점검 필요 사항
> - cluster 20의 VIP가 `4.4.4.4/24 eth0-1`로 되어 있음 – eth0-1 대역(172.16.200.0/24)과 맞지 않습니다. 의도된 값인지 확인 필요.
> - 이 장비가 `master` 모드인데 priority 1, 상대가 200 입니다. 장비 기종의 priority 해석(높을수록 우선인지)과 실제 Master 상태가 의도대로인지 `show ha` 류 명령으로 확인 권장.

---

## 14. 원격 접속 (line vty)

| 명령 | 의미 |
|---|---|
| `exec-timeout 10 0` | 10분 무입력 시 세션 종료 |
| `telnet port 2333` | Telnet 접속 포트 2333 (**평문 프로토콜 – 보안상 비활성화 권장**) |
| `ssh port 2222` | SSH 포트 2222 |
| `http port 8033` / `http secure-port 4433` | 웹 관리(HTTP 8033, HTTPS 4433) |
| `http multi-login` | 웹 관리 동시 로그인 허용 |
| `login server request-condition auth-fail` | 로컬 인증 실패 시 외부 인증 서버 질의 |
| `login server priority local` | 로컬 계정 우선 인증 |
| `login server privilege default monitor` | 외부 인증 사용자 기본 권한 = 모니터(읽기) |

---

## 15. 자주 쓰는 확인 명령 (참고)

설정을 본 뒤 실제 상태를 확인할 때 쓰는 일반적인 명령들입니다. (정확한 문법은 장비 버전에 따라 `?`로 확인)

| 목적 | 명령 예시 |
|---|---|
| 전체 설정 | `show running-config` |
| 인터페이스 상태 | `show interface` |
| 라우팅 테이블 | `show ip route` |
| 세션 확인 | `show session` |
| HA 상태 | `show ha` |
| 로그 | `show logging …` |

---

## 16. 점검 요약 (체크리스트)

- [ ] D-Cube 키·관리자 해시가 담긴 설정 원문 외부 공유 여부 → 공유했다면 키/비밀번호 변경
- [ ] Telnet(2333) 사용 필요 여부 → 불필요 시 비활성화
- [ ] HA cluster 20 VIP `4.4.4.4/24` 값 확인
- [ ] HA priority / master 설정이 의도대로 동작하는지 확인
- [ ] 정책 2·3이 서비스 제한 없이 전체 허용 → 필요한 포트만 허용할지 검토
- [ ] eth0-0(192.168.1.1) 보안 존 미지정 – 관리 전용인지 확인
- [ ] 서비스 객체 중 표준과 다른 프로토콜 정의(pptp, netbios-ssn 등) 사용 전 확인
