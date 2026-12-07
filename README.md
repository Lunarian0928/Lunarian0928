# 김창현 | 서비스 개발자

데이터 수집부터 서버, 화면, 배포까지 직접 만들고 운영하는 서비스 개발자입니다.  
AI 모델을 실제 서비스 기능으로 연결하는 일을 주로 해 왔습니다.  
2026년 7월부터 밸리언트데이터 농축산AX연구팀에서 낙농 현장 데이터·AI 플랫폼을 개발하고 있습니다.

---

## Tech Stack

**화면**  
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)

**서버**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

**데이터**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square)

**AI**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

**운영**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

---

## Experience

### 밸리언트데이터 · 농축산AX연구팀 연구원 (2026.07 ~ 현재)

> 국가 연구개발 과제 '소량 다품종 유제품의 품질 관리를 위한 AI 기반 제조공정 최적화 기술개발'(산업통상부 기계·장비산업기술개발사업)에서 낙농 현장 데이터·AI 플랫폼 개발을 사내 단독으로 담당

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

#### 서버·데이터
- 착유 로봇, 개체 목걸이 센서, 축사 환경 센서(MQTT), 기상 관측, CCTV 영상 등 5종 원천의 수집 경로 구축 및 적재
- 수백 개 원천 테이블을 표준 스키마로 변환하는 적재 파이프라인 구현, 스키마 정의를 읽어 필수값·범위·단위를 검증하는 품질 검증 단계 설계
- FastAPI로 대시보드 조회 API 구현 (기간·조건 필터, 페이지 처리, 실행 이력과 변경 이력 조회), 로그인과 역할별 권한 분리
- Docker Compose 기반 서버 배포 구성
- 현장 센서 수신 중단 시 서버 수신 기록과 통신 회선 사용량을 대조하여 원인 구간을 좁히는 장애 대응 수행

#### 화면
- React 19 + TypeScript + Vite로 운영 대시보드 구현 (수집·데이터·AI 모델·문헌 4개 영역, 화면 약 40개)
- CCTV 영상 스트리밍 재생 화면(hls.js)과 표준 스키마 관계를 탐색하는 3D 그래프 화면(three.js) 구현
- 영상 판정 결과 검수 웹앱 구현 (검수 대기열, 문항 검수, 검수자 권한 분리)
- 색·간격·상태 표시를 디자인 토큰과 공통 부품으로 통일, 두 가지 해상도 기준의 화면 넘침 점검 자동화

#### AI 기능 연결
- CCTV 영상에서 개체 검출과 자세 분류로 무리 단위 행동을 판정하고, 집계 결과를 일일 리포트 화면으로 게시하는 흐름 구현
- 언어모델이 생성한 축사 환경 제어 결정을 규칙으로 검증하고, 위반 시 기존 규칙 기반 결정으로 대체하는 안전 구조 설계
- 개체별 사료 급이량 예측 모델 학습 및 평가

#### 개발 운영
- 요구사항 명세서, 소프트웨어 설계서, 시험결과서 등 개발 산출물 작성
- 여러 AI 코딩 에이전트 세션에 작업을 나누고, 대기 목록과 인계 문서로 작업을 이어 가는 개발 운영 체계 구성

※ 사내 과제로 코드와 데이터는 공개하지 않습니다.

---

## Projects

### Viva — 진료기록 기반 AI 생활습관 가이드 서비스
> 건강검진·진료기록·처방전을 기반으로 복약·식단·운동·수면 가이드를 자동 생성하는 반응형 웹 서비스

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

담당: 서버와 화면 양쪽 (2026.05 ~ 2026.06, 저장소 커밋 400건 중 225건 작성)
<!-- 확인: 팀 인원. 커밋 기록의 작성자는 본인 포함 3명입니다 -->

#### 화면
- React 19 + Vite + Tailwind CSS로 화면 구성, React Router 기반 라우터 가드와 Google SSO 로그인 흐름 구현
- 공통 API 호출 래퍼 구현 (401 응답 시 토큰 자동 갱신, 만료 시 로그인 화면 이동)
- 채팅 화면 구현 (예시 질문, 메시지 수정·삭제·재생성, 건강검진·식단 고정 패널)
- 건강검진 목록·결과·수정·삭제 화면, 식단 가이드 달력 화면, OCR 처방전 자동 입력 화면 구현

