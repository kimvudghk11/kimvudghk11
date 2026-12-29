<div align="center">

# 안녕하세요, 백엔드 개발자 김평화입니다 👋

**천재적인 재능은 없을지 몰라도, 원인을 찾을 때까지 매달리는 근성만큼은 누구보다 자신 있습니다.**

[![Blog](https://img.shields.io/badge/Blog-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@kimvudghk11/posts)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/%ED%8F%89%ED%99%94-%EA%B9%80-b022863a0)

</div>

---

## 🙋 About Me

게임을 만들다 개발에 빠져, 지금은 워드프레스 호스팅과 키워드 분석 서비스의 백엔드를 만들고 운영합니다.
결제와 환불, 서버 생성, **AWS 인프라 이관**, 고객 문의까지 서비스가 돌아가는 데 필요한 일을 두루 맡고 있습니다.

- **증상보다 원인을 고칩니다.** 타임아웃이 나면 시간을 늘리기 전에 왜 느린지 따라갑니다.
- **재시도에는 끝나는 조건을 둡니다.** 끝나지 않는 재시도는 조용히 쌓이는 장애가 됩니다.
- **판단할 수 없으면 지우지 않습니다.** 삭제는 되돌릴 방법을 준비한 뒤에 합니다.
- **AI가 쓴 코드도 이유를 묻습니다.** "왜 이런 구조일까?"에 답할 수 있어야 제 코드라고 생각합니다.

---

## 🛠 Skills

| | |
|---|---|
| **Backend** | TypeScript, Node.js, NestJS, TypeORM |
| **Database** | PostgreSQL, MySQL, Redis |
| **DevOps** | AWS, Docker, GitHub Actions |
| **Frontend** | React, Next.js |
| **Learning** | Java, Spring, Kubernetes, Rust, Go |

---

## 🚀 Projects

### [Rauha](https://github.com/kimvudghk11/Rauha) · AI 개발팀 데스크톱 앱

오픈소스 AI 개발 도구를 비교 분석해 만든 나만의 AI 개발 조직입니다.

- 구현이 반복해서 실패하면 상위 모델이 이어받습니다.
- git worktree로 여러 작업을 동시에 진행합니다.
- 위험한 명령은 승인을 받거나 차단합니다.

`TypeScript` `Electron` `Claude Agent SDK`

### [payment-hub](https://github.com/kimvudghk11/payment-hub) · 결제 허브 서버

여러 서비스의 결제를 하나로 모으는 서버입니다. 가짜 토스 서버로 검증했고, 실제 결제 연동은 하지 않았습니다.

| 문제 | 해결 |
|---|---|
| PG 타임아웃으로 결제 결과를 모름 | 호출 전에 기록하고, `UNKNOWN` 상태를 대사 배치가 확정 |
| 동시 요청으로 인한 이중 결제 | 주문 행 락, 부분 유니크 인덱스, 멱등키 |
| 결제 이벤트 유실과 중복 | Transactional Outbox, HMAC 서명 웹훅 |

`NestJS` `TypeScript` `PostgreSQL` `Docker`

---

## ✍️ Writing

**사이트 서버 수천 대 무중단 이관기**

1. [공개 SFTP를 닫고 웹 파일 관리자로 대체하기](https://velog.io/@kimvudghk11/%EA%B3%B5%EA%B0%9C-SFTP%EB%A5%BC-%EB%8B%AB%EA%B3%A0-%EC%9B%B9-%ED%8C%8C%EC%9D%BC-%EA%B4%80%EB%A6%AC%EC%9E%90%EB%A1%9C-%EB%8C%80%EC%B2%B4%ED%95%98%EA%B8%B0-1-%EC%84%A4%EA%B3%84%ED%8E%B8)
2. [웹 파일 관리자 보안 점검과 트러블슈팅](https://velog.io/@kimvudghk11/%EC%A0%84%EC%B2%B4-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-Private-Subnet-%EC%9D%B4%EA%B4%80%EA%B8%B0-2-%EC%9B%B9-%ED%8C%8C%EC%9D%BC-%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%B3%B4%EC%95%88-%EC%A0%90%EA%B2%80%EA%B3%BC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
3. [사이트 서버 수천 대를 무중단으로 이관하기](https://velog.io/@kimvudghk11/%EC%A0%84%EC%B2%B4-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-Private-Subnet-%EC%9D%B4%EA%B4%80%EA%B8%B0-3-%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%84%9C%EB%B2%84-%EC%88%98%EC%B2%9C-%EB%8C%80%EB%A5%BC-%EB%AC%B4%EC%A4%91%EB%8B%A8%EC%9C%BC%EB%A1%9C-%EC%9D%B4%EA%B4%80%ED%95%98%EA%B8%B0)
