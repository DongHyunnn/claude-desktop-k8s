# k8s-pod

회사 쿠버네티스 포탈로 배포한 devcontainer 팟에 SSH로 접속하고, Claude Desktop Code 기능까지 연결해주는 맥용 통합 CLI.

```bash
k8s-pod install      # 한 번만: SSH 환경 구축
k8s-pod up           # 매일: 포워딩 시작
k8s-pod bootstrap    # 한 번만: Claude Code 설치 + OAuth 자동 완료
k8s-pod ssh          # 팟에 접속
k8s-pod down         # 작업 끝날 때
```

---

## 목차

1. [해결하는 문제](#해결하는-문제)
2. [설치](#설치)
3. [설정](#설정)
4. [최초 셋업 (한 번만)](#최초-셋업-한-번만)
5. [일상 사용](#일상-사용)
6. [Claude Desktop Code 연결](#claude-desktop-code-연결)
7. [명령어 레퍼런스](#명령어-레퍼런스)
8. [상태 파일 구조](#상태-파일-구조)
9. [트러블슈팅](#트러블슈팅)
10. [설계 결정 정리](#설계-결정-정리)

---

## 해결하는 문제

**환경 전제**:
- K8s devcontainer 팟 (Ubuntu 22.04, root 실행)
- `/root`가 NFS PVC로 영구 보존됨
- 다른 팀이 포탈로 배포를 관리하므로 **Deployment 편집 불가**
- **RBAC 제한으로 Secret/ConfigMap 생성 불가**, pods/services는 가능
- 팟 이미지에 sshd 미포함, Claude Code 미설치

**하고 싶은 것**:
1. 맥에서 `ssh` 한 줄로 팟 접속
2. Claude Desktop의 Code 기능을 팟에 연결 (원격 개발)
3. 팟이 재배포되어도 최소 명령으로 복구

**k8s-pod가 하는 일**:
- 팟 안에 **sshd 설치 + 자동 기동 스크립트**를 PVC(`/root`)에 심어둠 → 재배포에도 생존
- Claude Desktop이 요구하는 **non-root 유저(`dev`)** 자동 생성 (`/home/dev`를 PVC 안 경로로 심볼릭 링크)
- 맥↔팟 **포트 포워딩을 자동 재연결 루프**로 유지
- Claude Code의 **OAuth 인증 URL을 맥 브라우저에서 자동 오픈**

---

## 설치

### 전제 조건 (맥)

- `kubectl` (회사 K8s 클러스터에 접근 가능한 kubeconfig 설정 완료)
- `lsof`, `pgrep`, `pkill`, `open` (macOS 기본)
- `~/.ssh/id_ed25519` (없으면 `ssh-keygen -t ed25519`로 생성)

### k8s-pod 설치

```bash
mkdir -p ~/bin
mv ~/Downloads/k8s-pod ~/bin/k8s-pod   # 다운받은 스크립트를 ~/bin에
chmod +x ~/bin/k8s-pod
```

`~/bin`이 PATH에 없다면 (zsh 기준):
```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

확인:
```bash
k8s-pod help
```

---

## 설정

스크립트 상단의 6줄만 환경에 맞춰 수정하면 됩니다:

```bash
NAMESPACE="${K8S_POD_NAMESPACE:-your-namespace}"
DEPLOY_LABEL="${K8S_POD_LABEL:-app=devcontainer,username=your-name}"
LOCAL_PORT="${K8S_POD_LOCAL_PORT:-2222}"
SSH_ALIAS="${K8S_POD_SSH_ALIAS:-k8s-dev}"
```

- `DEPLOY_LABEL`은 팟을 찾을 때 쓰는 라벨 셀렉터. 팟 이름이 재배포마다 바뀌므로 라벨로 찾는 방식
- `SSH_ALIAS`는 `~/.ssh/config`에 자동 추가되는 alias 이름 — 바꾸면 `ssh <alias>`도 같이 바뀜
- `LOCAL_PORT`는 맥에서 쓰는 포트 — 다른 용도로 쓰고 있으면 변경

환경변수로 설정하는 방법 (스크립트 수정 없이):
```bash
export K8S_POD_NAMESPACE="my-ns"
export K8S_POD_LABEL="app=devcontainer,username=alice"
# ~/.zshrc 등에 추가하면 영구 반영
```

---

## 최초 셋업 (한 번만)

### 1단계: `install`

팟에 SSH 환경을 주입하고, 맥의 `~/.ssh/config`도 자동 설정합니다.

```bash
k8s-pod install
```

이 명령이 하는 일:
- 맥의 `~/.ssh/id_ed25519.pub`을 팟의 `/root/.ssh/authorized_keys`에 저장
- `/root/setup-ssh.sh` 스크립트를 팟에 생성 (sshd 기동 + dev 유저 생성 로직)
- `~/.ssh/config`에 `Host k8s-dev` 블록 추가 (User: `dev`, Port: `2222`, IdentityFile 등)

모두 멱등하므로 여러 번 실행해도 안전합니다.

### 2단계: `up`

```bash
k8s-pod up
```

이 명령이 하는 일:
- 팟에서 `/root/setup-ssh.sh` 실행 → sshd 기동, dev 유저 생성
- 맥 → 팟 포트 포워딩을 백그라운드 루프로 시작 (끊기면 자동 재연결)
- 로그는 `~/.k8s-pod/forward.log`에 쌓임

완료되면 `ssh k8s-dev`로 접속 가능:
```bash
k8s-pod ssh
# 또는
ssh k8s-dev
```

### 3단계: `bootstrap`

Claude Desktop Code 연동을 쓰려면 팟 안에 Claude Code가 설치/인증돼 있어야 합니다.

```bash
k8s-pod bootstrap
```

이 명령이 하는 일:
1. 팟에 Node.js LTS + `@anthropic-ai/claude-code` 설치 (이미 있으면 스킵)
2. `/usr/local/bin/claude`, `/usr/local/bin/node` 심볼릭 링크 생성 (non-interactive SSH에서도 PATH에 잡히도록)
3. 팟 안에서 `claude` 대화형 실행
4. OAuth URL이 출력되면 **맥 브라우저에서 자동 오픈**
5. 사용자가 브라우저에서 로그인 → 받은 코드를 현재 터미널에 붙여넣기
6. 인증 완료 후 `/exit` → 스크립트가 검증 후 종료

브라우저가 자동으로 안 열리면 화면에 뜬 URL을 직접 복사해 열면 됩니다.

---

## 일상 사용

```bash
# 아침: 작업 시작
k8s-pod up

# 팟 터미널이 필요할 때
k8s-pod ssh

# Claude Desktop Code 사용 (k8s-dev를 SSH 환경으로 선택)

# 저녁: 포워딩 정리
k8s-pod down
```

그 외:

```bash
k8s-pod status    # 지금 포워딩 + SSH 상태 한눈에
k8s-pod logs      # 포워딩 루프 로그 tail (끊김 원인 조사)
k8s-pod restart   # 포워딩 꼬였을 때
k8s-pod shell     # kubectl exec로 root 진입 (트러블슈팅)
k8s-pod doctor    # 환경 + 팟 상태 전체 진단
```

### 팟이 재배포된 경우

회사 포탈이 팟을 재배포하면 팟 이름이 바뀝니다. 하지만:
- `DEPLOY_LABEL` 셀렉터로 자동 탐색하므로 이름 바뀜 무관
- `/root/setup-ssh.sh`, `authorized_keys`, Claude Code, OAuth 인증 모두 **PVC에 영구 보존**

따라서 재배포 후엔 그냥:
```bash
k8s-pod up
```
한 번이면 전부 복구됩니다. `install`이나 `bootstrap`을 다시 실행할 필요 없음.

---

## Claude Desktop Code 연결

1. Claude Desktop → **Code 탭**
2. 세션 시작 영역의 **Environment 드롭다운** → **`+ Add SSH connection`**
3. 입력:

   | 필드 | 값 |
   |---|---|
   | Name | `Bertha Dev` (원하는 이름) |
   | SSH Host | `k8s-dev` |
   | SSH Port | (비움) |
   | Identity File | (비움) |

   Port/Key 비워두면 `~/.ssh/config`에서 읽음.

4. **새 세션 시작**:
   - Environment: `Bertha Dev` 선택
   - Project folder: `/home/dev/workspace`
   - Model: Sonnet 4.6 또는 Opus 4.7

5. 최초 실행 시 Desktop이 자체 CLI 번들(~230MB)을 팟 `/home/dev/.claude/remote/...`에 내려받습니다. 첫 응답이 몇 십 초 걸릴 수 있으나, 번들은 PVC에 보존되므로 다음부턴 빠름.

---

## 명령어 레퍼런스

### 셋업 명령

| 명령 | 설명 | 언제 |
|---|---|---|
| `install` | 맥과 팟의 SSH 환경 구축 | 맥 바꿨을 때 / 팟 처음 쓸 때 |
| `bootstrap` | 팟에 Node + Claude Code 설치 + OAuth | 팟 처음 쓸 때 (PVC라 재배포해도 재실행 불필요) |

### 런타임 명령

| 명령 | 설명 |
|---|---|
| `up` | sshd 기동 + 포워딩 루프 시작 |
| `down` | 포워딩 종료 + 포트 정리 |
| `restart` | down + up |
| `status` | 팟 / 포워딩 / SSH 상태 출력 |
| `ssh [args...]` | `ssh k8s-dev`와 동일. 포워딩 꺼져있으면 자동으로 `up` 실행 |
| `shell` | `kubectl exec`로 팟에 root 진입 |
| `logs` | 포워딩 루프 로그 tail -f |

### 유틸리티

| 명령 | 설명 |
|---|---|
| `doctor` | kubectl/SSH키/팟내 파일/dev유저/claude 바이너리 일괄 점검 |
| `help` | 전체 명령 목록 |

---

## 상태 파일 구조

```
~/.k8s-pod/
├── forward.log   # 포워딩 루프의 stdout/stderr (`logs` 명령으로 tail)
├── forward.pid   # 루프 PID
└── pod           # 최근 탐색된 팟 이름 (캐시)
```

`~/.ssh/config`에 추가되는 블록:
```
Host k8s-dev
    HostName 127.0.0.1
    Port 2222
    User dev
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
    ServerAliveCountMax 3
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

---

## 트러블슈팅

### `k8s-pod up` 시 "No pod found"

팟이 라벨 매칭 안 되거나, 네임스페이스 틀렸거나, kubeconfig 컨텍스트가 다른 클러스터를 가리키고 있을 수 있음.

```bash
k8s-pod doctor
kubectl config current-context
kubectl get pod -n <네임스페이스> -l <라벨>
```

### `ssh k8s-dev` 접속 실패

| 증상 | 원인 / 해결 |
|---|---|
| `Connection refused` | 포워딩이 죽음 → `k8s-pod restart` |
| `Permission denied (publickey)` | authorized_keys 주입 실패 또는 키 불일치 → `k8s-pod install` 재실행 |
| `Could not resolve hostname k8s-dev` | `~/.ssh/config` 미설정 → `k8s-pod install` |
| 패스프레이즈 반복 질문 | `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` |

### Claude Desktop Code가 "process exited with code 1"

`~/Library/Logs/Claude/ssh.log`를 확인:
```bash
grep "ccd-cli\|stderr\|exited" ~/Library/Logs/Claude/ssh.log | tail -20
```

흔한 패턴:

| stderr 메시지 | 원인 | 해결 |
|---|---|---|
| `--dangerously-skip-permissions cannot be used with root` | root 유저로 SSH 접속 중 | `~/.ssh/config`에 `User dev` 확인. 없으면 `k8s-pod install` |
| `command not found` | 번들이 실행 PATH 못 찾음 | 팟에 `/usr/local/bin/claude`, `/usr/local/bin/node` 심볼릭 링크 확인. 없으면 `k8s-pod bootstrap` |

### `bootstrap`에서 브라우저가 안 열림

OAuth URL 형식이 스크립트의 정규식에 안 걸리는 경우 발생. 터미널에 그대로 URL이 출력되므로 **수동으로 복사해서 열면 됩니다**. 인증 자체엔 영향 없음.

원하면 스크립트 내 `grep -oE 'https://[a-zA-Z0-9.-]*(anthropic\.com|claude\.com|claude\.ai)[...]'` 패턴을 수정.

### 포워딩이 자주 끊김

`~/.ssh/config`의 `ServerAliveInterval`을 `15`로 낮춤. 회사 VPN/프록시면 중간 idle timeout 때문일 수 있음.

백그라운드 루프 자체가 죽었는지는:
```bash
k8s-pod status
```
"Loop running (PID: ...)" 나오면 루프는 살아있음.

### 포트 2222가 이미 사용 중

```bash
k8s-pod down
# 그래도 안 되면 강제:
lsof -tiTCP:2222 -sTCP:LISTEN | xargs kill -9
```

### 인증 안 됐다고 나오는데 `claude` 직접 실행은 됨

dev 유저와 root 유저는 서로 다른 인증 파일을 갖습니다:
- root: `/root/.claude/.credentials.json`
- dev: `/home/dev/.claude/.credentials.json`

`bootstrap`은 dev 유저로 `claude`를 실행해 dev의 credential을 생성합니다. Desktop은 dev로 접속하므로 이쪽이 필요.

---

## 설계 결정 정리

| 결정 | 이유 |
|---|---|
| Deployment 수정 안 함, sshd 런타임 설치 | 포탈이 Deployment 편집 막음 |
| Secret 안 쓰고 authorized_keys 직접 주입 | RBAC가 Secret 생성 금지. `/root` PVC라 영구성 확보 |
| Service 안 만들고 pod로 직접 포워딩 | 라벨 셀렉터로 재배포 대응 가능. Service 있어도 과한 추상화 |
| dev 유저 추가 | Claude Desktop은 `--dangerously-skip-permissions` 플래그를 항상 붙이는데 CLI가 root + 이 플래그를 거부 |
| `/home/dev`를 `/root/dev-home` 심볼릭 링크로 | dev 홈을 PVC에 보존. 재배포 후에도 유지 |
| `StrictHostKeyChecking no` | 팟 재배포 시 host key 갱신. 개발 포워딩이라 수용 가능한 트레이드오프 |
| 포워딩 자동 재연결 루프 | `kubectl port-forward`는 idle/네트워크 변화에 약함 |
| `ssh -tt | tee log` 방식의 OAuth URL 캡처 | expect 없이 순수 bash로 구현. 터미널은 평소처럼 대화형 유지 |
| `install`과 `bootstrap` 분리 | `install`은 빠르고 순수 SSH. `bootstrap`은 네트워크 의존적이고 느림. 재시도 단위 분리 |

---

## 라이선스 / 기여

개인용 도구. 필요한 사람 가져다 쓰세요.

이 스크립트는 특정 환경(회사 K8s + 포탈 기반 devcontainer + PVC 마운트 경로 등)을 전제로 합니다. 다른 환경에서 쓰려면 상단 설정 + 팟 내 PVC 마운트 경로(`/root`)를 본인 환경에 맞게 조정 필요.
