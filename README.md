# 👋 안녕하세요, 매 순간 성장을 갈망하는 학습자 김경욱입니다 🤗

## 🚀 About Me
- 🎓 **숭실대학교** 컴퓨터학부 재학 중  
- 🌱 현재 **Java & Spring** 생태계를 공부 하고 있습니다. 
- ✍️ 복습하기 위해 [VELOG](https://velog.io/@ruddnr/posts)에 꾸준히 기록하고 있습니다. 
- 🌏 **언어 역량 강화**: 영어 수업을 대비하기 위해 꾸준히 영어를 학습하고 있습니다.


## 🏆 Awards
- 🥇 **숭실대학교 AX·핀테크 기반 글로벌 취업역량 강화 프로그램 대상** (숭실대 총장상, 2026.07)


## 🤝 Activities

- **코드하나 코더스 3기 · 초등학생 대상 SW·AI 교육봉사** (2025.08 ~ 2026.01)
- **[숭실대학교 해외봉사단 에버그린 1기 · 인도네시아](https://github.com/GyeungUk/GyeungUk/blob/main/docs/evergreen-1-indonesia.pdf)** (2026.01.28 ~ 2026.02.08)
- **전국 대학생 IT 연합 동아리 UMC 10기 Spring Boot 파트 수료** (2026.03.14 ~ 2026.08.22)
- **코리아 핀테크 위크 청년 온라인 서포터즈 1기** (2026.09 ~ 2026.12)
- **SK AX Pre-SKALA 온라인 AI 부트캠프 수료** (2026.10 ~ 2026.11)


## 🎬 금융 IT 이야기

은행 앱과 창구에서 생기는 궁금증을 백엔드 개발자의 관점에서 [인스타그램 릴스](https://www.instagram.com/yaruu0_0/)로 풀어냅니다.

- **대표 영상** · [송금 중 연결이 끊기면 앱이 알아서 다시 보내도 될까? (130편)](https://www.instagram.com/yaruu0_0/reel/DhCWkuvThC-/)
- **관련 코드** · [LIFT 결제 승인 코드](https://github.com/LIFE-SFHIFT/LIFT/blob/d623d711a9af13680154120a98e6fb4032cc9d95/src/main/java/com/lift/domain/lifetransition/service/LifeReportService.java#L90-L110) — 이미 결제된 리포트라면 승인 요청을 다시 보내지 않고 기존 결과를 반환합니다.


## 📜 Certifications
- **ADSP** (2025.02)
- **SQLD** (2025.06)
- **OPIc IM2** (2025.01)
- **TOEIC 790** (2026.06)


### 🏆 Algorithm & Problem Solving
<a href="https://solved.ac/gyeunguk2062">
  <img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=gyeunguk2062" width="380" />
</a>

* **주요 언어:** Java ☕ 

## 🛠 Tech Stack
- **Language**: ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white)
- **Framework**: ![Spring Boot](https://img.shields.io/badge/spring_boot-%236DB33F.svg?style=flat&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/spring_security-%236DB33F.svg?style=flat&logo=spring&logoColor=white)
- **Auth**: ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-EB5424?style=flat&logo=auth0&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
- **Database**: ![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=flat&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=flat&logo=redis&logoColor=white)
- **Infra**: ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

  
## 💻 Projects
 
### 🫂 [보듬 (Bodeum)](https://github.com/UMC-10th-Bodeum/Bodeum-Backend)
> 장애아동과 보호자를 위한 복지·의료·교육 정보 통합 플랫폼 (UMC 10th 팀 프로젝트)
- **담당**: AUTH 도메인 전체(초기 인증 설계, OAuth 콜백, Redis 기반 세션, 온보딩, 회원 프로필/탈퇴 생명주기) + 배포·인프라(배포 파이프라인 구축, 헬스체크, S3 설정 검증, 핫픽스 절차) + Flyway 마이그레이션 관리
- **Tech**: Java, Spring Boot, Spring Security, OAuth 2.0, JWT, MySQL, Redis, AWS, Docker, GitHub Actions

### 🦋 [NAVI](https://github.com/GyeungUk/pre-skala-2026-navi)
> 일상 대화에서 약속을 감지해 일정 등록을 제안하고, 사용자가 승인하면 실행하는 AI 비서 (SK AX Pre-SKALA AI 해커톤 2026 팀 프로젝트)
- **담당**: 계정 API 개발, Google·Slack OAuth 연동, AI 에이전트용 MCP 도구 구현(Google 캘린더 일정 조회, Gmail 검색, Slack 채널 메시지 조회)
- **Tech**: Python, FastAPI, OAuth 2.0, MCP, Docker, Kubernetes, GitHub Actions

### 🧑‍🎓 [YouFare (청년복지)](https://github.com/GyeungUk/youfare)
> 청년 복지 정보 플랫폼
- OAuth2/JWT 인증, 정부 공공 API 연동, 프로필 기반 컨텍스트 주입 AI 챗봇, 동시성 제어가 필요한 포인트·랭킹 시스템 구현
- **Tech**: Spring Boot, React/Vite, PostgreSQL(Supabase)
  
### 🏛 [LIFT (생애전환)](https://github.com/LIFE-SFHIFT/LIFT)
> 퇴직·이직·실직 등 생애 전환기의 행정 절차·공공 혜택을 진단 설문 기반으로 안내하는 웹 서비스
- 실업급여·건강보험 임의계속·국민연금 납부예외·퇴직금 세금 4종을 판단하는 룰 엔진 설계, JWT 인증 및 소셜 로그인 구조 구현, 토스페이먼츠 연동 기반 플랜별 결제·접근 제어(소유권→결제→플랜 3단 게이트), 정부24·지자체 RSS 공공데이터 연동, PRD 작성
- **Tech**: Java 21, Spring Boot, Spring Security, JWT, Next.js, PostgreSQL

### 🗂️ [Handover (국제처 업무 인수인계)](https://github.com/GyeungUk/handover)
> 대학 국제처의 연간 업무와 인수인계 문서를 관리하는 업무 워크스페이스
- 담당자별 업무·일정과 인수인계 문서의 작성→제출→파트장 검토→승인·아카이브 흐름 구현, 기존 문서(PDF·HWP/HWPX·DOCX·XLSX·이미지)에서 OCR·AI 기반 초안 생성 및 분류, 학사일정 변경에 따른 업무 일정 조정 제안
- 직번·비밀번호 인증과 서버 세션 기반 접근 제어, Spring API·Flyway 마이그레이션 설계, Vercel 프론트엔드·Render 백엔드 배포
- **Tech**: Java 21, Spring Boot, Next.js, React, PostgreSQL, Flyway, OpenAI API, OCR, Docker, Vercel, Render

  
## 📚 Currently Learning
- **김영한의 스프링 로드맵**: MVC 1편을 통해 HTTP 원리와 서버 구조 파악 중 
- **AUTH & 배포: 보듬(Bodeum)**:프로젝트에서 다룬 인증 흐름(OAuth, 세션 관리)과 배포 파이프라인을 심화 복습 중
- **Language Skill**: 기술 문서 독해 및 소통 역량을 위해 토익 900점을 목표로 학습 중 ☺️ 
