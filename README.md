# 휴대폰 전용 Tailscale Exit Node → 해외 VPN

> 패치는 메인 서버의 `~/project/minipc/phone-vpn`에서 작성하고 miniPC의 `~/project/phone-vpn`으로 배포한다. 두 VPN 유닛은 miniPC에 설치된 `/usr/local/libexec/eruin-phone-vpn.py`를 실행한다. 키와 `proton.conf`는 miniPC에서 관리한다.

## 2026-12-06 모드 추가 · networkd drop-in 권한 수정

- `set-mode vpn|direct` 추가. `direct`는 휴대폰 IPv4의 rule 1000과 nft drop을 빼서 miniserver를 집 회선 exit node로 쓴다(해외에서 한국 망용).
  모드 파일 `/var/lib/eruin-phone-vpn/mode`(0644), 없으면 `vpn`. guard가 부팅·재적용 때 읽는다. IPv6 차단은 두 모드 공통.
  웹 제어: [minipc-control](../minipc-control/README.md). CLI: `sudo systemctl start eruin-phone-mode@direct` / `@vpn`.
- 12/4 networkd 재시작으로 rule 1000/1001과 table 1053이 지워져 휴대폰이 차단됐던 장애: `/etc/systemd/networkd.conf.d/`가
  root 전용 권한이라 `systemd-network` 사용자가 80번 drop-in을 못 읽었다. 디렉터리 755·파일 644로 고친 뒤 networkd 재시작에도 규칙이 유지됨을 확인했다.
- **Tailscale ↔ guard 분리**: `tailscaled.service.d/80-eruin-phone-vpn-guard.conf`를 `Requires=`→`Wants=`(After 유지)로 바꿨다.
  guard가 실패·재시작해도 Tailscale(원격 접속·제어 페이지)은 유지된다(재시작 시 tailscaled PID 불변 확인).
  대신 `eruin-phone-vpn-guard.service.d/50-failsafe.conf`: `guard` 실패 시 `failsafe`(nftables drop만 적용, 라우팅 검사 없음)를 실행하고
  유닛은 failed로 남긴다 → 휴대폰은 새지 않고 차단, hub의 `phone-vpn` 감시가 down으로 표시. 원본 drop-in 백업 `/root/tailscaled-80-eruin-phone-vpn-guard.conf.bak-20261206`.
  배포 원본은 `phone-vpn/deploy/`.
- 이전 설치본 백업: `/root/eruin-phone-vpn.py.bak-20261206`.

## 현재 운영 — 2026-11-17 miniPC 이전 완료

두 장비의 Tailscale exit node 광고·승인은 유지하며, Proton VPN 경유와 단절 시 차단만 miniPC로 이전했다.

| 선택한 exit node | 휴대폰 NX769J의 인터넷 경로 | 다른 기기의 인터넷 경로 |
|---|---|---|
| `eruinserver` (`100.75.87.16`) | 집 회선의 일반 exit node | 집 회선의 일반 exit node |
| `miniserver` (`100.111.110.113`, miniPC) | Proton VPN | 집 회선의 일반 exit node |

VPN 적용 대상은 기존 휴대폰 `100.94.121.104` 및 `fd7a:115c:a1e0::6735:7969`로 한정한다.
miniPC 자체 서비스는 기존 집 회선과 DNS를 사용한다. 휴대폰의 인터넷 IPv6는 차단하고,
VPN 중단 시 집 회선으로 우회하지 않는 기존 방식을 유지했다.

miniPC에서 실제 VPN IP `159.26.103.227`/`US`, 집 회선 IP `1.241.24.254`,
휴대폰과 AERO의 서로 다른 경로, VPN 중단 시 IPv4·IPv6 경로 차단 및 복구를 확인했다.
AdGuard의 두 LAN 주소 `192.168.0.3`, `192.168.0.5`에서 정상 질의·광고 차단을 검증하고,
기존 miniPC 서비스가 활성 상태임을 확인했다. 공인 IP는 변경될 수 있다.
소유자가 휴대폰에서 **Exit node → miniserver** 선택 후 공인 IP가 Proton임을 확인했다.
실제 휴대폰 트래픽에 대한 VPN NAT 기록과 Proton 터널 전송량을 대조해 경유 동작도 확인했다.

