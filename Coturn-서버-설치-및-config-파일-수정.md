# coturn이란?

- coturn은 **WebRTC 프로젝트에서 TURN/STUN 서버로 활용되는 오픈소스 소프트웨어**이다.
- NAT와 방화벽을 넘어 사용자 간의 안정적인 통신을 지원하는 데 핵심적인 역할을 한다.
- 주로 **WebRTC** 기반의 영상 통화, 음성 통화, 그리고 P2P 데이터 전송 등에서 클라이언트 간의 연결 문제를 해결하는 데 활용된다.

- - -
# coturn 설치

우분투 서버 인스턴스에 다음과 같이 coturn을 설치해주었다.

```
sudo apt update
sudo apt install coturn
```

- - -
# coturn config 파일 수정

coturn을 설치하고나면 `/etc/turnserver.conf` 경로로 설정 파일에 접근할 수 있다.

```
sudo vi /etc/turnserver.conf
```

설정 파일의 길이는 매우매우 길지만, 서버 테스트를 위해 실제로 변경한 값은 아래와 같다.

## listening-port

- TURN 서버가 **클라이언트의 요청을 수신할 포트 번호**를 지정한다.
- 기본적으로 TURN 서버는 **UDP와 TCP를 모두 3478 포트에서 수신**한다.

```
# TURN listener port for UDP and TCP (Default: 3478).
# Note: actually, TLS & DTLS sessions can connect to the
# "plain" TCP & UDP port(s), too - if allowed by configuration.
#
listening-port=3478
```

- `listening-port` 뿐만 아니라 TLS와 DTLS 프로토콜을 위한 설정도 밑에서 다룰 수 있다.
- 실제로 변경한 값은 없지만, 추후 필요할 수도 있어서 정리해두자면,
    - `tls-listening-port`
        - 기본적으로 **TLS 통신을 위한 포트**는 **5349**로 설정된다.
        - 사실상 일반 포트(`listening-port`)와 이 TLS 포트는 기능적으로 동등하지만, RFC 5766 규격을 만족하기 위해 둘 다 사용된다고 한다.
    - `alt-listening-port`
        - 일반 UDP 및 TCP 리스너의 **대체 포트**이다.
        - 값이 기본값(또는 0)으로 설정되면 `listening-port` **+ 1**로 설정된다.
    - `alt-tls-listening-port`
        - **TLS 및 DTLS 프로토콜의 대체 포트**이다.
        - 값이 기본값(또는 0)으로 설정되면 `tls-listening-port` **+ 1**로 설정된다.

```
# TURN listener port for TLS (Default: 5349).
# Note: actually, "plain" TCP & UDP sessions can connect to the TLS & DTLS
# port(s), too - if allowed by configuration. The TURN server
# "automatically" recognizes the type of traffic. Actually, two listening
# endpoints (the "plain" one and the "tls" one) are equivalent in terms of
# functionality; but Coturn keeps both endpoints to satisfy the RFC 5766 specs.
# For secure TCP connections, Coturn currently supports
# TLS version 1.0, 1.1 and 1.2.
# For secure UDP connections, Coturn supports DTLS version 1.
#
#tls-listening-port=5349

# Alternative listening port for UDP and TCP listeners;
# default (or zero) value means "listening port plus one".
# This is needed for RFC 5780 support
# (STUN extension specs, NAT behavior discovery). The TURN Server
# supports RFC 5780 only if it is started with more than one
# listening IP address of the same family (IPv4 or IPv6).
# RFC 5780 is supported only by UDP protocol, other protocols
# are listening to that endpoint only for "symmetry".
#
#alt-listening-port=0

# Alternative listening port for TLS and DTLS protocols.
# Default (or zero) value means "TLS listening port plus one".
#
#alt-tls-listening-port=0
```

## listening-ip

