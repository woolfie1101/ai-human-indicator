# 인간지표(Human Indicator) - Technical Requirements Document

**버전**: 1.0 (Simplified MVP)

**작성일**: 2025년 8월

**개발 기간**: 4주 (MVP)

**타겟**: 글로벌 시장 (미국 중심)

---

## 📋 목차

1. 시스템 아키텍처
2. 기술 스택
3. 프론트엔드 구조
4. 백엔드 구조
5. 크롤링 시스템
6. 감정 분석 엔진
7. 데이터베이스 설계
8. API 설계
9. 배포 및 운영
10. 개발 워크플로우

---

## 🏗 시스템 아키텍처

### 전체 아키텍처 (단순화)

```
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE                          │
│  ┌─────────────────┐ ┌─────────────────┐                   │
│  │   Web Browser   │ │   Mobile Web    │                   │
│  └─────────────────┘ └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
                              │
                            HTTPS (폴링)
                              │
┌─────────────────────────────────────────────────────────────┐
│                   FRONTEND (Next.js)                        │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Vercel + React 18 + TypeScript + Tailwind               │ │
│  │ • Chart Components (TradingView Lightweight)            │ │
│  │ • Sentiment Display System                              │ │
│  │ • Community Filter UI                                   │ │
│  │ • Polling-based Data Fetching                          │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                        Firebase SDK (폴링)
                              │
┌─────────────────────────────────────────────────────────────┐
│                FIREBASE BACKEND (Serverless)                │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────┐ │
│  │ Cloud Functions  │ │    Firestore     │ │ Cloud Storage│ │
│  │ • Simple APIs    │ │ • Daily Data     │ │ • Static     │ │
│  │ • No WebSocket   │ │ • No Real-time   │ │   Assets     │ │
│  └──────────────────┘ └──────────────────┘ └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                      HTTP (일일 배치)
                              │
┌─────────────────────────────────────────────────────────────┐
│              PYTHON ANALYSIS SERVER                         │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Simple FastAPI + Daily Cron Jobs                        │ │
│  │ • Reddit/Twitter Crawlers (Daily)                      │ │
│  │ • LLM Sentiment Analysis (Batch)                       │ │
│  │ • Data Aggregation (Once Daily)                        │ │
│  │ • Market Data Integration (Yahoo Finance)              │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘

```

### 단순화된 데이터 플로우

```
1. [매일 오전 9시] Python 서버가 크롤링 시작
2. [Reddit/Twitter] 지난 24시간 데이터 수집
3. [LLM 분석] 배치로 감정 분석 실행
4. [Firebase 저장] 일일 집계 데이터 저장
5. [사용자 방문] 웹사이트에서 API 호출로 데이터 조회
6. [차트 표시] 폴링으로 가져온 데이터를 차트에 표시

```

---

## 🛠 기술 스택

### Frontend Stack

```json
{
  "framework": "Next.js 14 (App Router)",
  "language": "TypeScript",
  "ui_library": "React 18",
  "styling": "Tailwind CSS + tweakcn",
  "charts": "TradingView Lightweight Charts",
  "state_management": "Zustand",
  "data_fetching": "SWR (Polling)",
  "deployment": "Vercel"
}

```

### Backend Stack

```json
{
  "platform": "Firebase (Google Cloud)",
  "database": "Firestore",
  "functions": "Cloud Functions (Node.js 18)",
  "storage": "Cloud Storage",
  "mcp_integration": "Firebase MCP + SDK",
  "scheduling": "Cloud Scheduler (daily cron)"
}

```

### Analysis Server Stack

```json
{
  "framework": "FastAPI",
  "language": "Python 3.11",
  "scheduling": "APScheduler (daily jobs)",
  "llm_providers": ["OpenAI GPT-4"],
  "web_scraping": ["praw", "tweepy"],
  "data_processing": ["pandas", "numpy"],
  "deployment": "Railway",
  "monitoring": "Basic logging"
}

```

### Development Tools

```json
{
  "code_style": "agents.md 규칙",
  "task_management": "taskmaster MCP",
  "version_control": "Git + GitHub",
  "package_manager": "pnpm (Frontend), Poetry (Python)"
}

```

---

## ⚛️ 프론트엔드 구조

### Next.js 프로젝트 구조 (상세)

```
human-indicator-frontend/
├── README.md
├── package.json
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
│
├── app/                              # Next.js App Router
│   ├── globals.css                   # Global styles + Tailwind
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # 홈페이지 (메인 대시보드)
│   ├── loading.tsx                   # Global loading UI
│   ├── error.tsx                     # Global error UI
│   │
│   ├── api/                          # API Routes (Firebase 프록시)
│   │   ├── hot-tickers/
│   │   │   └── route.ts             # GET /api/hot-tickers
│   │   ├── major-tickers/
│   │   │   └── route.ts             # GET /api/major-tickers
│   │   ├── sentiment/
│   │   │   └── [ticker]/
│   │   │       └── route.ts         # GET /api/sentiment/BTC
│   │   └── chart/
│   │       └── [ticker]/
│   │           └── route.ts         # GET /api/chart/BTC
│   │
│   ├── (dashboard)/                  # Dashboard 그룹 라우팅
│   │   ├── layout.tsx               # Dashboard layout
│   │   ├── page.tsx                 # 메인 대시보드 (Hot + Major tickers)
│   │   └── [ticker]/                # 종목 상세 페이지
│   │       ├── page.tsx             # /BTC, /TSLA 등
│   │       ├── loading.tsx          # 개별 종목 로딩
│   │       └── error.tsx            # 개별 종목 에러
│   │
│   └── about/
│       └── page.tsx                 # 서비스 소개 페이지
│
├── components/                       # React 컴포넌트들
│   ├── ui/                          # tweakcn 기본 컴포넌트
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── badge.tsx
│   │   ├── tooltip.tsx
│   │   ├── modal.tsx
│   │   └── skeleton.tsx
│   │
│   ├── charts/                      # 차트 관련 컴포넌트
│   │   ├── TradingViewChart.tsx     # 메인 차트 컴포넌트
│   │   ├── SentimentOverlay.tsx     # 감정 마커 오버레이
│   │   ├── ChartTooltip.tsx         # 차트 포인트 클릭 시 툴팁
│   │   ├── ChartControls.tsx        # 시간대 선택 (1D, 1W, 1M)
│   │   └── ChartLegend.tsx          # 차트 범례 (감정 색상 설명)
│   │
│   ├── dashboard/                   # 대시보드 컴포넌트들
│   │   ├── HotTickersList.tsx       # 오늘의 핫 종목 리스트
│   │   ├── MajorTickersList.tsx     # 주요 종목 고정 리스트
│   │   ├── ViralPostsList.tsx       # 🆕 오늘의 핫한 게시글 리스트
│   │   ├── TickerCard.tsx           # 개별 종목 카드 컴포넌트
│   │   ├── SentimentCard.tsx        # 감정 요약 카드
│   │   ├── ViralPostCard.tsx        # 🆕 바이럴 게시글 카드
│   │   ├── TrendingReasonBadge.tsx  # "왜 핫해졌나" 표시
│   │   └── DashboardHeader.tsx      # 대시보드 헤더
│   │
│   ├── sentiment/                   # 감정 분석 관련 컴포넌트
│   │   ├── SentimentScore.tsx       # 감정 점수 + 이모지 표시
│   │   ├── SentimentTrend.tsx       # 24시간 감정 변화 그래프
│   │   ├── CommunityFilter.tsx      # Reddit/Twitter 필터
│   │   ├── ReactionsList.tsx        # 실제 커뮤니티 반응들
│   │   ├── DataQualityBadge.tsx     # 데이터 신뢰도 배지
│   │   └── ConfidenceIndicator.tsx  # 분석 신뢰도 표시
│   │
│   ├── common/                      # 공통 컴포넌트들
│   │   ├── Header.tsx               # 사이트 헤더
│   │   ├── Footer.tsx               # 사이트 푸터
│   │   ├── LoadingSpinner.tsx       # 로딩 스피너
│   │   ├── ErrorBoundary.tsx        # 에러 처리
│   │   ├── ShareButton.tsx          # 소셜 공유 버튼
│   │   └── ThemeToggle.tsx          # tweakcn 테마 변경
│   │
│   └── modals/                      # 모달 컴포넌트들
│       ├── SentimentDetailModal.tsx # 차트 포인트 클릭 시 모달
│       ├── ShareModal.tsx           # 공유 옵션 모달
│       └── AboutModal.tsx           # 서비스 설명 모달
│
├── lib/                             # 유틸리티 라이브러리들
│   ├── firebase/                    # Firebase 관련
│   │   ├── config.ts               # Firebase 설정
│   │   ├── firestore.ts            # Firestore 클라이언트
│   │   └── auth.ts                 # 인증 (Phase 2용)
│   │
│   ├── api/                        # API 호출 함수들
│   │   ├── sentiment.ts            # 감정 데이터 API
│   │   ├── market.ts               # 시장 데이터 API
│   │   ├── tickers.ts              # 종목 리스트 API
│   │   ├── 🆕 viral-posts.ts        # 바이럴 게시글 API
│   │   └── client.ts               # API 클라이언트 설정
│   │
│   ├── utils/                      # 유틸리티 함수들
│   │   ├── sentiment-helpers.ts    # 감정 점수 → 이모지/라벨 변환
│   │   ├── chart-helpers.ts        # 차트 데이터 처리 함수들
│   │   ├── format.ts               # 숫자/날짜/통화 포맷팅
│   │   ├── constants.ts            # 상수 정의 (티커 목록 등)
│   │   └── validation.ts           # 데이터 유효성 검사
│   │
│   └── hooks/                      # Custom React Hooks
│       ├── use-sentiment-data.ts   # 감정 데이터 폴링 훅
│       ├── use-chart-data.ts       # 차트 데이터 폴링 훅
│       ├── use-hot-tickers.ts      # 핫 종목 데이터 훅
│       ├── 🆕 use-viral-posts.ts    # 바이럴 게시글 데이터 훅
│       ├── use-polling.ts          # 일반적 폴링 훅
│       └── use-local-storage.ts    # 로컬 저장소 관리
│
├── stores/                         # Zustand 상태 관리
│   ├── sentiment-store.ts          # 감정 데이터 상태
│   ├── chart-store.ts              # 차트 상태 관리
│   ├── ui-store.ts                 # UI 상태 (모달, 필터 등)
│   └── user-store.ts               # 사용자 설정 (테마, 선호도)
│
├── types/                          # TypeScript 타입 정의
│   ├── sentiment.ts                # 감정 분석 관련 타입
│   ├── market.ts                   # 시장 데이터 타입
│   ├── ticker.ts                   # 종목 정보 타입
│   ├── api.ts                      # API 응답 타입
│   └── ui.ts                       # UI 컴포넌트 타입
│
├── styles/                         # 스타일 파일들
│   ├── components/                 # 컴포넌트별 CSS (필요시)
│   └── themes/                     # tweakcn 테마 설정
│       ├── default.ts
│       ├── dark.ts
│       └── crypto.ts
│
└── public/                         # 정적 파일들
    ├── icons/                      # 파비콘, PWA 아이콘들
    ├── images/                     # 이미지 자산들
    └── manifest.json               # PWA 매니페스트 (Phase 2)

```

