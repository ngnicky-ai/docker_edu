# Docker Education (도커 교육/실습 자료)

이 저장소는 칼리 리눅스(Kali Linux) 환경에서 도커 컨테이너의 입문부터 중급 활용까지의 과정을 실습하고 공부할 수 있도록 작성된 마크다운(.md) 문서를 포함하고 있습니다.

## 📚 목차 및 교육 진행 과정

### 1. [도커 기초 입문 및 기본 명령어 (01_docker_basics.md)](./01_docker_basics.md)
* 도커(Docker)란 무엇인가?
* 칼리 리눅스에 도커 설치하기
* 기본 컨테이너 명령어 (`run`, `ps`, `logs`, `exec`)
* 간단한 백그라운드 컨테이너 실습

### 2. [도커 커스텀 이미지 제작 및 컴포즈 활용법 (02_docker_advanced.md)](./02_docker_advanced.md)
* 커스텀 이미지 빌드하기 (`Dockerfile` 작성)
* 컨테이너 환경의 데이터 관리 (Volume & Bind Mount)
* 다중 컨테이너 오케스트레이션 및 관리 (`Docker Compose`)
* 실전 예제 구축 (WordPress + MySQL 구성)

### 3. [도커 Nginx 로드 밸런싱 구축 (03_docker_load_balancing.md)](./03_docker_load_balancing.md)
* 리버스 프록시 및 로드 밸런서 개념 (Nginx)
* 다중 백엔드 컨테이너 분산 구성
* Docker Compose를 활용한 트래픽 분산(Round-Robin) 테스트

## 💻 실습 환경
- **Test OS**: Kali Linux (Debian 계열)
- **Engine**: Docker Engine & Docker Compose 플러그인 필요

> **기고자 & 소스**: 이 자료는 개인 및 사내 스터디 용도로 작성되었으며, 필요시 언제든지 포크(Fork)하여 사용할 수 있습니다.
