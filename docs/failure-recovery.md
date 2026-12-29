# 권한 거부 재현과 복구 기록

`Permission denied`는 "권한이 없어서 안 돼요"라는 메시지입니다. 이 메시지가 나오는 상황 세 가지를 일부러 만들고, 이유를 찾아 다시 고쳤습니다. 모두 `/srv/practice` 안에서 했고, 관리자가 아닌 내 계정으로 막혀 봤습니다.


**기록 순서:** 일부러 막기(재현) → 이유 찾기(원인 확인) → 다시 고치기(복구)

**명령어 읽는 법:** `chmod`는 권한을 바꾸는 명령어입니다.

| 명령어 | 뜻 |
|---|---|
| `chmod u-r` | 소유자(주인)의 읽기 권한을 끕니다 |
| `chmod u+r` | 소유자(주인)의 읽기 권한을 켭니다 |
| `chmod u-x` | 소유자(주인)의 실행(들어가기) 권한을 끕니다 |
| `chmod u+x` | 소유자(주인)의 실행(들어가기) 권한을 켭니다 |

## 한눈에 보기

| 무엇이 막혔나 | 막은 방법 | 나온 오류 메시지 | 이유를 찾은 명령어 | 고친 명령어 |
|---|---|---|---|---|
| [읽기 거부](#1-읽기-거부) | `chmod u-r secret.txt` | `cat: secret.txt: Permission denied` | `id`, `ls -l secret.txt` | `chmod u+r secret.txt` |
| [실행 거부](#2-실행-거부) | `chmod u-x run.sh` | `bash: ./run.sh: Permission denied` | `ls -l run.sh`, `echo $?` | `chmod u+x run.sh` |
| [디렉토리 진입 거부](#3-디렉토리-진입-거부) | `chmod u-x room` | `bash: cd: room: Permission denied` | `ls -ld room`, `namei -l` | `chmod u+x room` |


## 1. 읽기 거부

파일 내용을 볼 수 없는 상황입니다. 파일의 읽기 권한 `r`을 꺼서 만들었습니다.

**일부러 막기 (재현)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ whoami
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "secret note" > secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 644 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
secret note
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-r secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
cat: secret.txt: Permission denied
```

**이유 찾기 (원인 확인)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ id
uid=1000(sj_ee_6255) gid=1000(sj_ee_6255) groups=1000(sj_ee_6255),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 4 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:36 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l secret.txt
--w-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:36 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -u guestuser cat secret.txt
secret note
```

**이유:** `secret.txt`의 권한은 `--w-r--r--`였습니다. 소유자 자리에 `r`이 없습니다.

- **나:** 파일의 주인이라서 소유자 자리만 적용됩니다. 기타 자리에 `r`이 있어도 읽을 수 없었습니다.
- **guestuser:** 주인도 아니고 그룹에도 없어서 기타 자리가 적용됩니다. 거기에는 `r`이 있어서 읽을 수 있었습니다.

**다시 고치기 (복구)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+r secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l secret.txt
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:36 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
secret note
```

## 2. 실행 거부

파일은 있지만 실행할 수 없는 상황입니다. 파일의 실행 권한 `x`를 꺼서 만들었습니다.

- `run.sh`는 실행하면 내 계정 이름을 보여 주는 파일입니다.
- `echo $?`는 바로 앞 명령이 잘 됐는지 번호로 알려 줍니다. **0**은 성공이고, **126**은 파일은 찾았지만 실행하지 못했다는 뜻입니다.

**실행 권한이 있을 때와 없을 때**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ printf '#!/bin/bash\nwhoami\n' > run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 644 run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat run.sh
#!/bin/bash
whoami
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+x run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ./run.sh
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
0
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-x run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ./run.sh
bash: ./run.sh: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
126
```

**이유 찾기 (원인 확인)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 4 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:38 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l run.sh
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 19 Dec 26 21:38 run.sh
```

**이유:** 파일 내용은 그대로였고, 소유자 자리의 `x`만 없어졌습니다.

- **`x`가 있을 때:** 계정 이름이 나오고 번호는 0이었습니다.
- **`x`가 없을 때:** 막혔고 번호는 126이었습니다.

**다시 고치기 (복구)**


```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+x run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l run.sh
-rwxr--r-- 1 sj_ee_6255 sj_ee_6255 19 Dec 26 21:38 run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ./run.sh
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
0
```

## 3. 디렉토리 진입 거부

디렉토리 안으로 들어갈 수 없는 상황입니다. 디렉토리의 들어가기 권한 `x`를 꺼서 만들었습니다.

`namei -l`은 파일까지 가는 길에 있는 디렉토리의 권한을 하나씩 보여 주는 명령어입니다.

**일부러 막기 (재현)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ mkdir room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "inside room" > room/inside.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 644 room/inside.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 755 room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat room/inside.txt
inside room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-x room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd room
bash: cd: room: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat room/inside.txt
cat: room/inside.txt: Permission denied
```

**이유 찾기 (원인 확인)**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld room
drw-r-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:39 room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ namei -l /srv/practice/room/inside.txt
f: /srv/practice/room/inside.txt
drwxr-xr-x root       root       /
drwxr-xr-x root       root       srv
drwxr-xr-x sj_ee_6255 sj_ee_6255 practice
drw-r-xr-x sj_ee_6255 sj_ee_6255 room
                                 inside.txt - Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo ls -l room/inside.txt
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:39 room/inside.txt
```


**이유:** 파일이 아니라 디렉토리에서 막혔습니다.

- **파일 `inside.txt`:** 권한이 `-rw-r--r--`라서 읽을 수 있는 상태였습니다.
- **디렉토리 `room`:** 권한이 `drw-r-xr-x`였습니다. 소유자 자리에 `x`가 없어서 들어갈 수 없었습니다.


**다시 고치기 (복구)**

**복구**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+x room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld room
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:39 room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd room
sj_ee_6255@GNIA-C202-K06:/srv/practice/room$ pwd
/srv/practice/room
sj_ee_6255@GNIA-C202-K06:/srv/practice/room$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat room/inside.txt
inside room
```

## 4. 같은 메시지, 다른 원인

`secret.txt`와 `room/inside.txt`를 열었더니 둘 다 `Permission denied`가 나왔습니다. 메시지만 봐서는 이유를 알 수 없어서, 파일과 디렉토리의 권한을 각각 확인했습니다.


```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-r secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-x room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
cat: secret.txt: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat room/inside.txt
cat: room/inside.txt: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l secret.txt
--w-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:36 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld room
drw-r-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:39 room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+r secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+x room
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l room/inside.txt
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:39 room/inside.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
secret note
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat room/inside.txt
inside room
```

### 점검 절차

| 순서 | 나에게 묻기 | 명령어 | 무엇을 보나 |
|---|---|---|---|
| 1 | 나는 누구인가? | `id` | 내 계정과 그룹 |
| 2 | 디렉토리에 들어갈 수 있나? | `namei -l <파일의 전체 경로>` | 가는 길의 디렉토리에 `x`가 있는지 |
| 3 | 파일을 읽거나 실행할 수 있나? | `ls -l <파일>` | 읽기는 `r`, 실행은 `x`가 있는지 |
| 4 | 나는 어느 자리인가? | `id`와 `ls -l`을 비교 | 소유자, 그룹, 기타 중 처음 맞는 한 자리 |
| 5 | 고쳐졌나? | `chmod`로 없는 권한만 켜고, 같은 명령 다시 실행 | 이제 되는지 |

### 내가 원인을 구분한 근거

| 열려던 파일 | 확인한 명령어 | 없던 권한 | 고친 방법 |
|---|---|---|---|
| `secret.txt` | `ls -l secret.txt` | **파일**의 소유자 자리에 `r` | `chmod u+r secret.txt` |
| `room/inside.txt` | `ls -ld room` | **디렉토리** `room`의 소유자 자리에 `x` | `chmod u+x room` |

메시지는 같았지만, 하나는 파일의 권한이 문제였고 하나는 디렉토리의 권한이 문제였습니다.
