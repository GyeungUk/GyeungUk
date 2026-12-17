# 👋 안녕하세요, 김경욱입니다

## 🚀 About Me

- 🎓 **금융 IT 백엔드 개발자**를 꿈꾸는 숭실대학교 컴퓨터학부 학생입니다. Java와 Spring Boot로 백엔드를 개발합니다.
- 🏦 대표 프로젝트 [**PayFlow**](https://github.com/GyeungUk/PayFlow)에서는 장학금 지급 도중 서버가 멈추는 상황을 재현했습니다. 재시작 후 학교와 모의 은행의 기록을 대조해 학생 1,000명에게 장학금이 한 번씩만 입금됐는지 확인했습니다.
- ✍️ [기술 블로그](https://velog.io/@ruddnr/posts) · [금융 IT 릴스](https://www.instagram.com/yaruu0_0/)

## 🏆 Awards

- 🥇 **숭실대학교 AX·핀테크 기반 글로벌 취업역량 강화 프로그램 대상** · 숭실대 총장상 (2026.07)

## 🤝 Activities

- **코드하나 코더스 3기 · 초등학생 대상 SW·AI 교육봉사** (2025.08 ~ 2026.01)
- **[숭실대학교 해외봉사단 에버그린 1기 · 인도네시아](https://github.com/GyeungUk/GyeungUk/blob/main/docs/evergreen-1-indonesia.pdf)** (2026.01.28 ~ 2026.02.08)
- **전국 대학생 IT 연합 동아리 UMC 10기 Spring Boot 파트 수료** (2026.03.14 ~ 2026.08.22)
- **코리아 핀테크 위크 청년 온라인 서포터즈 1기** (2026.09 ~ 2026.12)
- **SK AX Pre-SKALA 온라인 AI 부트캠프 수료** (2026.10 ~ 2026.11)

## 🎬 금융 IT 이야기

은행 앱과 창구에서 생기는 궁금증을 짧은 영상으로 풀고, 코드로 재현한 과정을 기술 블로그에 기록합니다.

- **대표 영상** · [송금 중 연결이 끊기면 앱이 알아서 다시 보내도 될까?](https://www.instagram.com/yaruu0_0/reel/DhCWkuvThC-/) · 릴스 130편
- **관련 코드** · 은행에서 입금을 마친 뒤 응답만 사라질 수도 있습니다. [PayFlow의 HTTP 테스트](https://github.com/GyeungUk/PayFlow/blob/main/src/test/java/com/payflow/recovery/LostResponseTest.java)에서는 이 상황을 재현하고, 같은 지급 ID로 결과를 조회해 **송금 1회, 조회 1회, 입금 1건**으로 끝나는지 확인했습니다.

## 📜 Certifications

- **ADsP** (2025.02)
- **SQLD** (2025.06)
- **OPIc IM2** (2025.01)
- **TOEIC 790** (2026.06)

### 🏆 Algorithm & Problem Solving

<a href="https://solved.ac/gyeunguk2062"><img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=gyeunguk2062" alt="김경욱의 solved.ac 프로필" width="380" /></a>

- 주로 Java로 알고리즘 문제를 풉니다.

## 🛠 Tech Stack

- **Language** · ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB.svg?style=flat&logo=python&logoColor=white)
- **Framework** · ![Spring Boot](https://img.shields.io/badge/spring_boot-%236DB33F.svg?style=flat&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/spring_security-%236DB33F.svg?style=flat&logo=spring&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688.svg?style=flat&logo=fastapi&logoColor=white)
- **Auth** · ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-EB5424?style=flat&logo=auth0&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
- **Database** · ![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=flat&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=flat&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1.svg?style=flat&logo=postgresql&logoColor=white) ![H2](https://img.shields.io/badge/H2-235377.svg?style=flat) ![JDBC](https://img.shields.io/badge/JDBC-435B71.svg?style=flat) ![Flyway](https://img.shields.io/badge/Flyway-CC0200.svg?style=flat&logo=flyway&logoColor=white)
- **Test** · ![JUnit](https://img.shields.io/badge/JUnit-25A162.svg?style=flat&logo=junit5&logoColor=white)
- **Infra** · ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

## 💻 Projects

### 🏦 [PayFlow](https://github.com/GyeungUk/PayFlow)
> 장학금 대량 지급과 장애 복구

송금 전에 지급 ID와 요청 내용을 저장해 중복 요청을 식별합니다. 여러 송금이 동시에 들어오면 [계좌 ID 순서로 행을 잠가](https://github.com/GyeungUk/PayFlow/blob/main/src/main/java/com/payflow/bank/JdbcBank.java) 잔액을 갱신합니다.

| 실험 | 확인한 결과 |
| --- | --- |
| [500번째 입금 직후 JVM 강제 종료](https://github.com/GyeungUk/PayFlow/blob/main/src/test/java/com/payflow/recovery/CrashRecoveryTest.java) | 500번은 조회로 확인하고 501번부터 송금해 **1,000명에게 한 번씩** 지급했습니다. |
| [JVM 4개가 같은 명단을 동시 처리](https://github.com/GyeungUk/PayFlow/blob/main/src/postgresTest/java/com/payflow/recovery/PostgresRecoveryTest.java) | 잔액 600만 원으로 10만 원씩 64건을 요청해 **60건 입금, 4건 거절**을 확인했습니다. |
| [모의 은행 두 곳의 원장 대사](https://github.com/GyeungUk/PayFlow/blob/main/src/main/java/com/payflow/operations/ScholarshipClose.java) | 승인액 **1억 원**을 입금 완료 9,980만 원, 거절 10만 원, 확인 중 10만 원으로 나눠 대조했습니다. |

- **Tech** · `Java 21` · `JDBC` · `H2` · `PostgreSQL 16` · `JUnit 6`

[장애 복구 설계](https://github.com/GyeungUk/PayFlow/blob/main/docs/recovery.md) · [개발 기록](https://velog.io/@ruddnr/series/PayFlow) · [500번째 입금 직후의 복구 과정](https://velog.io/@ruddnr/payflow-06) · [1억 원 지급 마감](https://velog.io/@ruddnr/payflow-48)

### 🏛 [LIFT](https://github.com/LIFE-SFHIFT/LIFT)
> 퇴직과 이직에 필요한 행정 절차와 공공 혜택 안내

실업급여 등 4가지 항목을 판단하는 규칙을 설계하고 토스페이먼츠 테스트 결제를 연동했습니다. [결제 승인 코드](https://github.com/LIFE-SFHIFT/LIFT/blob/d623d711a9af13680154120a98e6fb4032cc9d95/src/main/java/com/lift/domain/lifetransition/service/LifeReportService.java#L90-L110)는 이미 결제한 리포트의 기존 결과를 반환합니다. 리포트를 열 때는 소유권, 결제 상태, 플랜을 확인합니다.

- **Tech** · `Java 21` · `Spring Boot` · `Spring Security` · `PostgreSQL` · `Next.js`

### 🫂 [보듬 (Bodeum)](https://github.com/UMC-10th-Bodeum/Bodeum-Backend)
> 장애아동과 보호자를 위한 복지·의료·교육 정보 플랫폼

UMC 10기 팀 프로젝트에서 OAuth 로그인, Redis 세션, 온보딩부터 회원 탈퇴까지 인증과 회원 관리를 담당했습니다. 배포 파이프라인과 헬스 체크를 구축하고 Flyway로 데이터베이스 변경을 관리했습니다.

- **Tech** · `Java` · `Spring Boot` · `MySQL` · `Redis` · `AWS` · `Docker` · `GitHub Actions`

### 🧑‍🎓 [YouFare](https://github.com/GyeungUk/youfare)
> 청년 복지 정보 플랫폼

복지 정보 스크랩 시 포인트가 누락되지 않도록 사용자 행에 비관적 락을 적용했습니다. [테스트](https://github.com/GyeungUk/youfare/blob/main/src/test/java/com/youfare/domain/scrap/ScrapConcurrencyTest.java)에서는 5건을 동시에 스크랩하면 총 10포인트가 적립되는지 확인합니다. 정부 공공 API와 사용자 프로필을 활용한 AI 챗봇도 구현했습니다.

- **Tech** · `Spring Boot` · `PostgreSQL` · `Supabase` · `React`

### 🦋 [NAVI](https://github.com/GyeungUk/pre-skala-2026-navi)
> 대화에서 약속을 찾아 일정 등록을 제안하는 AI 비서

SK AX Pre-SKALA AI 해커톤 팀 프로젝트에서 계정 API와 Google·Slack OAuth 연동을 담당했습니다. 에이전트가 캘린더 일정, Gmail, Slack 메시지를 조회하는 MCP 도구를 구현했습니다.

- **Tech** · `Python` · `FastAPI` · `MCP` · `Docker` · `Kubernetes`

### 🗂️ [Handover](https://github.com/GyeungUk/handover)
> 대학 국제처 업무 인수인계

담당자별 문서 작성부터 검토·승인·보관까지의 절차와 세션 기반 접근 제어를 구현했습니다. 기존 문서를 OCR과 AI로 분류하고 인수인계 초안을 생성하는 기능을 개발했습니다.

- **Tech** · `Java 21` · `Spring Boot` · `PostgreSQL` · `Flyway` · `Next.js` · `OpenAI API`

## 📚 Currently Learning

- 김영한의 스프링 MVC 1편을 따라 HTTP 요청이 서버에서 처리되는 과정을 공부합니다.
- 보듬에서 구현한 OAuth 인증 흐름과 세션 관리, 배포 파이프라인을 복습합니다.
- 기술 문서 독해와 영어 소통 능력을 기르며 TOEIC 900점을 목표로 공부합니다.
