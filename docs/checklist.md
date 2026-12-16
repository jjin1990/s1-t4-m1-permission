# 계정과 권한 점검 체크리스트

> 산출물 1 · 주제4 미션1 「아무나 내 문서를 삭제하지 못하게 하기」
> 점검 환경: Docker 컨테이너 `linux-lab` (ubuntu:22.04), 작업 계정 `star` (sudo 가능한 일반 계정)
> 모든 출력은 내 환경에서 직접 실행한 원문이다. 프롬프트는 `$`로 줄였고, 컨테이너 시각은 UTC다.

## 1. 점검 표

| # | 항목 | 확인 명령어 | 결과 |
|---|---|---|---|
| 1 | 실습 디렉토리 준비 | `ls -ld /srv` <br> `sudo mkdir /srv/practice` <br> `sudo chown star:star /srv/practice` <br> `ls -ld /srv/practice` | `/srv`는 `root root`라 star의 `mkdir`은 거부 → sudo로 만들고 소유자를 star로 변경: `drwxr-xr-x 2 star star ... /srv/practice` |
| 2 | 사용자 2개와 그룹 1개 생성, 그룹 소속 | `id devuser` <br> `id guestuser` | devuser: `groups=1002(devuser),1001(devteam)` <br> guestuser: `groups=1003(guestuser)` → devuser만 devteam 소속 |
| 3 | 계정 전환 후 실행 주체 | `whoami` → `su - devuser` → `whoami` → `exit` → `whoami` | `star` → `devuser` → `star` |
| 4 | 파일과 디렉토리의 rwx 권한 대응 | 아래 [2. rwx 권한 대응표](#2-rwx-권한-대응표) | 파일 1행, 디렉토리 1행으로 정리 |
| 5 | 읽기 전용 파일(444) 삭제 1차 | `chmod 444 readonly.txt` <br> `rm -f readonly.txt` <br> `ls -l readonly.txt` | 삭제됨: `ls: cannot access 'readonly.txt': No such file or directory` |
| 6 | 읽기 전용 파일(444) 삭제 2차 | `chmod u-w /srv/practice` <br> `rm -f readonly.txt` <br> `ls -l readonly.txt` | 거부: `rm: cannot remove 'readonly.txt': Permission denied`, 파일 남음 |
| 7 | 두 시도가 달랐던 이유 | `ls -ld /srv/practice` (1차·2차 비교) | 아래 [3. 읽기 전용 파일 삭제 실험](#3-읽기-전용-파일-삭제-실험) |
| 8 | 공유 디렉토리 설정 | `sudo chgrp devteam /srv/practice/shared` <br> `chmod 770 /srv/practice/shared` <br> `ls -ld /srv/practice/shared` | `drwxrwx--- 2 star devteam ... /srv/practice/shared` |
| 9 | 그룹 소속 계정(devuser) 접근 | `su - devuser` 후 `echo ... > shared/memo.txt`, `ls -l`, `cat` | 만들기·목록·읽기 모두 성공 |
| 10 | 그룹 밖 계정(guestuser) 접근 | `su - guestuser` 후 `ls`, `touch`, `cat`, `cd` | 네 가지 모두 `Permission denied` |
| 11 | 거부 뒤 실제로 안 만들어졌는지 | `sudo -u devuser ls -l /srv/practice/shared` | `memo.txt`만 있음, guestuser의 `memo2.txt` 없음 |
| 12 | 프로세스 실행 계정 | `sleep 600 &` <br> `sudo sleep 600 &` <br> `ps -eo user:20,pid,comm \| grep sleep` | `star 446 sleep` / `root 450 sleep` |
| 13 | 일반 계정으로 root 프로세스 종료 | `kill 450` | `-bash: kill: (450) - Operation not permitted` |

## 2. rwx 권한 대응표

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat readtest.txt`) | 내용 고치기 (444 파일에 `echo "add" >>` → 거부) | 프로그램으로 실행 (`./run.sh`) | 444 (`r--r--r--`) |
| 디렉토리 | 안의 이름 목록 보기 (`ls`) | 안에 파일 만들기·지우기 (`touch`, `rm`) | 안으로 진입 (`cd`), 안의 파일에 접근 | 555 (`r-xr-xr-x`) |

- 파일 444 = 소유자·그룹·기타 모두 읽기만. 디렉토리 555 = 2차 삭제 시도 때 `/srv/practice`에서 w만 뺀 상태

## 3. 읽기 전용 파일 삭제 실험

| 시도 | 결과 |
|---|---|
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 삭제됨. `ls -l readonly.txt` → `ls: cannot access 'readonly.txt': No such file or directory` |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | `rm: cannot remove 'readonly.txt': Permission denied`. `ls -l readonly.txt` → `-r--r--r-- 1 star star 5 ... readonly.txt` (파일 남음) |

| | 파일 권한 | 디렉토리 `/srv/practice` 권한 (star는 소유자) | 결과 |
|---|---|---|---|
| 1차 | `-r--r--r--` (444) | `drwxr-xr-x` (755) → 소유자 자리에 w 있음 | 삭제됨 |
| 2차 | `-r--r--r--` (444) | `dr-xr-xr-x` (555) → 소유자 자리에 w 없음 | 거부 |

**결과가 달랐던 이유**

1차와 2차 모두 파일 권한은 444로 같았다. 다른 점은 디렉토리 /srv/practice의 소유자 자리 w 유무 하나였다. 그래서 파일 삭제는 파일 권한이 아니라 디렉토리의 w 권한이 결정한다.

- 두 시도 모두 일반 계정 star로 수행했다. root는 디렉토리에 w가 없어도 삭제할 수 있어서 결과가 같아지기 때문이다.
- 2차 시도 뒤 `chmod u+w /srv/practice`로 디렉토리 w를 되돌렸다 (`drwxr-xr-x`).

## 4. 프로세스 실행 계정의 차이

| 실행 방법 | 실행 계정 | star가 `kill` 할 수 있나 |
|---|---|---|
| `sleep 600 &` | star | 됨 (`kill 446`) |
| `sudo sleep 600 &` | root | 거부 (`Operation not permitted`), `sudo kill 450`으로만 정리 |

**차이**

내 계정으로 실행한 sleep의 주인은 star이고, sudo로 실행한 sleep의 주인은 root였다. star는 자기 sleep만 멈출 수 있었고 root의 sleep은 Operation not permitted로 거부됐다. 그래서 프로세스가 어떤 계정으로 실행됐는지 확인해야 그 프로세스가 무엇을 할 수 있는지 알 수 있다.

## 5. 출력 원문

### ① 실습 디렉토리 준비
```
$ ls -ld /srv
drwxr-xr-x 2 root root 4096 Nov 14 14:04 /srv
$ mkdir /srv/practice
mkdir: cannot create directory '/srv/practice': Permission denied
$ sudo mkdir /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 root root 4096 Dec 13 00:51 /srv/practice
$ sudo chown star:star /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 star star 4096 Dec 13 00:51 /srv/practice
```

### ② 사용자 2개, 그룹 1개, 그룹 소속
```
$ sudo groupadd devteam
$ sudo useradd -m -s /bin/bash devuser
$ sudo useradd -m -s /bin/bash guestuser
$ sudo usermod -aG devteam devuser
$ sudo passwd devuser
passwd: password updated successfully
$ sudo passwd guestuser
passwd: password updated successfully
$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
```

### ③ 계정 전환 후 실행 주체
```
$ whoami
star
$ su - devuser
Password:
$ whoami
devuser
$ exit
logout
$ whoami
star
```

### ④ rwx 대응표에 쓴 확인 (파일 r·w·x, 디렉토리 r·w·x)
```
$ cat readtest.txt
secret
$ ls -l readonly.txt
-r--r--r-- 1 star star 5 Dec 13 03:03 readonly.txt
$ echo "add" >> readonly.txt
-bash: readonly.txt: Permission denied
$ cat readonly.txt
test
$ ./run.sh
star
$ ls /srv/practice/shared
memo.txt
$ touch /srv/practice/shared/bonus_star.txt
$ cd /srv/practice/shared && pwd
/srv/practice/shared
```

### ⑤ 읽기 전용 파일 삭제 1차
```
$ cd /srv/practice
$ echo "test" > readonly.txt
$ chmod 444 readonly.txt
$ ls -l readonly.txt
-r--r--r-- 1 star star 5 Dec 13 02:52 readonly.txt
$ ls -ld /srv/practice
drwxr-xr-x 2 star star 4096 Dec 13 02:52 /srv/practice
$ rm -f readonly.txt
$ ls -l readonly.txt
ls: cannot access 'readonly.txt': No such file or directory
```

### ⑥ 읽기 전용 파일 삭제 2차와 되돌리기
```
$ echo "test" > readonly.txt
$ chmod 444 readonly.txt
$ ls -l readonly.txt
-r--r--r-- 1 star star 5 Dec 13 03:03 readonly.txt
$ chmod u-w /srv/practice
$ ls -ld /srv/practice
dr-xr-xr-x 2 star star 4096 Dec 13 03:03 /srv/practice
$ rm -f readonly.txt
rm: cannot remove 'readonly.txt': Permission denied
$ ls -l readonly.txt
-r--r--r-- 1 star star 5 Dec 13 03:03 readonly.txt
$ chmod u+w /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 star star 4096 Dec 13 03:03 /srv/practice
```

### ⑦ 공유 디렉토리 설정
```
$ mkdir /srv/practice/shared
$ ls -ld /srv/practice/shared
drwxrwxr-x 2 star star 4096 Dec 13 03:22 /srv/practice/shared
$ chgrp devteam /srv/practice/shared
chgrp: changing group of '/srv/practice/shared': Operation not permitted
$ sudo chgrp devteam /srv/practice/shared
$ chmod 770 /srv/practice/shared
$ ls -ld /srv/practice/shared
drwxrwx--- 2 star devteam 4096 Dec 13 03:22 /srv/practice/shared
```

### ⑧ 그룹 소속 계정(devuser) 접근 — 성공
```
$ su - devuser
Password:
$ whoami
devuser
$ echo "hello from devuser" > /srv/practice/shared/memo.txt
$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devuser 19 Dec 13 03:37 memo.txt
$ cat /srv/practice/shared/memo.txt
hello from devuser
$ exit
logout
```

### ⑨ 그룹 밖 계정(guestuser) 접근 — 거부
```
$ su - guestuser
Password:
$ whoami
guestuser
$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
$ touch /srv/practice/shared/memo2.txt
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
$ cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied
$ cd /srv/practice/shared
-bash: cd: /srv/practice/shared: Permission denied
$ exit
logout
```

### ⑩ 거부 뒤 실제로 안 만들어졌는지 (그룹 안 계정으로 확인)
```
$ whoami
star
$ sudo -u devuser ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devuser 19 Dec 13 03:37 memo.txt
```

### ⑪ 프로세스 실행 계정
```
$ whoami
star
$ sleep 600 &
[1] 446
$ sudo -v
$ sudo sleep 600 &
[2] 448
$ ps -eo user:20,pid,comm | grep sleep
star                     446 sleep
root                     450 sleep
```

### ⑫ 일반 계정으로 root 프로세스 종료 시도와 정리
```
$ kill 450
-bash: kill: (450) - Operation not permitted
$ echo $?
1
$ ps -eo user:20,pid,comm | grep sleep
star                     446 sleep
root                     450 sleep
$ kill 446
$ sudo kill 450
[1]-  Terminated              sleep 600
[2]+  Terminated              sudo sleep 600
$ ps -eo user:20,pid,comm | grep sleep
$
```