miniPC의 `eruin-phone-vpn.service`, `eruin-phone-vpn-guard.service`는 활성·자동 시작 상태다.
IP forwarding은 `/etc/sysctl.d/99-tailscale-phone-vpn.conf`에 저장하고,
networkd의 외부 관리 경로·policy 보존과 forwarding 설정도 drop-in으로 저장했다.
기존 서버의 두 VPN 서비스는 중지·자동 시작 해제했고, VPN policy·방화벽·인터페이스와
Tailscale의 VPN guard 의존성을 제거했다. 기존 서버의 일반 exit 동작을 실제 route lookup으로 확인했다.

miniPC에서 운영·검증:

```bash
sudo systemctl status eruin-phone-vpn eruin-phone-vpn-guard --no-pager
sudo cat /run/eruin-phone-vpn/status.json
sudo python3 -B /home/eruin/project/phone-vpn/verify_live.py --dns-server 192.168.0.3 --dns-server 192.168.0.5
```

기존 검증 도구의 기본 DNS 주소는 과거 서버용이다. miniPC에서 기존 서버의 Tailscale DNS 주소
`100.75.87.16`은 응답하지 않아 위 명령은 실제 사용 가능한 두 LAN DNS 주소를 명시한다.
Tailscale 전역 DNS 설정과 AdGuard 설정은 이번 이전에서 변경하지 않았다.

miniPC 검증 기록은 `evidence/migration-verification.json`이다.
이전 시 메인 서버의 Proton 설정·키·서비스·운영 도구 및 `wireguard-tools` 패키지를 삭제했다. 현재 메인 서버에는 패치용 소스가 있다.
삭제 전 전체 자료와 이전 보고서·설정·키 백업은 miniPC의
`/root/phone-vpn-main-retirement/20261117T052357Z/main-phone-vpn.tar.gz`에 root 전용으로 보관한다.
같은 Proton 키를 두 장비에서 동시에 활성화하지 않는다.
아래 설치·장애 복구 기록은 이전 전 `eruinserver` 기준이며 현재 운영 위치는 miniPC다.

`evidence/`의 과거 JSON·출력 로그는 일회성 산출물 정리에서 제거했다. 아래 결과는 당시 관측 기록이며, 설치·진단·회귀 검사 도구는 유지한다. 검증 도구를 다시 실행하면 지원하는 결과 파일을 새로 생성한다.

## 2026-11-05 Exit Node VPN 경로 장애

서버 점검에서 WireGuard 서비스는 실행 중이지만 IPv4/IPv6 policy 우선순위
1000/1001 및 table 1053의 private throw/unreachable 경로가 사라진 것을 확인했다.
휴대폰 출발지의 실제 route lookup은 `wgphone` 대신 `enp2s0`를 선택했다.
2026-11-04 06:13 KST의 systemd-networkd 재시작 및 기본값인
`ManageForeignRoutingPolicyRules=yes`, `ManageForeignRoutes=yes`와 일치하는 현상이다.

**소유자가 복구 스크립트를 실행하여 policy와 guard 경로를 복원했다.**
실행 명령은 다음과 같다.

```bash
sudo python3 /home/eruin/project/phone-vpn/repair_networkd.py
```

초기 복구 스크립트가 남아 있는 `wgphone` 기본 경로를 table 충돌로 오인한
문제를 수정했다. 기존 설치 baseline과 인터페이스 소유 표시를 확인하고,
table 1053에 이 설치가 생성하는 경로만 남아 있을 때 selector를 복구한다.
타 설치 경로·policy 충돌은 계속 거부한다. 해당 장애 회귀 검사와 기존 검사
country lookup의 HTTP 429 fallback 및 실제 IPv6 `dev lo` 경로 검사도 추가했다.
현재 회귀 검사와 기존 검사 총 19개가 통과했다.

