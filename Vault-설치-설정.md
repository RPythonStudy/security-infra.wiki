> 이 문서는 저자가 WSL2 Ubuntu에 vault server를 docker containder로 설치하는 방법을 정리한 것입니다. 
> 프로젝트 폴더에 docker-compose 파일로 구현되었고, 마운트 폴더는 자동화스크립트로 구현되어 있습니다.

### Vault CLI 설치
> auto unseal 기능 구현에 필요   
> sudo 권한으로 설치하고 wsl2에는 vaultadmin/vaultop 2단계 계정체계를 구현   

#### 설치여부 확인
```bahs
vault --version
```

#### 설치 스크립트
https://developer.hashicorp.com/vault/install?product=vault
- 패키지 서명키(GPG key)를 다운로드
```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vault
```
- 그러나 먹통이 되어 진행되지 않으므로 아래의 폴더를 만들고
```bash
sudo mkdir -p /usr/local/src/vault
```
- 설치파일을 저장한다.
```bash
sudo mv ~/vault_1.20.0_linux_amd64.zip /usr/local/src/vault/
```
해당폴더로 이동
```bash
cd /usr/local/src/vault/
```
압축해제
```bash
sudo unzip vault_1.20.0_linux_amd64.zip
```
바이너리를 시스템경로로 이동 설치
```bash
sudo mv vault /usr/local/bin/
```
검증
```bahs
vault --version
```