### 프론트엔드 핵심 기능 정의

### **1. 대시보드 기능들**

- **HotTickersList**: 일일 업데이트되는 핫 종목 10-20개 표시
- **MajorTickersList**: 고정 주요 종목 20개 그리드 표시
- **ViralPostsList**: 🆕 오늘의 바이럴 게시글 TOP 5 표시
- **SentimentSummary**: 전체 시장 감정 요약 (공포/탐욕 비율)
- **TrendingReasons**: 각 핫 종목이 왜 화제가 되었는지 간단 설명

### **2. 종목 상세 페이지 기능들**

- **TradingViewChart**: 가격 차트 + 감정 마커 오버레이
- **SentimentHistory**: 지난 30일간 감정 변화 그래프
- **CommunityBreakdown**: Reddit vs Twitter 감정 비교
- **SampleReactions**: 해당 종목 대표 반응 5-10개 표시
- **RelatedViralPosts**: 🆕 해당 종목 관련 인기 게시글들 표시
- **FutureResultHint**: 과거 비슷한 감정일 때 결과 (교육용)

### **3. 🆕 바이럴 게시글 기능들**

- **ViralPostCard**: 개별 바이럴 게시글 카드 (내용+링크+참여도)
- **EngagementMetrics**: 좋아요/댓글/리트윗/조회수 시각화
- **PostSummaryGenerator**: LLM 생성 재미있는 게시글 요약
- **MemeTagDisplay**: 게시글 카테고리 태그 (loss_porn, diamond_hands 등)
- **ViralityIndicator**: 바이럴 확산 정도 시각화 (🔥🔥🔥)

### **4. 인터랙티브 기능들**

- **ChartPointClick**: 차트 특정 지점 클릭 시 모달 팝업
- **CommunityToggle**: Reddit/Twitter/Discord 개별 선택
- **TimeframeSelector**: 1일/1주일/1개월 차트 전환
- **ShareGenerator**: 재미있는 반응 소셜미디어 공유 카드 생성
- **PostLinkTracker**: 🆕 외부 게시글 클릭 추적 (analytics용)

### **4. UI/UX 기능들**

- **ResponsiveDesign**: 모바일/태블릿/데스크톱 최적화
- **ThemeSystem**: tweakcn으로 다크/라이트 테마
- **LoadingStates**: 데이터 로딩 중 스켈레톤 UI
- **ErrorHandling**: 네트워크 오류 시 친화적 에러 메시지

---

## 🔧 백엔드 구조

### Firebase Cloud Functions 구조

```
firebase-functions/
├── package.json
├── tsconfig.json
├── .gitignore
│
├── src/
│   ├── index.ts                    # 메인 엔트리 포인트
│   │
│   ├── api/                        # HTTP API 함수들
│   │   ├── hot-tickers.ts          # 핫 종목 리스트 API
│   │   ├── major-tickers.ts        # 주요 종목 리스트 API
│   │   ├── viral-posts.ts          # 🆕 바이럴 게시글 API
│   │   ├── sentiment.ts            # 종목별 감정 데이터 API
│   │   ├── chart-data.ts           # 차트 + 감정 통합 API
│   │   └── health.ts               # 서버 상태 체크 API
│   │
│   ├── schedulers/                 # 스케줄링 함수들
│   │   ├── daily-aggregation.ts    # 매일 감정 집계
│   │   ├── hot-tickers-update.ts   # 매일 핫 종목 순위 업데이트
│   │   └── data-cleanup.ts         # 오래된 데이터 정리
│   │
│   ├── utils/                      # 유틸리티 함수들
│   │   ├── firestore-helpers.ts    # Firestore 쿼리 헬퍼들
│   │   ├── sentiment-calculator.ts # 감정 점수 계산 로직
│   │   ├── ticker-validator.ts     # 종목 심볼 유효성 검사
│   │   └── response-formatter.ts   # API 응답 포맷팅
│   │
│   ├── types/                      # TypeScript 타입 정의
│   │   ├── sentiment.ts            # 감정 데이터 타입
│   │   ├── market.ts               # 시장 데이터 타입
│   │   └── api.ts                  # API 타입 정의
│   │
│   └── config/                     # 설정 파일들
│       ├── firebase.ts             # Firebase 설정
│       ├── cors.ts                 # CORS 설정
│       └── constants.ts            # 상수 정의
│
└── firestore.rules                 # Firestore 보안 규칙

```