기존 설치의 guard를 다시 적용하고, 기존 sysctl 설정이 의도한 IPv6 forwarding을
복구한다. `/etc/systemd/networkd.conf.d/80-eruin-phone-vpn.conf`에 외부 관리
policy/route 보존 및 IPv6 forwarding 설정을 저장한다. networkd 설정은 다음
서비스 시작부터 읽으며 이번 복구에서는 networkd/Tailscale/VPN을 재시작하지 않는다.
기존 main routing table과 resolver 보존 및 실제 VPN IP/국가, 휴대폰 경로, DNS를
검증하고 `evidence/networkd-repair.json`에 결과를 기록한다.
휴대폰에서 Exit Node를 선택한 뒤 실제 공인 IP 전환도 별도로 확인한다.

소유자의 첫 복구 검증은 IPinfo의 HTTP 429 때문에 중단됐으나, 복구 자체는
완료됐다. 후속 서버 검사에서 휴대폰 경로가 `wgphone`/table 1053을 선택하고,
VPN 공인 IP `159.26.103.227`, Cloudflare 판정 `US`, 집 회선 공인 IP
`1.241.24.254`, IPv6 인터넷 차단, LAN/Tailscale 주소에서 AdGuard 정상
질의 및 차단을 확인했다. `verify_live.py`는 이제 IPinfo 실패 시 Cloudflare
trace를 조회하고 관측 IP가 검증한 VPN IP와 일치할 때만 국가를 인정한다.
후속 검사에서도 위 경로와 DNS 동작을 확인했다.
휴대폰의 복구 후 실제 공인 IP 전환은 소유자 확인이 필요하다.

## 현재 상태

**호스트 설치와 표준 경로 복구를 완료했고 실제 Proton 연결 및 서버 검증을 통과했다.**
검증 시 서버 자체 IP는 `1.241.24.254`, VPN 경로의 IP는 `159.26.103.227`, 국가는 `US`였다.
기본 경로·기존 policy·서버 DNS는 보존됐고, 실제 WireGuard 서비스와 guard가 활성 상태다.
당시 서버 측 설치·연결 검증을 완료했다.
소유자가 셀룰러에서 Exit Node 끔/켬에 따른 IP 전환과 웹 연결을 확인했고,
30초 VPN 중단 중에는 새 연결 실패, 복구 후에는 정상 연결을 확인했다.
당시 중단 시험에서도 서버 인터넷·DNS 유지, IPv4/IPv6 우회 불가 및 실제 VPN 복구를 확인했다.
**마지막 Exit Node 모드 DNS 검증에서 고유 테스트 질의가 AdGuard에 보이지 않아, Tailscale의 Use with exit node 설정을 확인 중이다.**
공인 IP는 통신사/Proton에 의해 바뀔 수 있으며 위 값은 검증 당시 관측값이다.

검증 결과: 실제 WireGuard/IPv4/IPv6 패킷을 사용한 격리 검사 **13개 통과**,
설정 파일 안전성 검사 **6개 통과**, 실제 Tailscale unit과 함께 한 systemd unit 검증 **exit 0**.
위 결과는 당시 격리 검사·설정 검사·systemd unit 검증의 요약이다.
systemd 검증에서 기존 xfs_scrub unit의 CPUAccounting 제거 경고가 있었지만 신규 unit의 오류나 순환 의존성은 없었다.
이 결과는 실제 Proton·휴대폰 검증 완료를 의미하지 않는다.

현재 AdGuard DNS는 LAN `192.168.0.3` 및 Tailscale `100.75.87.16`에서 기존대로 실행 중이다.
서버는 이미 Exit Node로 등록돼 있고 IPv4·IPv6 전달이 활성화돼 있다.

