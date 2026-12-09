# kubeadm으로 홈랩 장비 3대에 Kubernetes 고가용성 클러스터 구축하기

미니 PC 두 대와 Raspberry Pi 4 한 대에 **컨트롤 플레인 3개로 구성된 Kubernetes 클러스터**를 만들었다. Mac에서는 가상 IP(VIP) 하나로 접속하고, 세 장비 모두 일반 워크로드를 실행할 수 있게 했다. 첫 노드가 `Ready`가 되는 과정부터 Nginx Pod가 어느 장비에 배치되는지까지 따라간 실습이다.

## 구현 단계

| 단계 | 작업 대상 | 상태 | 작업 내용과 검증 결과 |
| --- | --- | --- | --- |
| 1. 노드와 런타임 준비 | 세 장비 | **완료** | containerd의 CRI를 활성화하고 runc의 cgroup 드라이버를 `systemd`로 맞췄다. 세 노드에 kubeadm·kubelet·kubectl v1.37.3을 설치했다. |
| 2. 첫 컨트롤 플레인과 VIP | g3s | **완료** | kube-vip와 `kubeadm init`으로 공통 API 주소를 구성했다. Flannel 설치 전에도 VIP를 통한 노드 조회는 성공했고, 설치 후 `g3s`가 `Ready`가 됐다. |
| 3. 컨트롤 플레인 확장 | m80q-server → rpi4-server | **완료** | 두 장비를 차례로 합류시켰다. 최종 화면에서 노드 3대가 모두 `Ready`이고 etcd 멤버 3개의 Raft index가 일치했다. |
| 4. Mac에서 앱 배포 | Mac · homelab | **완료** | VIP로 접속해 `web-test`를 배포했다. Nginx Pod는 `m80q-server`에서 실행됐고 `web-test` Service에는 클러스터 내부 주소와 80번 포트가 할당됐다. |

[![Mac의 노드 3대, g3s의 kube-vip Lease, m80q-server의 etcd Raft 상태, rpi4-server에서 조회한 Pod와 Service](screenshot/kubeadm-cluster-complete.png)](screenshot/kubeadm-cluster-complete.png)

*2026-12-09 실습 완료 화면. 오른쪽 위의 VIP 보유자는 `m80q-server`이고, 왼쪽 아래에서 `LEADER`로 표시된 etcd 주소는 `g3s`의 `10.10.10.40:2379`다. 오른쪽 아래의 `NODE` 열을 보면 각 Pod가 실제로 실행된 장비를 알 수 있다.*

## 타임라인

| 시점 | 관찰한 변화 |
| --- | --- |
| 2026-12-09 01:34 · 완료 화면 촬영 | Mac에서 `homelab` 컨텍스트로 노드 3대를 조회했다. kube-vip와 Flannel은 노드마다 하나씩, CoreDNS 두 개는 모두 `g3s`에서 실행 중이었다. |
| 노드 합류 | `m80q-server`는 가입 12초 뒤 조회했을 때 `NotReady`였다가 `Ready`로 바뀌었다. 이어서 arm64인 `rpi4-server`를 같은 클러스터에 합류시켰다. |
| 첫 노드 초기화 | `g3s`에서 VIP 후보로 ARP 탐사 3회를 보내 응답이 없는 것을 확인했다. kube-vip를 준비하고 API를 시작한 뒤 Flannel을 설치했다. |

