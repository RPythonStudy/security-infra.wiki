# Bitwarden 서버 도커 설치 가이드 (WSL2 Ubuntu)

> 본 가이드는 WSL2 Ubuntu 환경에서 Bitwarden(오픈소스 버전) 서버를 **Docker**로 설치하는 표준 절차입니다.  
> 공식문서([공식 사이트](https://bitwarden.com/help/install-on-premise-linux/))를 참고하여, 의료 데이터/보안 인프라용으로 현장 실무에 맞게 작성되었습니다.

---

## 1. 시스템 요구사항

- WSL2 기반 Ubuntu (권장: 22.04 LTS)
- Docker 및 Docker Compose 설치됨  
  (참고: [Docker 공식 설치 가이드](https://docs.docker.com/engine/install/ubuntu/))

---

## 2. Bitwarden 서버용 폴더 준비

```bash
mkdir -p ~/bitwarden
cd ~/bitwarden

