# macOS 사용자를 위한 Ubuntu Linux 실습 환경 가이드

## 1. 이번 교육에서 사용하는 실습 환경

이번 교육의 목적은 Docker 사용법을 배우는 것이 아니라 **Ubuntu Linux 환경에서 Linux 기본 명령어와 운영체제 사용 방법을 학습하는 것**입니다.

강사님과 Mac 사용자는 운영체제가 다르기 때문에 Ubuntu를 실행하는 방식에 차이가 있습니다.

### 강사님 환경: Windows + WSL2

Windows에서는 WSL2(Windows Subsystem for Linux)를 이용하여 Windows 내부에서 Linux 환경을 실행합니다.

```
Windows 10 / 11
      |
      v
    WSL2
      |
      v
    Ubuntu
      |
      v
 Linux 명령어 실습
```

WSL2는 Windows에서 Linux 커널을 실행할 수 있도록 지원하는 환경입니다.

### Mac 사용자 환경: macOS + Docker Desktop

macOS는 Linux와 다른 운영체제이므로 WSL2를 사용할 수 없습니다.

대신 Docker Desktop을 설치하여 내부 Linux 환경에서 Ubuntu 컨테이너를 실행할 수 있습니다.

```
macOS
  |
  v
Docker Desktop
  |
  v
내부 Linux 가상 머신
  |
  v
Ubuntu Container
  |
  v
Linux 명령어 실습
```

### 두 환경의 차이

| 구분 | Windows 강사 환경 | Mac 학생 환경 |
| --- | --- | --- |
| 기본 운영체제 | Windows | macOS |
| Linux 실행 방식 | WSL2 | Docker Desktop 내부 Linux VM |
| Ubuntu 실행 | Ubuntu 배포판 | Ubuntu 컨테이너 |
| 실습 터미널 | Ubuntu 터미널 | Mac 터미널에서 Docker로 접속 |
| Linux 명령어 | 사용 가능 | 사용 가능 |

**중요:** 실행 방식은 다르지만 Ubuntu 컨테이너 내부에 접속한 이후에는 동일한 Linux 명령어를 사용할 수 있습니다.

---

## 2. Docker Desktop과 Ubuntu는 무엇이 다른가요?

Docker Desktop과 Ubuntu는 서로 다른 역할을 합니다.

### Docker Desktop

Docker 컨테이너를 생성하고 실행할 수 있도록 지원하는 프로그램입니다.

Mac에서는 Docker Desktop이 내부 Linux 가상 머신을 이용하여 Linux 컨테이너를 실행합니다.

다운로드:

https://www.docker.com/products/docker-desktop/

### Ubuntu

Ubuntu는 Linux 배포판 중 하나로, 실제 Linux 명령어와 운영체제 환경을 학습하기 위해 사용하는 운영체제입니다.

이번 교육에서는 Docker Desktop을 이용해 Ubuntu 컨테이너를 실행하고 그 안에서 Linux 명령어를 실습합니다.

쉽게 비유하면 다음과 같습니다.

- Docker Desktop: Ubuntu를 실행할 수 있도록 도와주는 환경
- Ubuntu: 실제 Linux 명령어를 실습하는 공간

따라서 Docker Desktop을 설치했다고 해서 실습이 끝난 것이 아닙니다. Docker Desktop을 통해 Ubuntu 컨테이너까지 실행해야 합니다.

---

## 3. Mac에서 Ubuntu Linux 실습 환경 구성하기

### STEP 1. Docker Desktop 설치

아래 공식 홈페이지에서 Docker Desktop을 다운로드합니다.

https://www.docker.com/products/docker-desktop/

Mac 기종에 맞는 설치 파일을 선택해야 합니다.

- Apple Silicon: M1 / M2 / M3 / M4 / M5
- Intel: Intel 프로세서 사용 Mac

설치가 완료되면 Docker Desktop을 실행합니다.

로그인 화면이 나오더라도 일반적인 개인 실습은 로그인 없이 진행할 수 있습니다. Skip 옵션이 표시되면 건너뛰어도 됩니다.