### 백엔드 핵심 기능 정의

### **1. API 엔드포인트 기능들**

- **getHotTickers**: 일일 업데이트된 핫 종목 순위 10-20개 반환
- **getMajorTickers**: 고정 주요 종목 20개 현재 감정 상태 반환
- **🆕 getViralPosts**: 오늘의 바이럴 게시글 TOP 5-10개 반환 (링크 포함)**
- **getSentimentData**: 특정 종목의 감정 히스토리 + 현재 상태
- **getChartWithSentiment**: 가격 데이터 + 감정 오버레이 통합 반환
- **🆕 getTickerViralPosts**: 특정 종목 관련 인기 게시글들 반환**
- **getTickerSearch**: 종목 검색 기능 (Phase 2)

### **2. 데이터 집계 기능들**

- **dailySentimentAggregation**: 매일 오후 10시에 당일 감정 집계
- **hotTickersRanking**: 매일 오전 9시에 핫 종목 순위 계산
- **🆕 viralPostsRanking**: 매일 오후 6시에 바이럴 게시글 TOP 10 선정**
- **weeklyTrendAnalysis**: 매주 일요일에 주간 트렌드 분석
- **dataQualityCheck**: 데이터 품질 모니터링 및 이상치 탐지

### **3. 유틸리티 기능들**

- **sentimentScoreCalculator**: 여러 커뮤니티 감정을 가중평균으로 계산
- **confidenceEvaluator**: 데이터량 기반 신뢰도 점수 계산
- **trendingReasonDetector**: 핫해진 이유 자동 감지 (뉴스, 이벤트)
- **🆕 engagementScoreCalculator**: 플랫폼별 참여도를 종합 점수로 변환**
- **🆕 viralContentSummarizer**: LLM으로 게시글 재미있는 요약 생성**
- **responseFormatter**: 일관된 API 응답 포맷 생성

---

## 🐍 크롤링 시스템

### Python 분석 서버 구조 (상세)

```
analysis-server/
├── requirements.txt
├── pyproject.toml                  # Poetry 설정
├── .env.example
├── Dockerfile
├── README.md
│
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI 메인 앱
│   ├── config.py                   # 환경 설정 관리
│   └── dependencies.py             # 의존성 주입
│
├── crawlers/                       # 크롤링 모듈들
│   ├── __init__.py
│   ├── base/
│   │   ├── __init__.py
│   │   ├── base_crawler.py         # 추상 크롤러 클래스
│   │   ├── rate_limiter.py         # API 제한 관리
│   │   └── data_validator.py       # 크롤링 데이터 검증
│   │
│   ├── reddit/
│   │   ├── __init__.py
│   │   ├── reddit_crawler.py       # Reddit 메인 크롤러
│   │   ├── subreddit_manager.py    # 서브레딧 관리
│   │   ├── post_processor.py       # 게시글 처리
│   │   └── comment_processor.py    # 댓글 처리
│   │
│   ├── twitter/
│   │   ├── __init__.py
│   │   ├── twitter_crawler.py      # Twitter 메인 크롤러
│   │   ├── tweet_processor.py      # 트윗 처리
│   │   ├── hashtag_tracker.py      # 해시태그 추적
│   │   └── fintwit_monitor.py      # FinTwit 계정 모니터링
│   │
│   └── utils/
│       ├── __init__.py
│       ├── text_cleaner.py         # 텍스트 정제
│       ├── ticker_detector.py      # 종목 심볼 인식
│       ├── spam_filter.py          # 스팸/봇 댓글 필터링
│       └── duplicate_remover.py    # 중복 제거
│
├── analyzers/                      # 감정 분석 모듈들
│   ├── __init__.py
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── openai_client.py        # OpenAI API 클라이언트
│   │   ├── prompt_templates.py     # LLM 프롬프트 템플릿들
│   │   ├── response_parser.py      # LLM 응답 파싱
│   │   ├── batch_processor.py      # 배치 분석 처리
│   │   └── 🆕 viral_summarizer.py   # 바이럴 게시글 요약 생성
│   │
│   ├── sentiment/
│   │   ├── __init__.py
│   │   ├── sentiment_analyzer.py   # 메인 감정 분석기
│   │   ├── american_memes.py       # 미국 투자 밈/속어 처리
│   │   ├── confidence_calculator.py # 신뢰도 계산
│   │   ├── trend_detector.py       # 감정 트렌드 감지
│   │   └── 🆕 viral_classifier.py   # 바이럴 게시글 분류 (loss_porn, gain_porn 등)
│   │
│   ├── aggregators/
│   │   ├── __init__.py
│   │   ├── community_aggregator.py # 커뮤니티별 집계
│   │   ├── daily_aggregator.py     # 일일 감정 집계
│   │   ├── weekly_aggregator.py    # 주간 트렌드 집계
│   │   ├── hot_ticker_ranker.py    # 핫 종목 순위 계산
│   │   └── 🆕 viral_post_ranker.py  # 바이럴 게시글 순위 계산
│   │
│   └── 🆕 engagement/               # 참여도 분석 모듈들
│       ├── __init__.py
│       ├── engagement_calculator.py # 플랫폼별 참여도 점수 계산
│       ├── virality_detector.py    # 바이럴 잠재력 감지
│       ├── platform_normalizer.py  # 플랫폼별 지표 표준화
│       └── trend_momentum.py       # 확산 모멘텀 계산
│
├── integrations/                   # 외부 서비스 연동
│   ├── __init__.py
│   ├── firebase/
│   │   ├── __init__.py
│   │   ├── firestore_client.py     # Firestore 연동
│   │   ├── cloud_storage.py        # Cloud Storage 연동
│   │   └── mcp_integration.py      # Firebase MCP + SDK
│   │
│   ├── market_data/
│   │   ├── __init__.py
│   │   ├── yahoo_finance.py        # Yahoo Finance API
│   │   ├── alpha_vantage.py        # Alpha Vantage (백업)
│   │   └── data_normalizer.py      # 데이터 표준화
│   │
│   └── external_apis/
│       ├── __init__.py
│       ├── reddit_api.py           # Reddit API 래퍼
│       ├── twitter_api.py          # Twitter API 래퍼
│       └── rate_limit_manager.py   # API 제한 통합 관리
│
├── jobs/                           # 배치 작업들
│   ├── __init__.py
│   ├── daily_crawling_job.py       # 매일 크롤링 작업
│   ├── sentiment_analysis_job.py   # 매일 감정 분석 작업
│   ├── hot_tickers_job.py          # 매일 핫 종목 계산 작업
│   ├── 🆕 viral_posts_job.py        # 매일 바이럴 게시글 선정 작업
│   └── data_cleanup_job.py         # 오래된 데이터 정리
│
├── models/                         # 데이터 모델들
│   ├── __init__.py
│   ├── sentiment_models.py         # 감정 데이터 Pydantic 모델
│   ├── market_models.py            # 시장 데이터 모델
│   ├── crawler_models.py           # 크롤링 데이터 모델
│   └── api_models.py               # API 응답 모델
│
├── utils/                          # 공통 유틸리티
│   ├── __init__.py
│   ├── logging_config.py           # 로깅 설정
│   ├── error_handlers.py           # 에러 처리
│   ├── performance_monitor.py      # 성능 모니터링
│   └── helpers.py                  # 기타 헬퍼 함수들
│
└── tests/                          # 테스트 파일들
    ├── test_crawlers/
    ├── test_analyzers/
    ├── test_integrations/
    └── test_jobs/

```

### 크롤링 시스템 핵심 기능 정의

### **1. Reddit 크롤링 기능들**

