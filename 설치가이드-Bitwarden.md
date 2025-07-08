### Bitwarden 서버 Docker 설치/운영 가이드 (WSL2 Ubuntu 표준)

> 이 문서는 리눅스 환경에서 Bitwarden 서버를 Docker 기반으로 설치, 운영, 유지보수하는 방법을 정리합니다. (저는 WSL2에 설치해도 구동되었습니다).  
> 원문 공식문서: [Bitwarden Install On-Premise Linux](https://bitwarden.com/help/install-on-premise-linux/)

---

### 1. 사전 준비 (권장 사양)

| 항목     | 최소              | 권장             |
|----------|-------------------|------------------|
| CPU      | x64, 1.4GHz       | x64, 2GHz 듀얼코어 |
| 메모리   | 2GB RAM           | 4GB RAM          |
| 저장공간 | 12GB              | 25GB             |
| Docker   | Engine 26+, Compose (자동 포함) |


---

### 2. 설치 요약 (Quick TL;DR)

1. 도메인 설정 및 80/443 포트 오픈(필요시)
2. Docker, Docker Compose 설치
3. Bitwarden 전용 계정 및 디렉터리 생성
4. Bitwarden 설치용 **installation id**와 **key** 발급 ([발급 사이트](https://bitwarden.com/host))
5. Bitwarden 설치 및 설정파일 편집
6. 컨테이너 기동 및 접속 테스트
7. 정기 백업 및 업데이트 권장

---

### 3. 상세 설치 절차

### 3.1. 도메인 및 포트 준비

- 공식 도메인 없이도 설치 가능(테스트시 localhost/내부IP)
- 외부 공개 시 `bitwarden.example.com` 형태의 DNS 세팅, 80/443 포트 오픈 권장

### 3.2. Docker, Docker Compose 설치
예시
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo apt install -y docker-compose-plugin
sudo docker --version
sudo docker compose version
```

### 3.3. Bitwarden 전용 사용자 및 디렉토리 생성 (Best Practice)

Bitwarden 공식 권장 방식에 따라,  
서버에서 Bitwarden만을 위한 전용 사용자 계정과 디렉토리를 생성하면  
보안 및 서비스 격리 측면에서 더 안전하게 운영할 수 있습니다.

### 3.3.1. Bitwarden 사용자 생성

```bash
sudo adduser bitwarden
```
비밀번호는 강력하게 설정해야 합니다. 개발단계에서는 편의를 위해 모든 비밀번호를 예를 들어서 mustchangePW1234* 로 통일해서 진행할 수도 있습니다.
```bash
sudo passwd bitwarden
```
Create a docker group (if it doesn’t already exist):
```bash
sudo groupadd docker
```
Add the bitwarden user to the docker group:
```bash
sudo usermod -aG docker bitwarden
```
Create a bitwarden directory:
```bash
sudo mkdir /opt/bitwarden
```
Set permissions for the /opt/bitwarden directory:
```bash
sudo chmod -R 700 /opt/bitwarden
```
Set the bitwarden user as owner of the /opt/bitwarden directory:
```bash
sudo chown -R bitwarden:bitwarden /opt/bitwarden
```

### bitwarden으로 계정변경
```bash
sudo su - bitwarden
```
```bash
cd /opt/bitwarden
```
설명대로 진행






 
