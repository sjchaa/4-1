# 권한 거부 재현과 복구 기록

`Permission denied`는 "권한이 없어서 거부됨"이라는 뜻이다. 이 메시지가 나오는 상황 세 가지를 일부러 만들고, 원인을 찾아 고친 기록이다. 모두 실습용 폴더 `/srv/practice` 안에서 일반 계정으로 했다.

**각 기록의 순서:** 거부 만들기(재현) → 원인 확인 → 고치기(복구)

여기서 `chmod u-r`은 소유자의 읽기 권한을 빼고, `chmod u+r`은 다시 준다는 뜻이다. `r` 자리에 `x`를 쓰면 실행 또는 들어가기 권한이다.

## 한눈에 보기

| 거부 종류 | 만든 방법 | 오류 메시지 원문 | 원인 확인 | 복구 |
|---|---|---|---|---|
| [읽기 거부](#1-읽기-거부) | `chmod u-r secret.txt` | `cat: secret.txt: Permission denied` | `id`, `ls -l secret.txt` | `chmod u+r secret.txt` |
| [실행 거부](#2-실행-거부) | `chmod u-x run.sh` | `bash: ./run.sh: Permission denied` | `ls -l run.sh`, `echo $?` | `chmod u+x run.sh` |
| [디렉토리 진입 거부](#3-디렉토리-진입-거부) | `chmod u-x room` | `bash: cd: room: Permission denied` | `ls -ld room`, `namei -l` | `chmod u+x room` |

## 1. 읽기 거부

파일 내용을 볼 수 없는 상황이다. 봉투에 봉해 둔 문서와 비슷하다. 파일의 읽기 권한 `r`을 빼서 만들었다.

**재현**

```text
[출력 6-1 붙여넣기]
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

**원인 확인**

```text
[출력 6-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ id
uid=1000(sj_ee_6255) gid=1000(sj_ee_6255) groups=1000(sj_ee_6255),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 4 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:36 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l secret.txt
--w-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:36 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -u guestuser cat secret.txt
secret note
```

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- `ls -l`에서 빠진 글자는 어느 자리의 무엇인가요?
- 기타 자리에는 r이 있는데도 소유자인 내가 거부된 이유는 무엇인가요?
-->

[직접 쓰기]
`secret.txt`의 권한이 `--w-r--r--`로, 소유자 자리에 `r`이 없었다. 나는 파일의 소유자라서 소유자 자리만 적용됐고, 기타 자리에 `r`이 있어도 읽을 수 없었다. 소유자도 그룹도 아닌 guestuser는 기타 자리가 적용돼 파일을 읽을 수 있었다.

**복구**

```text
[출력 6-3 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+r secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l secret.txt
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 12 Dec 26 21:36 secret.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat secret.txt
secret note
```

## 2. 실행 거부

프로그램 파일은 있지만 실행할 수 없는 상황이다. `run.sh`는 내 계정 이름을 보여 주는 두 줄짜리 파일이고, 여기서 실행 권한 `x`를 빼서 만들었다. `echo $?`는 바로 앞 명령의 결과 번호로, 0은 성공이고 126은 파일은 찾았지만 실행하지 못했다는 뜻이다.

**실행 권한이 있을 때와 없을 때**

```text
[출력 6-4 붙여넣기]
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

**원인 확인**

```text
[출력 6-5 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 4 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:38 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l run.sh
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255 19 Dec 26 21:38 run.sh
```

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- 종료 코드는 두 번의 실행에서 각각 얼마였나요?
- 파일 내용은 그대로인데 결과가 달라진 이유는 무엇인가요?
-->

[직접 쓰기]  
실행 권한이 있을 때는 계정 이름이 나오고 종료 코드가 0이었다. 권한을 뺀 뒤에는 거부되고 126이 나왔다. 파일 내용은 그대로였고, 달라진 것은 소유자 자리의 `x`가 없어진 것뿐이었다.

**복구**

```text
[출력 6-6 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+x run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l run.sh
-rwxr--r-- 1 sj_ee_6255 sj_ee_6255 19 Dec 26 21:38 run.sh
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ./run.sh
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
0
```

## 3. 디렉토리 진입 거부

폴더 안으로 들어갈 수 없는 상황이다. 방문이 잠기면 안에 있는 물건에도 손이 닿지 않는 것과 비슷하다. 폴더의 들어가기 권한 `x`를 빼서 만들었다. `namei -l`은 파일까지 가는 길을 한 칸씩 나눠 권한을 보여 준다.

**재현**

```text
[출력 6-7 붙여넣기]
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

**원인 확인**

```text
[출력 6-8 붙여넣기]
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

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- `inside.txt` 자체의 권한에는 문제가 있었나요?
- 경로의 어느 칸에서 막혔나요?
-->

[직접 쓰기]  
`inside.txt`의 권한은 `-rw-r--r--`로 읽을 수 있는 상태였다. `namei -l`로 경로를 확인하니 `room`의 권한이 `drw-r-xr-x`로, 소유자 자리에 `x`가 없었다. 파일이 아니라 파일로 가는 길인 `room` 디렉토리에서 막힌 것이다.

**복구**

```text
[출력 6-9 붙여넣기]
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

`cat secret.txt`와 `cat room/inside.txt`는 똑같이 `Permission denied`로 끝나지만 고쳐야 할 대상이 다르다. 열이 난다고 병이 모두 같지 않듯, 메시지만 보고는 원인을 알 수 없어 확인 명령어로 구분했다.

```text
[출력 6-10 붙여넣기]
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

| 순서 | 확인할 것 | 명령어 | 판단 |
|---|---|---|---|
| 1 | 누가 실행하나 | `id` | 내 계정과 그룹을 확인한다 |
| 2 | 가는 길이 막혔나 | `namei -l <전체 경로>` | 위쪽 디렉토리에 x가 없으면 진입 문제다 |
| 3 | 파일 권한이 부족한가 | `ls -l <파일>` | 읽기는 r, 직접 실행은 x가 있어야 한다 |
| 4 | 어느 자리를 봐야 하나 | `id`와 `ls -l` 비교 | 소유자, 그룹, 기타 중 처음 맞는 한 자리만 적용된다 |
| 5 | 고쳐졌나 | `chmod` 후 같은 명령 재실행 | 빠진 권한만 되돌리고 다시 확인한다 |

### 내가 원인을 구분한 근거

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- 두 `cat` 가운데 파일 권한이 원인인 것과 디렉토리 권한이 원인인 것은 각각 무엇인가요?
- 어떤 명령어의 어느 글자를 보고 구분했나요?
-->

[직접 쓰기]  
- **`cat secret.txt`:** `ls -l secret.txt`에서 파일의 소유자 자리에 `r`이 없었다. 파일 권한이 원인이므로 파일에 `r`을 되돌렸다.
- **`cat room/inside.txt`:** `ls -ld room`에서 디렉토리의 소유자 자리에 `x`가 없었다. 디렉토리 권한이 원인이므로 `room`에 `x`를 되돌렸다.

메시지는 둘 다 `Permission denied`였지만, 파일과 상위 디렉토리의 권한을 각각 확인해 원인을 구분했다.