- **subredditMonitor**: r/wallstreetbets, r/stocks, r/cryptocurrency 모니터링
- **postCrawler**: 제목 + 본문에서 종목 멘션 탐지
- **commentCrawler**: 댓글에서 감정 표현 수집
- **engagementCollector**: 업보트, 다운보트, 댓글수, 어워드 수집 🆕
- **viralPostDetector**: 참여도 급상승 게시글 자동 탐지 🆕
- **authorAnonymizer**: 사용자 정보 익명화 처리

### **2. Twitter 크롤링 기능들**

- **hashtagTracker**: $BTC, $TSLA 등 해시태그 모니터링
- **fintwitMonitor**: 주요 FinTwit 인플루언서 계정 추적
- **tweetProcessor**: 트윗 텍스트에서 감정 추출
- **engagementCollector**: 좋아요/리트윗/댓글/조회수 수집 🆕
- **viralTweetDetector**: 급속 확산 트윗 자동 탐지 🆕
- **spamFilter**: 봇 계정 및 스팸 트윗 필터링

### **3. 바이럴 게시글 선정 기능들** 🆕

- **engagementScoreCalculator**: 플랫폼별 참여도를 종합 점수로 변환
- **viralityRanker**: 일일 TOP 10 바이럴 게시글 순위 계산
- **contentSummarizer**: LLM으로 게시글 재미있는 요약 생성
- **memeTagClassifier**: 게시글을 밈 카테고리별로 분류
- **linkValidator**: 원본 게시글 링크 유효성 검사

### **4. 데이터 처리 기능들**

- **tickerExtractor**: 텍스트에서 종목 심볼 정확 추출
- **duplicateRemover**: 중복 게시글/댓글 제거
- **qualityFilter**: 의미있는 투자 관련 텍스트만 선별
- **timeStampNormalizer**: 다양한 시간대 데이터 표준화
- **dataValidator**: 수집된 데이터 유효성 검사

---

## 🧠 감정 분석 엔진

### LLM 분석 시스템 구조

```
analyzers/llm/
├── prompt_templates.py             # 프롬프트 관리
├── openai_client.py               # OpenAI API 클라이언트
├── batch_processor.py             # 배치 분석 처리
├── response_parser.py             # LLM 응답 파싱
├── cost_optimizer.py              # 비용 최적화
└── accuracy_tracker.py            # 분석 정확도 추적

```

### LLM 감정 분석 핵심 기능들

### **1. 프롬프트 엔지니어링 기능들**

- **americanInvestorPrompt**: 미국 투자자 밈/속어 특화 프롬프트
- **contextualPrompt**: 종목별 맞춤 분석 (테크주 vs 암호화폐)
- **batchPrompt**: 여러 텍스트를 한번에 분석하는 효율적 프롬프트
- **confidencePrompt**: 분석 신뢰도도 함께 예측하는 프롬프트
- **🆕 viralSummaryPrompt**: 바이럴 게시글을 재미있게 요약하는 프롬프트

### **2. 미국 투자 문화 특화 기능들**

- **memeDetector**: "diamond hands", "paper hands", "HODL" 등 밈 인식
- **slangProcessor**: "to the moon", "buy the dip", "apes together" 등 속어 처리
- **emotionClassifier**: 미국식 과장된 감정 표현 정확 분류
- **sarcasticDetector**: 미국인들의 비꼬는 표현 인식 ("thanks for the discount!")
- **🆕 lossPornDetector**: "loss porn" 게시글 자동 분류
- **🆕 gainPornDetector**: "gain porn" 게시글 자동 분류

### **3. 🆕 바이럴 게시글 분석 기능들**

- **viralContentSummarizer**: 긴 게시글을 재미있는 한 줄로 요약
- **memeTagClassifier**: 게시글을 밈 카테고리로 분류
- **humorLevelDetector**: 게시글의 유머 수준 측정 (0.0-1.0)
- **viralPotentialPredictor**: 바이럴 가능성 예측
- **emotionalIntensityMeter**: 감정 강도 측정 (과장/절제 정도)

### **4. 분석 품질 관리 기능들**

- **confidenceCalculator**: 텍스트 명확성 기반 신뢰도 계산
- **contextValidator**: 실제 투자 관련 텍스트인지 검증
- **biasDetector**: 과도하게 편향된 의견 탐지
- **qualityScorer**: 분석 가치가 있는 텍스트인지 점수화
- **🆕 viralityValidator**: 진짜 바이럴인지 조작인지 검증

### **5. 비용 최적화 기능들**

- **batchManager**: 10-20개씩 묶어서 한번에 분석
- **cacheManager**: 같은 텍스트 중복 분석 방지
- **tokenEstimator**: 분석 전 토큰 수 예측으로 비용 제어
- **priorityQueue**: 중요한 종목 우선 분석
- **🆕 viralPostPrioritizer**: 바이럴 게시글은 우선순위 높게 분석

---

## 🗄 데이터베이스 설계

### Firestore Collections (완전 상세 스키마)

### **1. daily_sentiment** (일일 감정 집계)

```tsx
interface DailySentiment {
  id: string;                       // {ticker}_{date} 형태 "BTC_2025-08-30"
  ticker: string;                   // "BTC", "TSLA", "AAPL"
  date: string;                     // "2025-08-30"

  // 커뮤니티별 감정 분석 결과
  reddit_sentiment: number | null;  // -1.0 ~ 1.0 (매우 약세 ~ 매우 강세)
  twitter_sentiment: number | null; // -1.0 ~ 1.0
  discord_sentiment: number | null; // Phase 2
  youtube_sentiment: number | null; // Phase 2
  overall_sentiment: number;        // 가중 평균 계산 결과

  // 커뮤니티별 데이터 품질
  reddit_mentions: number;          // Reddit 언급 수
  twitter_mentions: number;         // Twitter 언급 수
  total_mentions: number;           // 전체 언급 수
  confidence_score: number;         // 0.0 ~ 1.0 (데이터 신뢰도)
  data_tier: 'TIER_1' | 'TIER_2' | 'TIER_3' | 'TIER_4';

  // 감정 변화 추이
  sentiment_change_24h: number;     // 전날 대비 감정 변화
  volatility_score: number;         // 감정 변동성 (하루 내 변화폭)

  // 대표 반응들 (최대 10개)
  sample_reactions: Array<{
    text: string;                   // 원문 (200자 이내)
    text_summary: string;           // LLM 요약 (50자 이내)
    sentiment: number;              // 개별 감정 점수
    confidence: number;             // 개별 신뢰도
    source: 'reddit' | 'twitter';  // 출처
    engagement_score: number;       // 종합 인기도 점수
    likes: number;
    replies: number;
    post_id: string;                // 원본 게시글 ID
    post_url: string;               // 원본 링크
  }>;

  // 키워드 분석
  trending_keywords: string[];      // ["buy", "dip", "moon", "crash"]
  bearish_keywords: string[];       // ["sell", "dump", "crash"]
  bullish_keywords: string[];       // ["buy", "moon", "diamond"]

  // 메타데이터
  created_at: Timestamp;
  last_updated: Timestamp;
  analysis_version: string;         // LLM 모델 버전 추적
}

```

### **2. hot_tickers** (핫 종목 일일 순위)

