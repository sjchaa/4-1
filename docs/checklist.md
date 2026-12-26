# 계정과 권한 점검 체크리스트

여러 사람이 함께 쓰는 서버에서 **누가 무엇을 할 수 있는지** 직접 확인한 기록이다. 실습용 폴더 `/srv/practice`를 만들고, 계정을 바꿔 가며 되는 일과 막히는 일을 비교했다.

**읽는 순서:** 점검표에서 결과를 한눈에 보고, 궁금한 행의 "근거"를 누르면 실제 실행 화면으로 간다.

- **실습 환경:** [직접 쓰기] Ubuntu 22.04.5 LTS
- **점검한 날짜:** [2026.12.26]

## 점검표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 1. 실습 디렉토리의 소유자가 자기 계정이다 | `ls -ld /srv/practice` | 소유자는 `sj_ee_6255`, 권한은 755 [근거](#1-실습-디렉토리) |
| 2. devuser는 devteam 소속이다 | `id devuser` | devuser의 groups에 devteam이 있음 [근거](#2-사용자와-그룹) |
| 3. guestuser는 devteam 소속이 아니다 | `id guestuser` | guestuser의 groups에 devteam이 없음 [근거](#2-사용자와-그룹) |
| 4. 새 계정으로 전환된다 | `su - devuser`, `su - guestuser`, `whoami` | `whoami` 결과가 devuser, guestuser로 바뀜 [근거](#2-사용자와-그룹) |
| 5. 삭제 1차: 디렉토리에 쓰기 권한이 있을 때 444 파일 | `rm -f readonly.txt`, `ls -l readonly.txt` | 삭제됨. 다시 보니 `No such file or directory` [근거](#3-읽기-전용-파일-삭제-실험) |
| 6. 삭제 2차: 디렉토리에 쓰기 권한이 없을 때 444 파일 | `chmod u-w /srv/practice`, `rm -f readonly.txt`, `ls -l readonly.txt` | 삭제 거부되어 파일이 남음. `rm: cannot remove 'readonly.txt': Permission denied` [근거](#3-읽기-전용-파일-삭제-실험) |
| 7. 실험 뒤 디렉토리 쓰기 권한을 되돌렸다 | `chmod u+w /srv/practice`, `ls -ld /srv/practice` | 555에서 755로 돌아옴 [근거](#3-읽기-전용-파일-삭제-실험) |
| 8. 파일과 디렉토리에서 r, w, x의 뜻이 다르다 | `cat`, `echo >>`, `ls`, `touch`, `chmod` | 파일의 w는 내용 추가, 디렉토리의 w는 안에 파일 만들기로 확인 [근거](#4-rwx-권한-대응표) |
| 9. 공유 디렉토리는 devteam만 접근하게 설정됐다 | `ls -ld /srv/practice/shared` | `root:devteam`, 권한 2770, 기타 권한 없음 [근거](#5-공유-디렉토리-그룹-경계) |
| 10. devuser는 공유 디렉토리를 읽고 쓴다 | `su - devuser` 후 `echo >`, `cat`, `ls -l` | 파일 만들기, 읽기, 목록 보기 모두 성공 [근거](#5-공유-디렉토리-그룹-경계) |
| 11. guestuser는 공유 디렉토리에서 거부된다 | `su - guestuser` 후 `cat`, `ls -l`, `touch` | 읽기, 목록 보기, 파일 만들기 모두 `Permission denied` [근거](#5-공유-디렉토리-그룹-경계) |
| 12. 프로세스마다 실행 계정이 다르다 | `ps -eo user:20,pid,comm \| grep sleep` | 하나는 `sj_ee_6255`, 하나는 `root`로 실행됨 [근거](#6-프로세스-실행-계정) |
| 13. 일반 계정은 root 프로세스를 종료하지 못한다 | `kill <PID>` | 종료 거부됨. `Operation not permitted` [근거](#6-프로세스-실행-계정) |
| 14. 실습 후 권한이 의도한 상태로 남아 있다 | `ls -l /srv/practice`, `su - devuser` 후 `ls -l /srv/practice/shared` | practice 755, shared 2770, readonly.txt 444 [근거](#7-실습-후-최종-상태) |

## 먼저 알아두면 쉬운 말

| 말 | 쉬운 뜻 |
|---|---|
| 계정 | 컴퓨터를 쓰는 사람 한 명의 이름 |
| 그룹 | 여러 계정을 묶은 팀 |
| 디렉토리 | 파일을 담는 폴더 |
| 권한 | 파일이나 폴더에 무엇을 할 수 있는지 정한 규칙 |
| root | 거의 모든 것을 할 수 있는 관리자 계정 |
| sudo | 명령 하나를 관리자 권한으로 실행하는 방법 |
| 프로세스 | 지금 실행 중인 프로그램 |
| `Permission denied` | "권한이 없어서 거부됨"이라는 뜻의 메시지 |

## 권한 읽는 법

`ls -l`로 파일을 보면 맨 앞에 `drwxr-xr-x` 같은 글자가 나온다. 첫 글자는 종류이고, 나머지는 세 글자씩 **소유자, 그룹, 기타**의 권한이다. `r`은 읽기, `w`는 쓰기, `x`는 실행 또는 들어가기이며 `-`는 꺼져 있다는 뜻이다.

```text
d  rwx     r-x   r-x
|   |       |     |
|   소유자   그룹   기타
종류 (d: 디렉토리, -: 파일)

r = 4, w = 2, x = 1  →  rwx = 7, r-x = 5, r-- = 4, --- = 0
```

숫자는 켜진 권한을 더한 값이다. 예를 들어 444는 모두에게 읽기만 켠 것이고, 755는 소유자에게 모두, 나머지에게는 읽기와 들어가기만 켠 것이다. 접근할 때는 소유자, 그룹, 기타 가운데 **처음 맞는 한 자리만** 적용된다.

## 1. 실습 디렉토리

실험할 전용 폴더를 만들고 주인을 내 계정으로 바꿨다. 관리자 권한 없이 실험하기 위해서다. 아래 출력에서 맨 앞의 권한과 소유자 이름을 보면 된다.

```text
[출력 1-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:~/4-1$ sudo mkdir -p /srv/practice &&
> sudo chown "$(whoami):$(id -gn)" /srv/practice &&
> chmod 755 /srv/practice &&
> ls -ld /srv/practice
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 20:44 /srv/practice
```

## 2. 사용자와 그룹

팀원과 외부인을 한 명씩 만들어, 소속에 따라 접근 결과가 달라지는지 비교할 준비를 했다.

| 계정 | devteam 소속 | 역할 |
|---|---|---|
| `devuser` | 예 | 공유 디렉토리를 쓰는 팀원 |
| `guestuser` | 아니요 | 접근이 막혀야 하는 외부 계정 |

**그룹 소속 확인** (`groups=` 뒤에 `devteam`이 있으면 팀원이다)

```text
[출력 2-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:~/4-1$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
sj_ee_6255@GNIA-C202-K06:~/4-1$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
sj_ee_6255@GNIA-C202-K06:~/4-1$ getent group devteam
devteam:x:1001:devuser
```

**devuser로 전환** (`whoami`는 지금 어떤 계정인지 보여 준다)

```text
[출력 2-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:~/4-1$ su - devuser
Password: 
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.18.58.1-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Dec 26 20:59:51 KST 2026

  System load:  0.2                 Processes:             53
  Usage of /:   0.2% of 1006.85GB   Users logged in:       1
  Memory usage: 8%                  IPv4 address for eth0: 172.23.0.133
  Swap usage:   0%

  => /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 is using 100.0%
     of 96MB


This message is shown once a day. To disable it please create the
/home/devuser/.hushlogin file.
devuser@GNIA-C202-K06:~$ whoami
devuser
devuser@GNIA-C202-K06:~$ exit
logout
```

**guestuser로 전환**

```text
[출력 2-3 붙여넣기]
sj_ee_6255@GNIA-C202-K06:~/4-1$ su - guestuser
Password: 
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.18.58.1-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Dec 26 21:02:07 KST 2026

  System load:  0.17                Processes:             51
  Usage of /:   0.2% of 1006.85GB   Users logged in:       1
  Memory usage: 8%                  IPv4 address for eth0: 172.23.0.133
  Swap usage:   0%

  => /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 is using 100.0%
     of 96MB

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

This message is shown once a day. To disable it please create the
/home/guestuser/.hushlogin file.
guestuser@GNIA-C202-K06:~$ whoami
guestuser
guestuser@GNIA-C202-K06:~$ exit
logout
```

## 3. 읽기 전용 파일 삭제 실험

"읽기만 되는 파일은 지울 수 없을까?"를 확인한 실험이다. 두 번 모두 같은 일반 계정으로, 이름과 권한(444)이 같은 파일을 지웠다. 다른 점은 **2차에서만 파일이 들어 있는 폴더의 쓰기 권한을 뺐다**는 것이다.

| 시도 | 결과 |
|---|---|
| 1차. 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 삭제됨. `rm`은 메시지 없이 끝났고, `ls`에서 `No such file or directory`가 나옴 |
| 2차. 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | 삭제되지 않음. `rm: cannot remove 'readonly.txt': Permission denied`가 나오고 파일이 남아 있음 |

마지막 `ls`에서 `No such file or directory`가 나오면 파일이 지워진 것이고, 파일 정보가 나오면 남아 있는 것이다.

**1차 시도**

```text
[출력 3-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:~/4-1$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ whoami
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "readonly test" > readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:17 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:17 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ rm -f readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
0
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
ls: cannot access 'readonly.txt': No such file or directory
```

**2차 시도**

```text
[출력 3-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ whoami
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "readonly test" > readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-w /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
dr-xr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:18 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:18 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ rm -f readonly.txt
rm: cannot remove 'readonly.txt': Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:18 readonly.txt
```

**쓰기 권한 되돌리기**

```text
[출력 3-3 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+w /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:18 /srv/practice
```

### 두 시도의 결과가 달랐던 이유

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- 두 시도에서 파일 권한(`ls -l readonly.txt`)은 같았나요, 달랐나요?
- 디렉토리 권한(`ls -ld /srv/practice`)은 어떻게 달랐나요?
- 그렇다면 삭제 가능 여부는 파일 자체의 권한과 디렉토리의 권한 중 무엇이 정했나요?
- 삭제는 파일 내용을 고치는 일인가요, 디렉토리에 적힌 이름을 고치는 일인가요?
-->

[직접 쓰기]  
두 시도에서 파일 권한은 둘 다 444(-r--r--r--)로 같았다. 달라진 것은 폴더의 권한이다. 1차 시도 때는 755(drwxr-xr-x)였고, 2차 시도 때는 쓰기 권한이 빠진 555(dr-xr-xr-x)였다.

그래서 1차에서는 파일이 지워졌고, 2차에서는 지워지지 않았다. 파일을 지울 수 있는지 없는지는 파일 권한이 아니라 폴더 권한이 정한다. 삭제는 파일을 실행하는 일이 아니라, 폴더에 적힌 파일 이름을 지우는 쓰기 작업이기 때문이다.

## 4. rwx 권한 대응표

같은 `r`, `w`, `x`라도 파일과 폴더에서 할 수 있는 일이 다르다. 권한을 하나씩 켜고 끄면서 실제로 된 일을 적었다.

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat`) | 내용 덧붙이기 (`echo >>`) | 직접 실행하기 (`./run.sh`) | 444는 모두 r만, 644는 소유자에게 w 추가, run.sh는 744 |
| 디렉토리 | 안에 든 이름 목록 보기 (`ls`) | 안에 파일 만들기 (`touch`), 지우기 (`rm`) | 안에 든 파일에 접근하기 (`cat lab/a.txt`) | 444는 r만, 111은 x만, 555는 r과 x, 755는 소유자에게 w 추가 |

**파일에서 확인** (r은 `cat`, w는 `echo >>`)

```text
[출력 4-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat readonly.txt
readonly test
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "add" >> readonly.txt
bash: readonly.txt: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 644 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "add" >> readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat readonly.txt
readonly test
add
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 18 Dec 26 21:20 readonly.txt

```

파일의 x는 `run.sh`로 확인했다. 출력은 [실행 거부 기록](failure-recovery.md#2-실행-거부)에 있다.

**디렉토리에서 확인** (r은 `ls`, w는 `touch`, x는 안의 파일 `cat`)

```text
[출력 4-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cd /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ mkdir lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "inside lab" > lab/a.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls --color=never lab
a.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat lab/a.txt
cat: lab/a.txt: Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 111 lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls --color=never lab
ls: cannot open directory 'lab': Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat lab/a.txt
inside lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 555 lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls --color=never lab
a.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ cat lab/a.txt
inside lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ touch lab/b.txt
touch: cannot touch 'lab/b.txt': Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 755 lab
sj_ee_6255@GNIA-C202-K06:/srv/practice$ touch lab/b.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls --color=never lab
a.txt  b.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld lab
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:21 lab
```

## 5. 공유 디렉토리 그룹 경계

팀원만 쓰는 공용 폴더를 만들고, 팀원은 들어가고 외부인은 막히는지 확인했다. 권한 2770에서 770은 소유자와 그룹에게 모두 허용하고 기타에게는 아무것도 허용하지 않는다는 뜻이다. 맨 앞의 2는 이 폴더에 새로 만든 파일도 `devteam` 그룹에 속하게 한다.

**설정** (`root:devteam`, 2770)

```text
[출력 5-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo mkdir -p /srv/practice/shared &&
> sudo chown root:devteam /srv/practice/shared &&
> sudo chmod 2770 /srv/practice/shared &&
> ls -ld /srv/practice/shared
drwxrws--- 2 root devteam 4096 Dec 26 21:24 /srv/practice/shared
```

**devuser로 접근: 성공**

```text
[출력 5-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ su - devuser
Password: 
devuser@GNIA-C202-K06:~$ whoami
devuser
devuser@GNIA-C202-K06:~$ echo "hello team" > /srv/practice/shared/memo.txt
devuser@GNIA-C202-K06:~$ cat /srv/practice/shared/memo.txt
hello team
devuser@GNIA-C202-K06:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 11 Dec 26 21:25 memo.txt
devuser@GNIA-C202-K06:~$ exit
logout
```

**guestuser로 접근: 거부**

```text
[출력 5-3 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ su - guestuser
Password: 
guestuser@GNIA-C202-K06:~$ whoami
guestuser
guestuser@GNIA-C202-K06:~$ cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied
guestuser@GNIA-C202-K06:~$ ls -l /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@GNIA-C202-K06:~$ touch /srv/practice/shared/memo2.txt
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
guestuser@GNIA-C202-K06:~$ exit
logout
```

**거부된 파일이 실제로 생기지 않았는지 devuser로 확인**

```text
[출력 5-4 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -u devuser ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 11 Dec 26 21:25 memo.txt
```

### 어느 자리가 거부를 만들었나

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- 공유 디렉토리의 권한 글자에서 소유자, 그룹, 기타 자리는 각각 어디인가요?
- devuser와 guestuser에게는 각각 어느 자리가 적용되나요? `id` 출력의 무엇을 보고 알 수 있나요?
- guestuser를 막은 자리의 값은 얼마인가요?
-->

[직접 쓰기]  
공유 디렉토리의 권한은 `drwxrws---`이다. 소유자 자리는 `rwx`, 그룹 자리는 `rws`, 기타 자리는 `---`이다.

- **devuser:** `id` 출력의 groups에 devteam이 있어서 그룹 자리가 적용됐고, 읽고 쓸 수 있었다.
- **guestuser:** 소유자인 root도 아니고 devteam에도 없어서 기타 자리가 적용됐다. 기타 자리의 값은 0이라 읽기, 쓰기, 들어가기가 모두 거부됐다.

## 6. 프로세스 실행 계정

프로그램은 실행한 계정의 권한으로 움직인다. 아무 일도 하지 않고 기다리기만 하는 `sleep`을 내 계정과 관리자로 하나씩 실행해 비교했다. 첫 번째 열이 실행한 계정이다.

**자기 계정의 sleep과 sudo로 띄운 sleep**

```text
[출력 7-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -v
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sleep 300 &
[1] 21223
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo sleep 300 &
[2] 21226
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sleep 1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
sj_ee_6255             21223 sleep
root                   21231 sleep
```

**일반 계정으로 root의 sleep 종료 시도: 거부**

```text
[출력 7-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ROOT_PID=$(pgrep -u root -x sleep)
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "$ROOT_PID"
21231
sj_ee_6255@GNIA-C202-K06:/srv/practice$ kill $ROOT_PID
bash: kill: (21231) - Operation not permitted
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $?
1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ps -eo user:20,pid,comm | grep sleep
sj_ee_6255             21223 sleep
root                   21231 sleep
sj_ee_6255             21394 sleep
```

### 두 프로세스의 차이와 sudo 사용 범위

<!-- 쓰기 도움말: 이 부분은 제출 화면에 보이지 않습니다. 아래 질문에 답하듯 쓰세요.
- 같은 `sleep`인데 실행 계정은 어떻게 달랐나요?
- 일반 계정의 `kill`은 왜 거부됐나요?
- 프로그램을 필요 없이 sudo로 띄우면 어떤 위험이 있나요?
- 이번 실습에서 sudo가 꼭 필요했던 작업은 무엇이었나요?
-->

[직접 쓰기]  
똑같은 `sleep`이지만 그냥 실행한 것은 내 계정 `sj_ee_6255`로, sudo로 실행한 것은 `root`로 돌고 있었다. 일반 계정은 다른 계정의 프로세스를 종료할 권한이 없어서 `kill`이 `Operation not permitted`로 거부됐다.

sudo로 띄운 프로그램은 관리자 권한으로 움직이므로 실수했을 때 피해가 커진다. 그래서 계정과 그룹 만들기, `/srv` 아래 폴더의 소유자 바꾸기처럼 관리자 권한이 꼭 필요한 작업에만 sudo를 써야 한다.

## 7. 실습 후 최종 상태

실험하면서 바꾼 권한이 의도한 상태로 돌아왔는지 마지막으로 확인했다.

**실습 디렉토리**

```text
[출력 8-1 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice /srv/practice/shared
drwxr-xr-x 5 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:39 /srv/practice
drwxrws--- 2 root       devteam    4096 Dec 26 21:25 /srv/practice/shared
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l /srv/practice
total 24
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:21 lab
-r--r--r-- 1 sj_ee_6255 sj_ee_6255   18 Dec 26 21:20 readonly.txt
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:39 room
-rwxr--r-- 1 sj_ee_6255 sj_ee_6255   19 Dec 26 21:38 run.sh
-rw-r--r-- 1 sj_ee_6255 sj_ee_6255   12 Dec 26 21:36 secret.txt
drwxrws--- 2 root       devteam    4096 Dec 26 21:25 shared
```

**공유 디렉토리 (devuser로 전환해 확인)**

```text
[출력 8-2 붙여넣기]
sj_ee_6255@GNIA-C202-K06:/srv/practice$ su - devuser
Password: 
devuser@GNIA-C202-K06:~$ whoami
devuser
devuser@GNIA-C202-K06:~$ ls -ld /srv/practice/shared
drwxrws--- 2 root devteam 4096 Dec 26 21:25 /srv/practice/shared
devuser@GNIA-C202-K06:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 11 Dec 26 21:25 memo.txt
devuser@GNIA-C202-K06:~$ cat /srv/practice/shared/memo.txt
hello team
devuser@GNIA-C202-K06:~$ exit
logout
```
