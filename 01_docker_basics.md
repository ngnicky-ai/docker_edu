# 도커(Docker) 기본 명령어 실습

이 문서는 칼리 리눅스 환경에서 도커(Docker)를 처음 접하는 사용자를 위한 **도커의 기본 개념과 컨테이너 활용법**에 대한 입문 과정을 다룹니다.

## 1. 도커(Docker) 소개
도커는 애플리케이션을 신속하게 구축, 테스트 및 배포할 수 있는 소프트웨어 플랫폼입니다. 도커는 소프트웨어를 **컨테이너(Container)**라는 표준화된 유닛으로 패키징하며, 이 컨테이너에는 라이브러리, 시스템 도구, 코드, 런타임 등 소프트웨어를 실행하는 데 필요한 모든 것이 포함되어 있습니다.

### 주요 개념
- **도커 이미지(Image)**: 컨테이너를 실행하기 위해 필요한 파일 시스템과 실행할 애플리케이션의 설정값을 포함한 읽기 전용 템플릿입니다.
- **도커 컨테이너(Container)**: 이미지를 실행한 상태로 독립된 환경에서 애플리케이션이 구동됩니다.
- **도커 허브(Docker Hub)**: 공식 및 개인이 만든 도커 이미지를 공유하고 다운로드할 수 있는 중앙 저장소입니다.

---

## 2. 도커 및 도커 엔진 설치 (Kali Linux 기준)

칼리 리눅스는 기본적으로 데비안(Debian) 계열이므로 `apt` 패키지 매니저를 통해 도커를 쉽게 설치할 수 있습니다.

```bash
# 패키지 매니저 업데이트
sudo apt update

# 도커 설치
sudo apt install -y docker.io

# 시스템 부팅 시 도커 서비스가 자동으로 시작되도록 활성화 및 서비스 시작
sudo systemctl enable docker --now

# 도커 서비스 상태 확인
sudo systemctl status docker

# 설치된 버전 확인
docker -v
```

> **참고:** 매번 `sudo`를 입력하기 번거롭다면 현재 사용자를 `docker` 그룹에 추가하세요.
> `sudo usermod -aG docker $USER` (적용 후 재로그인 필요)

---

## 3. 도커 기본 명령어 실습

### 3.1 컨테이너 실행하기 (`docker run`)

가장 기초적인 우분투 이미지나 Hello-world 이미지를 실행하여 도커 컨테이너를 구동해 봅니다.

```bash
# Hello-world 테스트 컨테이너 실행
sudo docker run hello-world

# 우분투 이미지 기반으로 bash 쉘 실행 (-it 옵션은 터미널 상호작용에 필수)
sudo docker run -it ubuntu /bin/bash
```
- `-i`: 상호 입출력을 가능하게 함.
- `-t`: tty (터미널) 할당.

(컨테이너 내부에서 `exit`을 입력하면 컨테이너는 종료와 함께 빠져나오게 됩니다.)

### 3.2 실행 중인 컨테이너 확인하기 (`docker ps`)
현재 실행 중이거나 종료된 컨테이너의 목록을 확인할 수 있습니다.

```bash
# 실행 중인 컨테이너만 확인
sudo docker ps

# 종료된 컨테이너를 포함한 모든 컨테이너 확인 (-a)
sudo docker ps -a
```

### 3.3 로컬 이미지 목록 확인하기 (`docker images`)
현재 시스템에 다운로드된 이미지들의 목록을 보여줍니다.

```bash
sudo docker images
```

### 3.4 컨테이너 관리 (중지, 시작, 삭제)

컨테이너를 정지하거나 다시 시작, 삭제하는 방법입니다.

```bash
# 컨테이너 중지 (CONTAINER ID 혹은 NAMES 사용)
sudo docker stop <컨테이너_ID_또는_이름>

# 컨테이너 다시 시작
sudo docker start <컨테이너_ID>

# 컨테이너 삭제 (삭제 시 컨테이너는 중지 상태여야 함)
sudo docker rm <컨테이너_ID>

# 종료된 모든 컨테이너 한 번에 삭제 구문 (도커 정리 시 편함)
sudo docker container prune
```

### 3.5 이미지 삭제 (`docker rmi`)
더 이상 사용하지 않는 이미지를 삭제하여 디스크 공간을 확보합니다. (이 이미지를 참조하는 컨테이너가 없어야 합니다)

```bash
sudo docker rmi <이미지_ID_또는_리포지토리:태그>
```

---

## 4. 백그라운드 구동과 로그 확인 (웹 서버 띄워보기)

간단한 Nginx 웹 서버를 도커를 활용하여 백그라운드 환경으로 띄우고 포트 포워딩을 해봅니다.

```bash
# Nginx 컨테이너를 백그라운드(-d)로 실행하고, 로컬 포트 8080을 컨테이너 80포트로 연결
sudo docker run -d -p 8080:80 --name my_nginx nginx

# 로컬호스트로 접속해 Nginx가 잘 뜨는지 확인
curl http://localhost:8080
```

#### 로그 확인 (`docker logs`)
백그라운드에서 실행중인 애플리케이션의 로그(오류 또는 접근 기록 등)를 볼 때 사용합니다.
```bash
sudo docker logs my_nginx
```

#### 돌아가는 컨테이너 속으로 접속하기 (`docker exec`)
이미 실행되어 있는 컨테이너 안으로 들어가 명령을 실행합니다. (중지되지 않습니다.)
```bash
# my_nginx 컨테이너의 bash 쉘 열기
sudo docker exec -it my_nginx /bin/bash
# (웹 서버 내부를 탐색하고 exit로 나옵니다)
```

---
**다음 스텝:** [02_docker_advanced.md](./02_docker_advanced.md) 과정을 통해 볼륨, 네트워크 등 고오급 활용법과 Dockerfile, Docker Compose 작성을 실습해 봅니다.