```tsx
interface HotTicker {
  id: string;                       // auto-generated
  date: string;                     // "2025-08-30"

  // 순위 정보
  rank: number;                     // 1-20
  ticker: string;                   // "TSLA"
  company_name: string;             // "Tesla, Inc."
  sector: string;                   // "electric_vehicles", "crypto", "tech"

  // 인기 급상승 지표
  mention_count_24h: number;        // 24시간 총 언급 수
  mention_count_7d_avg: number;     // 7일 평균 대비
  mention_growth_rate: number;      // % 증가율 (vs 7일 평균)
  sentiment_average: number;        // 평균 감정 점수
  sentiment_intensity: number;      // 감정 강도 (절댓값 평균)

  // 인기 원인 분석
  trending_reason: string | null;   // "Earnings report", "Elon Musk tweet"
  trending_keywords: string[];      // 급증한 키워드들
  related_news_headline: string | null; // 관련 뉴스 헤드라인
  catalyst_detected: boolean;       // 특정 이벤트 감지 여부

  // 시장 데이터 스냅샷
  current_price: number;
  price_change_24h: number;         // $ 변화
  price_change_percent_24h: number; // % 변화
  volume_24h: number | null;
  market_cap: number | null;

  // 핫한 게시글 정보 (가장 인기있는 게시글)
  top_post_id: string | null;       // 해당 종목 관련 최고 인기 게시글
  top_post_engagement: number | null; // 종합 인기도 점수

  // 메타데이터
  created_at: Timestamp;
  expires_at: Timestamp;            // 7일 후 자동 삭제
}

```

### **3. major_tickers** (주요 종목 마스터 데이터)

```tsx
interface MajorTicker {
  ticker: string;                   // Primary key "BTC"
  company_name: string;             // "Bitcoin"
  display_name: string;             // "Bitcoin (BTC)"
  sector: string;                   // "cryptocurrency", "tech_stock", "meme_stock"

  // 종목 정보
  market_cap: number | null;        // 시가총액
  logo_url: string | null;          // 로고 이미지 URL
  description: string;              // 간단한 설명

  // 분석 설정
  is_active: boolean;               // 분석 대상 여부
  priority: number;                 // 분석 우선순위 (1-20)
  analysis_frequency: 'hourly' | 'daily'; // 분석 빈도

  // 현재 감정 상태 (매일 업데이트)
  current_sentiment: number;        // 최신 감정 점수
  sentiment_change_24h: number;     // 24시간 변화
  sentiment_change_7d: number;      // 7일 변화
  last_analysis_date: string;       // 마지막 분석 날짜
  data_tier: 'TIER_1' | 'TIER_2' | 'TIER_3' | 'TIER_4';

  // 통계 데이터 (주간 업데이트)
  avg_daily_mentions: number;       // 최근 7일 평균 언급수
  sentiment_volatility: number;     // 감정 변동성 지표
  peak_sentiment_date: string | null; // 최고 감정 기록 날짜
  trough_sentiment_date: string | null; // 최저 감정 기록 날짜

  // 메타데이터
  created_at: Timestamp;
  last_updated: Timestamp;
}

```

### **4. raw_posts** (원시 게시글 데이터)

```tsx
interface RawPost {
  id: string;                       // auto-generated
  post_id: string;                  // 플랫폼별 고유 ID
  ticker: string;                   // 관련 종목
  source: 'reddit' | 'twitter' | 'discord' | 'youtube';
  crawl_date: string;               // "2025-08-30"

  // 게시글 원본 데이터
  title: string;                    // 제목 (Reddit) 또는 트윗 텍스트
  content: string;                  // 본문 내용
  full_text: string;                // title + content 합본
  author_hash: string;              // 익명화된 사용자 ID
  post_url: string;                 // 원본 링크

  // 참여도 지표 (플랫폼별)
  likes: number | null;             // 좋아요/업보트
  dislikes: number | null;          // 싫어요/다운보트 (Reddit만)
  replies: number | null;           // 댓글/답글 수
  retweets: number | null;          // 리트윗 수 (Twitter만)
  views: number | null;             // 조회수
  shares: number | null;            // 공유 수

  // 종합 인기도 계산
  engagement_score: number;         // 플랫폼별 가중치 적용한 종합 점수
  viral_potential: number;          // 바이럴 가능성 점수 (0.0 ~ 1.0)

  // 감정 분석 결과
  is_analyzed: boolean;
  sentiment_score: number | null;   // LLM 분석 결과 (-1.0 ~ 1.0)
  sentiment_label: 'BULLISH' | 'BEARISH' | 'NEUTRAL' | null;
  confidence: number | null;        // 분석 신뢰도
  key_phrases: string[];            // LLM이 추출한 핵심 문구들

  // 품질 및 필터링
  is_spam: boolean;                 // 스팸 여부
  is_duplicate: boolean;            // 중복 여부
  is_bot_generated: boolean;        // 봇 생성 의심 여부
  quality_score: number;            // 전체 품질 점수 (0.0 ~ 1.0)
  contains_ticker: boolean;         // 종목 심볼 포함 여부

  // 시간 정보
  post_created_at: Timestamp;       // 원본 게시글 작성 시간
  crawled_at: Timestamp;            // 크롤링 수집 시간
  analyzed_at: Timestamp | null;    // 감정 분석 완료 시간
}

```

### **5. daily_viral_posts** (오늘의 핫한 게시글) ⭐ NEW

```tsx
interface DailyViralPost {
  id: string;                       // auto-generated
  date: string;                     // "2025-08-30"

  // 순위 정보
  rank: number;                     // 1-10 (일일 TOP 10)
  ticker: string;                   // 관련 주요 종목

  // 게시글 정보
  post_id: string;                  // 원본 게시글 ID
  source: 'reddit' | 'twitter';    // 출처
  title: string;                    // 제목/트윗 텍스트
  content: string;                  // 본문 (있는 경우)
  summary: string;                  // LLM이 생성한 재미있는 요약 (100자)
  post_url: string;                 // 원본 링크

  // 바이럴 지표들
  total_engagement: number;         // 종합 참여도 점수
  likes: number;                    // 좋아요/업보트
  replies: number;                  // 댓글/답글 수
  retweets: number | null;          // 리트윗 (Twitter만)
  views: number | null;             // 조회수
  viral_score: number;              // 바이럴 점수 (0-100)

  // 감정 분석
  sentiment_score: number;          // 감정 점수
  sentiment_label: 'BULLISH' | 'BEARISH' | 'NEUTRAL';
  emotion_intensity: number;        // 감정 강도 (0.0 ~ 1.0)

  // 분류 및 태그
  post_type: 'prediction' | 'reaction' | 'meme' | 'analysis' | 'news';
  humor_level: number;              // 유머 수준 (0.0 ~ 1.0)
  meme_tags: string[];              // ["diamond_hands", "paper_hands", "to_the_moon"]

  // 영향력 분석
  author_influence: number;         // 작성자 영향력 점수
  cascade_potential: number;        // 추가 확산 가능성

  // 메타데이터
  selected_at: Timestamp;           // 핫 게시글로 선정된 시간
  expires_at: Timestamp;            // 7일 후 자동 삭제
  created_at: Timestamp;
}

```

### **6. market_data** (시장 차트 데이터)

```tsx
interface MarketData {
  id: string;                       // {ticker}_{date}_{hour} 형태
  ticker: string;                   // "BTC", "TSLA"
  date: string;                     // "2025-08-30"
  hour: number | null;              // 0-23 (시간별 데이터, null이면 일일 데이터)

  // OHLCV 데이터
  open: number;
  high: number;
  low: number;
  close: number;
  volume: number;

  // 변화율 계산
  change_24h: number;               // 24시간 가격 변화 ($)
  change_percent_24h: number;       // 24시간 변화율 (%)
  change_7d: number;                // 7일 변화 ($)
  change_percent_7d: number;        // 7일 변화율 (%)

  // 추가 시장 지표
  market_cap: number | null;        // 시가총액
  trading_volume_24h: number | null; // 24시간 거래량

  // 데이터 출처
  data_source: 'yahoo_finance' | 'alpha_vantage' | 'binance';
  last_updated: Timestamp;
  is_market_hours: boolean;         // 시장 시간 여부
}

```

### **7. user_analytics** (사용자 분석 데이터)

