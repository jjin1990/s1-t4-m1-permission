# 보너스 · 계정별 접근 범위

> 주제4 미션1 「아무나 내 문서를 삭제하지 못하게 하기」 보너스 과제
> 요구사항 1과 3에서 만든 계정(star, devuser, guestuser)과 디렉토리(`/srv/practice`, `/srv/practice/shared`)를 그대로 사용했다.
> 모든 출력은 내 환경에서 직접 실행한 원문이다. 프롬프트는 `$`로 줄였다.

## 1. 계정별 접근 범위 표

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정(star) | /srv/practice | 됨 | 됨 | 됨 |
| 자기 계정(star) | /srv/practice/shared | 됨 | 됨 | 됨 |
| devuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_devuser.txt': Permission denied` | 됨 |
| devuser | /srv/practice/shared | 됨 | 됨 | 됨 |
| guestuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_guestuser.txt': Permission denied` | 됨 |
| guestuser | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/bonus_guestuser.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |

- 목록 읽기 = `ls 디렉토리` (디렉토리 r), 파일 만들기 = `touch 디렉토리/파일` (디렉토리 w), 진입 = `cd 디렉토리 && pwd` (디렉토리 x)

## 2. 왜 이렇게 나왔나

두 디렉토리의 권한
```
drwxr-xr-x  star star     /srv/practice          (755)
drwxrwx---  star devteam  /srv/practice/shared   (770)
```

권한은 소유자 → 그룹 → 기타 순서로 검사하고, 내가 해당하는 첫 자리 하나에서 결정된다.

| 계정 | /srv/practice에서 적용되는 자리 | /srv/practice/shared에서 적용되는 자리 |
|---|---|---|
| star | 소유자 `rwx` | 소유자 `rwx` |
| devuser | 기타 `r-x` (star도 아니고 star 그룹도 아님) | 그룹 `rwx` (devteam 소속) |
| guestuser | 기타 `r-x` | 기타 `---` |

**표에서 알게 된 것**

devuser와 guestuser는 /srv/practice에서는 둘 다 기타 자리가 적용돼서 결과가 같았지만, shared에서는 devuser만 그룹 자리가 적용돼서 결과가 갈렸다. 두 계정의 차이를 만든 것은 devteam 소속 하나였다.

## 3. 출력 원문

### 자기 계정(star)
```
$ whoami
star
$ ls /srv/practice
entertest  readonly.txt  readtest.txt  run.sh  shared
$ touch /srv/practice/bonus_star.txt
$ cd /srv/practice && pwd
/srv/practice
$ ls /srv/practice/shared
memo.txt
$ touch /srv/practice/shared/bonus_star.txt
$ cd /srv/practice/shared && pwd
/srv/practice/shared
```

### devuser
```
$ su - devuser
Password:
$ whoami
devuser
$ ls /srv/practice
bonus_star.txt  entertest  readonly.txt  readtest.txt  run.sh  shared
$ touch /srv/practice/bonus_devuser.txt
touch: cannot touch '/srv/practice/bonus_devuser.txt': Permission denied
$ cd /srv/practice && pwd
/srv/practice
$ ls /srv/practice/shared
bonus_star.txt  memo.txt
$ touch /srv/practice/shared/bonus_devuser.txt
$ cd /srv/practice/shared && pwd
/srv/practice/shared
$ exit
logout
```

### guestuser
```
$ su - guestuser
Password:
$ whoami
guestuser
$ ls /srv/practice
bonus_star.txt  entertest  readonly.txt  readtest.txt  run.sh  shared
$ touch /srv/practice/bonus_guestuser.txt
touch: cannot touch '/srv/practice/bonus_guestuser.txt': Permission denied
$ cd /srv/practice && pwd
/srv/practice
$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
$ touch /srv/practice/shared/bonus_guestuser.txt
touch: cannot touch '/srv/practice/shared/bonus_guestuser.txt': Permission denied
$ cd /srv/practice/shared && pwd
-bash: cd: /srv/practice/shared: Permission denied
$ exit
logout
```