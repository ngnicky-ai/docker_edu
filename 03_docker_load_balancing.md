# 도커(Docker) 고급 과정: Nginx를 활용한 로드 밸런싱(Load Balancing) 구축

서비스의 트래픽이 많아질 것을 대비해 여러 대의 웹 서버(컨테이너)를 구동시켜 부하를 분산시키는 '로드 밸런싱' 환경을 구축해봅니다. 본 문서에서는 Docker Compose와 Nginx를 사용하여 라운드 로빈(Round-Robin) 방식으로 트래픽을 분산하는 실습을 진행합니다.

---

## 1. 실습 환경 구성 개요

로드밸런서는 들어오는 모든 HTTP 요청(Port 80)을 받아, 뒷단(Backend)에 있는 여러 대의 웹 서버 컨테이너(App 1, App 2, App 3 등)로 트래픽을 골고루 나누어줍니다.

*   `nginx` 컨테이너 (1대): 리버스 프록시 및 로드 밸런서 역할
*   `웹 애플리케이션` 컨테이너 (N대): 실제 요청을 처리하는 동일한 역할을 하는 백엔드 워커

### 1.1 작업 디렉토리 생성 및 이동

```bash
mkdir -p /home/kali/docker_edu/load_balancing_test
cd /home/kali/docker_edu/load_balancing_test
```

---

## 2. Nginx 설정 파일 (`nginx.conf`) 작성

Nginx가 요청을 받을 때, 백엔드 컨테이너 그룹인 `web-app`으로 트래픽을 전달하도록 설정 파일을 작성합니다.

**`nginx.conf`**
```nginx
events {}

http {
    # 'web-app' 이라는 이름으로 묶일 백엔드 서버 그룹 정의
    upstream web-app {
        # 각 서버 주소 (뒤에서 docker-compose가 알아서 컨테이너 3대를 web 서버로 할당시킵니다)
        server web_backend_1:80;
        server web_backend_2:80;
        server web_backend_3:80;
    }

    server {
        listen 80;

        location / {
            # 위에서 정의한 upstream 블록(web-app)으로 모든 트래픽을 토스(Proxy)
            proxy_pass http://web-app;
        }
    }
}
```

---

## 3. Docker Compose 설정 (`docker-compose.yml`)

Nginx 로드 밸런서 한 대와 백엔드 서비스를 할 웹 서버들을 동시에 구동시키기 위한 환경을 정의합니다. 백엔드 웹 서버로는 간단히 서버 IP를 반환하는 이미지를 사용하여, 어느 서버에서 응답이 왔는지 확인할 수 있게 구성합니다.

**`docker-compose.yml`**
```yaml
version: '3.8'

services:
  lb:
    image: nginx:latest
    container_name: nginx_loadbalancer
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web_backend_1
      - web_backend_2
      - web_backend_3

  web_backend_1:
    image: nginxdemos/hello:latest
    container_name: web_backend_1

  web_backend_2:
    image: nginxdemos/hello:latest
    container_name: web_backend_2

  web_backend_3:
    image: nginxdemos/hello:latest
    container_name: web_backend_3
```

> `nginxdemos/hello` 이미지는 접속할 때마다 해당 컨테이너의 내부 IP 주소와 서버 정보를 반환해 주는 아주 유용한 테스트용 컨테이너입니다.

---

## 4. 로드 밸런서 실행 및 분산 테스트

### 4.1 서비스 일괄 구동
```bash
# 백그라운드로 모든 컨테이너 시작
sudo docker compose up -d

# 구동 상태 확인
sudo docker compose ps
```

### 4.2 트래픽 분산(웹 요청) 테스트

리눅스의 `curl` 명령어를 사용하여 로드 밸런서 포트(8080)로 연속된 요청을 보내 봅니다.

```bash
# 약 5번 정도 curl 명령어를 반복 실행하여 응답 서버(Server address)가 바뀌는지 확인합니다.
curl -s http://localhost:8080 | grep "Server address:"
curl -s http://localhost:8080 | grep "Server address:"
curl -s http://localhost:8080 | grep "Server address:"
```

#### ✅ 예상 결과 (라운드 로빈)
응답 값 중 IP가 매번 다음과 같이 번갈아 가며 나옵니다.
*   Server address: 172.18.0.3:80
*   Server address: 172.18.0.4:80
*   Server address: 172.18.0.2:80

이는 한 대의 서버로 요청이 들어왔지만 각 컨테이너(web_backend 1~3)들이 공평하게 요청을 나누어 처리하고 있음을 의미합니다!

### 4.3 정리하기
실습이 완료되면 리소스를 위해 컴포즈를 내립니다.
```bash
sudo docker compose down
```

---
**요약:** 로드 밸런싱을 구축하면 서버 한 대의 컨테이너가 죽더라도 다른 컨테이너가 즉시 요청을 이어받을 수 있기 때문에 고가용성(HA)을 보장할 수 있습니다. 스케일 인아웃(Scale-In/Out)을 위해 `docker-compose up --scale web_backend=5` 와 같은 명령어를 곁들여서 구축하는 방법도 있습니다.