작업 중 사용한 명령과 당시 터미널 출력은 [실습 대화 원문](https://chatgpt.com/share/6b18e6fe-1554-83e8-b653-10537a393eef)에서 확인할 수 있다.

## 디렉토리 구조

```text
.
├── README.md
├── diagrams/
│   └── control-plane-nodes.svg       # 장비별 구성 요소와 VIP 보유 관계
└── screenshot/
    └── kubeadm-cluster-complete.png    # 네 터미널에서 확인한 최종 상태
```

## 아키텍처

### 장비별 구성과 VIP

[![홈랩 장비별 구성도. 세 장비에 kube-vip와 컨트롤 플레인이 있고, m80q-server가 VIP를, g3s가 etcd 리더를 맡았다.](diagrams/control-plane-nodes.svg)](diagrams/control-plane-nodes.svg)

Mac이 `10.10.10.254:6443`으로 보낸 요청은 **실선**을 따라 VIP 보유자인 `m80q-server`의 API 서버에 도달했다. **점선**은 다른 두 장비가 Lease를 인계받았을 때의 경로다. 새 보유자의 kube-vip가 같은 VIP를 자신의 LAN 인터페이스에 붙이고 ARP로 알리므로 Mac은 같은 주소를 계속 사용한다.

각 장비의 kubelet은 containerd를 통해 로컬 정적 Pod를 실행한다. kube-apiserver·kube-controller-manager·kube-scheduler·etcd는 kubeadm이 구성하고, kube-vip는 실습에서 추가했다. Flannel과 kubeadm 기본 구성의 kube-proxy는 각각 DaemonSet으로 배치된다. 그림의 etcd 리더와 DNS·앱 Pod 위치는 완료 스크린샷을 기준으로 표시했다.

| 노드 | LAN IP | 아키텍처 | 운영체제 | 촬영 당시 역할 |
| --- | --- | --- | --- | --- |
| `g3s` | `10.10.10.40` | amd64 | Ubuntu 26.04 LTS | 첫 컨트롤 플레인, etcd 리더, CoreDNS Pod 2개 |
| `m80q-server` | `10.10.10.30` | amd64 | Ubuntu 24.04.4 LTS | VIP 보유, etcd 팔로워, Nginx Pod |
| `rpi4-server` | `10.10.10.50` | arm64 | Ubuntu 24.04.4 LTS | 세 번째 컨트롤 플레인, etcd 팔로워 |

### API 요청과 앱 트래픽 경로

```mermaid
flowchart LR
    mac["Mac · kubectl"] --> vip["API VIP<br/>10.10.10.254:6443"]
    vip --> api["m80q-server<br/>kube-apiserver"]
    api --> m["m80q-server<br/>로컬 etcd"]
    m <-->|Raft| g["g3s<br/>etcd 리더"]
    g <-->|Raft| r["rpi4-server<br/>etcd"]

    client["클러스터 내부 클라이언트"] --> svc["web-test · ClusterIP<br/>10.109.169.224:80"]
    svc --> pod["m80q-server · Nginx Pod<br/>10.244.1.2:80"]
```

세 장비가 각각 API 서버와 로컬 etcd 멤버를 실행하는 **stacked etcd** 구성이다. kube-vip가 Lease를 획득한 장비에서 VIP를 ARP로 알리면 Mac의 API 요청이 그 장비로 간다. etcd는 별도로 리더를 선출하며, 멤버 3개 중 2개가 합의하면 쓰기를 확정할 수 있다. 앱에 접속하는 Pod는 CoreDNS에서 `web-test`의 주소를 얻고 Service를 통해 Nginx에 도달한다. [kubeadm HA 토폴로지](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/) · [kube-vip ARP 모드](https://kube-vip.io/docs/modes/arp/)

## 설치 및 구현 절차

아래 주소와 버전은 실습값이다. 다른 LAN에서 재현할 때는 노드별 IP와 인터페이스를 바꾸고, 세 노드가 공유할 VIP 하나를 DHCP 할당 범위에서 제외한다. Pod 대역(`10.244.0.0/16`)과 Service 대역(`10.96.0.0/12`)은 LAN·VPN·기존 컨테이너 네트워크와 겹치지 않게 정한다.

### 1. 세 노드의 네트워크와 containerd 준비

1. 공유기에 각 노드의 LAN IP를 예약한다. 각 노드에서 `ip -4 route get <다른 노드의 LAN IP>`로 `dev`와 `src`를 확인한다. 실습에서 `g3s`의 장치는 `wlp1s0`, 주소는 `10.10.10.40`이었다. VIP를 올리기 전에 `g3s`에서 `sudo arping -D -I wlp1s0 -c 3 10.10.10.254`로 중복 사용 여부를 점검한다.
2. 세 장비에서 `sudo swapoff -a`를 실행하고 `/etc/fstab`의 swap 항목을 주석 처리한다. `net.ipv4.ip_forward = 1`을 `/etc/sysctl.d/99-kubernetes.conf`에 저장하고 `sudo sysctl --system`으로 적용한다. Flannel용 `br_netfilter`를 `sudo modprobe br_netfilter`로 로드하고 `/etc/modules-load.d/kube-flannel.conf`에도 모듈명을 기록한다.
3. 세 노드에서 containerd 2.x를 준비한다. `/etc/containerd/config.toml`이 없는 장비에서만 `containerd config default`로 기본 파일을 만든다. 기존 파일에서는 `disabled_plugins`의 CRI 항목을 제거하고 아래 runc 설정을 반영한다. 실습에서 `m80q-server`는 containerd가 이미 실행 중이었지만 CRI가 비활성화돼 있었다. [Kubernetes 컨테이너 런타임 설정](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)

```toml
# /etc/containerd/config.toml · containerd 2.x, 설정 형식 v3
[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

```bash
sudo systemctl enable --now containerd
sudo systemctl restart containerd
sudo ctr plugins ls | grep -w cri
sudo containerd config dump | grep -E 'disabled_plugins|SystemdCgroup'
```

CRI 플러그인의 상태가 `ok`이고 runc의 `SystemdCgroup`이 `true`인지 확인한다. 세 장비에 같은 Kubernetes 마이너 버전의 패키지 저장소를 등록하고 같은 패치 버전을 설치한다. [kubeadm 설치 문서](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

<details>
<summary>Ubuntu에서 실습 버전(v1.37.3) 설치하기</summary>

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo install -d -m 0755 /etc/apt/keyrings
repo=https://pkgs.k8s.io/core:/stable:/v1.37/deb
curl -fsSL "$repo/Release.key" | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes.gpg] $repo/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
pkg=$(apt-cache madison kubeadm | awk '$3 ~ /^1\.37\.3-/ {print $3; exit}')
test -n "$pkg" && sudo apt-get install -y "kubeadm=$pkg" "kubelet=$pkg" "kubectl=$pkg" &&
  sudo apt-mark hold kubeadm kubelet kubectl
sudo systemctl enable kubelet
kubeadm version -o short
```

</details>

### 2. kube-vip를 준비하고 g3s에서 첫 컨트롤 플레인 시작

세 노드에서 kube-vip v1.3.2의 정적 Pod 매니페스트를 만든다. 아래 `LAN_IF`에는 **현재 장비에서 다른 노드로 연결되는 인터페이스**를 넣는다. 먼저 각 노드의 홈 디렉토리에 운영용 파일을 준비한다. [kube-vip 정적 Pod 설치](https://kube-vip.io/docs/installation/static/)

```bash
VIP=10.10.10.254
LAN_IF=wlp1s0  # g3s의 값. 다른 노드에서는 1단계에서 확인한 dev로 변경
IMAGE=ghcr.io/kube-vip/kube-vip:v1.3.2
sudo ctr -n k8s.io images pull "$IMAGE"
sudo ctr -n k8s.io run --rm --net-host "$IMAGE" vip-manifest /kube-vip manifest pod \
  --interface "$LAN_IF" --address "$VIP" --controlplane --arp --leaderElection \
  --namespace kube-system --k8sConfigPath /etc/kubernetes/admin.conf > "$HOME/kube-vip.yaml"
```

**첫 노드인 `g3s`에서만** 초기화 중에 쓸 `super-admin.conf`를 호스트에서 마운트한다. kubelet이 감시하는 경로에 이 파일을 설치한 뒤 `kubeadm init`을 실행한다.

```bash
sed 's|path: /etc/kubernetes/admin.conf|path: /etc/kubernetes/super-admin.conf|' \
  "$HOME/kube-vip.yaml" > "$HOME/kube-vip-bootstrap.yaml"
sudo install -D -m 600 "$HOME/kube-vip-bootstrap.yaml" /etc/kubernetes/manifests/kube-vip.yaml
```

<details>
<summary>g3s의 초기화 설정 · ~/kubeadm-init.yaml</summary>

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: "10.10.10.40"
  bindPort: 6443
nodeRegistration:
  name: g3s
  criSocket: unix:///run/containerd/containerd.sock
  taints: []
  kubeletExtraArgs:
    - name: node-ip
      value: "10.10.10.40"
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.37.3
controlPlaneEndpoint: "10.10.10.254:6443"
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
```

</details>

```bash
sudo kubeadm config validate --config "$HOME/kubeadm-init.yaml" &&
  sudo kubeadm init --config "$HOME/kubeadm-init.yaml" --upload-certs
```

초기화에 성공하면 출력된 가입 토큰, CA 공개키 해시, 인증서 키를 다음 노드 가입에 사용한다. VIP로 첫 노드가 조회되면 kube-vip의 호스트 마운트를 운영용 `admin.conf`로 전환한다.

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf --server=https://10.10.10.254:6443 get nodes -o wide
sudo install -m 600 "$HOME/kube-vip.yaml" /etc/kubernetes/manifests/kube-vip.yaml
```

### 3. Flannel 설치 후 나머지 두 노드 합류

`g3s`에서 Flannel v0.28.11을 한 번 적용한다. 매니페스트의 Pod 대역은 초기화 설정의 `podSubnet`과 일치해야 한다. 새 노드가 합류하면 같은 DaemonSet이 그 노드에도 Flannel Pod를 띄운다. [Flannel 설치 문서](https://github.com/flannel-io/flannel)

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf apply \
  -f https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf wait --for=condition=Ready node/g3s --timeout=180s
```

`m80q-server`, `rpi4-server` 순서로 한 대씩 가입한다. 각 장비에서 `sudo install -m 600 /dev/null /run/kubeadm-join.yaml`로 설정 파일을 만들고 `sudoedit /run/kubeadm-join.yaml`로 아래 값을 채운다. `apiServerEndpoint`는 공통 VIP이고, `advertiseAddress`와 `node-ip`는 가입할 장비 자신의 LAN 주소다. [kubeadm 고가용성 클러스터 구성](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)

<details>
<summary>두 번째 노드의 가입 설정 · rpi4-server에서는 이름과 노드 IP 두 곳을 변경</summary>

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: JoinConfiguration
discovery:
  bootstrapToken:
    apiServerEndpoint: "10.10.10.254:6443"
    token: "<가입 토큰>"
    caCertHashes:
      - "sha256:<CA 공개키 해시>"
controlPlane:
  certificateKey: "<인증서 키>"
  localAPIEndpoint:
    advertiseAddress: "10.10.10.30"
    bindPort: 6443
nodeRegistration:
  name: m80q-server
  criSocket: unix:///run/containerd/containerd.sock
  taints: []
  kubeletExtraArgs:
    - name: node-ip
      value: "10.10.10.30"
```

</details>

```bash
sudo kubeadm join --config /run/kubeadm-join.yaml &&
  sudo install -D -m 600 "$HOME/kube-vip.yaml" /etc/kubernetes/manifests/kube-vip.yaml
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf wait --for=condition=Ready "node/$(hostname -s)" --timeout=180s
```

### 4. Mac에서 homelab 접속과 앱 배포

`g3s`에서 Mac 전용 kubeconfig를 발급한다. 실습 계정은 홈랩 관리자 권한을 사용한다. 이 파일에는 개인 키가 들어 있으므로 발급할 때부터 소유자만 읽을 수 있게 한다.

```bash
(umask 077 && sudo kubeadm kubeconfig user --config "$HOME/kubeadm-init.yaml" \
  --client-name homelab-mac --org kubeadm:cluster-admins > "$HOME/homelab-mac.conf")
```

이제 Mac의 터미널에서 실행한다. 홈랩 설정을 별도 파일로 선택하면 기존 클러스터 컨텍스트도 보존된다.

```bash
mkdir -p "$HOME/.kube"
(umask 077 && scp sancho@10.10.10.40:homelab-mac.conf "$HOME/.kube/homelab.conf")
chmod 600 "$HOME/.kube/homelab.conf"
export KUBECONFIG="$HOME/.kube/homelab.conf"
kubectl config rename-context "$(kubectl config current-context)" homelab
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
kubectl get nodes -o wide
```

API 주소가 `https://10.10.10.254:6443`이고 노드 3대가 `Ready`이면 Nginx를 배포한다. `-o wide`의 `NODE` 열에서 실제 배치 위치를 확인한다.

```bash
kubectl create deployment web-test --image=nginx:stable-alpine
kubectl rollout status deployment/web-test --timeout=180s
kubectl expose deployment web-test --type=ClusterIP --port=80 --target-port=80
kubectl get pods -l app=web-test -o wide
kubectl get service web-test
```

완료 화면에 기록된 결과는 Pod `Running`과 Service `10.109.169.224:80`이다. DNS와 HTTP 응답까지 시험하려면 같은 네임스페이스에서 아래 명령을 실행한다. Nginx 기본 페이지가 출력되면 이름 조회부터 Service를 거친 요청까지 성공한 것이다.

```bash
kubectl run web-client --rm -i --restart=Never --image=busybox:1.36 \
  --command -- wget -qO- http://web-test
```

### 5. VIP 보유자와 etcd 리더 대조

Mac의 `homelab` 컨텍스트에서 다음 두 출력을 비교한다. 첫 번째는 VIP를 광고하는 노드를, 두 번째는 etcd 쓰기를 조율하는 멤버를 보여준다.

```bash
kubectl -n kube-system get lease plndr-cp-lock \
  -o 'custom-columns=HOLDER:.spec.holderIdentity,LEASE-SEC:.spec.leaseDurationSeconds,TRANSITIONS:.spec.leaseTransitions'
kubectl -n kube-system exec etcd-m80q-server -- etcdctl \
  --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key --write-out=table endpoint status --cluster
```

촬영 시점의 Lease는 `m80q-server / 15초 / 전환 2회`였다. etcd 세 멤버의 term은 `2`, Raft index는 `21618`이었고 `.40`만 리더였다. 다른 시점에 조회하면 보유자와 인덱스는 달라질 수 있다.

<details>
<summary>추가 실습 · VIP 인계를 직접 확인하는 방법</summary>

1. Mac에서 `kubectl get nodes`와 `kubectl -n kube-system get pods -o wide`로 노드 3대가 `Ready`이고 kube-vip Pod 3개가 `Running`인지 확인한다. 위 Lease 명령으로 현재 보유자를 찾는다.
2. 그 장비의 **고정 LAN IP**로 SSH 접속한다. `sudo mv /etc/kubernetes/manifests/kube-vip.yaml /etc/kubernetes/kube-vip.yaml.hold`로 해당 장비의 kube-vip만 잠시 멈춘다.
3. Mac에서 같은 VIP로 Lease와 노드를 다시 조회한다. 다른 장비의 이름이 보유자로 표시되고 노드 조회가 성공하면 공통 주소를 통한 API 접속이 인계된 것이다.
4. 원래 장비에서 `sudo mv /etc/kubernetes/kube-vip.yaml.hold /etc/kubernetes/manifests/kube-vip.yaml`로 복구한 뒤, kube-vip Pod 3개가 다시 `Running`인지 확인한다.

</details>

## 기술적 고민과 학습 기록

- **API가 응답하는데 왜 첫 노드는 `NotReady`였을까?** kube-vip와 API 서버는 호스트 네트워크에서 먼저 시작할 수 있다. 그래서 Mac과 같은 LAN에서 쓸 API 주소는 이미 유효했다. 이어서 Pod 네트워크를 담당하는 Flannel을 설치하자 `kubectl wait`가 `node/g3s condition met`을 반환했다.
- **세 대가 모두 컨트롤 플레인인데 Nginx는 어디서 실행될까?** 초기화와 가입 설정에 `taints: []`를 지정해 일반 Pod도 배치할 수 있게 했다. 실제로 스케줄러가 Nginx를 배정한 곳은 `m80q-server`였고, CoreDNS 복제본 두 개는 `g3s` 한 대에 모여 있었다. 복제본 수와 배치 위치는 각각 확인해야 한다.
- **VIP Lease의 15초는 어떤 시간일까?** 보유자가 갱신하는 Lease의 유효 시간이다. 실제 API 중단 시간을 측정하려면 VIP로 요청을 반복하면서 보유자 변경 전후의 마지막 성공과 첫 복구 응답을 기록해야 한다. 완료 화면에는 촬영 시점까지의 전환 횟수가 남아 있다.
- **`--upload-certs`의 2시간이 지나면 기존 노드도 영향을 받을까?** 2시간은 새 컨트롤 플레인에 인증서를 전달하기 위해 올린 Secret의 기본 보관 시간이다. 이미 합류한 노드는 로컬 인증서를 사용한다. 나중에 컨트롤 플레인을 추가할 때는 인증서 묶음을 다시 업로드해 새 키로 가입시킨다. [kubeadm 인증서 공유](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)
# kubeadm-cluster-start