```tsx
interface UserAnalytics {
  id: string;                       // auto-generated
  date: string;                     // "2025-08-30"

  // 페이지 뷰 통계
  total_page_views: number;
  unique_visitors: number;
  hot_tickers_views: number;        // 핫 종목 페이지 조회
  major_tickers_views: number;      // 주요 종목 페이지 조회
  chart_interactions: number;       // 차트 클릭 횟수

  // 인기 종목 순위 (일일)
  most_viewed_tickers: Array<{
    ticker: string;
    views: number;
    avg_session_time: number;       // 평균 체류 시간 (초)
  }>;

  // 사용자 행동 패턴
  mobile_users_percent: number;     // 모바일 사용자 비율
  avg_session_duration: number;     // 평균 세션 시간
  bounce_rate: number;              // 이탈률
  return_visitor_rate: number;      // 재방문자 비율

  // 공유 통계
  social_shares: Array<{
    platform: 'twitter' | 'facebook' | 'telegram';
    shares_count: number;
    viral_posts: string[];          // 많이 공유된 게시글 ID들
  }>;
}

```

### **8. crawler_logs** (크롤링 로그)

```tsx
interface CrawlerLog {
  id: string;                       // auto-generated
  date: string;                     // "2025-08-30"
  job_type: 'daily_crawling' | 'sentiment_analysis' | 'ranking_update';

  // 실행 결과
  status: 'success' | 'partial_success' | 'failed';
  start_time: Timestamp;
  end_time: Timestamp;
  duration_seconds: number;

  // 크롤링 통계
  reddit_posts_collected: number;
  twitter_tweets_collected: number;
  total_texts_analyzed: number;
  llm_api_calls: number;
  estimated_cost: number;           // 예상 비용 ($)

  // 에러 및 이슈
  errors: Array<{
    error_type: string;
    error_message: string;
    affected_ticker: string | null;
    timestamp: Timestamp;
  }>;

  // 성능 지표
  api_rate_limits_hit: number;
  duplicate_posts_filtered: number;
  spam_posts_filtered: number;

  created_at: Timestamp;
}

```

### **9. system_config** (시스템 설정)

```tsx
interface SystemConfig {
  key: string;                      // Primary key "major_tickers_list"

  // 주요 종목 설정
  major_tickers_list: string[];     // ["BTC", "ETH", "TSLA", ...]

  // 크롤링 설정
  crawling_schedule: {
    reddit_frequency: string;       // "daily_9am_utc"
    twitter_frequency: string;      // "daily_9am_utc"
    analysis_frequency: string;     // "daily_2pm_utc"
  };

  // LLM 설정
  llm_config: {
    model: string;                  // "gpt-4"
    max_tokens: number;             // 4000
    temperature: number;            // 0.1
    batch_size: number;             // 20
  };

  // 임계값 설정
  data_thresholds: {
    tier_1_min_mentions: number;    // 100
    tier_2_min_mentions: number;    // 20
    tier_3_min_mentions: number;    // 5
    min_market_cap: number;         // 1_000_000_000
  };

  last_updated: Timestamp;
  updated_by: string;               // "admin" or "auto_system"
}

```

### 데이터베이스 핵심 기능들

### **1. 데이터 저장 기능들**

- **saveDailyCrawlData**: 매일 크롤링한 원시 데이터 저장
- **saveSentimentAnalysis**: LLM 분석 결과 저장
- **updateHotTickersRanking**: 핫 종목 순위 업데이트
- **archiveOldData**: 30일 이상 오래된 데이터 아카이브

### **2. 데이터 조회 기능들**

- **getTickerSentimentHistory**: 특정 종목의 감정 히스토리 조회
- **getTodaysHotTickers**: 오늘의 핫 종목 순위 조회
- **getMajorTickersStatus**: 주요 종목들 현재 상태 조회
- **getSampleReactions**: 특정 날짜/종목의 대표 반응들 조회

### **3. 데이터 집계 기능들**

- **calculateDailySentiment**: 하루치 원시 데이터를 감정 점수로 집계
- **calculateWeightedAverage**: 커뮤니티별 가중 평균 계산
- **detectTrendingReasons**: 언급량 급증 원인 자동 감지
- **generateConfidenceScore**: 데이터량 기반 신뢰도 계산

---

## 🔌 API 설계

### 단순화된 API 엔드포인트들

### **1. 메인 대시보드 APIs**

```
GET /api/hot-tickers?limit=10
├─ 오늘의 핫 종목 순위 반환
├─ 응답: { hot_tickers: HotTicker[], last_updated: string }
└─ 캐시: 6시간 (하루 4번 업데이트)

GET /api/major-tickers
├─ 주요 종목 20개 현재 감정 상태 반환
├─ 응답: { major_tickers: MajorTickerStatus[], last_updated: string }
└─ 캐시: 2시간 (하루 12번 업데이트)

GET /api/viral-posts?limit=5  ⭐ NEW
├─ 오늘의 가장 핫한 게시글 TOP 5 반환
├─ 응답: { viral_posts: DailyViralPost[], last_updated: string }
├─ 포함 데이터: 게시글 내용, 링크, 참여도, 감정 분석
└─ 캐시: 6시간 (하루 4번 업데이트)

```

### **2. 종목 상세 APIs**

```
GET /api/sentiment/{ticker}?timeframe=30d&communities=reddit,twitter
├─ 특정 종목의 감정 히스토리 반환
├─ 응답: { sentiment_history: DailySentiment[], stats: SentimentStats }
└─ 캐시: 1시간

GET /api/chart/{ticker}?timeframe=30d
├─ 차트 데이터 + 감정 오버레이 통합 반환
├─ 응답: { market_data: OHLCV[], sentiment_overlay: SentimentPoint[] }
└─ 캐시: 30분 (차트 데이터는 자주 변경)

GET /api/ticker/{ticker}/viral-posts?limit=3  ⭐ NEW
├─ 특정 종목 관련 인기 게시글들 반환
├─ 응답: { viral_posts: DailyViralPost[], ticker_info: TickerInfo }
└─ 캐시: 2시간

```

### **3. 유틸리티 APIs**

```
GET /api/search?q={query}
├─ 종목 검색 기능 (Phase 2)
└─ 응답: { results: TickerSearchResult[] }

GET /api/health
├─ 서버 상태 및 데이터 최신성 체크
├─ 포함: 마지막 크롤링 시간, 분석 상태, 에러 여부
└─ 응답: { status: "ok", last_crawl: string, data_freshness: number }

```

### API 응답 형식 표준화

```tsx
// 모든 API 공통 응답 형식
interface ApiResponse<T> {
  success: boolean;
  data: T;
  message?: string;
  timestamp: string;
  cache_info: {
    cached: boolean;
    expires_at: string;
    last_updated: string;
  };
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}

// 바이럴 게시글 API 응답 예시
interface ViralPostsResponse {
  viral_posts: Array<{
    rank: number;
    ticker: string;
    title: string;
    summary: string;           // "Tesla owner posts epic loss porn 😭"
    post_url: string;         // 원본 링크
    source: 'reddit' | 'twitter';
    engagement_score: number;  // 종합 인기도
    sentiment_emoji: string;   // 😱, 🚀, 😐
    viral_tags: string[];     // ["diamond_hands", "loss_porn"]
  }>;
  stats: {
    total_posts_analyzed: number;
    avg_engagement: number;
    most_viral_ticker: string;
  };
}

```

---

## 📱 폴링 기반 데이터 흐름

### 프론트엔드 데이터 fetching 전략

### **1. SWR을 이용한 폴링**

```tsx
// 핫 종목 데이터 - 10분마다 폴링
const { data: hotTickers } = useSWR(
  '/api/hot-tickers',
  fetcher,
  { refreshInterval: 600000 } // 10분
);

// 감정 데이터 - 5분마다 폴링
const { data: sentiment } = useSWR(
  `/api/sentiment/${ticker}`,
  fetcher,
  { refreshInterval: 300000 } // 5분
);

// 차트 데이터 - 1분마다 폴링 (시장 시간에만)
const { data: chartData } = useSWR(
  `/api/chart/${ticker}`,
  fetcher,
  {
    refreshInterval: isMarketOpen ? 60000 : 0, // 1분 or 정지
    revalidateOnFocus: true
  }
);

```

