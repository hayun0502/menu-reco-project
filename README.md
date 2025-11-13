# Menu Reco Project

A menu recommendation & reward points simulation service for restaurant customers.  
외식 브랜드 매장 고객을 위한 **메뉴 추천 + 리워드 포인트 시뮬레이션 웹 서비스**입니다.

---

## 1. Overview

`menu-reco-project`는 패밀리 레스토랑과 같은 외식 브랜드 매장을 이용하는 고객을 위해,
다음과 같은 기능을 제공하는 웹 서비스입니다.

- 인원 수, 예산, 선호 카테고리에 따른 **메뉴 조합 추천**
- 주문 금액과 포인트 정책에 따른 **리워드 포인트 적립/사용 시뮬레이션**
- 로그인한 사용자 기준 **개인화된 시뮬레이션 경험**

이 프로젝트는 실제 외식/리테일 환경에서 활용 가능한 **실전형 서비스 아키텍처**를 목표로 합니다.

---

## 2. Features (MVP)

### 2.1 Authentication

- 이메일/비밀번호 기반 회원가입 및 로그인
- JWT 기반 인증 (Access Token / Refresh Token)
- 인증된 사용자만 추천 및 시뮬레이션 기능 사용 가능

### 2.2 Menu Browsing

- 브랜드(예: Outback, Ashley 등)별 메뉴 조회
- 카테고리(스테이크, 파스타, 샐러드 등) 필터링
- 메뉴 상세 정보 제공 (이름, 설명, 가격, 칼로리 등)

### 2.3 Menu Recommendation

- 인원 수, 예산, 선호 카테고리 기반 조건 입력
- 룰 기반 알고리즘을 활용한 메뉴 조합 추천
- 추천 조합별 총 금액 및 예상 적립 포인트 계산

### 2.4 Reward Points Simulation

- 선택한 메뉴 조합에 대해 포인트 적립/사용 시뮬레이션
- 현재 보유 포인트, 사용 포인트, 적립 포인트, 예상 잔여 포인트 계산
- 다양한 조합을 비교하며 최적의 결제 전략 탐색

---

## 3. Tech Stack

### Backend

- Java 21
- Spring Boot 3.5.3
- Spring Security + JWT
- Spring Data JPA
- MySQL
- Redis
- Gradle

### Frontend

- Next.js (App Router)
- React 18
- TypeScript
- Material UI (MUI)
- Axios / Fetch API

---

## 4. Architecture

[Client]  Next.js + MUI
   |
   |  REST API (JSON)
   v
[Server] Spring Boot (JWT, JPA)
   |
   |  Read/Write
   v
[DB]     MySQL

[Cache]  Redis (세션/토큰/추천 결과 캐싱 등 향후 확장)

- 프론트엔드는 Next.js 기반으로 인증 상태와 추천/시뮬레이션 UI를 구성합니다.
- 백엔드는 Spring Boot 기반 REST API 서버로, 인증/인가, 메뉴 관리, 추천 로직, 포인트 시뮬레이션을 담당합니다.
- 데이터베이스는 관계형 DBMS(PostgreSQL 또는 MySQL)를 사용하며, Redis는 캐시 및 인증 토큰 관리에 활용할 수 있도록 설계합니다.

---

## 5. Domain Model (ERD Summary)

### Core Entities

- `users` : 서비스 회원 정보 및 포인트 잔액 관리  
- `brands` : 외식 브랜드 / 매장 정보  
- `menu_categories` : 메뉴 카테고리 (스테이크, 파스타 등)  
- `menus` : 브랜드별 메뉴 정보  
- `reward_policies` : 포인트 적립 정책 정보  
- `simulations` : 포인트/주문 시뮬레이션 기록  
- `simulation_items` : 시뮬레이션별 메뉴 상세 정보  

자세한 컬럼 및 관계는 `/docs/erd.md` 또는 ERD 다이어그램에 정리할 수 있습니다.

## 6. Project Structure

```text
menu-reco-project/
  backend/
    src/
      main/
        java/com/example/menureco/
          config/
          auth/
          user/
          menu/
          recommendation/
          reward/
          common/
        resources/
          application.yml
    build.gradle
    
  frontend/
    app/                 # Next.js App Router
      auth/
      menu/
      simulate/
      my/
    components/
    lib/
    package.json

  docs/
    architecture.md
    api-spec.md
    erd.png

  README.md
```


## 7. Getting Started

### 7.1 Backend

cd backend

# Build
./gradlew clean build

# Run
./gradlew bootRun

- `application.yml`에 데이터베이스 및 Redis 설정을 추가해야 합니다.

### 7.2 Frontend

cd frontend

# Install dependencies
npm install

# Run dev server
npm run dev

- `.env.local` 파일에 백엔드 API URL 및 필요한 환경 변수를 설정합니다.

---

## 8. Roadmap

- [ ] 관리자(매장/마케팅)용 대시보드
- [ ] 추천 알고리즘 고도화 (Collaborative Filtering 등)
- [ ] 실제 주문/결제 플로우와의 연동
- [ ] Docker 및 CI/CD 파이프라인 구성

---

## 9. License

This project is for personal portfolio and study purposes.  
별도 라이선스가 명시되지 않은 경우, 상용 서비스에 직접 사용하는 것은 권장하지 않습니다.