- **TURN 릴레이 서버**가 어떤 IP 주소에서 클라이언트의 요청을 수신할지 정의할 수 있다.
    - TURN 서버가 특정 네트워크 인터페이스에서만 요청을 수신하도록 제한하여, TURN 서버의 트래픽 관리를 할 수 있다.
- 여러 개의 `listening-ip`을 지정할 수 있으며, **각 IP 주소에 대해 서버가 리스닝**하도록 설정할 수도 있다.

```
# Listener IP address of relay server. Multiple listeners can be specified.
# If no IP(s) specified in the config file or in the command line options,
# then all IPv4 and IPv6 system IPs will be used for listening.
#
#listening-ip=172.17.19.101
listening-ip=192.168.0.6
#listening-ip=10.207.21.238
#listening-ip=2607:f0d0:1002:51::4
```

## external-ip

- **Amazon EC2** 같은 NAT(네트워크 주소 변환) 뒤에 있는 TURN 서버의 **외부 IP와 내부 IP 주소 매핑**을 정의한다.
    - NAT 환경에서는 외부에서 접근 가능한 **공인 IP**와 내부 네트워크에서 사용되는 **사설 IP**가 다르기 때문에, 이 설정이 필요하다.
- TURN 서버가 클라이언트에게 자신의 릴레이 IP 주소를 보고할 때, 여기서 설정한 **공인 IP**가 `XOR-RELAYED-ADDRESS` 필드로 전송된다.
    - `XOR-RELAYED-ADDRESS` 필드란?
        - **XOR-RELAYED-ADDRESS** 필드는 TURN 서버가 클라이언트에게 자신의 릴레이 IP 주소를 전달하기 위해 사용되는 필드이다.
        - 작동 방식
            1. TURN 서버가 클라이언트의 요청을 처리하고, 클라이언트에게 할당된 릴레이 IP 주소를 계산한다.
            2. TURN 서버는 이 IP 주소에 XOR 연산을 적용한 후, 응답 메세지 헤더의 XOR-RELAYED-ADDRESS 필드에 포함시켜 클라이언트에게 응답한다.
            3. 클라이언트는 수신한 XOR 값을 해독하기 위해, 사전에 정의된 키를 사용하여 원래의 릴레이 IP 주소를 복원할 수 있다.
        - 이로써 NAT 환경에서 TURN 서버를 사용하는 클라이언트가 서로 올바르게 연결될 수 있도록 보장할 수 있다.

```
# For Amazon EC2 users:
#
# TURN Server public/private address mapping, if the server is behind NAT.
# In that situation, if a -X is used in form "-X <ip>" then that ip will be reported
# as relay IP address of all allocations. This scenario works only in a simple case
# when one single relay address is be used, and no RFC5780 functionality is required.
# That single relay address must be mapped by NAT to the 'external' IP.
# The "external-ip" value, if not empty, is returned in XOR-RELAYED-ADDRESS field.
# For that 'external' IP, NAT must forward ports directly (relayed port 12345
# must be always mapped to the same 'external' port 12345).
#
# In more complex case when more than one IP address is involved,
# that option must be used several times, each entry must
# have form "-X <public-ip/private-ip>", to map all involved addresses.
# RFC5780 NAT discovery STUN functionality will work correctly,
# if the addresses are mapped properly, even when the TURN server itself
# is behind A NAT.
#
# By default, this value is empty, and no address mapping is used.
#
#external-ip=60.70.80.91
#
#OR:
#
#external-ip=60.70.80.91/172.17.19.101
#external-ip=60.70.80.92/172.17.19.102
external-ip=223.130.155.54/192.168.0.6
```

## min-port, max-port

- TURN 서버가 클라이언트의 요청을 처리할 때 사용할 수 있는 **UDP 포트의 최소값과 최대값**을 설정한다.
- 이 포트는 클라이언트가 TURN 서버를 통해 다른 클라이언트와 통신할 때 사용된다.