### STEP 2. Docker 설치 확인

Mac 터미널을 열고 다음 명령어를 입력합니다.

```
docker --version
```

Docker 버전이 출력되면 Docker CLI가 정상적으로 설치된 것입니다.

추가로 다음 명령어를 실행합니다.

```
docker info
```

Docker Engine 관련 정보가 출력되면 Docker Desktop과의 연결도 확인할 수 있습니다.

### STEP 3. Ubuntu 컨테이너 실행하기

다음 명령어를 입력합니다.

```
docker run -it --name ubuntu ubuntu:latest /bin/bash
```

각 명령어의 의미는 다음과 같습니다.

| 명령어 | 의미 |
| --- | --- |
| `docker run` | 새로운 컨테이너 생성 및 실행 |
| `-i` | 표준 입력을 유지 |
| `-t` | 터미널을 할당 |
| `--name ubuntu` | 컨테이너 이름을 ubuntu로 지정 |
| `ubuntu:latest` | 사용할 Ubuntu 이미지 |
| `/bin/bash` | Ubuntu 내부에서 Bash 셸 실행 |

처음 실행하는 경우 Ubuntu 이미지가 자동으로 다운로드됩니다.

정상적으로 실행되면 다음과 같은 화면이 표시됩니다.

```
root@컨테이너ID:/#
```

이 화면이 나오면 Ubuntu Linux 환경에 정상적으로 접속한 것입니다.

### STEP 4. Ubuntu Linux 명령어 실습

이제부터 입력하는 명령어는 Mac 자체가 아니라 Ubuntu 컨테이너 내부에서 실행됩니다.

현재 위치 확인:

```
pwd
```

현재 사용자 확인:

```
whoami
```

파일 및 디렉터리 목록 확인:

```
ls
```

Ubuntu 버전 확인:

```
cat /etc/os-release
```

디렉터리 생성:

```
mkdir devops
```

디렉터리 이동:

```
cd devops
```

파일 생성:

```
touch hello.txt
```

파일에 내용 작성:

```
echo "Hello Ubuntu Linux!" > hello.txt
```

파일 내용 확인:

```
cat hello.txt
```

이와 같이 일반적인 Linux 기본 명령어를 실습할 수 있습니다.

---

## 4. Ubuntu에서 exit를 입력하면 왜 종료되나요?

Ubuntu 실습 중 다음 명령어를 입력하면 Ubuntu 터미널에서 빠져나오게 됩니다.

```
exit
```

왜 이런 현상이 발생할까요?

우리가 실행한 명령어를 다시 살펴보겠습니다.

```
docker run -it --name ubuntu ubuntu:latest /bin/bash
```

이 명령어는 Ubuntu 컨테이너 내부에서 Bash라는 셸 프로그램을 실행합니다.

현재 실행 중인 Bash가 컨테이너의 메인 프로세스입니다.

따라서 `exit`를 입력하면 Bash가 종료되고, 메인 프로세스가 종료되면서 컨테이너도 함께 종료됩니다.

여기서 중요한 점은 Ubuntu 이미지가 삭제된 것이 아니라는 것입니다.

- Ubuntu Image: 그대로 존재
- Ubuntu Container: 종료된 상태
- 컨테이너 내부 데이터: 컨테이너가 삭제되지 않았다면 유지

### 종료된 Ubuntu에 다시 접속하기

컨테이너가 종료되었다면 다음 명령어를 실행합니다.

```
docker start ubuntu
```

기존 컨테이너를 다시 시작한 후 다음 명령어로 접속합니다.

```
docker exec -it ubuntu /bin/bash
```

이제 다시 Ubuntu Linux 명령어를 실습할 수 있습니다.

---

## 5. Docker 명령어의 역할 이해하기

이번 실습에서 사용한 주요 Docker 명령어를 정리합니다.

