# 권한 관련 실패 3종의 재현과 복구 기록

> 산출물 2 · 주제4 미션1 「아무나 내 문서를 삭제하지 못하게 하기」
> 점검 환경: Docker 컨테이너 `linux-lab` (ubuntu:22.04), 대상은 모두 `/srv/practice` 안, 세 시도 모두 일반 계정 `star`로 수행
> 모든 출력은 내 환경에서 직접 실행한 원문이다. 프롬프트는 `$`로 줄였고, 컨테이너 시각은 UTC다.

## 한눈에 보기

| 거부 | 대상 | 재현 방법 | 오류 메시지 원문 | 원인 | 복구 명령 |
|---|---|---|---|---|---|
| 실행 거부 | 파일 `/srv/practice/run.sh` | `chmod u-x run.sh` | `-bash: ./run.sh: Permission denied` (종료 코드 126) | 소유자 자리에 파일 x(실행) 없음 | `chmod u+x run.sh` |
| 읽기 거부 | 파일 `/srv/practice/readtest.txt` | `chmod u-r readtest.txt` | `cat: readtest.txt: Permission denied` | 소유자 자리에 파일 r(내용 읽기) 없음 | `chmod u+r readtest.txt` |
| 디렉토리 진입 거부 | 디렉토리 `/srv/practice/entertest` | `chmod u-x entertest` | `-bash: cd: entertest: Permission denied` | 소유자 자리에 디렉토리 x(진입) 없음 | `chmod u+x entertest` |

