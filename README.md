# 👋 안녕하세요, 지민입니다

**"클라우드 인프라를 코드로 정의하고, 장애를 디버깅하며, 아키텍처 결정을 내리는 엔지니어"**

집에서 운영하는 Kubernetes 클러스터에서 **54일째 무중단** 운영 중입니다.
지금 보시는 이 프로필도, 제 블로그도 모두 홈서버 위에서 돌아갑니다.

---

## 🚀 What I Do

🏠 **Homelab Kubernetes 클러스터 운영**
- 베어메탈 3노드 클러스터 직접 구축
- 54일 무중단 운영 (99.9% Uptime)
- Cilium + Istio Service Mesh
- GitOps 자동 배포 (ArgoCD)

☁️ **Cloud Infrastructure**
- AWS EKS Multi-AZ (99.9% SLA)
- Terraform IaC (40+ 리소스 관리)
- Jenkins + ArgoCD CI/CD 파이프라인
- Full-Stack Observability

🛡️ **Deep Dive Troubleshooting**
- Cilium vs Istio 계층 분리 (L3/L4 vs L7)
- MySQL + Envoy Proxy 충돌 해결
- NetworkPolicy 디버깅

---

## 📝 Blog: [blog.jiminhome.shop](https://blog.jiminhome.shop)

실패와 해결 과정을 기록합니다. "튜토리얼 따라하기"가 아닌, **실제 운영 경험**을 공유합니다.

### 대표 포스트

**[Deep Dive: Cilium vs Istio 계층 분리 여정](https://blog.jiminhome.shop/study/layer-separation/)**
- 문제: blog.jiminhome.shop 사이트 다운
- 원인: Cilium NetworkPolicy L7 오버엔지니어링
- 해결: L3/L4(Cilium)와 L7(Istio) 역할 분리
- 배운 것: "Right Tool for the Right Job"

**[MySQL + Istio Sidecar 충돌 해결기](https://blog.jiminhome.shop/study/mysql-istio/)**
- 문제: JDBC 연결 timeout
- 원인: Envoy Proxy가 MySQL 프로토콜 파싱 실패
- 해결: MySQL Pod sidecar 제외
- 배운 것: Service Mesh ≠ 만능 해결책

**[홈서버 54일 무중단 운영기](https://blog.jiminhome.shop/projects/homelab/)**
- 도전: 베어메탈 K8s로 99.9% Uptime 달성
- 문제: 정전, 네트워크 끊김, 디스크 고장
- 해결: UPS, Longhorn 3-replica, ArgoCD selfHeal
- 배운 것: 클라우드 SLA의 소중함

👉 **Hosted on Homelab Kubernetes** - 블로그 자체가 인프라 증명

---

## 🛠️ Tech Stack

### Infrastructure as Code
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)

### Container & Orchestration
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cilium](https://img.shields.io/badge/Cilium-F8C517?style=flat-square&logo=cilium&logoColor=black)
![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white)

### Observability
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white)

### CI/CD
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

### Cloud
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=wlals2&show_icons=true&theme=tokyonight&hide_border=true&bg_color=1a1b27&title_color=70a5fd&icon_color=bf91f3&text_color=38bdae)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=wlals2&layout=compact&theme=tokyonight&hide_border=true&bg_color=1a1b27&title_color=70a5fd&text_color=38bdae)

---

## 🎯 Current Focus

- 🔥 Homelab K8s 클러스터 무중단 운영 (54일째)
- 📊 Full-Stack Observability (Prometheus + Loki + Jaeger)
- 🛡️ Service Mesh 운영 (Cilium + Istio)
- 📚 Kafka Event-Driven Architecture 학습

---

## 📫 Contact

- 📧 **Email**: wlals2@naver.com
- 💼 **Blog**: [blog.jiminhome.shop](https://blog.jiminhome.shop)
- 🏠 **Homelab**: [아키텍처 문서](https://blog.jiminhome.shop/architecture/)
- 📚 **Docs**: [GitHub Docs](https://github.com/wlals2/blogsite/tree/main/docs)

---

<div align="center">

**"이론과 실전의 간극을 메우는 엔지니어가 되고 싶습니다."**

*Built with passion · Deployed with GitOps · Hosted on Homelab*

</div>