| 명령어 | 역할 |
| --- | --- |
| `docker images` | 다운로드한 이미지 목록 확인 |
| `docker pull ubuntu` | Ubuntu 이미지 다운로드 |
| `docker run` | 컨테이너 생성 및 실행 |
| `docker ps` | 실행 중인 컨테이너 확인 |
| `docker ps -a` | 종료된 컨테이너까지 전체 확인 |
| `docker start ubuntu` | 종료된 컨테이너 다시 시작 |
| `docker exec -it ubuntu /bin/bash` | 실행 중인 컨테이너 내부 접속 |
| `docker stop ubuntu` | 컨테이너 중지 |
| `docker logs ubuntu` | 컨테이너 실행 로그 확인 |
| `docker rm ubuntu` | 컨테이너 삭제 |
| `docker rm -f ubuntu` | 실행 중인 컨테이너도 강제 삭제 |

### Image와 Container의 차이

| 구분 | Image | Container |
| --- | --- | --- |
| 의미 | 컨테이너 생성에 사용하는 이미지 | 이미지로 생성한 실행 환경 |
| 예시 | ubuntu:latest | ubuntu |
| 상태 | 다운로드된 파일 | 실행 중 또는 종료 |
| 삭제 명령어 | docker rmi | docker rm |

쉽게 설명하면 Image는 운영체제 환경을 만들기 위한 원본이고, Container는 그 원본을 이용해 실제 실행한 환경입니다.

---

## 6. 이번 실습에서 발생한 오류와 원인

### 오류 1. docker: command not found

```
zsh: command not found: docker
```

**원인**

Mac 터미널에서 Docker 명령어를 찾지 못한 상황입니다.

Docker CLI가 설치되지 않았거나 PATH 환경변수에 실행 파일 경로가 등록되지 않은 경우 발생할 수 있습니다.

**해결 방법**

Docker Desktop 설치 및 실행 여부를 확인합니다.

필요한 경우 다음 명령어로 PATH를 추가할 수 있습니다.

```
export PATH="$PATH:/Applications/Docker.app/Contents/Resources/bin"
```

현재 터미널에서 다시 다음 명령어를 실행합니다.

```
docker --version
```

### 오류 2. container is not running

```
Error response from daemon:
container is not running
```

**원인**

실행 중이지 않은 컨테이너에 접속하려고 했기 때문입니다.

예를 들어 다음과 같이 실행한 경우입니다.

```
docker run --name ubuntu ubuntu
```

이 명령어는 대화형 터미널 옵션인 `-it`가 없습니다.

Ubuntu 이미지의 기본 실행 명령은 Bash입니다. 하지만 입력을 받을 터미널이 연결되지 않았기 때문에 Bash가 종료되고 컨테이너도 종료될 수 있습니다.

이후 다음 명령어를 실행하면 오류가 발생합니다.

```
docker exec -it ubuntu /bin/bash
```

`docker exec`는 실행 중인 컨테이너 내부에서 추가 명령어를 실행하는 명령어이기 때문입니다.

**해결 방법**

기존 컨테이너를 삭제하고 대화형 터미널로 다시 실행합니다.

```
docker rm -f ubuntu
docker run -it --name ubuntu ubuntu:latest /bin/bash
```

### 오류 3. container name already in use

```
Conflict. The container name "/ubuntu" is already in use
```

**원인**

이미 ubuntu라는 이름의 컨테이너가 존재하기 때문입니다.

종료된 컨테이너도 삭제하지 않았다면 이름이 유지됩니다.

**해결 방법**

```
docker rm -f ubuntu
```

기존 컨테이너를 삭제한 다음 다시 생성합니다.

```
docker run -it --name ubuntu ubuntu:latest /bin/bash
```

### 오류 4. Exited (127)

```
STATUS: Exited (127)
```

**원인**

종료 코드 127은 일반적으로 실행하려는 명령어나 실행 파일을 찾지 못했을 때 발생합니다.

단순히 `exit`를 입력했다면 일반적으로 `Exited (0)`으로 종료되어야 합니다.

따라서 127이 표시된다면 다음 명령어로 실제 실행 로그를 확인해야 합니다.

```
docker logs ubuntu
```

종료 코드만 보고 정확한 원인을 단정하지 않아야 합니다.

