### Bitwarden 서버 Docker 설치

> 이 문서는 저자가 WSL2 Ubuntu에 Bitwarden server를 docker containder로 설치하는 방법을 정리한 것입니다. 
> Bitwarden 설치문서에는 WSL2 Ubuntu에 설치하는 방법이 별도 없었기 때문에 [Bitwarden Install On-Premise Linux](https://bitwarden.com/help/install-on-premise-linux/)를 참고하여 진행했습니.
> 위 공식문서에서는 bitwarden 계정을 docker group에 속하도록 설정하라고 되어 있지만 저자는 이렇게 하지 않고 자동화 스크립트 시에 sudoers에 추가하는 방법을 사용하였습니다 (sudoers에 추가하는 것이 보안상 더 안전한 것으로 여겨지기 때문입니다.)

---

### 1. 사전 준비 (권장 사양)

| 항목     | 최소              | 권장             |
|----------|-------------------|------------------|
| CPU      | x64, 1.4GHz       | x64, 2GHz 듀얼코어 |
| 메모리   | 2GB RAM           | 4GB RAM          |
| 저장공간 | 12GB              | 25GB             |
| Docker   | Engine 26+, Compose (자동 포함) |


---

### 2. 설치 요약

1. 도메인 설정 및 80/443 포트 오픈(필요시)
2. Docker, Docker Compose 설치
3. Bitwarden 전용 계정 및 디렉터리 생성
4. Bitwarden 설치용 **installation id**와 **key** 발급 ([발급 사이트](https://bitwarden.com/host))
5. Bitwarden 설치 및 설정파일 편집
6. 컨테이너 기동 및 접속 테스트
7. 정기 백업 및 업데이트 권장

---

### 3. 상세 설치 절차

#### 3.1. 도메인 및 포트 준비

- 공식 도메인 없이도 설치 가능(테스트시 localhost/내부IP)
- 외부 공개 시 `bitwarden.example.com` 형태의 DNS 세팅, 80/443 포트 오픈 권장

#### 3.2. Docker, Docker Compose 설치
기존의 설치된 것을 사용

#### 3.3. Bitwarden 전용 사용자 및 디렉토리 생성 (Best Practice)

Bitwarden 공식 권장 방식에 따라,  
서버에서 Bitwarden만을 위한 전용 사용자 계정과 디렉토리를 생성하면  
보안 및 서비스 격리 측면에서 더 안전하게 운영할 수 있습니다.

##### 3.3.1. Bitwarden 사용자 생성

```bash
sudo adduser bitwarden
```
#### 3.3.2. 비밀번호 생성
비밀번호는 강력하게 설정해야 합니다. 개발단계에서는 편의를 위해 모든 비밀번호를 예를 들어서 mustchangePW1234* 로 통일해서 진행할 수도 있습니다.
```bash
sudo passwd bitwarden
```
#### 3.3.3. Create a bitwarden directory:
```bash
sudo mkdir /opt/bitwarden
```
#### 3.3.4. Set permissions for the /opt/bitwarden directory:
```bash
sudo chmod -R 700 /opt/bitwarden
```
#### 3.3.5. Set the bitwarden user as owner of the /opt/bitwarden directory:
```bash
sudo chown -R bitwarden:bitwarden /opt/bitwarden
```
### 3.4. 설치

#### 3.4.1. bitwarden으로 계정변경
```bash
sudo su - bitwarden
```
#### 3.4.2. 설치폴더로 이동
```bash
cd /opt/bitwarden
```
#### 3.4.3. 설치파일 다운로드
```bash
curl -Lso bitwarden.sh "https://func.bitwarden.com/api/dl/?app=self-host&platform=linux" && chmod 700 bitwarden.sh
```
#### 3.4.4. 자동스크립트로 설치
```bash
./bitwarden.sh install
```
- database이름을 입력하라고 할 때 기본값인 vault는 이미 다른 컨테이너 이름이므로 bitwarden_db를 입력하도록 합니다.
#### 3.4.5 installation id & key
https://bitwarden.com/host/
- Enter your installation key: 
- Enter your installation key:

#### 3.4.6. self-certificate
Do you want to generate a self-signed SSL certificate? (y/n): Y

### 3.5. 도커 컨테이너 실행
```bash
./bitwarden.sh start
```
### 3.6. 도커 컨테이너 종료
```bash
./bitwarden.sh stop
```
### 3.7. 도커 컨테이너 실행 검증
- sudo 권한이 있는 개발자계정의 터니멀에서 아래의 명령을 수행해야 합니다. (공식 매뉴얼에서는 docker group에 bitwaarden 게정이 속하므로 `docker ps`가 가능하지만 저자는 docker group에 bitwarden 계정을 소속시키지 않았기 때문에 bitwarden 계정에서는 docker ps 실행되지 않기 때문입니다.)
```bash
sudo docker ps
```


### Bitwarden CLI 설치 설정

https://bitwarden.com/help/cli/#config
#### 서버와 연결
```bash
bw config server https://localhost
```





 
