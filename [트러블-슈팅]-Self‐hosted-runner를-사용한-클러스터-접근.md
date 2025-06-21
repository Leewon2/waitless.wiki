## Before(Gihhub-hosted runner )

- Github Actions의 기본 러너인 ubuntu-latest를 사용해서 배포 자동화 구축
  - Github-hosted runner는 EC2 내부 네트워크에 직접적인 접근이 불가능함

    - k8s API 서버에 접근 불가
    - 내부 프라이빗 IP를 인식하지 못했기 때문


```yaml
E0425 21:13:03.152411    3441 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://172.31.2.124:6443/api?timeout=32s\": dial tcp 172.31.2.124:6443: i/o timeout"
E0425 21:13:33.154188    3441 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://172.31.2.124:6443/api?timeout=32s\": dial tcp 172.31.2.124:6443: i/o timeout"
E0425 21:14:03.156369    3441 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://172.31.2.124:6443/api?timeout=32s\": dial tcp 172.31.2.124:6443: i/o timeout"
E0425 21:14:33.157891    3441 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://172.31.2.124:6443/api?timeout=32s\": dial tcp 172.31.2.124:6443: i/o timeout"
Unable to connect to the server: dial tcp 172.31.2.124:6443: i/o timeout
Error: Process completed with exit code 1.
```

<br>

## After(Self-hosted runner)


- 새로 TLS 인증서를 만들기엔 리스크가 크고 어렵다고 판단해 self-hosted runner 도입
- runner 자체를 k8s cluster 내부에 존재하도록 함

<br>

## 실행 과정

- Github에 self-hosted runner 등록
- ssh에 폴더 생성 및 등록

```yaml
# Create a folder
$ mkdir actions-runner && cd actions-runner
# Download the latest runner package
$ curl -o actions-runner-linux-x64-2.323.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.323.0/actions-runner-linux-x64-2.323.0.tar.gz
Copied! # Optional: Validate the hash
$ echo "0dbc9bf5a58620fc52cb6cc0448abcca964a8d74b5f39773b7afcad9ab691e19  actions-runner-linux-x64-2.323.0.tar.gz" | shasum -a 256 -c
# Extract the installer
$ tar xzf ./actions-runner-linux-x64-2.323.0.tar.gz
```

- runner 등록 스크립트 실행

```yaml
# Create the runner and start the configuration experience
$ ./config.sh --url https://github.com/teamsparta-hangry --token AZUPLIYFJTXLR3XWOWMEX6DIBQF5E
Copied!# Last step, run it!
$ ./run.sh
```
