### 김승원 (Seong Won Kim)

**웹 개발 → 보안 엔지니어 · 정보보안기사 보유(2026.12)**

보안을 중요하게 여기는 선임들에게 배웠고, 그 습관으로 작은 팀의 배포 환경을 직접 구성했습니다. 개발자 시절 주력 스택인 웹 프론트엔드와 REST API를 대상으로 흔히 발생할 수 있는 상황을 가정하여 취약점을 재현하고 진단해 고치는 저장소를 만들었습니다.

- **진행 중인 취약점 진단:** 직접 만든 웹(Next.js)과 REST API(Nest.js)에서 접근통제 누락, IDOR, SQL 인젝션, HttpOnly 속성이 없는 쿠키 등 결함 6개를 재현하고, 결함마다 진단 보고서(재현 절차, 원인, 조치)를 작성. 다음 순서는 CSRF와 저장형 XSS
- **실무에서 직접 구성한 것:** HTTPS(ALB + ACM), 개별 IAM 사용자 분리, GitHub Actions 배포와 시크릿 주입, OAuth 로그인과 HttpOnly 쿠키
- **실무에서 사용한 환경:** 프로젝트 범위로 제한된 최소 권한 IAM, Secrets Manager, OAuth 2-legged/3-legged 외부 API 연동

```mermaid
flowchart LR
  dev["웹 개발 실무<br/>프론트엔드 · REST API<br/>배포 · HTTPS · IAM · OAuth"]
  subgraph S["보안 전환: 자격 공부와 저장소를 병행"]
    direction TB
    cert["정보보안기사 취득<br/>2026.12"]
    app["secure-enroll-demo<br/>웹 · REST API 취약점<br/>재현 · 진단 · 수정"]
    net["ipsec-gateway-lab<br/>IPsec 터널<br/>기본 거부 접근제어"]
  end
  dev --> cert
  dev --> app
  dev --> net
  classDef dev fill:#1D4ED8,stroke:#1E3A8A,stroke-width:2px,color:#FFFFFF
  classDef cert fill:#D97706,stroke:#92400E,stroke-width:2px,color:#FFFFFF
  classDef repo fill:#15803D,stroke:#14532D,stroke-width:2px,color:#FFFFFF
  class dev dev
  class cert cert
  class app,net repo
```

#### 보안 저장소

| 저장소 | 내용 |
|---|---|
| [secure-enroll-demo](https://github.com/loquemedalagana/secure-enroll-demo)<br/>[![ci](https://github.com/loquemedalagana/secure-enroll-demo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/loquemedalagana/secure-enroll-demo/actions/workflows/ci.yml) | 세미나 신청 서비스를 웹(Next.js)·API(Nest.js)·DB(PostgreSQL)로 나누어 만들고, 인증과 인가의 결함을 일부러 넣은 뒤 테스트와 CI로 증명하고 고친 저장소. 결함마다 진단 보고서와 재현 스크립트가 있습니다. |
| [ipsec-gateway-lab](https://github.com/loquemedalagana/ipsec-gateway-lab)<br/>[![lab](https://github.com/loquemedalagana/ipsec-gateway-lab/actions/workflows/lab.yml/badge.svg)](https://github.com/loquemedalagana/ipsec-gateway-lab/actions/workflows/lab.yml) | 리눅스 네트워크 네임스페이스로 만든 VPN 게이트웨이 실습. IPsec ESP 터널(strongSwan IKEv2)과 nftables 기본 거부 + 명시 허용을 패킷 캡처와 연결 매트릭스로 확인합니다. |

두 저장소의 코드와 문서 초안은 AI 도구(Claude Code)로 작성했고, 범위와 검사 항목은 직접 정해 실행 결과를 직접 확인했습니다.

#### 웹 개발 저장소

| 저장소 | 내용 |
|---|---|
| [image-insight](https://github.com/loquemedalagana/image-insight)<br/>[![CI](https://github.com/loquemedalagana/image-insight/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/loquemedalagana/image-insight/actions/workflows/ci.yml) | JPG의 이미지 정보와 EXIF를 추출해 GraphQL API와 갤러리로 보여 주는 Next.js 15 개인 프로젝트. 2025년에 AI 도구 없이 1인 개발했습니다. |

#### 기술

- 보안: 접근통제(RBAC/ABAC), OAuth, IPsec, nftables, 쿠버네티스 네트워크 정책(Cilium), GitHub Actions 하드닝
- 웹: TypeScript, React, Next.js, Nest.js, Spring, GraphQL, PostgreSQL, AWS