### **2. 단계별 로딩 전략**

```
1. 페이지 로드 시: 캐시된 데이터 즉시 표시
2. 백그라운드: 최신 데이터 폴링으로 업데이트
3. 사용자 액션: 차트 클릭 등 상호작용 시 추가 데이터 로드
4. 주기적 갱신: 시장 시간대에만 활성화

```

---

## 🕐 배치 작업 스케줄링

### 간단한 Daily Cron Jobs

### **1. 매일 오전 9시 (UTC): 크롤링 작업**

```python
# jobs/daily_crawling_job.py

async def daily_crawling_pipeline():
    """매일 아침 크롤링 파이프라인"""

    # 1. 주요 종목 크롤링 (우선순위 높음)
    major_tickers = get_major_tickers()
    for ticker in major_tickers:
        await crawl_ticker_data(ticker, priority="high")

    # 2. 핫 종목 후보 발굴 (Reddit/Twitter 전체 스캔)
    trending_candidates = await scan_trending_mentions()

    # 3. 핫 종목 추가 크롤링
    for ticker in trending_candidates[:50]:  # 상위 50개만
        await crawl_ticker_data(ticker, priority="medium")

    # 4. 🆕 고참여도 게시글 우선 수집
    await crawl_viral_posts_candidates()

```

### **2. 매일 오후 2시 (UTC): 감정 분석 작업**

```python
# jobs/sentiment_analysis_job.py

async def daily_sentiment_analysis():
    """매일 오후 감정 분석 파이프라인"""

    # 1. 오늘 크롤링된 원시 데이터 조회
    raw_data = get_todays_crawl_data()

    # 2. 종목별로 그룹핑
    grouped_by_ticker = group_by_ticker(raw_data)

    # 3. 배치로 LLM 감정 분석
    for ticker, texts in grouped_by_ticker.items():
        sentiment_results = await analyze_ticker_sentiment_batch(ticker, texts)
        await save_sentiment_analysis(ticker, sentiment_results)

    # 4. 🆕 바이럴 게시글 감정 분석 및 요약 생성
    viral_candidates = get_high_engagement_posts()
    for post in viral_candidates:
        post_analysis = await analyze_viral_post_sentiment(post)
        post_summary = await generate_funny_summary(post)
        await save_viral_post_analysis(post, post_analysis, post_summary)

```

### **3. 매일 오후 6시 (UTC): 집계 및 순위 업데이트**

```python
# jobs/hot_tickers_job.py

async def update_daily_rankings():
    """매일 저녁 핫 종목 순위 및 집계 업데이트"""

    # 1. 오늘의 핫 종목 순위 계산
    hot_ranking = calculate_hot_tickers_ranking()
    await update_hot_tickers_collection(hot_ranking)

    # 2. 주요 종목 감정 요약 업데이트
    for ticker in MAJOR_TICKERS:
        daily_summary = aggregate_ticker_sentiment(ticker)
        await update_major_ticker_status(ticker, daily_summary)

    # 3. 🆕 오늘의 바이럴 게시글 TOP 10 선정
    viral_posts_ranking = calculate_viral_posts_ranking()
    await update_daily_viral_posts(viral_posts_ranking)

    # 4. 전체 시장 감정 지표 계산
    market_sentiment = calculate_overall_market_sentiment()
    await save_market_sentiment_summary(market_sentiment)

```

### 🆕 바이럴 게시글 선정 알고리즘

```python
# jobs/viral_post_ranker.py

def calculate_engagement_score(post_data):
    """플랫폼별 참여도를 종합 점수로 변환"""

    if post_data['source'] == 'reddit':
        # Reddit 참여도 계산 (업보트 중심)
        score = (
            post_data['likes'] * 1.0 +           # 업보트
            post_data['replies'] * 2.0 +         # 댓글 (높은 가중치)
            (post_data['likes'] / (post_data['dislikes'] + 1)) * 0.5  # 좋아요 비율
        )

    elif post_data['source'] == 'twitter':
        # Twitter 참여도 계산 (리트윗 중심)
        score = (
            post_data['likes'] * 0.5 +           # 좋아요
            post_data['retweets'] * 3.0 +        # 리트윗 (바이럴 핵심)
            post_data['replies'] * 1.5 +         # 답글
            (post_data['views'] or 0) * 0.001    # 조회수 (낮은 가중치)
        )

    # 시간 가중치 (최신 게시글에 더 높은 점수)
    hours_old = (datetime.now() - post_data['created_at']).total_seconds() / 3600
    time_weight = max(0.1, 1.0 - (hours_old / 24))  # 24시간 후 0.1로 감소

    return score * time_weight

def select_daily_viral_posts():
    """오늘의 바이럴 게시글 TOP 10 선정"""

    # 1. 오늘 수집된 모든 게시글 조회
    todays_posts = get_todays_posts_with_engagement()

    # 2. 각 게시글의 종합 참여도 점수 계산
    for post in todays_posts:
        post['engagement_score'] = calculate_engagement_score(post)
        post['viral_potential'] = predict_viral_potential(post)

    # 3. 참여도 순으로 정렬
    ranked_posts = sorted(todays_posts, key=lambda x: x['engagement_score'], reverse=True)

    # 4. 다양성 보장 (같은 종목 중복 방지)
    selected_posts = []
    used_tickers = set()

    for post in ranked_posts:
        if len(selected_posts) >= 10:
            break

        # 같은 종목은 최대 2개까지만
        ticker_count = sum(1 for p in selected_posts if p['ticker'] == post['ticker'])
        if ticker_count < 2:
            selected_posts.append(post)
            used_tickers.add(post['ticker'])

    return selected_posts

```

---

## 🎯 MVP 핵심 기능 구현 상세

### **1. LLM 감정 분석 (최우선)**

### 구현해야 할 세부 기능들:

- **americanMemeRecognizer**: "diamond hands", "paper hands" 등 정확 인식
- **bullishBearishClassifier**: 명확한 이진 분류 ("살껄" vs "팔껄")
- **confidenceEstimator**: 텍스트 명확성 기반 신뢰도 계산
- **batchOptimizer**: 비용 절약을 위한 배치 처리
- **resultValidator**: LLM 응답 유효성 검사 및 재분석

### **2. 커뮤니티 크롤링 (핵심 데이터)**

### Reddit 크롤링 기능들:

- **subredditScanner**: r/wallstreetbets, r/stocks, r/cryptocurrency 스캔
- **postMetadataCollector**: 제목, 본문, 좋아요, 댓글수, 조회수 수집
- **commentThreadCrawler**: 상위 댓글들 재귀적 수집
- **tickerMentionExtractor**: 텍스트에서 종목 심볼 정확 추출
- **qualityFilter**: 의미있는 투자 관련 글만 선별

### Twitter 크롤링 기능들:

- **hashtagMonitor**: $BTC, $TSLA 등 해시태그 트윗 수집
- **fintwitTracker**: 주요 투자 인플루언서 계정 모니터링
- **engagementCollector**: 좋아요, 리트윗, 댓글 수 수집
- **tweetThreadExtractor**: 연속된 트윗 스레드 전체 수집
- **botDetector**: 봇 계정 필터링

### **3. 주식 차트 데이터 (폴링 방식)**

### 구현해야 할 기능들:

- **yahooFinanceConnector**: Yahoo Finance API로 OHLCV 데이터 수집
- **dataPollingManager**: 시장 시간에만 폴링, 장외시간 정지
- **priceNormalizer**: 주식/암호화폐 가격 데이터 표준화
- **historicalDataFetcher**: 지난 30일 차트 데이터 일괄 수집
- **cacheManager**: API 호출 최소화를 위한 캐싱