#### 서비스 기능
- JWT + Google OAuth 2.0 인증 시스템 전체 구현 (Access 30분 / Refresh 14일)
- APScheduler + FCM 푸시 알림 기반 복약 알림 시스템 구현
- DUR 안전성 검사 5종 구현 (동일성분 중복·병용금기·회수약·1일 최대량 초과·효능군 중복, BLOCK/WARN/INFO 3단계)
- CLOVA OCR 처방전 자동 인식 구현 (요양기관·환자명·진단코드·처방약 목록 등 14개 필드 추출, 텍스트·좌표 이중 검증)

#### AI 기능
- 혈압·혈당·콜레스테롤·BMI 수치 조합으로 8개 위험군 분류 및 개인 맞춤 식단 플랜 매핑 엔진 직접 설계
- 식단·복약·수면 AI 가이드 자동 생성 구현 (임상진료지침 RAG 검색 → GPT-4o-mini 생성 → 파싱 → DB)
- 건강검진·처방약·식단·수면 컨텍스트 기반 멀티턴 챗봇 (20턴 히스토리, OpenAI Web Search 연동)

**GitHub**: https://github.com/AI-HealthCare-03/AH_03_06

---

### 케어픽 — 의료 진단 및 위치 기반 병원/의사 탐색 플랫폼
<!-- 확인: 서비스 이름 표기. 저장소 이름(carepick) 기준으로 적었습니다 -->

> 증상 입력으로 질병·진료과를 예측하고, 위치 기반으로 병원과 의사를 탐색하는 의료 정보 서비스

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

담당: 서버 (2024.09 ~ 2025.12, 서버 저장소 커밋 135건 중 131건 작성). Android 앱은 팀원 담당

#### 서비스 기능
- 일반 좌표 계산의 정확도 한계로, Hibernate Spatial + JTS 공간 인덱스를 도입하여 진료과·요일·운영시간·거리 복합 필터 검색 구현
- 주관적 리뷰 점수의 신뢰도 문제로, Times Higher Education 대학 순위 기반 학위·수련·직책 유형별 가중치를 결합한 의사 신뢰도 점수 산출 알고리즘 직접 설계
- Flask 예측 서버 신뢰 점수(score) 0.4 미만 시 GPT-4o로 자동 Fallback하는 이중 파이프라인 설계로 예측 커버리지 확보

#### AI 기능
- 공개 의료 데이터의 한계로, 네이버 지식인 크롤링(54,570건)과 GPT-4o Zero-Shot 증강을 결합하여 학습 데이터를 직접 설계 및 구축 → KM-BERT 파인튜닝으로 Top-3 Accuracy 83% 달성

**GitHub**: https://github.com/orgs/cbnu-development-team-tuktak/repositories

---

### 데이터 분석·모델링

| 프로젝트 | 내용 | 저장소 |
|---|---|---|
| 칼로리 소모량 예측 | 생리학 공식을 기준선으로 두고 잔차만 트리 모델이 학습하는 구조 설계, Optuna 최적화와 RidgeCV 스태킹 적용 | [calories-burned-prediction](https://github.com/Lunarian0928/calories-burned-prediction) |
| 투표 여부 예측 | 심리 문항 간 교차 비율 235개 파생 변수 생성, 트리 5종, 신경망, TabNet 스태킹으로 대회 AUC 0.7797. 다중 신경망을 결합한 팀 최종 제출은 0.7814 | [psychological-voting-prediction](https://github.com/Lunarian0928/psychological-voting-prediction) |
| 건강검진 데이터 분석 | 단측 검정(p<0.05)으로 흡연과 동맥경화 지수의 상관관계 검증, 위험군별 차이 시각화 | [smoking-health-analysis](https://github.com/Lunarian0928/smoking-health-analysis) |

---

## Education & Certifications

- 충북대학교 소프트웨어학부 (2020.03 ~ 2026.02) | GPA 4.12 / 4.5
- 오즈코딩스쿨 AI 헬스케어 캠프 (2025.12 ~ 2026.06)
- 정보처리산업기사 (2024.09)
- 컴퓨터활용능력 2급 (2021.08)
- 워드프로세서 (2022.02)

---

## Contact

- Email: thanks092834@gmail.com
- GitHub: https://github.com/Lunarian0928
