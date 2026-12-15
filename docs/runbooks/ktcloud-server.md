# kt cloud 서버 만들기

kt cloud에서 손으로 하는 일은 1번과 2번이 전부입니다. 콘솔에서 무언가 바꾸면 이 표도 같이 고칩니다. 이 문서만 보고 똑같이 다시 만들 수 있어야 합니다.

## 1. 콘솔에서 서버 만들기

| 항목 | 값 |
|---|---|
| Tier | TODO: 세 대를 같은 Tier에 둡니다 |
| 서버 이름 | kt-1, kt-2, kt-3 |
| 운영체제와 사양 | TODO: Ubuntu, 2 vCPU와 4GB 이상 |
| SSH 키페어 | TODO: 키 이름. 키 파일은 저장소에 올리지 않습니다 |
| 사설 IP | kt-1: TODO / kt-2: TODO / kt-3: TODO |
| 공인 IP | kt-1에만 연결합니다. 공개 저장소이므로 주소는 team 저장소에 적습니다 |

같은 Tier 안의 서버끼리는 방화벽을 열지 않아도 통신합니다.

## 2. 방화벽 열기

처음에는 밖으로 나가는 통신도 막혀 있습니다.

| 방향 | 출발지 | 목적지 | 포트 | 쓰는 곳 |
|---|---|---|---|---|
| 나가기 | 서버 Tier | 외부 전체 | TCP 80, 443 / UDP 53, 123 | 설치, GitHub, S3, 관제탑 |
| 들어오기 | 외부 전체 | kt-1 | TCP 80, 443 | 서비스 |
| 들어오기 | 2번, 4번 담당의 IP만 | kt-1 | TCP 22 | Ansible 접속 |

들어오는 규칙은 공인 IP에 접속 설정(포트 포워딩)을 먼저 한 다음 추가합니다.

## 3. 접속 확인

```bash
ssh -i ~/.ssh/ktcloud.pem ubuntu@공인IP
curl -I https://github.com    # kt-1 안에서 실행. 응답이 오면 나가는 통신이 열린 것입니다
```

로그인 이름은 고른 운영체제 이미지에 따라 다를 수 있습니다. 다르면 인벤토리의 `ansible_user`도 같이 바꿉니다.

## 4. k3s 설치

공식 플레이북 [k3s-ansible](https://github.com/k3s-io/k3s-ansible)을 씁니다. 내 컴퓨터의 리눅스나 맥에서 실행하고, 윈도우라면 WSL에서 실행합니다.

```bash
cd ansible    # infra 저장소 안에서 실행
python3 -m venv ~/ansible && source ~/ansible/bin/activate
pip install ansible netaddr
ansible-galaxy collection install -r requirements.yml

cp inventory/ktcloud.example.yml inventory/ktcloud.yml    # 파일을 열어 TODO를 채웁니다
ansible k3s_cluster -i inventory/ktcloud.yml -m ping      # 세 대 모두 pong이 나와야 합니다
ansible-playbook k3s.orchestration.site -i inventory/ktcloud.yml
```

설치가 끝나면 확인합니다. 세 대가 모두 `Ready`면 성공입니다.

```bash
ansible server -i inventory/ktcloud.yml -b -a "k3s kubectl get nodes"
```

이후 `kubectl`은 kt-1에 접속해서 씁니다. 플레이북이 바로 쓸 수 있게 설정해 둡니다.

## 5. 걸리기 쉬운 곳

- **세 대 모두 밖으로 나갈 수 있어야 합니다.** 설치 파일을 각 서버가 직접 내려받습니다. 다운로드 단계에서 멈추면 나가는 방화벽부터 봅니다.
- **`api_endpoint`는 kt-1의 사설 IP입니다.** 서버끼리는 이 주소의 6443 포트로 붙습니다. 공인 IP를 넣으면 kt-2와 kt-3이 합류하지 못합니다.
- **처음부터 다시 하려면** 아래 명령을 씁니다. 클러스터와 그 안의 데이터가 모두 지워집니다.

```bash
ansible-playbook k3s.orchestration.reset -i inventory/ktcloud.yml
```

## 노트북에서 먼저 연습하기

`inventory/laptop.example.yml`을 `inventory/laptop.yml`로 복사해 채우고, 4번 명령에서 `ktcloud.yml`만 `laptop.yml`로 바꿔 실행합니다.

| 노트북 메모리 | 구성 |
|---|---|
| 8GB | 가상머신 없이 우분투에 k3s 한 대. 인벤토리에서 `agent` 부분을 지웁니다 |
| 16GB 이상 | 가상머신 2대(각 4GB). kt cloud와 같은 모양으로 연습합니다 |
