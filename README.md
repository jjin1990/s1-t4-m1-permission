# s1-t4-m1-permission · 아무나 내 문서를 삭제하지 못하게 하기

코디세이 AI 올인원 1단계 · 주제4(Linux와 OS) 미션1 · 계정과 권한

여러 사람이 함께 쓰는 서버를 가정하고, 사용자와 그룹을 직접 만들어 파일과 디렉토리의 권한을 바꿔 가며 **누가 무엇을 할 수 있는지** 확인했다. 확인한 내용은 점검 체크리스트, 실패 재현·복구 기록, 계정별 접근 범위 표로 정리했다.

## 목차
1. [제출물](#1-제출물)
2. [실행 환경](#2-실행-환경)
3. [수행 체크리스트](#3-수행-체크리스트)
4. [수행 기록 요약](#4-수행-기록-요약)
5. [트러블슈팅](#5-트러블슈팅)
6. [검증 방법](#6-검증-방법)
7. [재현 방법](#7-재현-방법)
8. [AI 활용과 내 판단](#8-ai-활용과-내-판단)
9. [이 미션에서 배운 것](#9-이-미션에서-배운-것)

## 1. 제출물

| 파일 | 내용 |
|---|---|
| [docs/checklist.md](docs/checklist.md) | 산출물 1 · 계정과 권한 점검 체크리스트 (항목 / 확인 명령어 / 결과), rwx 권한 대응표, 읽기 전용 파일 삭제 실험 |
| [docs/failure-recovery.md](docs/failure-recovery.md) | 산출물 2 · 읽기·실행·디렉토리 진입 거부 재현과 복구, 같은 오류 메시지의 원인 구분 절차 |
| [docs/bonus.md](docs/bonus.md) | 보너스 · 계정별 접근 범위 표 |

- 명령어와 출력은 모두 내 환경에서 직접 실행한 **텍스트 원문**이다. 프롬프트는 `$`로 줄였다.
- 비밀번호, 키 파일은 저장소에 넣지 않았다.

## 2. 실행 환경

| 항목 | 값 |
|---|---|
| 내 컴퓨터 | Windows 11 + WSL2 Ubuntu, Docker Desktop 4.98.0 (Engine 29.9.2) |
| 실습 서버 | Docker 컨테이너 `linux-lab`, 이미지 `ubuntu:22.04` (amd64) |
| 작업 계정 | `star` (uid 1000, sudo 그룹에 속한 일반 계정) |
| 실습 계정·그룹 | `devuser` (devteam 소속), `guestuser` (소속 없음), 그룹 `devteam` |
| 실습 디렉토리 | `/srv/practice` (star 소유), `/srv/practice/shared` (그룹 devteam) |
| 시간 | 컨테이너 시각은 UTC (한국보다 9시간 느림) |

컨테이너는 이후 주제4 미션에서도 이어 쓰므로, 다음 미션에 필요한 포트 매핑과 네트워크 관리 권한을 **만들 때 한 번에** 지정했다. (이 두 가지는 컨테이너를 만든 뒤에는 바꿀 수 없다.)
```
$ docker run -dit --name linux-lab --hostname lab -p 20022:20022 -p 15034:15034 --cap-add NET_ADMIN ubuntu:22.04
$ docker ps
CONTAINER ID   IMAGE          COMMAND       CREATED          STATUS          PORTS                                                                                              NAMES
897dc3586275   ubuntu:22.04   "/bin/bash"   18 seconds ago   Up 17 seconds   0.0.0.0:15034->15034/tcp, [::]:15034->15034/tcp, 0.0.0.0:20022->20022/tcp, [::]:20022->20022/tcp   linux-lab
$ docker inspect linux-lab --format '{{.HostConfig.CapAdd}}'
[CAP_NET_ADMIN]
```

컨테이너의 첫 계정은 root라서, sudo를 설치하고 sudo를 쓸 수 있는 일반 계정을 만든 뒤 그 계정으로 모든 실습을 했다.
```
# apt install -y sudo procps
# useradd -m -s /bin/bash -G sudo star
# passwd star
# id star
uid=1000(star) gid=1000(star) groups=1000(star),27(sudo)
# su - star
$ whoami
star
$ sudo whoami
root
```

## 3. 수행 체크리스트

미션 요구사항과 내 결과를 하나씩 대조했다.

| 요구사항 | 결과 | 위치 |
|---|---|---|
| 실습 디렉토리 `/srv/practice`를 sudo mkdir로 만들고 sudo chown으로 내 계정 소유로 | ✅ `drwxr-xr-x star star` | checklist ① |
| devuser(그룹 안), guestuser(그룹 밖), 그룹 devteam | ✅ `id`로 소속 확인 | checklist ② |
| 새 계정으로 전환 후 whoami로 확인 | ✅ star → devuser → star | checklist ③ |
| 444 파일 삭제 1차 (그대로) | ✅ 삭제됨 | checklist ⑤ |
| 444 파일 삭제 2차 (상위 디렉토리 w 제거 후), 일반 계정, 결과가 달라진 이유 | ✅ Permission denied, 이유 작성, w 되돌림 | checklist ⑥, 3장 |
| rwx 대응표 (파일·디렉토리 각 1행, 숫자 표기) | ✅ 파일 444 / 디렉토리 555, 6칸 모두 직접 확인 | checklist 2장 |
| 공유 디렉토리 `/srv/practice/shared`, devteam만 읽고 쓰기 | ✅ `drwxrwx--- star devteam` | checklist ⑦ |
| devuser 접근 성공 / guestuser 접근 거부 | ✅ devuser 만들기·목록·읽기 성공, guestuser 4가지 거부 | checklist ⑧ ⑨ |
| 읽기·실행·디렉토리 진입 거부 재현과 복구, /srv/practice 안, 일반 계정 | ✅ 3종 모두 | failure-recovery 1~3 |
| run.sh (계정 이름 출력 2줄), 실행 권한 주고 빼기, 종료 코드 | ✅ 0 / 126 | failure-recovery 1 |
| 같은 오류 메시지의 원인 구분 명령과 절차 | ✅ 점검 절차 7단계 | failure-recovery 마지막 장 |
| 내 계정 프로세스와 sudo 프로세스의 실행 계정 비교 | ✅ star 446 / root 450 | checklist ⑪, 4장 |
| 일반 계정으로 sudo sleep kill → 거부 메시지 | ✅ Operation not permitted | checklist ⑫ |
| 체크리스트 1장, 항목마다 확인 명령 | ✅ 점검 표 13항목 | checklist 1장 |
| (보너스) 계정별 접근 범위 표 | ✅ 6행 | bonus.md |

## 4. 수행 기록 요약

| 단계 | 한 일 | 핵심 결과 |
|---|---|---|
| 실습 디렉토리 | `/srv`(root 소유)에 일반 계정으로 mkdir 시도 → sudo mkdir → chown | 일반 계정은 기타 자리 `r-x`라 디렉토리 w가 없어 거부됨 |
| 계정·그룹 | groupadd, useradd, `usermod -aG devteam devuser`, passwd | devuser만 devteam 소속 |
| 444 삭제 실험 | 1차 그대로 삭제 / 2차 `chmod u-w /srv/practice` 후 삭제 | 1차 삭제됨, 2차 거부 → **삭제는 디렉토리의 w가 결정** |
| 공유 디렉토리 | `sudo chgrp devteam`, `chmod 770` | devuser는 그룹 자리 `rwx`, guestuser는 기타 자리 `---` |
| 거부 3종 | run.sh u-x / readtest.txt u-r / entertest u-x | 모두 `Permission denied`, 원인은 각각 파일 x / 파일 r / 디렉토리 x |
| 프로세스 | `sleep 600 &`, `sudo sleep 600 &`, `ps`, `kill` | 실행 계정 star / root, star는 root 프로세스를 kill 못 함 |
| 보너스 | 3계정 × 2디렉토리 × 목록·만들기·진입 | devuser와 guestuser는 shared에서만 결과가 갈림 |

### 추가로 확인한 것 (요구사항 외)
- **주인은 못 읽고 남은 읽는 파일**: readtest.txt를 `--w-rw-r--`로 바꾸자 소유자 star는 `cat: readtest.txt: Permission denied`, guestuser는 `sudo -u guestuser cat`으로 `secret`을 읽었다. 권한 검사가 "내가 해당하는 첫 자리 하나"에서 끝난다는 증거다. (failure-recovery 2-3)
- **Permission denied가 아닌 거부**: 내가 속하지 않은 그룹으로 `chgrp`, 남의 프로세스 `kill`은 `Operation not permitted`로 나왔다. 접근이 아니라 작업 자체가 허락되지 않은 경우다.
- **기본 권한이 다른 이유**: sudo로 만든 `/srv/practice`는 `755`, star가 만든 `shared`는 처음에 `775`였다. 새로 만들 때 기본으로 빼 두는 권한(umask)이 root와 일반 계정에서 다르기 때문이다.

## 5. 트러블슈팅

| 날짜·단계 | 상황 | 원인 | 해결 | 확인 방법 | 배운 점 |
|---|---|---|---|---|---|
| 12/13 준비 | 일반 계정을 star로 정했는데 예시 이름 labuser로 만듦 | 복사한 명령의 이름을 바꾸지 않음 | `userdel -r labuser` 후 `useradd -m -s /bin/bash -G sudo star` | `id labuser` → `no such user`, `ls /home` → `star` | 복사한 명령은 Enter 전에 바꿀 부분을 확인한다 |
| 12/13 5단계 | `sleep 300`으로 띄웠는데 kill하기 전에 끝나 버림 (`[1]- Done sleep 300`) | 300초가 지남 | `sleep 600`으로 다시 실행 | `ps`에 star·root sleep 두 줄 | 실험할 시간을 넉넉하게 잡는다. 미션 글도 "sleep 300처럼"이라 시간은 바꿔도 된다 |
| 12/13 5단계 | `kill (root sleep의 PID 숫자)`를 그대로 입력 → `syntax error near unexpected token 'root'`, `$?` = 2 | 설명의 자리 표시를 실제 값으로 바꾸지 않음 | `ps`에 나온 번호로 `kill 450` | `Operation not permitted` 출력 | 자리 표시는 실제 값으로 바꾼다. 종료 코드 2 = 문법 오류 |
| 12/16 문서 작성 | `docker exec -it linux-lab bash` → `failed to connect to the docker API ... is the daemon running` | Docker Desktop을 켜지 않아 엔진이 꺼져 있음 | Docker Desktop 실행 → `docker start linux-lab` → `docker exec` | `root@lab:/#` | Docker Desktop을 끄면 컨테이너도 멈춘다. 지워진 게 아니라 멈춘 것이라 `run`이 아니라 `start` |

입력 실수 모음
| 친 것 | 메시지 | 고친 것 |
|---|---|---|
| sudo 비밀번호 틀림 | `Sorry, try again.` (다시 물음) | 다시 입력 |
| su 비밀번호 틀림 | `su: Authentication failure` (바로 끝남) | `su - guestuser` 다시 |
| `mkdir entertest` 두 번 | `mkdir: cannot create directory 'entertest': File exists` | 이미 있어서 난 메시지, 권한 문제 아님 |
| 터미널에서 복사하려고 Ctrl+C | `^C` (입력 줄 취소) | 선택 후 복사 또는 Ctrl+Shift+C |

## 6. 검증 방법

컨테이너에 들어가 아래 명령으로 지금 상태를 다시 확인할 수 있다.
```
$ id devuser; id guestuser                      # devuser만 devteam
$ ls -ld /srv/practice /srv/practice/shared     # star star 755 / star devteam 770
$ sudo -u devuser touch /srv/practice/shared/check.txt   # 성공 (그룹 rwx)
$ sudo -u guestuser ls /srv/practice/shared     # Permission denied (기타 ---)
$ ls -l /srv/practice/readonly.txt              # -r--r--r-- (444 파일이 남아 있음)
```

## 7. 재현 방법

```
# 1) 컨테이너 (내 컴퓨터의 Ubuntu 터미널)
docker run -dit --name linux-lab --hostname lab -p 20022:20022 -p 15034:15034 --cap-add NET_ADMIN ubuntu:22.04
docker exec -it linux-lab bash

# 2) root: sudo와 일반 계정
apt update && apt install -y sudo procps
useradd -m -s /bin/bash -G sudo star && passwd star
su - star

# 3) 실습 디렉토리
sudo mkdir /srv/practice && sudo chown star:star /srv/practice

# 4) 계정과 그룹
sudo groupadd devteam
sudo useradd -m -s /bin/bash devuser
sudo useradd -m -s /bin/bash guestuser
sudo usermod -aG devteam devuser
sudo passwd devuser; sudo passwd guestuser

# 5) 444 삭제 실험 (1차 → 2차 → 되돌리기)
cd /srv/practice
echo "test" > readonly.txt; chmod 444 readonly.txt; rm -f readonly.txt; ls -l readonly.txt
echo "test" > readonly.txt; chmod 444 readonly.txt; chmod u-w /srv/practice; rm -f readonly.txt; ls -l readonly.txt
chmod u+w /srv/practice

# 6) 공유 디렉토리
mkdir /srv/practice/shared
sudo chgrp devteam /srv/practice/shared
chmod 770 /srv/practice/shared

# 7) 거부 3종 (각각 빼기 → 시도 → 원인 확인 → 되돌리기)
chmod u-x run.sh; ./run.sh; echo $?; chmod u+x run.sh
chmod u-r readtest.txt; cat readtest.txt; chmod u+r readtest.txt
mkdir entertest; chmod u-x entertest; cd entertest; chmod u+x entertest

# 8) 프로세스 실행 계정
sleep 600 &
sudo -v; sudo sleep 600 &
ps -eo user:20,pid,comm | grep sleep
kill <root sleep의 PID>       # Operation not permitted
```
- run.sh는 계정 이름을 출력하는 2줄 셸 파일이다 (failure-recovery 1-1).
- 상세 명령과 출력은 docs 문서에 있다.

## 8. 이 미션에서 배운 것

입학연수 때 간단하게 배운 권한에 대해 깊게 배울 수 있어 좋았다. 앞으로 우리가 해야 하는 과정에 이 권한 설정이 얼마나 중요한지, 그리고 어떻게 해야 하는지 여러 실습을 통해 겪어 볼 수 있었다. 특히 아래 세 가지가 기억에 남는다.

1. 읽기 전용(444) 파일도 지워질 수 있었다. 파일을 지울 수 있는지는 파일 권한이 아니라 그 파일이 든 디렉토리의 w가 정한다.
2. 권한은 소유자 → 그룹 → 기타 순서로 보고 내가 해당하는 첫 자리에서 끝난다. 그래서 주인인 내가 못 읽는 파일을 guestuser는 읽을 수 있었다.
3. 같은 Permission denied라도 원인이 다 달라서, 메시지만 보지 않고 whoami, ls -l, ls -ld로 누가, 어떤 대상에, 어느 자리인지 확인해야 한다.