# 계정과 권한 점검 체크리스트

여러 사람이 함께 쓰는 서버에서 **누가 무엇을 할 수 있는지** 직접 확인한 기록입니다. 실습용 디렉토리 `/srv/practice`를 만들고, 계정을 바꿔 가며 되는 일과 막히는 일을 비교했습니다.

**읽는 순서:** 먼저 점검표에서 결과를 봅니다. 더 알고 싶은 줄의 "근거"를 누르면 실제 실행 화면으로 이동합니다.

- **실습 환경:** Windows의 WSL 2, Ubuntu 22.04.5 LTS
- **점검한 날짜:** 2026.12.26


## 점검표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 1. 실습 디렉토리의 주인이 나인가 | `ls -ld /srv/practice` | 주인은 `sj_ee_6255`(나), 권한은 755 [근거](#1-실습-디렉토리) |
| 2. devuser가 devteam 그룹에 있는가 | `id devuser` | 있음 [근거](#2-사용자와-그룹) |
| 3. guestuser가 devteam 그룹에 `없는가 | `id guestuser` | 없음 [근거](#2-사용자와-그룹) |
| 4. 계정이 잘 바뀌는가 | `su - devuser`, `su - guestuser`, `whoami` | `whoami`에 `devuser`, `guestuser`가 나옴 [근거](#2-사용자와-그룹) |
| 5. 디렉토리에 쓰기 권한이 **있을 때** 읽기 전용(444) 파일이 지워지는가 | `rm -f readonly.txt`, `ls -l readonly.txt` | 지워짐. 다시 찾으니 `No such file or directory` [근거](#3-읽기-전용-파일-삭제-실험) |
| 6. 디렉토리에 쓰기 권한이 **없을 때** 읽기 전용(444) 파일이 지워지는가 | `chmod u-w /srv/practice`, `rm -f readonly.txt`, `ls -l readonly.txt` | 안 지워짐. `rm: cannot remove 'readonly.txt': Permission denied` [근거](#3-읽기-전용-파일-삭제-실험) |
| 7. 실험 뒤 디렉토리의 쓰기 권한을 다시 켰는가 | `chmod u+w /srv/practice`, `ls -ld /srv/practice` | 다시 켬. 555에서 755로 돌아옴 [근거](#3-읽기-전용-파일-삭제-실험) |
| 8. 파일과 디렉토리에서 r, w, x의 뜻이 다른가 | `cat`, `echo >>`, `ls`, `touch`, `chmod` | 다름. 파일의 `w`는 내용 고치기, 디렉토리의 `w`는 안에 파일 만들기 [근거](#4-rwx-권한-대응표) |
| 9. 공유 디렉토리를 devteam 그룹만 쓰게 정했는가 | `ls -ld /srv/practice/shared` | 권한 2770. 주인은 `root`, 그룹은 `devteam`, 기타는 0 [근거](#5-공유-디렉토리-그룹-경계) |
| 10. devuser가 공유 디렉토리를 쓸 수 있는가 | `su - devuser` 후 `echo >`, `cat`, `ls -l` | 파일 만들기, 읽기, 목록 보기 모두 됨 [근거](#5-공유-디렉토리-그룹-경계) |
| 11. guestuser가 공유 디렉토리에서 막히는가 | `su - guestuser` 후 `cat`, `ls -l`, `touch` | 읽기, 목록 보기, 파일 만들기 모두 `Permission denied` [근거](#5-공유-디렉토리-그룹-경계) |
| 12. 같은 프로그램도 실행한 계정이 다를 수 있는가 | `ps -eo user:20,pid,comm \| grep sleep` | 하나는 `sj_ee_6255`, 하나는 `root`가 실행함 [근거](#6-프로세스-실행-계정) |
| 13. 내 계정으로 root의 프로세스를 끌 수 있는가 | `kill <PID>` | 못 끔. `Operation not permitted` [근거](#6-프로세스-실행-계정) |
| 14. 실습을 마친 뒤 권한이 원하는 상태인가 | `ls -l /srv/practice`, `su - devuser` 후 `ls -l /srv/practice/shared` | practice 755, shared 2770, readonly.txt 444 [근거](#7-실습-후-최종-상태) |


## 먼저 알아두면 쉬운 말

| 말 | 쉬운 뜻 |
|---|---|
| 계정 | 사용자 이름. 로그인할 때 씀 |
| 소유자 | 파일이나 디렉토리의 주인 |
| 그룹 | 계정 여러 개를 묶은 것 |
| 디렉토리 | 폴더 |
| 권한 | 누가 무엇을 할 수 있는지 정한 규칙 |
| root | 관리자 계정 |
| sudo | "이 명령은 관리자로 실행해 줘"라는 뜻 |
| 프로세스 | 지금 실행 중인 프로그램 |
| `Permission denied` | "권한이 없어서 안 돼요"라는 메시지 |

## 권한 읽는 법

`ls -l`을 치면 맨 앞에 `drwxr-xr-x` 같은 글자가 나옵니다. 이렇게 나눠서 읽습니다.

1. 첫 글자는 종류입니다. `d`는 디렉토리, `-`는 파일입니다.
2. 나머지는 세 글자씩 끊습니다. 순서는 **소유자, 그룹, 기타**입니다. 기타는 나머지 모두입니다.
3. `r`은 읽기, `w`는 쓰기, `x`는 실행하기입니다. 디렉토리에서 `x`는 들어가기입니다. `-`는 안 된다는 뜻입니다.

```text
d  rwx     r-x   r-x
|   |       |     |
|   소유자   그룹   기타
종류 (d: 디렉토리, -: 파일)

r = 4, w = 2, x = 1  →  rwx = 7, r-x = 5, r-- = 4, --- = 0
```

숫자는 켜진 권한을 더한 값입니다.

- **444:** 모두 읽기만 할 수 있습니다.
- **755:** 주인은 다 할 수 있고, 다른 사람은 쓰기만 못 합니다.

리눅스는 내가 소유자인지, 그룹에 있는지, 기타인지 차례로 봅니다. 그리고 **처음 맞는 한 자리만** 적용합니다.


## 1. 실습 디렉토리

실험에 쓸 디렉토리를 만들고, 주인을 내 계정으로 바꿨습니다.

`/srv`는 관리자(root)의 디렉토리라서 그 안에 디렉토리를 만들려면 `sudo`가 필요합니다. `sudo`로 만들면 주인도 root가 됩니다. 그래서 주인을 나로 바꿔, `sudo` 없이 실험할 수 있게 했습니다.

**화면에서 볼 곳:** 마지막 줄의 `drwxr-xr-x`(755)와 `sj_ee_6255`입니다. `sj_ee_6255`가 두 번 나오는데, 앞은 주인이고 뒤는 그룹입니다.


```text
sj_ee_6255@GNIA-C202-K06:~/4-1$ sudo mkdir -p /srv/practice &&
> sudo chown "$(whoami):$(id -gn)" /srv/practice &&
> chmod 755 /srv/practice &&
> ls -ld /srv/practice
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 20:44 /srv/practice
```

`chown` 명령어는 주인을 바꾸는 명령어이고 `$(whoami)` 명령어는 괄호안에 있는 명령어를 실행해서 결과를 넣으라는 것입니다. 그래서 제 계정인 sj_ee_6255로 주인이 변경됩니다.

동일하게 `$(id -gn)`을 입력하면 내 기본 그룹의 이름이 자동으로 들어갑니다. 우분투는 계정을 만들 때 같은 이름의 그룹도 만들기 때문에, 제 그룹 이름도 sj_ee_6255로 표시되는 것을 확인할 수 있습니다. 앞에 있는 sj_ee_6255는 주인, 뒤에 있는 sj_ee_6255는 그룹입니다.


## 2. 사용자와 그룹

그룹에 있는 사람과 없는 사람을 한 명씩 만들었습니다. 두 사람의 결과가 어떻게 다른지 비교하기 위해서입니다.

| 계정 | `devteam` 그룹에 있나 | 공유 디렉토리를 |
|---|---|---|
| `devuser` | 있음 | 쓸 수 있어야 함 |
| `guestuser` | 없음 | 쓸 수 없어야 함 |

**계정과 그룹 만들기** (`groupadd`는 그룹 만들기, `useradd`는 계정 만들기)

```text
sj_ee_6255@GNIA-C202-K06:~/4-1$ sudo groupadd -f devteam &&
> sudo useradd -m -s /bin/bash -G devteam devuser &&
> sudo useradd -m -s /bin/bash guestuser
```

`-m`은 그 계정의 개인 디렉토리도 만들라는 뜻이고, `-s /bin/bash`는 터미널에서 쓸 프로그램을 정한 것입니다.


**그룹 소속 확인** (`groups=` 뒤에 `devteam`이 있으면 그룹에 있는 것입니다)

| 명령어 | 쉬운 뜻 |
|---|---|
| `id devuser` | devuser의 번호와 그룹 보기 |
| `id guestuser` | guestuser의 번호와 그룹 보기 |
| `getent group devteam` | devteam 그룹에 누가 있는지 보기 |

```text
sj_ee_6255@GNIA-C202-K06:~/4-1$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
sj_ee_6255@GNIA-C202-K06:~/4-1$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
sj_ee_6255@GNIA-C202-K06:~/4-1$ getent group devteam
devteam:x:1001:devuser
```

**devuser로 전환** (`whoami` 다음 줄에 `devuser`가 나오면 바뀐 것입니다)

`1001`, `1002` 같은 숫자는 리눅스가 계정과 그룹에 자동으로 붙인 번호입니다. 우분투가 사람이 쓰는 계정에는 `1000`번부터 번호를 붙이는데 이미 내 계정인 `sj_ee_6255`에서 `1000`번을 쓰고 있어서 `1001`번부터 붙은 것으로 보입니다. `uid`는 계정 번호, `gid`는 기본 그룹 번호, `groups`는 들어 있는 모든 그룹입니다. 계정 번호와 그룹 번호는 따로 세기 때문에 `uid`, `gid` 숫자가 겹칠 수 있습니다.

```text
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

**guestuser로 전환** (`whoami` 다음 줄에 `guestuser`가 나오면 바뀐 것입니다)

```text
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

읽기만 되는 파일도 지울 수 있는지 알아본 실험입니다. 같은 계정으로 두 번 지워 봤습니다.

- **같은 점:** 파일 이름과 파일 권한(444)
- **다른 점:** 2차에서는 디렉토리의 쓰기 권한을 껐습니다.

| 시도 | 결과 |
|---|---|
| 1차. 읽기 전용 파일을 만들고 지워 봤습니다 | **지워짐.** 다시 찾으니 `No such file or directory`가 나옴 |
| 2차. 같은 파일을 다시 만들고, 디렉토리의 쓰기 권한을 끈 뒤 지워 봤습니다 | **안 지워짐.** `rm: cannot remove 'readonly.txt': Permission denied`가 나옴 |

**화면에서 볼 곳:** 맨 마지막 줄입니다. `No such file or directory`가 나오면 파일이 없어진 것이고, 파일 정보가 나오면 남아 있는 것입니다.


**1차 시도** (디렉토리에 쓰기 권한이 있을 때)

```text
sj_ee_6255@GNIA-C202-K06:~/4-1$ cd /srv/practice #실습용 디렉토리로 들어가기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ whoami
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "readonly test" > readonly.txt #글이 적힌 파일 만들기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 readonly.txt #파일 권한을 읽기만 되게 바꾸기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice #디렉토리 권한 확인을 해봄
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:17 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt #파일 권한 보기
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:17 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ rm -f readonly.txt #묻지 않고 파일 지워버리기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $? #바로 앞 명령의 결과 번호 보기 0이면 성공
0
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt #삭제된 것을 확인할 수 있음
ls: cannot access 'readonly.txt': No such file or directory
```

**2차 시도** (디렉토리에 쓰기 권한이 없을 때)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ whoami
sj_ee_6255
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "readonly test" > readonly.txt #글이 적힌 파일 만들기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod 444 readonly.txt #파일 권한을 읽기만 되게 바꾸기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u-w /srv/practice #디렉토리에서 소유자(나)의 쓰기 권한 끄기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
dr-xr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:18 /srv/practice
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:18 readonly.txt
sj_ee_6255@GNIA-C202-K06:/srv/practice$ rm -f readonly.txt #지우려면 권한이 없어서 안된다는 메시지가 아래에 있음
rm: cannot remove 'readonly.txt': Permission denied
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $? #1이 나왔으면 실패했다는 뜻
1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 sj_ee_6255 sj_ee_6255 14 Dec 26 21:18 readonly.txt
```

**쓰기 권한 다시 켜기**

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ chmod u+w /srv/practice #디렉토리에서 소유자(나)의 쓰기 권한 켜기
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ls -ld /srv/practice
drwxr-xr-x 2 sj_ee_6255 sj_ee_6255 4096 Dec 26 21:18 /srv/practice
```

### 두 시도의 결과가 달랐던 이유

두 시도에서 파일 권한은 둘 다 444(`-r--r--r--`)로 같았습니다. 달라진 것은 디렉토리의 권한입니다. 1차 시도 때는 755(`drwxr-xr-x`)였고, 2차 시도 때는 쓰기 권한이 빠진 555(`dr-xr-xr-x`)였습니다.

그래서 1차에서는 파일이 지워졌고, 2차에서는 지워지지 않았습니다. 파일을 지울 수 있는지 없는지는 파일 권한이 아니라 **디렉토리 권한**이 정합니다. 삭제는 파일을 실행하는 일이 아니라, 디렉토리에 적힌 파일 이름을 지우는 쓰기 작업이기 때문입니다.

**한 줄 정리:** 파일 권한은 같았고 디렉토리의 쓰기 권한만 달랐습니다. 그래서 1차는 지워지고 2차는 안 지워졌습니다.


## 4. rwx 권한 대응표

글자는 같아도 파일과 디렉토리에서 할 수 있는 일이 다릅니다. 권한을 하나씩 켜고 끄면서 실제로 된 일을 적었습니다.

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 보기 (`cat`) | 내용 덧붙이기 (`echo >>`) | 실행하기 (`./run.sh`) | 444, 644, 744 |
| 디렉토리 | 안에 있는 파일 이름 보기 (`ls`) | 안에 파일 만들기 (`touch`), 지우기 (`rm`) | 안에 있는 파일 열기 (`cat lab/a.txt`) | 444, 111, 555, 755 |

**숫자마다 소유자(나)에게 켜진 권한**

| 숫자 | 켜진 권한 | 어디에 썼나 |
|---|---|---|
| 444 | `r` | `readonly.txt`, `lab` 디렉토리 |
| 644 | `r`, `w` | `readonly.txt` |
| 744 | `r`, `w`, `x` | `run.sh` |
| 111 | `x` | `lab` 디렉토리 |
| 555 | `r`, `x` | `lab` 디렉토리 |
| 755 | `r`, `w`, `x` | `lab` 디렉토리 |

디렉토리에서 파일을 만들거나 지우려면 `w`와 `x`가 둘 다 있어야 합니다.

**파일에서 확인**

| 명령어 | 쉬운 뜻 |
|---|---|
| `cat readonly.txt` | 파일 내용 보기 (`r` 확인) |
| `echo "add" >> readonly.txt` | 파일 끝에 `add`라는 글 덧붙이기 (`w` 확인) |
| `chmod 644 readonly.txt` | 소유자(나)에게 쓰기 권한도 켜기 |
| `chmod 444 readonly.txt` | 다시 읽기만 되게 바꾸기 |

444일 때는 읽기만 되고 글을 덧붙이려 하니 막혔습니다. 644로 바꾸니 덧붙일 수 있었습니다.

```text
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

파일의 `x`는 `run.sh`로 확인했습니다. 화면은 [실행 거부 기록](failure-recovery.md#2-실행-거부)에 있습니다.

**디렉토리에서 확인**

| 명령어 | 쉬운 뜻 |
|---|---|
| `mkdir lab` | `lab` 디렉토리 만들기 |
| `echo "inside lab" > lab/a.txt` | `lab` 안에 `a.txt` 파일 만들기 |
| `chmod 444 lab` | 디렉토리의 권한 바꾸기. 숫자만 바꿔 가며 확인함 |
| `ls --color=never lab` | 안에 있는 파일 이름 보기 (`r` 확인) |
| `cat lab/a.txt` | 안에 있는 파일 열기 (`x` 확인) |
| `touch lab/b.txt` | 안에 빈 파일 만들기 (`w` 확인) |

`chmod` 줄 바로 아래를 보면, 그 권한으로 무엇이 되고 무엇이 막혔는지 알 수 있습니다.

- **444:** 파일 이름은 보였지만, 안에 있는 파일은 열 수 없었습니다.
- **111:** 파일 이름은 볼 수 없었지만, 이름을 아는 파일은 열 수 있었습니다.
- **555:** 이름도 보이고 파일도 열렸지만, 새 파일은 만들 수 없었습니다.
- **755:** 새 파일도 만들 수 있었습니다.

```text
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

**한 줄 정리:** 파일의 `w`는 내용을 고치는 권한이고, 디렉토리의 `w`는 안에 파일을 만들고 지우는 권한입니다.


## 5. 공유 디렉토리 그룹 경계

`devteam` 그룹만 쓰는 디렉토리를 만들었습니다. 그룹에 있는 사람은 쓸 수 있고, 없는 사람은 막히는지 확인했습니다.

권한 **2770**은 숫자를 하나씩 읽습니다.

- **2:** 새로 만든 파일이 자동으로 `devteam` 그룹의 파일이 됩니다.
- **7:** 소유자(`root`)는 다 할 수 있습니다.
- **7:** 그룹(`devteam`)은 다 할 수 있습니다.
- **0:** 기타(나머지 사람)는 아무것도 할 수 없습니다.

**설정** (마지막 줄에 `drwxrws---`와 `root devteam`이 보입니다)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo mkdir -p /srv/practice/shared && #shared 디렉토리 만들기
> sudo chown root:devteam /srv/practice/shared && #주인을 root, 그룹을 devteam으로 정함
> sudo chmod 2770 /srv/practice/shared && #root와 devteam 그룹만 쓸 수 있게 정함
> ls -ld /srv/practice/shared #잘 정했는지 권한과 주인 보기
drwxrws--- 2 root devteam 4096 Dec 26 21:24 /srv/practice/shared
```

**devuser로 접근: 성공** (파일을 만들고 읽었습니다)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ su - devuser
Password: 
devuser@GNIA-C202-K06:~$ whoami
devuser
devuser@GNIA-C202-K06:~$ echo "hello team" > /srv/practice/shared/memo.txt #공유 디렉토리에 파일 만들기
devuser@GNIA-C202-K06:~$ cat /srv/practice/shared/memo.txt #파일 내용 보기
hello team
devuser@GNIA-C202-K06:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 11 Dec 26 21:25 memo.txt
devuser@GNIA-C202-K06:~$ exit
logout
```

**guestuser로 접근: 거부** (`Permission denied`가 세 번 나옵니다)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ su - guestuser
Password: 
guestuser@GNIA-C202-K06:~$ whoami
guestuser
guestuser@GNIA-C202-K06:~$ cat /srv/practice/shared/memo.txt #파일 내용 볼랬더니 막힘1
cat: /srv/practice/shared/memo.txt: Permission denied
guestuser@GNIA-C202-K06:~$ ls -l /srv/practice/shared #어떤 파일이 있는지 볼랬더니 막힘2
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@GNIA-C202-K06:~$ touch /srv/practice/shared/memo2.txt #빈 파일 만들 막힘3
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
guestuser@GNIA-C202-K06:~$ exit
logout
```

**guestuser가 만들려다 거부된 파일이 진짜 안 생겼는지 확인** (`memo2.txt`가 없고 `memo.txt`만 있습니다)


```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -u devuser ls -l /srv/practice/shared #devuser 계정으로 공유 디렉토리의 파일 보기
total 4
-rw-rw-r-- 1 devuser devteam 11 Dec 26 21:25 memo.txt
```

### 어느 자리가 거부를 만들었나

**기타** 자리가 거부를 만들었습니다. 공유 디렉토리의 권한 `drwxrws---`를 나누면 이렇습니다.

| 자리 | 글자 | 숫자 | 누구 | 결과 |
|---|---|---|---|---|
| 소유자 | `rwx` | 7 | `root` | 다 할 수 있음 |
| 그룹 | `rws` | 7 | `devuser` | 읽고 쓸 수 있었음 |
| 기타 | `---` | 0 | `guestuser` | 모두 막힘 |

- **devuser:** `id`로 보니 `devteam` 그룹에 있어서 그룹 자리가 적용됐습니다.
- **guestuser:** 소유자도 아니고 `devteam` 그룹에도 없어서 기타 자리가 적용됐습니다.

그룹 자리의 `s`는 맨 앞 숫자 2 때문에 나온 표시입니다. `x`(들어가기)도 켜져 있다는 뜻입니다.

**한 줄 정리:** devuser는 `devteam` 그룹에 있어서 됐고, guestuser는 그룹에 없어서 막혔습니다.


## 6. 프로세스 실행 계정

프로그램은 실행한 계정의 권한으로 움직입니다. 그래서 어떤 계정이 실행했는지 확인했습니다.

`sleep`은 정한 시간 동안 기다리기만 하는 프로그램입니다. 한 번은 그냥 실행하고, 한 번은 sudo를 붙여 실행했습니다.

**내가 실행한 sleep과 sudo로 실행한 sleep** (맨 아래 두 줄의 첫 단어가 실행한 계정입니다)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo -v #sudo 비밀버호 미리 확인
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sleep 300 & #내 계정으로 300초동안 기다리는 프로그램 실행
[1] 21223
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sudo sleep 300 & #관리자로 같은 프로그램 실행하기
[2] 21226
sj_ee_6255@GNIA-C202-K06:/srv/practice$ sleep 1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ps -eo user:20,pid,comm | grep sleep #실행 중인 프로그램 중에 sleep만 골라서 보기
sj_ee_6255             21223 sleep
root                   21231 sleep
```

**내 계정으로 root의 sleep 끄기: 거부** (root의 sleep이 꺼지지 않고 그대로 있음.)

```text
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ROOT_PID=$(pgrep -u root -x sleep) #root가 실행한 sleep 번호 찾아서 ROOT_PID라는 이름으로 저장
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo "$ROOT_PID" #저장한 번호 확인
21231
sj_ee_6255@GNIA-C202-K06:/srv/practice$ kill $ROOT_PID #저장한 번호 프로그램 끄기했는데 막힘.
bash: kill: (21231) - Operation not permitted
sj_ee_6255@GNIA-C202-K06:/srv/practice$ echo $? #0번이 아니라서 실패했다는 뜻
1
sj_ee_6255@GNIA-C202-K06:/srv/practice$ ps -eo user:20,pid,comm | grep sleep 
sj_ee_6255             21223 sleep
root                   21231 sleep
sj_ee_6255             21394 sleep
```


### 두 프로세스의 차이와 sudo 사용 범위

- **차이:** 똑같은 `sleep`이지만, 그냥 실행한 것은 내 계정 `sj_ee_6255`로, sudo로 실행한 것은 `root`로 움직였습니다.
- **막힌 이유:** 일반 계정은 다른 계정의 프로세스를 끌 수 없습니다. 그래서 `Operation not permitted`가 나왔습니다.
- **sudo를 쓰는 범위:** 관리자로 실행하면 실수했을 때 피해가 큽니다. 그래서 계정과 그룹 만들기, `/srv` 안의 소유자 바꾸기처럼 꼭 필요한 일에만 씁니다.

**한 줄 정리:** 같은 프로그램도 누가 실행했는지에 따라 권한이 다릅니다. 내 계정으로는 root의 프로그램을 끌 수 없었습니다.


## 7. 실습 후 최종 상태

실험하면서 바꾼 권한이 원하는 상태로 돌아왔는지 마지막으로 확인했습니다.

**실습 디렉토리**

```text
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

**한 줄 정리:** 실습 디렉토리는 755, 공유 디렉토리는 2770, `readonly.txt`는 444로, 모두 원하는 상태입니다.