```
# Lower and upper bounds of the UDP relay endpoints:
# (default values are 49152 and 65535)
#
min-port=49152
max-port=65535
```

## verbose

- TURN 서버의 **로그 출력을 조절**하는 옵션이다.
- 기본적으로는 verbose 모드가 꺼져 있어서, TURN 서버는 최소한의 로그만 기록한다.

```
# Uncomment to run TURN server in 'normal' 'moderate' verbose mode.
# By default the verbose mode is off.
verbose

# Uncomment to run TURN server in 'extra' verbose mode.
# This mode is very annoying and produces lots of output.
# Not recommended under normal circumstances.
#
#Verbose
```

- `verbose` 모드
    - TURN 서버가 'normal' 또는 'moderate' verbose 모드에서 실행된다.
    - 로그 출력을 통해 TURN 서버의 동작에 대한 더 많은 정보를 제공하며, 문제를 진단하거나 디버깅할 때 유용하다.
- `Verbose` 모드
    - TURN 서버가 연결, 인증, 오류, 메시지 전송 등 다양한 이벤트에 대한 세부 정보를 로그로 남긴다.
- production 환경에서는 로그를 최소화하여 시스템 리소스를 절약하는 것이 좋지만, 문제가 발생했을 때는 verbose 모드를 활성화하여 더 많은 정보를 얻는 것이 좋다.

## fingerprint & It-cred-mech

- TURN 서버에서 **사용자 인증 및 보안 관련 기능**을 조정하는 옵션이다.

```
# Uncomment to use fingerprints in the TURN messages.
# By default the fingerprints are off.
#
fingerprint

# Uncomment to use long-term credential mechanism.
# By default no credentials mechanism is used (any user allowed).
#
lt-cred-mech

# This option is the opposite of lt-cred-mech.
# (TURN Server with no-auth option allows anonymous access).
# If neither option is defined, and no users are defined,
# then no-auth is default. If at least one user is defined,
# in this file, in command line or in usersdb file, then
# lt-cred-mech is default.
#
#no-auth
```

- `fingerprint`
    - TURN 메시지의 무결성을 확인하는 데 사용되는 해시값으로, 클라이언트와 서버 간의 통신을 보호하는 역할을 한다.
    - TURN 서버 응답 메세지의 마지막 부분에 포함된다.
- `lt-cred-mech`
    - **Long-Term Credential Mechanism**(장기 자격 증명 메커니즘)을 활성화한다.
        - `LT-cred-mech`는 사용자 인증을 위한 장기적인 자격 증명을 사용하여 보안을 강화한다. 사용자가 TURN 서버에 접근할 때 사용자 이름과 비밀번호를 요구한다.
        - 사용자 이름과 비밀번호는 서버에 저장되어 있으며, 클라이언트는 이 정보를 사용하여 반복적으로 TURN 서버에 인증을 수행할 수 있다.
    - `lt-cred-mech` 옵션이 주석 처리되어 있을 경우, 기본적으로 TURN 서버는 인증 메커니즘을 사용하지 않으며 모든 사용자가 접근할 수 있다.
- no-auth
    - 인증을 비활성화하여 **익명 접근**을 허용한다.
    - 따라서 TURN 서버는 인증 없이 모든 사용자의 접근을 허용하고 누구나 TURN 서버에 연결할 수 있다.

## user

- 여기에서 `LT-cred-mech`에 대한 사용자 이름과 비밀번호를 설정한다.

```
# 'Static' user accounts for the long term credentials mechanism, only.
# This option cannot be used with TURN REST API.
# 'Static' user accounts are NOT dynamically checked by the turnserver process,
# so they can NOT be changed while the turnserver is running.
#
#user=username1:key1
#user=username2:key2
# OR:
#user=username1:password1
#user=username2:password2
user=booskit:<비밀번호(Slack DM에 올려져 있습니다.)>
```