### 오류 5. bash: command not found

```
bash: Rlawjdgns3#: command not found
```

**원인**

Ubuntu 터미널에서 `Rlawjdgns3#`라는 문자열을 명령어로 입력했기 때문입니다.

Linux 터미널에서는 입력한 문자열을 명령어로 해석합니다.

정상적으로 접속한 상태라면 다음과 같은 프롬프트가 표시됩니다.

```
root@컨테이너ID:/#
```

프롬프트 자체는 입력하는 명령어가 아닙니다.

---

## 7. 맥사용자에게 권장하는 Ubuntu 실습 방법

이번 교육은 Linux 기본 명령어를 학습하는 것이 목적이므로 다음 방식을 권장합니다.

### 최초 실행

```
docker run -it --name ubuntu ubuntu:latest /bin/bash
```

### Linux 실습

```
pwd
whoami
ls
uname -a
cat /etc/os-release
mkdir devops
cd devops
touch hello.txt
echo "Linux Practice" > hello.txt
cat hello.txt
```

### Ubuntu에서 빠져나오기

```
exit
```

### 기존 컨테이너 재접속

```
docker start ubuntu
docker exec -it ubuntu /bin/bash
```

### 실습 종료 후 컨테이너 삭제

```
exit
docker rm ubuntu
```

주의: 컨테이너를 삭제하면 컨테이너 내부에 저장한 데이터도 함께 삭제될 수 있습니다.

---

## 8. 추가 안내: Docker Desktop과 Ubuntu VM 중 무엇을 사용해야 할까요?

이번 교육에서 진행하는 Linux 기본 명령어 학습은 Docker Desktop의 Ubuntu 컨테이너만으로도 충분히 진행할 수 있습니다.

다만 다음과 같은 차이가 있습니다.

| 학습 내용 | Docker Ubuntu 컨테이너 | Ubuntu VM |
| --- | --- | --- |
| Linux 기본 명령어 | 가능 | 가능 |
| 디렉터리 및 파일 관리 | 가능 | 가능 |
| 사용자 및 권한 관리 | 일부 가능 | 가능 |
| 패키지 설치 | 가능 | 가능 |
| 프로세스 관리 | 일부 제한 | 가능 |
| systemd 및 서비스 관리 | 일반적인 컨테이너에서는 제한 | 가능 |
| Linux 커널 및 부팅 학습 | 제한 | 가능 |
| 독립적인 Linux 운영체제 관리 | 제한 | 가능 |

Ubuntu 운영체제 자체를 깊이 있게 학습해야 하는 경우에는 Multipass 또는 UTM과 같은 가상화 도구를 활용할 수 있습니다.

- Multipass: https://canonical.com/multipass
- UTM: https://mac.getutm.app/

단, 현재 진행하는 기본 Linux 명령어 실습을 위해 반드시 Ubuntu VM을 추가로 설치할 필요는 없습니다.

---

## 최종 정리

1. Windows와 macOS는 Linux 환경을 실행하는 방식이 다릅니다.
2. Windows 강사 환경은 WSL2를 이용하고, Mac 학생 환경은 Docker Desktop을 이용합니다.
3. Docker Desktop은 Ubuntu 자체가 아니라 Ubuntu 컨테이너를 실행하기 위한 도구입니다.
4. Ubuntu 컨테이너 내부에 접속하면 Mac과 Windows 모두 동일한 Linux 기본 명령어를 사용할 수 있습니다.
5. `docker run -it`는 Ubuntu 컨테이너를 생성하고 대화형 터미널로 접속하는 명령어입니다.
6. `exit`는 컨테이너 내부의 Bash를 종료하므로 컨테이너도 종료될 수 있습니다.
7. 종료된 컨테이너는 `docker start`와 `docker exec`를 이용해 다시 사용할 수 있습니다.

**이번 시간에서는 Docker 자체를 학습하는 것이 아니라 Docker를 통해 Ubuntu Linux 환경에 접속하여 Linux 명령어를 실습하는 것이 핵심이었습니다.**