세 거부 모두 같은 문구 `Permission denied`로 나왔지만 원인은 서로 다르다. 그래서 아래 [점검 절차](#같은-오류-메시지의-원인을-구분한-방법)로 원인을 구분했다.

---

## 1. 실행 거부

### 1-1. 실행 파일 준비
자기 계정 이름을 출력하는 2줄짜리 셸 파일을 만들었다.
```
$ echo '#!/bin/bash' > /srv/practice/run.sh
$ echo 'whoami' >> /srv/practice/run.sh
$ cat /srv/practice/run.sh
#!/bin/bash
whoami
$ ls -l /srv/practice/run.sh
-rw-rw-r-- 1 star star 19 Dec 13 03:47 /srv/practice/run.sh
```

### 1-2. 실행 권한을 주고 실행 (정상)
```
$ chmod u+x run.sh
$ ls -l run.sh
-rwxrw-r-- 1 star star 19 Dec 13 03:47 run.sh
$ ./run.sh
star
$ echo $?
0
```

### 1-3. 실행 권한을 빼고 실행 (재현)
```
$ chmod u-x run.sh
$ ls -l run.sh
-rw-rw-r-- 1 star star 19 Dec 13 03:47 run.sh
$ ./run.sh
-bash: ./run.sh: Permission denied
$ echo $?
126
```
- 종료 코드는 실행 **직후** `echo $?`로 확인했다. 126 = 파일은 찾았지만 실행할 수 없음

### 1-4. 원인 확인
```
$ whoami
star
$ ls -l run.sh
-rw-rw-r-- 1 star star 19 Dec 13 03:47 run.sh
```
- star는 run.sh의 소유자라 **소유자 자리 `rw-`**가 적용된다. 그 자리에 **파일 x(실행)**가 없어서 거부됐다.

### 1-5. 복구와 재확인
```
$ chmod u+x run.sh
$ ./run.sh
star
$ echo $?
0
```

---

## 2. 읽기 거부

### 2-1. 재현
```
$ echo "secret" > readtest.txt
$ ls -l readtest.txt
-rw-rw-r-- 1 star star 7 Dec 13 03:51 readtest.txt
$ chmod u-r readtest.txt
$ ls -l readtest.txt
--w-rw-r-- 1 star star 7 Dec 13 03:51 readtest.txt
$ cat readtest.txt
cat: readtest.txt: Permission denied
```

### 2-2. 원인 확인
```
$ whoami
star
$ ls -l readtest.txt
--w-rw-r-- 1 star star 7 Dec 13 03:51 readtest.txt
```
- star는 readtest.txt의 소유자라 **소유자 자리 `-w-`**가 적용된다. 그 자리에 **파일 r(내용 읽기)**가 없어서 거부됐다.
- 그룹 자리(`rw-`)와 기타 자리(`r--`)에는 r이 있지만, 권한 검사는 소유자 → 그룹 → 기타 순서로 **내가 해당하는 첫 자리 하나**에서 끝나므로 상관없다.

### 2-3. 추가 확인 (요구사항 외)
같은 파일을 다른 계정으로 읽어 보았다.
```
$ sudo -u guestuser cat /srv/practice/readtest.txt
secret
```
- guestuser는 소유자도 아니고 star 그룹도 아니라 **기타 자리 `r--`**가 적용되어 읽을 수 있었다. (`sudo -u guestuser`는 root가 아니라 guestuser의 권한으로 실행된다.)
- 소유자 star는 못 읽고 guestuser는 읽는 결과로, 거부의 원인이 파일 자체가 아니라 **star에게 적용된 소유자 자리**라는 것을 확인했다.

### 2-4. 복구와 재확인
```
$ chmod u+r readtest.txt
$ ls -l readtest.txt
-rw-rw-r-- 1 star star 7 Dec 13 03:51 readtest.txt
$ cat readtest.txt
secret
```

---

## 3. 디렉토리 진입 거부

### 3-1. 재현
```
$ mkdir entertest
$ ls -ld entertest
drwxrwxr-x 2 star star 4096 Dec 13 03:56 entertest
$ chmod u-x entertest
$ ls -ld entertest
drw-rwxr-x 2 star star 4096 Dec 13 03:56 entertest
$ cd entertest
-bash: cd: entertest: Permission denied
```

### 3-2. 원인 확인
```
$ whoami
star
$ ls -ld entertest
drw-rwxr-x 2 star star 4096 Dec 13 03:56 entertest
```
- 대상이 디렉토리라서 `ls -l`이 아니라 `ls -ld`로 디렉토리 **자신**의 권한을 봤다.
- star는 entertest의 소유자라 **소유자 자리 `rw-`**가 적용된다. 그 자리에 **디렉토리 x(진입)**가 없어서 거부됐다.

### 3-3. 복구와 재확인
```
$ chmod u+x entertest
$ cd entertest
$ pwd
/srv/practice/entertest
$ cd ..
```

---

## 같은 오류 메시지의 원인을 구분한 방법

### 같은 `Permission denied`, 다른 원인
| 메시지 | 대상 | 확인 명령 | 없는 권한 |
|---|---|---|---|
| `-bash: ./run.sh: Permission denied` | 파일 | `ls -l run.sh` | 파일 x (실행) |
| `cat: readtest.txt: Permission denied` | 파일 | `ls -l readtest.txt` | 파일 r (내용 읽기) |
| `-bash: cd: entertest: Permission denied` | 디렉토리 | `ls -ld entertest` | 디렉토리 x (진입) |
| `cat: /srv/practice/shared/memo.txt: Permission denied` (guestuser, 체크리스트 ⑨) | 파일은 기타 r 있음 | `ls -ld /srv/practice/shared` | **상위 디렉토리** x (진입) |

- 메시지 앞부분(`-bash:`, `cat:`, `-bash: cd:`)으로 **어떤 동작**이 막혔는지는 알 수 있지만, **왜** 막혔는지는 메시지만으로 알 수 없다.

### 점검 절차
1. `whoami` — 지금 명령을 실행하는 계정이 누구인가
2. `id` — 그 계정이 어느 그룹에 속하나 (그룹 자리가 적용될지 판단할 때)
3. 대상이 파일이면 `ls -l 파일`, 디렉토리면 `ls -ld 디렉토리` — 소유자, 그룹, 권한 확인
4. 소유자 → 그룹 → 기타 순서로 내가 **어느 자리**에 해당하는지 판단 (처음 맞는 자리 하나에서 끝남)
5. 그 자리에 동작에 필요한 권한이 있는지 확인: 파일 읽기 = 파일 r, 파일 실행 = 파일 x, 디렉토리 진입 = 디렉토리 x, 디렉토리 안에 만들기·지우기 = 디렉토리 w
6. 파일 권한에 문제가 없으면 **상위 디렉토리**의 x(진입)를 확인
7. (필요하면) 다른 계정으로 같은 동작을 해 보고 결과를 비교

**내가 정리한 한 줄**

같은 Permission denied라도 메시지만 보면 원인을 알 수 없어서, whoami로 지금 누구인지 보고, ls -l(디렉토리는 ls -ld)로 대상의 권한을 본 뒤, 내가 소유자·그룹·기타 중 어느 자리에 해당하는지 판단해서 원인을 찾았다.

---

## 참고: Permission denied가 아닌 거부 메시지
실습 중 다른 문구의 거부도 만났다. 접근이 아니라 **작업 자체**가 허락되지 않을 때 나온다.
```
$ chgrp devteam /srv/practice/shared
chgrp: changing group of '/srv/practice/shared': Operation not permitted
$ kill 450
-bash: kill: (450) - Operation not permitted
```
- chgrp: 소유자여도 자기가 속하지 않은 그룹(devteam)으로는 바꿀 수 없음
- kill: 일반 계정은 다른 계정(root)이 실행한 프로세스를 멈출 수 없음