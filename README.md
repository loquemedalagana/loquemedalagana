### 김승원 (Seong Won Kim)

**Security Engineer / DevSecOps · Full-Stack Background · 정보보안기사 (2026.12) · NCP-Security (2027.01)**

<img src="https://raw.githubusercontent.com/loquemedalagana/loquemedalagana/main/NCP-SEC.png" alt="NAVER Cloud Platform Certified Professional Security" height="40" />

웹 풀스택(TypeScript · Next.js · Nest.js) 실무 경험을 바탕으로 애플리케이션과 인프라 보안을 다룹니다. 실무에서 AWS 기반 배포 환경의 접근통제, HTTPS, 인증·세션 보안을 직접 구성하고 운영했으며, 현재는 웹/API 취약점 진단 자동화, 리눅스 네트워크 보안(IPsec · nftables), 쿠버네티스 East-West 트래픽 보안(Cilium) 검증 파이프라인을 구축하고 있습니다.

#### 실무 보안 · 인프라 경험
- **클라우드 및 접근통제:** AWS 담당 영역별 IAM 권한 분리, 프로젝트 단위 권한 격리, Secrets Manager를 활용한 시크릿 관리
- **전송 및 인증 보안:** ALB + ACM 기반 HTTPS 종단 구성, OAuth 2.0(2-legged/3-legged) 외부 API 연동, HttpOnly 쿠키 기반 세션 보호
- **배포 파이프라인:** GitHub Actions 기반 CI/CD 구축 및 환경별 시크릿 주입 자동화

```mermaid
flowchart LR
  dev["웹 풀스택 & 인프라 실무<br/>Next.js · Nest.js · AWS<br/>IAM · HTTPS · OAuth · CI/CD"]
  subgraph S["보안 엔지니어링 & 자동화 검증"]
    direction TB
    app["secure-enroll-demo<br/>웹·API 취약점 진단<br/>재현 스크립트 · CI 검증"]
    net["ipsec-gateway-lab<br/>IPsec(strongSwan) · nftables<br/>기본 거부 정책 · 패킷 검증"]
    k8s["k8s-eastwest-security-portfolio<br/>K8s East-West 보안<br/>Cilium NetworkPolicy"]
    cert["정보보안기사<br/>2026.12 취득"]
    ncp["NCP-Security<br/>2027.01 취득"]
  end
  dev --> app
  dev --> net
  dev --> k8s
  dev --> cert
  dev --> ncp
  classDef dev fill:#1D4ED8,stroke:#1E3A8A,stroke-width:2px,color:#FFFFFF
  classDef cert fill:#D97706,stroke:#92400E,stroke-width:2px,color:#FFFFFF
  classDef repo fill:#15803D,stroke:#14532D,stroke-width:2px,color:#FFFFFF
  class dev dev
  class cert,ncp cert
  class app,net,k8s repo
```

#### Security & Infrastructure Repositories

| 저장소 | 주요 내용 |
|---|---|
| [secure-enroll-demo](https://github.com/loquemedalagana/secure-enroll-demo)<br/>[![ci](https://github.com/loquemedalagana/secure-enroll-demo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/loquemedalagana/secure-enroll-demo/actions/workflows/ci.yml) | Next.js · Nest.js · PostgreSQL 기반 웹 애플리케이션의 주요 보안 취약점(접근통제 누락, IDOR, SQL Injection, 쿠키 보안 속성 미흡, CSRF, Stored XSS 등 8종)을 재현·진단·조치하고, 회귀 방지를 위해 CI 테스트로 검증하는 저장소. 결함별 진단 보고서와 재현 스크립트 포함 |
| [ipsec-gateway-lab](https://github.com/loquemedalagana/ipsec-gateway-lab)<br/>[![lab](https://github.com/loquemedalagana/ipsec-gateway-lab/actions/workflows/lab.yml/badge.svg)](https://github.com/loquemedalagana/ipsec-gateway-lab/actions/workflows/lab.yml) | Linux Network Namespace 기반 VPN 게이트웨이 검증 환경. strongSwan(IKEv2) IPsec ESP 터널과 nftables 기본 거부(Default Deny) 정책을 구성하고, 패킷 캡처 및 연결 매트릭스로 정책 동작을 자동 검증 |
| [k8s-eastwest-security-portfolio](https://github.com/loquemedalagana/k8s-eastwest-security-portfolio) | Kubernetes 클러스터 내부(East-West) 트래픽 통제 및 측면 이동(Lateral Movement) 방지를 위한 네트워크 보안 포트폴리오. Cilium NetworkPolicy 기반 최소 권한 통신 제어 및 정책 검증 구성. 법학 전공자와 협업해 설계 요소를 ISMS-P 인증기준 6개 항목에 매핑 |

#### Application Repositories

| 저장소 | 주요 내용 |
|---|---|
| [image-insight](https://github.com/loquemedalagana/image-insight)<br/>[![CI](https://github.com/loquemedalagana/image-insight/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/loquemedalagana/image-insight/actions/workflows/ci.yml) | JPG 이미지 메타데이터 및 EXIF 정보를 추출해 GraphQL API와 웹 갤러리로 제공하는 Next.js 15 단독 개발 프로젝트 |
| [wgpu_start](https://github.com/loquemedalagana/wgpu_start) | TypeScript와 WebGPU(WGSL)로 작성한 렌더링 실습(2023). 렌더 파이프라인, Depth Buffer, MVP(Model-View-Projection) 행렬을 구성해 3D 큐브를 렌더링 |

#### Tech Stack
- **Security & Infra:** RBAC/ABAC, OAuth 2.0, AWS(IAM, ALB, ACM, Secrets Manager), IPsec(strongSwan), nftables, Kubernetes NetworkPolicy(Cilium), GitHub Actions Hardening
- **Development:** TypeScript, React, Next.js, Nest.js, Spring, GraphQL, PostgreSQL