- 여기서 **정적 사용자 계정**을 정의할 수 있다.
    - TURN 서버에서 사용할 수 있는 사용자 계정으로, 사용자의 인증 정보를 서버의 구성 파일에 미리 정의한다.
    - 정적 사용자 계정은 TURN 서버가 실행 중일 때 동적으로 변경할 수 없으며, 변경하려면 서버를 재시작해야 한다.
- 이 설정은 **TURN REST API**와 함께 사용할 수 없다.
    - TURN REST API를 사용하는 경우, **동적 사용자 관리가 필요**하며 이 설정 방식은 적합하지 않다.
    - REST API를 사용하려면 Coturn 설정 파일에서 REST API 관련 옵션을 활성화해야한다.

||정적 사용자 계정|동적 사용자 계정|
|---|---|---|
|계정 주인|서비스 관리자 또는 개발자|서비스 이용 고객의 계정 (WebRTC 클라이언트)|
|계정 정보 관리|turnserver.conf 파일에서 미리 정의|HTTP POST 요청을 `/api/users` 에 전송하여 사용자를 추가하거나 삭제 (요청 본문에 사용자 이름과 비밀번호를 포함)|
|서버 실행 중에 계정 변경 가능 유무|불가능|가능|

## realm

- 사용자가 **TURN 서버에 연결할 때 인증을 위한 범위를 정의하는 값**이다.
    - 여기서 사용자는 **정적 사용자와 동적 사용자 둘 다**를 의미한다.

```
# The default realm to be used for the users when no explicit
# origin/realm relationship is found in the database, or if the TURN
# server is not using any database (just the commands-line settings
# and the userdb file). Must be used with long-term credentials
# mechanism or with TURN REST API.
#
# Note: If the default realm is not specified, then realm falls back to the host domain name.
#       If the domain name string is empty, or set to '(None)', then it is initialized as an empty string.
#
realm=boostcamp-preview.kro.kr
```

- 사용자가 TURN 서버에 연결할 때, 이 `realm` 값은 인증 프로세스에서 사용된다.
    - 즉, 사용자가 로그인할 때 `username:password` 형태의 자격 증명과 함께 이 `realm`이 포함되어야 한다.
- 사용자가 특정 `realm`에 대한 자격 증명을 제공해야만 서버에 접근할 수 있기 때문에, `realm`을 적절히 설정하는 것이 중요하다.

- - -
# 클라우드 보안 그룹 설정

- 이제 위에서 설정한대로 클라우드의 보안 그룹을 설정해주어야 한다.
- UDP와 TCP의 3478 포트를 열어주면된다.
    - 만약 TLS를 사용한다면 5349 포트도 열어줘야 한다.

![image](https://github.com/user-attachments/assets/6cd96abf-8167-46da-a340-ee985ab34816)

- - -
# 시스템 시작시 coturn 서버 자동 실행

- 서버가 새로 시작될 때마다 coturn 서버도 자동으로 실행되도록 설정해줄 수 있다.
- 이전에서 작성했던 설정 파일이 아니라 다른 파일에서 해줘야한다.

```
sudo vi /etc/default/coturn
```

- 해당 파일에서는 `coturn` 서비스의 실행과 관련된 환경 설정을 담당한다.

```
# Uncomment it if you want to have the turnserver running as
# an automatic system service daemon
#
TURNSERVER_ENABLED=1
```

- 위와 같이 주석을 해제해주면 시스템이 시작될 때마다 coturn 서버도 자동으로 실행된다.

- - -
# 참고 자료

- [COTURN 서버설치](https://velog.io/@jupiter-j/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%A7%84%ED%96%89-COTURN-%EC%84%9C%EB%B2%84%EC%84%A4%EC%B9%98)
- [AWS EC2 / COTURN 서버](https://my-first-programming.tistory.com/entry/AWS-EC2-COTURN-%EC%84%9C%EB%B2%84)
- [[WebRTC samples] Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/)