| 휴대폰 상태 | DNS | 일반 인터넷 통신 |
|---|---|---|
| Tailscale 켬, Exit node None | 기존 AdGuard | 휴대폰의 셀룰러/현재 Wi-Fi로 직접 연결 |
| Tailscale 켬, eruinserver Exit node 선택 | 기존 AdGuard | 서버에서 휴대폰 전달 트래픽만 Proton VPN으로 보냄 |
| Exit node 선택 상태에서 Proton 단절 | 기존 AdGuard 및 서버 접근 유지 | 차단 — 집 회선으로 우회하지 않음 |

서버 자체 업데이트·서비스, 다른 기기의 트래픽 및 기존 Tailscale 서비스 경로는 보존한다.
AdGuard의 외부 DNS 조회는 기존 Cloudflare 업스트림과 집 회선을 유지한다. DNS의 해외 VPN 우회는 이 범위에 없다.
IPv6는 초기 구성에서 **휴대폰의 인터넷 전달만 차단**하며, Tailscale·내부 주소 접근은 유지한다.

## 범위와 구현

- 휴대폰: `100.94.121.104`, `fd7a:115c:a1e0::6735:7969` (NX769J).
- 기존 서버 Tailscale 주소: `100.75.87.16`.
- 신규 VPN 인터페이스: `wgphone`, MTU 1280.
- 신규 정책 테이블: **1053**, 규칙 우선순위 **1000, 1001**.
- 전용 nftables 테이블: **inet eruin_phone_vpn**.
- 기존 Tailscale 마크 `0x80000/0xff0000` 및 table 52는 변경하지 않는다.
- 규칙은 `iif tailscale0` + 휴대폰 출발지를 선택한다. 서버 자체 소켓에는 적용되지 않는다.
- 전용 테이블의 private/overlay 목적지는 `throw`로 기존 라우팅에 맡기며, 로컬 서버 목적지는 원래 local 테이블에서 처리한다.
- VPN 정상 시 전용 테이블의 기본 경로만 `wgphone`으로 설정한다.
- VPN 경로가 없어져도 `unreachable default`가 남는다. nftables FORWARD 규칙도 독립적으로 집 회선 fallback을 차단한다.
- 휴대폰 → VPN에만 NAT를 적용한다. host OUTPUT이나 기존 서비스 포트는 변경하지 않는다.
- `wg-quick` 대신 `wg setconf`와 필요한 인터페이스 설정만 사용한다. 제공 파일의 DNS/Table/SaveConfig를 적용하지 않으며 hooks는 거부한다.
- 원본 WireGuard 키는 채팅·인자·검증 보고서에 출력하지 않는다. 설치한 키 파일은 root 전용 600 권한이다.
- VPN 인터페이스의 `rp_filter`만 loose(2)로 설정하여 기존 WAN 경로와 다른 VPN 응답을 허용한다. 전역 sysctl은 바꾸지 않는다.

## 소유자가 준비할 항목

