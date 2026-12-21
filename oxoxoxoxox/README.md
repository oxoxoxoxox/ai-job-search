<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:134E4A,100:0F766E&amp;height=215&amp;section=header&amp;text=Youngjin%20Kim&amp;fontColor=FFFFFF&amp;fontSize=64&amp;fontAlignY=37&amp;desc=Backend%20Developer%20%7C%20Java%20%26%20Spring%20Boot&amp;descAlignY=62&amp;descSize=19" alt="Youngjin Kim · Backend Developer · Java &amp; Spring Boot" />
</p>

<p align="center">
  <a href="https://github.com/oxoxoxoxox"><img src="https://img.shields.io/badge/GitHub-oxoxoxoxox-24292F?style=flat-square&amp;logo=github" alt="GitHub: oxoxoxoxox" /></a>
  <a href="mailto:dudwlsaos132@naver.com"><img src="https://img.shields.io/badge/Email-Contact-0F766E?style=flat-square" alt="이메일로 연락하기" /></a>
</p>

---

## About Me

> **설계는 사용자 요구에서 시작하고, 개선은 측정으로 확인합니다.**  
> *Model with care. Improve with evidence.*

- **Data Modeling** · Open Closet에서 제공자·대여자 관계를 모델링하고, 역할별 대여 조회와 상태 변경 규칙을 API에 반영했습니다.
- **Performance** · 상품 목록의 반환 범위와 연관 데이터 조회를 개선하고, 응답 시간과 SQL 실행 횟수를 비교했습니다.
- **Collaboration** · RunnersHigh에서 모바일 앱 개발자와 API 규격을 맞추고, iOS 앱의 서버 접속 문제를 HTTPS 환경 구성으로 해결했습니다.
- **Learning by Building** · 실시간 채팅에 WebSocket/STOMP와 Redis Pub/Sub를 적용하고, Docker Compose와 GitHub Actions로 배포를 구성했습니다.

---

## Tech Stack

| Category | Skills |
| :--- | :--- |
| **Language** | ![Java](https://img.shields.io/badge/Java-17-0F766E?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) · JavaScript |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3D7222?style=flat-square&logo=springboot&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-C5264C?style=flat-square&logo=nestjs&logoColor=white) · Spring Data JPA · Spring Security |
| **Database** | ![MariaDB](https://img.shields.io/badge/MariaDB-23506D?style=flat-square&logo=mariadb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-B93A30?style=flat-square&logo=redis&logoColor=white) · MySQL |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker-1764AF?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-225DA5?style=flat-square&logo=githubactions&logoColor=white) · Docker Compose |
| **Tools** | Git · Swagger · Notion |

---

## Featured Projects

### 01. [Open Closet](https://github.com/oxoxoxoxox/OpenCloset_Back#readme)

> 지역 기반 P2P 의류 대여 서비스 · 2026년 12월 출시 목표로 팀 개발 중

**Role** · Backend Developer  
**Tech** · Java · Spring Boot · Spring Data JPA · MariaDB · Redis

- 제공자·대여자 관계와 역할별 내역 조회를 구현하고, 소유자만 대여 상태를 변경하도록 검증했습니다.
- WebSocket/STOMP와 Redis Pub/Sub로 거래 채팅을 구현했습니다.
- 커서 기반 페이지네이션과 이미지·찜 정보 일괄 조회를 적용하고, 커서 경계를 통합 테스트로 검증했습니다.
- Docker Compose 실행 환경과 GitHub Actions 배포 자동화를 구성했습니다.

| 첫 화면 조회 | 변경 전 | 변경 후 |
| :--- | ---: | ---: |
| p95 응답 시간 | 1,784.6ms | **31.6ms** |
| 요청당 SQL 실행 횟수 | 4,088회 | **5회** |

로컬 MariaDB에 상품 5,000개를 준비해 두 조건을 각각 30회 순차 측정했습니다. 반환량을 **4,000개에서 20개로** 바꾸고 연관 데이터를 일괄 조회한 결과입니다.

[팀 저장소](https://github.com/DevFlow-DEU/OpenCloset_Back) · [구현과 측정 근거](https://github.com/oxoxoxoxox/OpenCloset_Back#상품-목록-조회-개선)

### 02. [RunnersHigh](https://github.com/oxoxoxoxox/runnershigh_back#readme)

> 운동 수준과 참여 목적에 맞는 소규모 러닝 크루 모집 서비스

**Role** · Backend Lead · 4인 팀  
**Tech** · TypeScript · NestJS · MariaDB · Docker

- JWT 기반 회원 인증과 모집 글·크루 참여 API를 구현했습니다.
- 회원·모집 글·팀의 관계를 모델링하고, 앱 개발자와 요청·응답 형식을 조율했습니다.
- iOS 앱의 서버 접속 문제를 점검하고 Cloudtype SSL 인증을 적용해 HTTPS 통신 환경을 구성했습니다.

[저장소와 상세 README](https://github.com/oxoxoxoxox/runnershigh_back#readme)

---

## Honors & Awards

- **최우수상** · 동의대학교 캡스톤디자인 경진대회 · RunnersHigh
- **은상** · 국립부경대학교 지역현안 캡스톤디자인 경진대회 · RunnersHigh