### **4. 차트 위 감정 오버레이 (핵심 UX)**

### 구현해야 할 기능들:

- **sentimentMarkerRenderer**: 차트 위에 감정 포인트 표시
- **clickEventHandler**: 차트 특정 지점 클릭 시 모달 팝업
- **timeStampMatcher**: 차트 시간과 감정 데이터 시간 매칭
- **reactionPopupBuilder**: 해당 시점 커뮤니티 반응 모달 생성
- **historicalResultShower**: "그때 투자했다면" 결과 계산 표시

---

## 🚀 배치 작업 흐름 (Daily Pipeline)

### 전체 일일 파이프라인

```
📅 매일 실행되는 작업들

09:00 UTC - 크롤링 시작
├─ Reddit/Twitter에서 지난 24시간 데이터 수집
├─ 주요 20개 종목 우선 크롤링
└─ 트렌딩 종목 후보 50개 추가 크롤링

14:00 UTC - 감정 분석
├─ 수집된 텍스트 데이터를 LLM으로 배치 분석
├─ "살껄/팔껄" 이진 분류 + 신뢰도 계산
└─ Firebase에 분석 결과 저장

18:00 UTC - 집계 및 업데이트
├─ 커뮤니티별 감정 가중 평균 계산
├─ 핫 종목 순위 재계산
├─ 주요 종목 상태 업데이트
└─ 프론트엔드에서 조회할 수 있도록 최종 데이터 준비

```

---

## 💰 비용 및 성능 최적화

### **1. LLM 비용 최적화 기능들**

- **textBatcher**: 10-20개 텍스트를 한번에 분석
- **duplicateDetector**: 같은 내용 중복 분석 방지
- **qualityPrefilter**: LLM 분석 가치 있는 텍스트만 선별
- **tokenEstimator**: 분석 전 예상 비용 계산
- **resultCacher**: 분석 결과 캐싱으로 재분석 방지

### **2. Firebase 비용 최적화 기능들**

- **readOptimizer**: 불필요한 Firestore 읽기 방지
- **dataCompression**: 저장 데이터 크기 최소화
- **indexOptimizer**: 효율적인 쿼리를 위한 인덱스 설계
- **cachingLayer**: 자주 조회되는 데이터 캐싱

### **3. 크롤링 효율성 기능들**

- **smartRateLimiting**: API 제한 내에서 최대 효율 추출
- **priorityQueue**: 중요한 종목/커뮤니티 우선 처리
- **incrementalCrawling**: 새로운 데이터만 수집
- **errorRecovery**: 크롤링 실패 시 자동 재시도

---

## 📊 개발 워크플로우

### agents.md 코드 스타일 (상세)

```markdown
# Human Indicator Development Guidelines

## 1. Folder Naming
- kebab-case for folders: `sentiment-analysis/`, `chart-helpers/`
- PascalCase for components: `SentimentCard.tsx`
- snake_case for Python: `reddit_crawler.py`

## 2. Function Naming
- React: camelCase `handleChartClick()`, `fetchSentimentData()`
- Python: snake_case `analyze_sentiment()`, `crawl_reddit_posts()`
- Descriptive names: `calculateWeightedSentimentAverage()` not `calc()`

## 3. TypeScript Rules
- Strict typing everywhere
- Interface naming: `ISentimentData`, `IMarketData`
- Enum for constants: `enum SentimentTier { TIER_1 = "TIER_1" }`
- No `any` types in production code

## 4. Component Structure
- One component per file
- Props interface at top
- Hooks before JSX
- Export default at bottom

## 5. Python Code Style
- Type hints for all functions
- Docstrings for public methods
- Error handling with try/catch
- Use dataclasses for models

```

### taskmaster MCP 작업 리스트 (상세)

```markdown
# Human Indicator MVP Development Tasks

## Week 1: 크롤링 & 데이터 수집 (7 tasks)
- [ ] Setup Python FastAPI project structure
- [ ] Implement Reddit PRAW crawler for WSB/stocks/crypto subreddits
- [ ] Implement Twitter API v2 crawler for $TICKER hashtags
- [ ] Create ticker symbol detection algorithm
- [ ] Build data validation and cleaning pipeline
- [ ] Setup Firebase Firestore collections and indexes
- [ ] Create daily crawling job scheduler (APScheduler)

## Week 2: LLM 감정 분석 엔진 (6 tasks)
- [ ] Design American investor meme-aware LLM prompts
- [ ] Implement OpenAI GPT-4 batch processing system
- [ ] Create "buy/sell" binary classification logic
- [ ] Build confidence scoring algorithm
- [ ] Implement cost optimization (caching, batching)
- [ ] Test sentiment analysis accuracy with sample data

## Week 3: 프론트엔드 기본 구조 (8 tasks)
- [ ] Setup Next.js 14 project with TypeScript + Tailwind
- [ ] Configure tweakcn theme system (dark/light themes)
- [ ] Implement main dashboard layout and navigation
- [ ] Create HotTickersList component (dynamic daily list)
- [ ] Create MajorTickersList component (fixed 20 tickers)
- [ ] Setup SWR polling for data fetching
- [ ] Build responsive mobile-first design
- [ ] Create error boundaries and loading states

## Week 4: 차트 & 감정 오버레이 (7 tasks)
- [ ] Integrate TradingView Lightweight Charts
- [ ] Implement Yahoo Finance API for market data
- [ ] Create sentiment overlay markers on charts
- [ ] Build chart point click interaction (modal popup)
- [ ] Implement community filtering (Reddit/Twitter toggle)
- [ ] Create sentiment detail modal with sample reactions
- [ ] Deploy to Vercel (frontend) + Railway (Python backend)

## Week 5+: Phase 2 확장 기능들
- [ ] Add historical data expansion (3-6 months)
- [ ] Implement image analysis for memes/screenshots
- [ ] Add user participation system (vote/predict)
- [ ] Create social sharing card generator
- [ ] Add Discord/Telegram community support
- [ ] Implement premium features planning

```

---

## 🎯 MVP 범위 명확화

### **포함되는 기능들 (Must Have)**

1. **일일 크롤링**: Reddit + Twitter 주요 커뮤니티
2. **LLM 감정 분석**: "살껄/팔껄" 이진 분류 + 미국 밈 인식
3. **핫 종목 리스트**: 매일 업데이트되는 상위 10개
4. **주요 종목 모니터링**: 고정 20개 종목 일일 감정 상태
5. **인터랙티브 차트**: 클릭하면 해당 시점 반응 보여주기
6. **커뮤니티 필터**: Reddit vs Twitter 선택적 표시
7. **폴링 기반 업데이트**: 새로고침 없이 주기적 데이터 갱신

### **제외되는 기능들 (Phase 2)**

1. ❌ **실시간 WebSocket**: 하루 1회 업데이트로 충분
2. ❌ **이미지 분석**: 텍스트 분석에만 집중
3. ❌ **사용자 인증**: 모든 기능 공개
4. ❌ **개인화**: 모든 사용자에게 동일한 화면
5. ❌ **푸시 알림**: PWA/FCM 기능 제외
6. ❌ **복잡한 예측 모델**: 단순 감정 집계에만 집중

### **기술적 제약사항**

- **크롤링 빈도**: 하루 1회 (API 제한 및 비용 고려)
- **분석 대상**: 텍스트만 (이미지는 Phase 2)
- **업데이트 주기**: 일일 배치 (실시간 아님)
- **지원 종목**: 핫 종목 + 주요 종목 최대 50개
- **데이터 보관**: 최근 30일 (이후는 아카이브)

---

**💡 핵심 개발 철학**: **"완벽한 실시간보다는 정확한 일일 업데이트"**를 목표로, 4주 안에 동작하는 안정적인 MVP를 구축합니다.