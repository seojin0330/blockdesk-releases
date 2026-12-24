<img src="logo.png" width="96" height="96" alt="">

# Blockdesk

[English](README.en.md)

마인크래프트 자바 서버를 쉽게 만들고 관리하는 프로그램이에요. 서버를 돌릴 컴퓨터에 켜 두고, 그 컴퓨터나 폰이나 다른 컴퓨터의 브라우저에서 관리해요. 윈도우와 리눅스에서 돌아가요.

Blockdesk는 마인크래프트의 공식 제품이 아니고, Mojang이나 Microsoft와 관련이 없어요. (NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.)

**[받기](https://github.com/seojin0330/blockdesk-releases/releases/latest)** (윈도우, 리눅스 시험판)

![Blockdesk 개요 화면](screenshot.jpg)

## 할 수 있는 일

- 서버 만들기: Paper, Purpur, Fabric, 바닐라. 버전에 맞는 자바도 알아서 받아요.
- 켜기, 끄기, 다시 시작, 실시간 콘솔, CPU·메모리·TPS 그래프
- 핑 기록: 친구용 주소로 15초마다 재서, 1주일 안에 언제 느리고 언제 끊겼는지 보여 줘요. 다른 주소를 더해서 비교할 수도 있어요
- 접속한 사람 보기, 초대 목록, 관리자, 내보내기, 차단, 처음 상태로 되돌리기
- 백업과 되돌리기, 정해진 시각에 백업·다시 시작·명령어 실행, 다른 폴더에 하나 더 복사
- 플러그인과 모드 찾아서 설치, 업데이트 확인, 문제가 있으면 이전 버전으로
- 버전 올리기 (먼저 자동으로 백업해요)
- 친구 초대 도우미: 게임 터널(KairoLab, 초대 코드 필요), 공유기 포트 열기, playit.gg 안내
- 윈도우에서 리눅스 서버 관리처럼, 여러 컴퓨터를 한 화면에서 관리
- 서버마다 다른 도트 풍경. 켜면 낮, 끄면 밤이 되고, 접속한 사람이 서 있어요
- 계정마다 할 수 있는 일 정하기, 한국어와 영어, 폰 화면

## 윈도우에 설치

1. https://github.com/seojin0330/blockdesk-releases/releases/latest 에서 `windows-x64` 파일을 받아 압축을 풀고 `blockdesk.exe`를 실행해요.
2. "Windows의 PC 보호" 창이 뜨면 [추가 정보] → [실행]을 눌러요. 아직 프로그램에 유료 서명이 없어서 나오는 창이에요. 받은 파일이 맞는지는 `SHA256SUMS.txt`로 확인할 수 있어요.
3. 브라우저가 열리면 계정을 만들고 [서버 만들기]를 눌러요.

Blockdesk는 `사용자 폴더\Blockdesk`에 자기 파일과 서버를 모두 넣어요. 작업 표시줄 오른쪽의 Blockdesk 아이콘으로 화면을 다시 열 수 있어요. 아이콘에서 Blockdesk를 끝내도 게임 서버는 계속 돌아가요.

컴퓨터를 켤 때 자동으로 시작하려면 오른쪽 위 [Blockdesk 설정]에서 "컴퓨터를 켜면 Blockdesk도 켜기"를 켜고, 서버마다 그 서버 화면의 [설정]에서 "컴퓨터를 켤 때 이 서버도 켜기"를 켜요.

## 리눅스에 설치

리눅스판은 아직 시험판이에요. systemd가 있는 64비트 리눅스(우분투, 데비안 기준)에서 써요. 같은 곳에서 `linux-x64` 파일을 받아(라즈베리 파이 같은 ARM 컴퓨터는 `linux-arm64`), 게임 서버를 돌릴 일반 사용자로 실행하세요.

```sh
tar xzf blockdesk-*-linux-x64.tar.gz
cd blockdesk-*-linux-x64
./install.sh
```

화면이 없는 리눅스라면 계정을 만들 필요 없이 바로 다른 컴퓨터에 연결하면 돼요.

```sh
blockdesk pair
```

나온 코드를 윈도우 Blockdesk의 오른쪽 위 [Blockdesk 설정] → [컴퓨터]에 붙여 넣어요. 두 컴퓨터가 다른 집에 있으면 Tailscale 같은 VPN으로 먼저 연결하세요.

연결이 안 되면 리눅스 방화벽이 막고 있을 수 있어요. 우분투라면 `sudo ufw allow 6180/tcp`로 Blockdesk 포트를, `sudo ufw allow 25565/tcp`로 게임 포트를 열어요.

## 새 버전으로 올리기

오른쪽 위 [Blockdesk 설정]에서 [업데이트 확인]을 눌러요. 새 버전이 있으면 그 자리에서 받아 바꾸고, 게임 서버는 끄지 않아요.

Blockdesk를 켤 때와 하루에 한 번 새 버전이 있는지 확인하고, 있으면 화면 위에 "새 버전 나옴"이 보여요. 저절로 설치하지는 않아요. 확인하는 것도 싫으면 같은 곳에서 "새 버전이 나오면 알려 주기"를 꺼요.

## 다른 기기에서 접속

처음에는 Blockdesk를 켠 컴퓨터에서만 열려요. 같은 와이파이의 폰에서 보려면 오른쪽 위 [Blockdesk 설정]에서 "다른 기기에서 접속"을 켜요. 주소는 `https://`로 시작하고, 처음 한 번은 인증서 경고가 나와요. Blockdesk가 직접 만든 인증서라서 그래요.

Blockdesk 포트(기본 6180)를 공유기에서 인터넷에 열지는 마세요. 밖에서 관리하려면 아래의 웹사이트나 VPN을 쓰세요.

### 웹사이트에서 관리 (시험 중)

[Blockdesk 설정] → [웹에 연결]에서 코드를 만들어 [blockdesk.my.id](https://blockdesk.my.id)에 넣으면, 포트를 열지 않고 밖에서도 같은 화면으로 관리할 수 있어요. KairoLab 계정과 2단계 인증이 필요하고, 지금은 허용된 계정만 쓸 수 있어요.

코드를 넣은 계정은 서버와 파일을 모두 관리할 수 있으니 코드를 다른 사람에게 알려 주지 마세요. 그만 쓰려면 같은 곳에서 [연결 끊기]를 눌러요.

## 백업

백업은 `Blockdesk\backups`에 있는 보통 zip 파일이에요. Blockdesk 없이도 풀 수 있어요. 컴퓨터가 고장 나면 백업도 함께 사라지니까, 서버의 [백업]에서 "다른 폴더에도 복사"에 외장 하드나 클라우드 동기화 폴더를 적어 두세요.

## 비밀번호를 잊었다면

윈도우: `Win + R`을 누르고 아래를 넣어요. `이름`은 Blockdesk 계정 이름이에요.

```
"%USERPROFILE%\Blockdesk\app\blockdesk.exe" reset-password 이름
```

리눅스: `blockdesk reset-password 이름`

## 지우기

- 윈도우: 오른쪽 위 [Blockdesk 설정]에서 자동 시작을 끄고, 서버를 모두 끄고, 아이콘에서 Blockdesk를 끝낸 뒤 `사용자 폴더\Blockdesk`와 바로가기를 지워요. 그 폴더에 월드와 백업이 있으니 필요하면 먼저 옮기세요.
- 리눅스: 서버를 모두 끄고 `blockdesk service remove`를 sudo로 실행한 뒤 `~/Blockdesk`와 `/usr/local/bin/blockdesk`를 지워요.

## Blockdesk가 연결하는 곳

사용 기록이나 통계를 보내지 않아요. 새 버전 확인과 핑 재기 말고는 기능을 쓸 때만 아래에 연결해요.

| 언제 | 어디 |
| --- | --- |
| 서버 만들기, 버전 올리기 | papermc.io, purpurmc.org, fabricmc.net, mojang.com |
| 자바 받기 | adoptium.net, github.com |
| 플러그인 찾기와 업데이트 확인 (설치된 파일의 해시를 보내요) | modrinth.com |
| 꺼진 서버에서 처음 초대하는 사람의 이름 확인 | mojang.com |
| [공유기 확인하기]를 눌렀을 때 | 집 공유기, ipify.org |
| 게임 터널을 연결했을 때 (연결한 서버가 켜져 있는 동안 게임 접속이 이곳을 거쳐요) | tunnel.kairolab.kr, relay.kairolab.kr |
| [밖에서 접속해 보기]를 눌렀을 때 (서버 주소를 보내요) | mcsrvstat.us |
| 친구에게 알려 줄 주소를 저장해 뒀고 서버가 켜져 있을 때 (15초마다 핑만 재요) | 저장해 둔 그 주소와, 핑 기록에 더한 주소 |
| 웹에 연결했을 때 (Blockdesk가 켜져 있는 동안 계속 연결돼 있고, 웹사이트에서 보는 내용이 이곳을 거쳐요) | blockdesk.my.id, sso-api.kairolab.kr |
| 새 버전 확인 (켤 때와 하루에 한 번, 끌 수 있어요), [업데이트 확인]과 [업데이트하기]를 눌렀을 때 | github.com |

## 문제가 생겼거나 바라는 점이 있으면

[Issues](https://github.com/seojin0330/blockdesk-releases/issues)에 남겨 주세요. 비밀번호, 집 주소(IP), 연결 코드는 적지 마세요.

이 저장소에는 설치 파일과 안내만 있어요. Blockdesk에 들어 있는 다른 프로그램과 글꼴의 사용권은 받은 파일 속 `licenses.txt`에 있어요.
