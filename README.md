# Vibe to Production — คู่มือติดตั้ง GitOps Pipeline

คู่มือนี้อธิบายวิธีติดตั้ง pipeline แบบ **Vibe Coding → Production** บน Kubernetes โดยใช้:

| Component| Description |
|-----------|---------|
| **GitHub Webhook** | รับ event เมื่อมี `git push` |
| **Argo Events** | EventSource + Sensor แปลง webhook เป็น trigger |
| **Argo Workflows** | Clone repo → BuildKit build → Push Docker image |
| **Argo CD Image Updater** | ตรวจ image ใหม่ → commit tag กลับ Git manifest |
| **Argo CD** | Sync manifest → Deploy ขึ้น cluster |

---

### Repos ที่เกี่ยวข้อง

|Link| Repo | เนื้อหา |
|------|------|---------|
|[Link](https://github.com/jojo-saritrat/vibe-01)| `vibe-01` | แอป (HTML + Dockerfile) — **trigger point** |
|[Link](https://github.com/jojo-saritrat/vibe-k8s-manifest)| `vibe-k8s-manifest` | Kubernetes manifest (Deployment, Service) — **source of truth สำหรับ deploy** |
|เราอยู่ที่นี่| `vibe-to-production` | คู่มือ + manifest ทั้งหมด (install, pipeline, argocd) |

---

## สิ่งที่ต้องเตรียมก่อนเริ่ม

- Kubernetes cluster ที่เข้าถึงได้ด้วย `kubectl`
- `kubectl` เวอร์ชันที่รองรับ cluster
- GitHub account + repo `vibe-01` (และ `vibe-k8s-manifest`)
- Docker Hub account สำหรับ push image
- SSH key หรือ GitHub PAT สำหรับ clone repo แบบ private

### ตรวจสอบ cluster

```bash
kubectl cluster-info
kubectl get nodes
```

---

## Phase 1 — ติดตั้ง Argo CD

### Step 1.1 สร้าง namespace และติดตั้ง

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f ./install/argocd-v3.4.4.yaml --server-side
```

### Step 1.2 รอ pod พร้อม

```bash
kubectl -n argocd wait --for=condition=Ready pod -l app.kubernetes.io/name=argocd-server --timeout=300s
kubectl -n argocd get pods
```

### Step 1.3 ดึงรหัส admin ครั้งแรก

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

> เก็บรหัสนี้ไว้ — ใช้ login UI ด้วย user `admin` password ได้ผลจากคำสั่งด้านบน

### Step 1.4 (Optional) เข้า Argo CD UI ผ่าน port-forward (กรณีไม่อยากสร้าง Ingress หรือ Gateway API)

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

เปิด https://localhost:8080 (ยอมรับ self-signed cert)

---

## Phase 2 — ติดตั้ง Argo Workflows

### Step 2.1 ติดตั้ง

```bash
kubectl create namespace argo
kubectl apply -n argo -f ./install/argo-workflow-v4.0.6.yaml --server-side
```

> ใน lab อาจเพิ่ม `--secure=false` หาก UI มีปัญหา TLS  
> Production ควรเปิด auth เต็มรูปแบบ

### Step 2.2 ตรวจสอบ

```bash
kubectl -n argo rollout status deployment/argo-server
kubectl -n argo get pods
```

### Step 2.4 (Optional) เข้า Argo Workflows UI

```bash
kubectl -n argo port-forward svc/argo-server 2746:2746
```

เปิด http://localhost:2746

---

## Phase 3 — ติดตั้ง Argo Events + EventBus

### Step 3.1 ติดตั้ง Argo Events controller

```bash
kubectl create namespace argo-events
kubectl apply -n argo-events -f ./install/argo-event-v1.9.6.yaml --server-side
```

### Step 3.2 ติดตั้ง EventBus (NATS — ใช้ส่ง event ภายในระบบ)

```bash
kubectl apply -n argo-events -f ./install/argo-event-eventbus.yaml --server-side
```

### Step 3.3 ตรวจสอบ EventBus

```bash
kubectl -n argo-events get eventbus
kubectl -n argo-events get pods
```

---

## Phase 4 — RBAC (ให้ Sensor สร้าง Workflow ได้)

```bash
# Sensor (argo-events) สร้าง Workflow ใน namespace argo
kubectl create clusterrolebinding argo-events-sa-admin-binding \
  --clusterrole=admin \
  --serviceaccount=argo-events:argo-events-sa

# Workflow pod ทำงานใน namespace argo
kubectl create rolebinding argo-default-admin-binding \
  --clusterrole=admin \
  --serviceaccount=argo:default \
  --namespace=argo
```

> Workshop ใช้ `admin` เพื่อความง่าย — Production ควรจำกัดสิทธิ์ให้แคบลง

---

## Phase 5 — สร้าง Secrets

### Step 5.1 GitHub Webhook Secret (HMAC)

Secret นี้ต้องตรงกับที่ตั้งใน GitHub Webhook **และ** ใน EventSource (`webhookSecret`)

```bash
# เปลี่ยน YOUR_WEBHOOK_SECRET เป็นข้อความอะไรก็ได้เช่น "nongkai-1234"
kubectl create secret generic github-secret -n argo-events \
  --from-literal=secret='YOUR_WEBHOOK_SECRET'
```

### Step 5.2 Docker Hub Secret (สำหรับ BuildKit push)

```bash
kubectl create secret docker-registry dockerhub-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=YOUR_DOCKERHUB_USER \
  --docker-password=YOUR_DOCKERHUB_TOKEN \
  --docker-email=YOUR_EMAIL \
  -n argo
```

> ใช้ **Access Token** ของ Docker Hub ไม่ใช่รหัสผ่าน account โดยตรง

### Step 5.3 GitHub Token สำหรับ clone repo ใน Workflow (private repo)

```bash
kubectl create secret generic argo-git-cred \
  --from-literal=password=YOUR_GITHUB_PAT \
  -n argo
```

> PAT ต้องมีสิทธิ์ `repo` (อ่าน source code)  
> ถ้า repo public อาจข้ามได้ แต่แนะนำให้ใช้ authenticated clone เสมอ

### Step 5.4 SSH Key สำหรับ Argo CD ดึง manifest repo

แก้ไข `argocd/argo-secret.yaml` ให้เป็น SSH key ของคุณ (อย่า commit key จริงลง public repo)

```bash
kubectl apply -n argocd -f ./argocd/argo-secret.yaml
```

หรือสร้างด้วย CLI:

```bash
kubectl create secret generic argo-git-cred -n argocd \
  --from-literal=url=git@github.com:YOUR_ORG/vibe-k8s-manifest.git \
  --from-literal=sshPrivateKey="$(cat ~/.ssh/id_ed25519)" \
  --from-literal=insecure=true \
  --from-literal=enableLfs=true
kubectl label secret argo-git-cred -n argocd \
  argocd.argoproj.io/secret-type=repository
```
**Note วิธีสร้าง Key**
```bash
ssh-keygen -t ed25519 -C "vibe-to-prod"
```

---

## Phase 6 — ติดตั้ง Argo CD Image Updater

```bash
kubectl apply -n argocd -f ./install/argocd-image-updater-v1.2.2.yaml
```

ตรวจสอบ:

```bash
kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-image-updater
```

---

## Phase 7 — Deploy EventSource และ Sensor

### Step 7.1 EventSource (รับ GitHub webhook)

```bash
kubectl apply -n argo-events -f ./eventsource.yaml
```

ไฟล์นี้กำหนด:
- Service port **12000**
- Endpoint **`/webhook`**
- Repo **`jojo-saritrat/vibe-01`**, event **`push`**
- Webhook secret จาก `github-secret`

> แก้ `owner` / `names` ในไฟล์ให้ตรงกับ GitHub org/repo ของคุณ

### Step 7.2 Sensor (trigger Argo Workflow)

> แก้ไข `username`, `password` ในไฟล์ให้เรียบร้อย ในกรณี production ให้เอา secret inject เข้ามา
> แก้ไข container registry

```bash
kubectl apply -n argo-events -f ./sensor-ci.yaml
```

Sensor จะ:
1. รับ event จาก EventSource `workshop-repo`
2. สร้าง Workflow ใน namespace `argo`
3. **Init container:** `git clone` + `git checkout` commit SHA
4. **Main container:** BuildKit build จาก Dockerfile → push `docker.io/jumpboxacademy/vibe-01:<commit-sha>`

> แก้ image name ใน `sensor-ci.yaml` ให้ตรงกับ Docker Hub ของคุณ

### Step 7.3 ตรวจสอบ

```bash
kubectl -n argo-events get eventsource,sensor
kubectl -n argo-events get svc
kubectl -n argo-events get pods
```

Service ที่ได้มักชื่อ:

```
github-listener-eventsource-svc   ClusterIP   ...   12000/TCP
```

---

## Phase 8 — ตั้งค่า Argo CD Application

### Step 8.1 สร้าง Application

```bash
kubectl apply -n argocd -f ./argocd/argo-app.yaml
```

`argo-app.yaml` ชี้ไปที่:
- **Source:** `vibe-k8s-manifest` repo
- **Destination:** namespace `default` ใน cluster
- **Sync policy:** automated + prune + selfHeal

### Step 8.2 ตั้งค่า Image Updater

```bash
kubectl apply -n argocd -f ./argocd/vibe-updater.yaml
```

Image Updater จะ:
- ตรวจ image `jumpboxacademy/vibe-01` บน Docker Hub
- ใช้ strategy `newest-build`
- Write-back tag ใหม่กลับ Git manifest ผ่าน secret `argo-git-cred`

### Step 8.3 ตรวจสอบใน Argo CD

```bash
kubectl -n argocd get applications
kubectl -n argocd describe application vibe-01-app
```

---

## Phase 9 — Expose EventSource ให้ GitHub เรียกได้

GitHub webhook ต้อง POST มาที่ URL สาธารณะ — เลือกวิธีใดวิธีหนึ่ง:

### ตัวเลือก A — Port-forward (ทดสอบ local)

```bash
kubectl -n argo-events port-forward svc/github-listener-eventsource-svc 12000:12000
```

Payload URL ชั่วคราว: `http://YOUR_PUBLIC_IP:12000/webhook`  
(ต้องมี tunnel เช่น ngrok ถ้า GitHub เรียกจาก internet)

```bash
ngrok http 12000
# ใช้ URL จาก ngrok + /webhook
```

### ตัวเลือก B — LoadBalancer Service

แก้ EventSource service type เป็น LoadBalancer หรือสร้าง Service แยก

### ตัวเลือก C — Ingress / Gateway (Production)

สร้าง Ingress ชี้ไป `github-listener-eventsource-svc:12000` path `/webhook`

---

## Phase 10 — ตั้งค่า GitHub Webhook

1. ไปที่ GitHub repo **`vibe-01`** → **Settings** → **Webhooks** → **Add webhook**
2. ตั้งค่าดังนี้:

| ฟิลด์ | ค่า |
|-------|-----|
| **Payload URL** | `https://<your-ingress-or-ngrok>/webhook` |
| **Content type** | `application/json` |
| **Secret** | ค่าเดียวกับ `YOUR_WEBHOOK_SECRET` ใน Step 5.1 |
| **SSL verification** | Enable (ถ้าใช้ HTTPS จริง) |
| **Events** | **Just the push event** |

3. กด **Add webhook** แล้วดู **Recent Deliveries** ว่าได้ `200 OK`

> URL ใน README เดิม `<github-listener-eventsource-svc:12000>` เป็น **ชื่อ service ภายใน cluster** — GitHub เรียกตรงไม่ได้ ต้อง expose ผ่าน Ingress/ngrok/LoadBalancer ก่อน

---

## Phase 11 — ทดสอบ End-to-End

### Step 11.1 Push code ไป vibe-01

```bash
cd vibe-01
# แก้ index.html หรือไฟล์อื่น
git add .
git commit -m "test: trigger pipeline"
git push origin main
```

### Step 11.2 ตรวจ webhook delivery

GitHub → Webhooks → Recent Deliveries → ต้องได้ **200**

### Step 11.3 ตรวจ Workflow

```bash
kubectl -n argo get workflows
kubectl -n argo logs -l workflows.argoproj.io/workflow --tail=50
```

Workflow สำเร็จเมื่อ:
- Clone repo ได้
- BuildKit build + push image `:commit-sha` สำเร็จ

### Step 11.4 ตรวจ Image Updater

```bash
kubectl -n argocd logs deploy/argocd-image-updater --tail=50
```

ควรเห็นการอัปเดต tag ใน `vibe-k8s-manifest`

### Step 11.5 ตรวจ Argo CD sync

```bash
kubectl -n argocd get application vibe-01-app -o yaml | grep -A2 sync
kubectl -n default get deploy,pods
```

### Step 11.6 เปิดแอป

```bash
kubectl -n default get svc vibe-01
# ถ้าเป็น LoadBalancer ใช้ EXTERNAL-IP
# หรือ port-forward:
kubectl -n default port-forward svc/vibe-01 8081:80
```

เปิด http://localhost:8081

---

## Flow สรุป (Step-by-Step ของ Pipeline)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub vibe-01
    participant ES as EventSource
    participant SN as Sensor
    participant WF as Argo Workflow
    participant DH as Docker Hub
    participant IU as Image Updater
    participant Git as vibe-k8s-manifest
    participant CD as Argo CD
    participant Pod as Pod vibe-01

    Dev->>GH: git push
    GH->>ES: POST /webhook (push event)
    ES->>SN: event via EventBus
    SN->>WF: create Workflow
    WF->>GH: git clone + checkout SHA
    WF->>DH: buildkit push image:SHA
    IU->>DH: detect newest tag
    IU->>Git: commit updated image tag
    CD->>Git: sync manifest
    CD->>Pod: rollout new Deployment
```

---

## ไฟล์ Config สำคัญ (Quick Reference)

> ทุกไฟล์อยู่ใน repo **`vibe-to-production`** — `cd vibe-to-production` ก่อนรันคำสั่งด้านล่าง

### โครงสร้างไฟล์

```
vibe-to-production/
├── README.md
├── eventsource.yaml              # GitHub webhook listener
├── sensor-ci.yaml                # Trigger BuildKit workflow
├── argocd/
│   ├── argo-secret.yaml          # Git SSH cred สำหรับ Argo CD
│   ├── argo-app.yaml             # Application → vibe-k8s-manifest
│   └── vibe-updater.yaml         # Image updater config
└── install/                      # Manifest pin version จาก upstream
    ├── argocd-v3.4.4.yaml
    ├── argo-workflow-v4.0.6.yaml
    ├── argo-event-v1.9.6.yaml
    ├── argo-event-eventbus.yaml
    └── argocd-image-updater-v1.2.2.yaml
```

### ตาราง Apply

| ไฟล์ | Namespace | คำสั่ง |
|------|-----------|--------|
| `install/argocd-v3.4.4.yaml` | `argocd` | `kubectl apply -n argocd -f ./install/argocd-v3.4.4.yaml --server-side` |
| `install/argo-workflow-v4.0.6.yaml` | `argo` | `kubectl apply -n argo -f ./install/argo-workflow-v4.0.6.yaml --server-side` |
| `install/argo-event-v1.9.6.yaml` | `argo-events` | `kubectl apply -n argo-events -f ./install/argo-event-v1.9.6.yaml --server-side` |
| `install/argo-event-eventbus.yaml` | `argo-events` | `kubectl apply -n argo-events -f ./install/argo-event-eventbus.yaml --server-side` |
| `install/argocd-image-updater-v1.2.2.yaml` | `argocd` | `kubectl apply -n argocd -f ./install/argocd-image-updater-v1.2.2.yaml --server-side` |
| `eventsource.yaml` | `argo-events` | `kubectl apply -n argo-events -f ./eventsource.yaml` |
| `sensor-ci.yaml` | `argo-events` | `kubectl apply -n argo-events -f ./sensor-ci.yaml` |
| `argocd/argo-secret.yaml` | `argocd` | `kubectl apply -n argocd -f ./argocd/argo-secret.yaml` |
| `argocd/argo-app.yaml` | `argocd` | `kubectl apply -n argocd -f ./argocd/argo-app.yaml` |
| `argocd/vibe-updater.yaml` | `argocd` | `kubectl apply -n argocd -f ./argocd/vibe-updater.yaml` |

### Secrets (สร้างด้วย kubectl — ไม่มีไฟล์ใน repo)

| Secret | Namespace | ใช้กับ |
|--------|-----------|--------|
| `github-secret` | `argo-events` | GitHub webhook HMAC (ตรงกับ EventSource `webhookSecret`) |
| `dockerhub-secret` | `argo` | BuildKit push image |
| `argo-git-cred` | `argo` | Workflow clone private repo (GitHub PAT) |
| `argo-git-cred` | `argocd` | Argo CD + Image Updater ดึง/push manifest (SSH) |

> ไฟล์ใน `install/` เป็น manifest ที่ pin version จาก upstream — เนื้อหาเทียบเท่ากับ link ติดตั้งในแต่ละ Phase ของคู่มือ

---

## Troubleshooting

### Webhook ได้ 404 / Connection refused

- ตรวจว่า EventSource pod รัน: `kubectl -n argo-events get pods`
- ตรวจ URL ลงท้าย `/webhook` ถูกต้อง
- ตรวจว่า expose service ออก internet แล้ว (ngrok/Ingress)

### Webhook ได้ 401 / Invalid signature

- Secret ใน GitHub ต้องตรงกับ `github-secret` ใน cluster
- ลบแล้วสร้าง secret ใหม่ทั้งสองฝั่ง

### Workflow ล้มเหลวตอน clone

- สร้าง `argo-git-cred` ใน namespace `argo` (Step 5.3)
- ตรวจ PAT ยังไม่หมดอายุและมีสิทธิ์อ่าน repo

### Workflow ล้มเหลวตอน push image

- ตรวจ `dockerhub-secret` ใน namespace `argo`
- ตรวจ username/image name ใน `sensor-ci.yaml`
- BuildKit ต้อง `privileged: true` — บาง cluster มี Pod Security จำกัด

### Argo CD sync ไม่ได้

- ตรวจ `argo-git-cred` ใน namespace `argocd` (SSH key)
- ตรวจ repo URL ใน `argo-app.yaml` ตรงกับ secret
- `kubectl -n argocd describe application vibe-01-app`

### Image Updater ไม่อัปเดต manifest

- ตรวจ logs: `kubectl -n argocd logs deploy/argocd-image-updater`
- ตรวจ `writeBackConfig` ชี้ secret ถูก namespace
- ตรวจ image name ใน deployment ตรงกับ `vibe-updater.yaml`

### Sensor ไม่ trigger Workflow

```bash
kubectl -n argo-events logs deploy/eventbus-controller --tail=30
kubectl -n argo-events logs deploy/sensor-controller --tail=30
kubectl -n argo-events describe sensor github-sensor
```

---

## Variant: VCF 9.x (Security Policy เข้มงวด)

ถ้า cluster มี Pod Security / VCF 9.x ใช้ไฟล์แยก:

| ไฟล์ | หมายเหตุ |
|------|----------|
| `vibe-to-production-vcf9/eventsource-vcf9.yaml` | EventSource + securityContext |
| `vibe-to-production-vcf9/sensor-ci-vcf9.yaml` | Sensor + Workflow แบบ non-root / seccomp |
| `argocd-vcf9/*.yaml` | ชี้ manifest repo `vibe-k8s-vcf9` |
| `vibe-k8s-vcf9/` | Deployment + security patch |

```bash
kubectl apply -n argo-events -f vibe-to-production-vcf9/eventsource-vcf9.yaml
kubectl apply -n argo-events -f vibe-to-production-vcf9/sensor-ci-vcf9.yaml
kubectl apply -n argocd -f argocd-vcf9/
```

---

## Checklist ก่อน Workshop

- [ ] Argo CD pods Running
- [ ] Argo Workflows pods Running
- [ ] Argo Events + EventBus Running
- [ ] RBAC bindings สร้างแล้ว
- [ ] Secrets ครบ: `github-secret`, `dockerhub-secret`, `argo-git-cred` (argo + argocd)
- [ ] EventSource + Sensor Applied
- [ ] Argo CD Application + Image Updater Applied
- [ ] GitHub webhook ชี้ URL สาธารณะ + secret ตรงกัน
- [ ] ทดสอบ push แล้ว workflow สำเร็จ
- [ ] Argo CD sync แล้ว pod ขึ้นใหม่

---

## คำสั่ง Quick Copy (ติดตั้งทั้งหมดตามลำดับ)

```bash
cd vibe-to-production

# Phase 1-3: Core platforms
kubectl create namespace argocd
kubectl apply -n argocd -f ./install/argocd-v3.4.4.yaml --server-side

kubectl create namespace argo
kubectl apply -n argo -f ./install/argo-workflow-v4.0.6.yaml --server-side
kubectl patch deployment argo-server -n argo --type='json' -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/args", "value": ["server", "--auth-mode=server"]}]'

kubectl create namespace argo-events
kubectl apply -n argo-events -f ./install/argo-event-v1.9.6.yaml --server-side
kubectl apply -n argo-events -f ./install/argo-event-eventbus.yaml --server-side

# Phase 4: RBAC
kubectl create clusterrolebinding argo-events-sa-admin-binding --clusterrole=admin --serviceaccount=argo-events:argo-events-sa
kubectl create rolebinding argo-default-admin-binding --clusterrole=admin --serviceaccount=argo:default --namespace=argo

# Phase 5: Secrets (แก้ค่าก่อนรัน!)
kubectl create secret generic github-secret -n argo-events --from-literal=secret='YOUR_WEBHOOK_SECRET'
kubectl create secret docker-registry dockerhub-secret --docker-server=https://index.docker.io/v1/ --docker-username=YOUR_USER --docker-password=YOUR_TOKEN --docker-email=YOUR_EMAIL -n argo
kubectl create secret generic argo-git-cred --from-literal=password=YOUR_GITHUB_PAT -n argo

# Phase 6-8: Updater + App configs
kubectl apply -n argocd -f ./install/argocd-image-updater-v1.2.2.yaml --server-side
kubectl apply -n argo-events -f ./eventsource.yaml
kubectl apply -n argo-events -f ./sensor-ci.yaml
kubectl apply -n argocd -f ./argocd/argo-secret.yaml
kubectl apply -n argocd -f ./argocd/argo-app.yaml
kubectl apply -n argocd -f ./argocd/vibe-updater.yaml
```

จากนั้นตั้ง GitHub webhook และ expose EventSource ตาม Phase 9–10