1. [Proton 계정](https://account.protonvpn.com/) → **Downloads → WireGuard configuration**.
2. Linux용으로 해외 무료 서버의 `.conf`를 생성·다운로드한다. 파일에 실제 계정의 키가 필요하다.
3. 서버의 다음 경로에 저장하고 권한을 제한한다. PrivateKey나 파일 본문을 채팅에 보내지 않는다.

```bash
chmod 700 /home/eruin/project/phone-vpn
chmod 600 /home/eruin/project/phone-vpn/proton.conf
python3 /home/eruin/project/phone-vpn/phone_vpn.py check-config /home/eruin/project/phone-vpn/proton.conf
```

마지막 명령은 주소·endpoint·DNS 제거 여부 등 비밀이 아닌 검증 결과만 출력한다.
Proton 무료 플랜의 설정 파일 생성은 [공식 문서](https://protonvpn.com/support/wireguard-configurations)에 안내돼 있다.
특정 국가가 필요하면 다운로드 화면에서 실제 선택 가능한 해외 서버를 확인한다.

## 실제 설치 — 파일 준비 및 격리 검증 완료 후

호스트 적용에는 관리자 권한이 필요하다. `sudo -n`은 현재 비밀번호 인증을 요구하므로 소유자가 서버 터미널에서 실행해야 한다.
파일이 준비되면 에이전트가 아래 작업의 적용·검증을 이어갈 수 있도록 경로를 알려준다.

```bash
sudo python3 /home/eruin/project/phone-vpn/install.py /home/eruin/project/phone-vpn/proton.conf --install-deps
```

설치와 서버 검증을 한 번의 관리자 인증으로 실행하고, 에이전트가 읽을 수 있는 비밀 없는 결과를 남기려면 다음 명령을 사용한다.

```bash
sudo python3 /home/eruin/project/phone-vpn/apply_and_verify.py
```

이 명령은 VPN 정상 상태를 최대 100초 기다린 뒤 호스트 검증을 수행하고 `evidence/deployment.json`에 결과를 저장한다.
키 파일과 프로세스 환경은 보고서에 포함하지 않는다. 실패 시에도 차단 규칙은 유지한다.

이 도구는 현재 주소·라우팅 자원 충돌·Exit Node 승인·IP 전달을 먼저 확인한다.
`wireguard-tools`가 없을 때만 해당 패키지를 설치한다. 패키지 업그레이드나 서버 재부팅은 하지 않는다.
그 후 다음 파일을 설치한다.

| 파일 | 역할 |
|---|---|
| `/usr/local/libexec/eruin-phone-vpn.py` | 전용 라우팅·방화벽·VPN 관리 |
| `/etc/wireguard/wgphone.conf` | 정제된 실제 VPN 키/peer 설정, root 600; Ubuntu wg AppArmor 허용 경로 |
| `/etc/eruin-phone-vpn/settings.json` | 인터페이스 주소와 MTU |
| `/etc/eruin-phone-vpn/baseline.json` | 적용 전 기본 경로·정책·DNS |
| `/etc/eruin-phone-vpn/nft-before.txt` | 적용 전 방화벽 기록, 통째 복원에는 사용하지 않음 |
| `/etc/systemd/system/eruin-phone-vpn-guard.service` | 부팅 시 fail-closed 규칙 적용 |
| `/etc/systemd/system/eruin-phone-vpn.service` | VPN 유지·자동 재시도 |
| `/etc/systemd/system/tailscaled.service.d/80-eruin-phone-vpn-guard.conf` | 부팅 시 guard 성공 후 Tailscale 시작 |

Tailscale 서비스의 부팅 의존성만 추가하고 **실행 중인 Tailscale을 재시작하지 않는다.**
이 의존성은 부팅 중 차단 규칙 적용 전에 국내 Exit Node 전달이 열리는 것을 막는다.
guard 자체에 오류가 있으면 Tailscale 시작도 실패하게 되므로 실제 적용 전에 unit 문법과 격리 테스트를 통과해야 한다.
VPN 실패 시 guard는 계속 유지되며, 단순 VPN stop/restart로 제거하지 않는다.

최초 적용에서는 Ubuntu의 `wg` AppArmor가 이전 경로 `/etc/eruin-phone-vpn/wireguard.conf` 읽기를 거부했다.
로그로 원인을 확인했으며 허용된 표준 경로로 수정했다. 이미 최초 버전을 설치한 상태에서는 다음 복구 명령을 사용한다.

```bash
sudo python3 /home/eruin/project/phone-vpn/repair_apparmor.py
```

이 명령은 소유권을 확인한 기존 설정을 표준 경로로 복사하고 관리 프로그램을 갱신한 뒤, VPN만 재시작해 검증한다.
guard와 Tailscale은 계속 유지한다. 원래 키 파일은 root 전용 백업으로 남는다.

## 적용 후 실제 검증 — 완료 판정에 필수

```bash
sudo systemctl status eruin-phone-vpn-guard.service eruin-phone-vpn.service --no-pager
sudo cat /run/eruin-phone-vpn/status.json
sudo python3 /home/eruin/project/phone-vpn/verify_live.py
```

호스트 검증은 기본 경로·기존 policy·DNS 유지, 실제 WireGuard handshake, 집/VPN 공인 IP 차이,
VPN 국가가 KR이 아닌지, 휴대폰의 경로 선택, IPv6 차단 및 AdGuard 응답을 확인한다.
해외 IP 위치는 `ipinfo.io`의 외부 지리 정보 판정이므로 실제 서비스가 인식하는 국가는 다를 수 있다.
API가 응답하지 않으면 해외 국가 검증을 완료했다고 간주하지 않는다.

휴대폰은 **Wi-Fi를 끄고 셀룰러에서** 다음을 각각 검증해야 한다.

1. Exit node **None**: 웹 사용 가능, 통신사 IP, AdGuard 쿼리 기록 확인.
2. Exit node **eruinserver**: 웹 사용 가능, 서버와 다른 해외 VPN IP/국가, AdGuard 차단 확인.
3. Exit node를 유지한 채 서버 VPN만 중지: 새 인터넷 연결이 실패하며 서버 DNS/관리 연결은 유지됨을 확인.
4. VPN 재시작: 해외 IP로 다시 연결되는지 확인.

VPN 중단 검증 명령은 다음과 같다. 시험 후에는 반드시 다시 시작한다.

```bash
sudo systemctl stop eruin-phone-vpn.service
# 휴대폰에서 새로운 연결 실패와 서버 자체 인터넷·AdGuard 유지 확인
sudo systemctl start eruin-phone-vpn.service
```

서버 확인과 자동 재시작을 포함하는 30초 중단 시험도 준비했다. 휴대폰의 Exit Node를 `eruinserver`로
선택한 상태에서 아래 명령을 실행하고, 터미널의 `VPN IS NOW OFF` 표시 중에 새 웹 요청이 실패하는지 확인한다.
이 도구는 중단 중 서버 인터넷·DNS·차단 규칙 및 IPv4/IPv6의 우회 불가를 검사하고, 종료 시 VPN을 다시 시작한다.

```bash
sudo python3 /home/eruin/project/phone-vpn/test_outage.py
```

서버 측 결과는 `evidence/outage-test.json`에 저장한다. 휴대폰에서 실제 실패·복구를 확인했다는 소유자 관측도 별도로 필요하다.

휴대폰 Tailscale의 **Use Tailscale DNS**는 켜고 Android Private DNS와 브라우저 DoH는 꺼 둔다.
Tailscale DNS 콘솔의 전역 nameserver `100.75.87.16` 옆 **⋯ → Edit → Use with exit node**도 켜야 한다.
이 설정을 생략하면 Exit Node 사용 중에는 전역 nameserver와 별개로 Exit Node DNS가 선택될 수 있다.
설정 후 휴대폰을 재연결하고 고유한 `.example.com` 테스트 질의가 AdGuard 로그에 도달하는지 확인한다.
기존 서비스 응답은 `/home/eruin/project/adguard-home/check-services.py`로 설치 전 기록과 비교한다.

## 복구

휴대폰에서 먼저 **Exit node → None**을 선택한다. DNS 필터링은 그대로 사용할 수 있다.

```bash
sudo python3 /home/eruin/project/phone-vpn/rollback.py
```

이 설치 소유의 규칙·전용 테이블·인터페이스·unit 및 Tailscale 의존성만 제거한다.
다른 nftables 테이블이나 전체 ruleset을 덮어쓰지 않는다. Tailscale을 재시작하지 않는다.
키·검증·적용 전 기록은 `/etc/eruin-phone-vpn`에 root 전용으로 남긴다.
복구 후 기존 Exit Node를 선택하면 원래 집 회선으로 나간다.

## 격리 테스트 범위

`tests/network_lab.py`는 호스트 네트워크와 분리한 컨테이너 안에서
가상 휴대폰·집 WAN·로컬 모의 VPN 서버 및 **실제 WireGuard 터널**을 생성한다.
호스트의 Docker 소켓·네트워크 namespace·설정 디렉터리를 공유하지 않는다.
검증은 실제 Proton 접속과 휴대폰 셀룰러 시험을 대체하지 않는다.
설정 파일이나 키를 Docker build context에 보내지 않도록 `.dockerignore`로 차단했다.
