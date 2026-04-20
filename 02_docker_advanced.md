# 도커(Docker) 초중급 과정: 커스텀 이미지 제작 및 배포

본 문서에서는 백엔드/프론트엔드 서비스를 띄우기 위한 **사용자 정의 이미지 제작(Dockerfile)** 방법과, 여러 컨테이너를 동시에 정의하고 관리하는 **도커 컴포즈(Docker Compose)** 구성 및 저장소 관리 방법에 대해 다룹니다.

---

## 1. 커스텀 이미지 만들기 (Dockerfile)

매번 이미지를 받고 직접 환경설정을 수정한 후 운영하긴 까다롭습니다. 때문에 인프라를 코드로 관리하듯 설정값들을 명세서 형태로 작성하는데, 이를 `Dockerfile`이라고 부릅니다.

### 1.1 Dockerfile 작성 예시
간단한 파이썬 기반 웹 서비스 앱을 감싸는 이미지를 만들어 보겠습니다.

먼저, 임의의 작업 디렉토리를 만드시고 아래와 같이 `main.py`와 `Dockerfile`을 작성합니다.

**`main.py`**
```python
from http.server import HTTPServer, BaseHTTPRequestHandler

class SimpleHTTPRequestHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b'Hello, Docker World!')

httpd = HTTPServer(('0.0.0.0', 8000), SimpleHTTPRequestHandler)
print("Server running on port 8000...")
httpd.serve_forever()
```

**`Dockerfile`**
```dockerfile
# 1. Base image (기반 이미지 정의)
FROM python:3.9-slim

# 2. 컨테이너 내부의 작업 디렉토리 지정
WORKDIR /app

# 3. 로컬의 main.py를 컨테이너의 /app 디렉토리로 복사
COPY main.py .

# 4. 포트 8000 노출 (문서화 목적)
EXPOSE 8000

# 5. 컨테이너가 켜질 때 실행될 기본 명령
CMD ["python", "main.py"]
```

### 1.2 이미지 빌드 밎 실행 (`docker build`)

작성된 도커파일을 바탕으로 이미지를 빌드합니다.

```bash
# 현재 디렉토리(.)에 있는 Dockerfile을 사용해 'my-python-app' 이라는 이름의(태그 지정) 이미지를 빌드
sudo docker build -t my-python-app:1.0 .

# 빌드된 이미지 확인
sudo docker images | grep my-python-app

# 이미지 실행
sudo docker run -d -p 8000:8000 my-python-app:1.0
curl http://localhost:8000   # 결과: Hello, Docker World!
```

---

## 2. 데이터 유지하기 (Volumes & Bind Mounts)

도커 컨테이너는 종료되거나 삭제되면 휘발성으로 데이터가 전부 날아갑니다. 영구적으로 데이터를 유지하기 위해서는 볼륨(Volume) 또는 바인드 마운트(Bind Mount)를 사용해야 합니다.

### 2.1 도커 볼륨 사용하기
도커 엔진 내부 영역에 데이터를 안전하게 보관합니다. 데이터베이스 컨테이너 구성에 적합합니다.

```bash
# 볼륨 생성
sudo docker volume create db_data

# 볼륨을 사용하여 MySQL 컨테이너 띄우기
sudo docker run -d --name my-db \
    -e MYSQL_ROOT_PASSWORD=secret \
    -v db_data:/var/lib/mysql \
    mysql:8.0
```

### 2.2 바인드 마운트 (Bind Mount) 사용하기
호스트 리눅스의 특정 디렉토리 경로를 컨테이너 경로에 그대로 연결합니다. 주로 실시간 코드 개발 및 로그 관리에 적합합니다.

```bash
# 호스트의 현재 디렉토리($PWD)를 Nginx의 웹루트 디렉토리에 마운트하여 컨테이너 실행
sudo docker run -d -p 8080:80 \
    -v $PWD/html:/usr/share/nginx/html \
    nginx
```

---

## 3. 도커 컨테이너 오케스트레이션 기초 (Docker Compose)

실제 서비스는 웹(Web) 단독으로만 돌지 않고 주로 Web 서버, WAS/API 서버, DB (데이터베이스)가 유기적으로 얽혀 동작하게 됩니다. `docker-compose`는 복수 개의 컨테이너 환경을 코드로 직관적으로 정의하게 도와줍니다.

### 3.1 Docker Compose 설치 (Kali Linux 기준)
```bash
# 최신 컴포즈 플러그인 설치
sudo apt install -y docker-compose-plugin

# 설치 확인
docker compose version
```

### 3.2 docker-compose.yml 작성

간단한 WordPress 환경(웹 + DB)을 한 번에 구성하는 스크립트 작성 예시입니다.

**`docker-compose.yml`**
```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: wp_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - wp_db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wp_web
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306 # 컨테이너 이름으로 핑/통신이 가능합니다.
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db

# 사용할 볼륨 정의
volumes:
  wp_db_data:
```

### 3.3 Compose 명령어

```bash
# 백그라운드 환경으로 구성된 모든 서비스들을 일괄 실행
sudo docker compose up -d

# 실행중인 서비스 상태 확인
sudo docker compose ps

# 구동된 컨테이너 전부 중지 후 제거 (네트워크 및 기본 데이터까지 삭제)
sudo docker compose down
```

### 결론
`Dockerfile`로는 개별적인 컨테이너 환경을 구축하고, `docker-compose.yml`은 이러한 다수의 컨테이너 환경들간의 연결고리와 네트워크 구성을 체계적으로 정의 및 관리하는 데에 쓰입니다.
