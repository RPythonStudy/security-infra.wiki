# Bitwarden 서버 Docker 설치/운영 가이드 (WSL2 Ubuntu 표준)

> 이 문서는 WSL2 Ubuntu 등 리눅스 환경에서 Bitwarden 서버를 Docker 기반으로 설치, 운영, 유지보수하는 방법을 정리합니다.  
> 원문 공식문서: [Bitwarden Install On-Premise Linux](https://bitwarden.com/help/install-on-premise-linux/)

---

## 1. 사전 준비 (권장 사양)

| 항목     | 최소              | 권장             |
|----------|-------------------|------------------|
| CPU      | x64, 1.4GHz       | x64, 2GHz 듀얼코어 |
| 메모리   | 2GB RAM           | 4GB RAM          |
| 저장공간 | 12GB              | 25GB             |
| Docker   | Engine 26+, Compose (자동 포함) |

> **Tip:** 가상환경/서버 호스팅시 DigitalOcean도 추천.  
> WSL2에서도 원활히 동작합니다.

---

## 2. 설치 요약 (Quick TL;DR)

1. 도메인 설정 및 80/443 포트 오픈(필요시)
2. Docker, Docker Compose 설치
3. Bitwarden 전용 계정 및 디렉터리 생성
4. Bitwarden 설치용 **installation id**와 **key** 발급 ([발급 사이트](https://bitwarden.com/host))
5. Bitwarden 설치 및 설정파일 편집
6. 컨테이너 기동 및 접속 테스트
7. 정기 백업 및 업데이트 권장

---

## 3. 상세 설치 절차

### 3.1. 도메인 및 포트 준비

- 공식 도메인 없이도 설치 가능(테스트시 localhost/내부IP)
- 외부 공개 시 `bitwarden.example.com` 형태의 DNS 세팅, 80/443 포트 오픈 권장

### 3.2. Docker, Docker Compose 설치

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo apt install -y docker-compose-plugin
sudo docker --version
sudo docker compose version
