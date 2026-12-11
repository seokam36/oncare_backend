# 온케어 스케줄 - 방문요양 일정·인력 매칭 플랫폼

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket·STOMP-010101?style=flat-square&logo=socketdotio&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)

보호자의 방문요양 신청에 조건이 맞는 요양보호사를 추천하고, 배정부터 수락, 방문 완료, 후기까지 한곳에서 관리하는 서비스입니다.

이 저장소는 백엔드입니다. 화면은 [oncare_frontend](https://github.com/limjunhee/oncare_frontend)에 있습니다.

## 프로젝트 소개

### 배경
- 고령화로 방문요양 수요는 늘고 있지만, 일정과 인력 배정은 엑셀과 전화에 의존하는 경우가 많습니다.
- 담당자가 사람마다 가능한 시간과 거리를 직접 비교하면 일정이 겹치거나 일부 요양보호사에게 업무가 몰리기 쉽습니다.
- 요양보호사가 갑자기 방문을 취소하면 대신 갈 사람을 찾는 데 시간이 걸립니다.

### 목표
- 근무 시간, 성별, 일정 중복 같은 필수 조건은 시스템이 먼저 걸러 냅니다.
- 남은 후보는 거리, 최근 근무량, 돌봄 연속성을 점수로 계산해 상위 3명을 추천합니다.
- 최종 선택은 관리자가 하고, 요양보호사가 수락해야 방문이 확정됩니다.

### 개발 정보

| 항목 | 내용 |
|---|---|
| 기간 | 2026.09.23 ~ 2026.10.15 |
| 인원 | 4명 |
| 형태 | 팀 프로젝트 (백엔드, 프론트엔드) |

## 팀원과 담당 기능

| 이름 | GitHub | 백엔드 담당 |
|---|---|---|
| 주석암 (조장) | [seokam36](https://github.com/seokam36) | 추천 후보 필터링, 배정·수락·거절·완료 처리, 묶음 신청 배정, 주소 좌표 변환, 실시간 채팅·관리자 알림 |
| 임준희 | [limjunhee](https://github.com/limjunhee) | JWT 로그인과 토큰 재발급, 이메일 인증, 서비스 신청, 보호자 문의 |
| 정형진 | [Hyeongjin3581](https://github.com/Hyeongjin3581) | 추천 점수 계산, 결원 관리, 보호자·수급자 관리, 탈퇴 회원 처리 |
| 박현민 | [hyeon9654](https://github.com/hyeon9654) | 요양보호사·근무 가능 시간 관리, 후기, AI 문의 상담·FAQ·후기 감정 분석 |

## 주요 기능

<table>
  <tr>
    <td align="center"><b>보호자 · 여러 날짜 방문 신청</b></td>
    <td align="center"><b>관리자 · 추천 후보 상위 3명</b></td>
  </tr>
  <tr>
    <td><img src="docs/images/apply.png" alt="희망 날짜 여러 개와 날짜별 시간을 선택하는 방문 신청 화면" width="400"></td>
    <td><img src="docs/images/assign.png" alt="2일 묶음 신청에 대해 점수순으로 추천된 요양보호사 3명을 보여 주는 배정 화면" width="400"></td>
  </tr>
  <tr>
    <td align="center"><b>보호자 ↔ 요양보호사 실시간 채팅</b></td>
    <td align="center"><b>AI 문의 상담</b></td>
  </tr>
  <tr>
    <td><img src="docs/images/chat.png" alt="보호자와 요양보호사 화면에 같은 대화가 실시간으로 표시되는 채팅 화면" width="400"></td>
    <td><img src="docs/images/ai-inquiry.png" alt="보호자 질문에 AI가 답변한 문의 상담 화면" width="400"></td>
  </tr>
</table>

<sub>화면의 이름·주소·일정은 샘플 데이터입니다.</sub>

| 사용자 | 기능 |
|---|---|
| 공통 | 로그인, 토큰 재발급, 이메일 인증 회원가입 |
| 보호자 | 수급자 등록, 여러 날짜 방문 신청, 일정 확인, 요양보호사와 채팅, AI 문의 상담, 후기 작성 |
| 요양보호사 | 근무 가능 시간 등록, 배정 수락·거절, 확정된 방문 취소·완료, 보호자와 채팅, 받은 후기 확인 |
| 관리자 | 요양보호사 가입 승인, 추천 후보 확인과 배정, 결원 관리, 문의 답변, 실시간 알림, FAQ 승인, 후기 감정 분석 |

## 기술 스택

<table>
<tr>
<td width="100"><b>백엔드</b></td>
<td>
<img src="https://skillicons.dev/icons?i=java,spring,gradle&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square" alt="Java 21">
<img src="https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square" alt="Spring Boot 4.1">
<img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square" alt="Spring Data JPA">
<img src="https://img.shields.io/badge/WebClient-6DB33F?style=flat-square" alt="WebClient">
<img src="https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white" alt="Gradle">
</td>
</tr>
<tr>
<td width="100"><b>인증</b></td>
<td>
<img src="https://img.shields.io/badge/JWT_(HttpOnly_쿠키)-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT (HttpOnly 쿠키)">
<img src="https://img.shields.io/badge/BCrypt-555555?style=flat-square" alt="BCrypt">
</td>
</tr>
<tr>
<td width="100"><b>데이터</b></td>
<td>
<img src="https://skillicons.dev/icons?i=mysql,redis&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square" alt="MySQL 8">
<img src="https://img.shields.io/badge/Redis_(토큰·인증번호)-DC382D?style=flat-square" alt="Redis (토큰·인증번호)">
</td>
</tr>
<tr>
<td width="100"><b>실시간 통신</b></td>
<td>
<img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="WebSocket">
<img src="https://img.shields.io/badge/STOMP_(채팅·알림)-6DB33F?style=flat-square" alt="STOMP (채팅·알림)">
</td>
</tr>
<tr>
<td width="100"><b>외부 API</b></td>
<td>
<img src="https://img.shields.io/badge/카카오_로컬_API_(주소→좌표)-FFCD00?style=flat-square&logo=kakao&logoColor=black" alt="카카오 로컬 API (주소→좌표)">
<img src="https://img.shields.io/badge/Gemini_(문의·후기_분석)-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini (문의·후기 분석)">
<img src="https://img.shields.io/badge/Gmail_SMTP_(인증_메일)-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail SMTP (인증 메일)">
</td>
</tr>
<tr>
<td width="100"><b>프론트엔드</b></td>
<td>
<img src="https://skillicons.dev/icons?i=react,vite,tailwind&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logoColor=black" alt="React 19">
<img src="https://img.shields.io/badge/Vite_8-646CFF?style=flat-square" alt="Vite 8">
<img src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square" alt="Tailwind CSS 4">
<img src="https://img.shields.io/badge/React_Router_7-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router 7">
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white" alt="Axios">
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square" alt="Recharts">
</td>
</tr>
</table>

### 선택 이유
- **Redis**: 리프레시 토큰과 이메일 인증번호는 정해진 시간이 지나면 사라져야 합니다. 만료 시간을 지정할 수 있어 따로 삭제 작업을 만들지 않아도 됩니다.
- **WebSocket + STOMP**: 채팅은 서버가 먼저 메시지를 보낼 수 있어야 해서 WebSocket을 썼습니다. STOMP의 구독 주소로 채팅방과 관리자 알림을 나누고, 구독할 때 권한도 검사합니다.
- **카카오 로컬 API**: 거리 점수를 계산하려면 주소를 위도와 경도로 바꿔야 합니다. 국내 도로명 주소를 바로 검색할 수 있어 선택했습니다.

## 서비스 아키텍처

```mermaid
flowchart LR
    client["React 웹<br/>보호자 · 요양보호사 · 관리자"]

    subgraph server["Spring Boot"]
        api["REST API"]
        ws["STOMP 메시지 처리<br/>채팅 · 관리자 알림"]
    end

    db[("MySQL")]
    redis[("Redis<br/>리프레시 토큰, 인증번호")]
    kakao["카카오 로컬 API<br/>주소 → 좌표"]
    gemini["Gemini<br/>문의 상담, 후기 분석"]
    smtp["Gmail SMTP<br/>인증 메일"]

    client -->|HTTP| api
    client <-->|WebSocket| ws
    api --> db
    ws --> db
    api --> redis
    api --> kakao
    api --> gemini
    api --> smtp
```

## 핵심 기능

### 1. 요양보호사 추천과 배정

```mermaid
flowchart LR
    request["보호자 신청"] --> filter["필수 조건 필터"]
    filter --> score["점수 계산<br/>상위 3명 추천"]
    score --> assign["관리자 선택"]
    assign --> answer{"요양보호사 응답"}
    answer -->|수락| confirm["방문 확정"]
    confirm -->|방문| done["완료 · 후기"]
    answer -->|거절| vacancy["결원<br/>관리자에게 알림"]
    confirm -->|취소| vacancy
    vacancy --> filter
```

**필수 조건**은 하나라도 맞지 않으면 후보에서 제외합니다.
- 근무 중이고 가입 승인이 끝난 요양보호사
- 보호자가 선호하는 성별
- 방문 시간이 등록한 근무 가능 시간 안에 있음
- 같은 시간에 다른 방문이 없음

**추천 점수**는 100점 만점입니다.

| 항목 | 배점 | 기준 |
|---|---|---|
| 거리 | 50점 | 가까울수록 높고, 25km 이상이면 0점 |
| 근무량 | 30점 | 최근 30일 완료 근무가 적을수록 높고, 20회 이상이면 0점 |
| 돌봄 연속성 | 20점 | 같은 수급자를 2회 방문했으면 5점, 이후 1회마다 5점 추가 |

거리는 저장된 좌표로 하버사인 공식을 이용해 계산한 직선거리입니다.

관련 코드: [AutoAssignService](src/main/java/oncare_backend/service/AutoAssignService.java), [CareWorkerRecommendationService](src/main/java/oncare_backend/service/CareWorkerRecommendationService.java), [CareWorkerReportService](src/main/java/oncare_backend/service/CareWorkerReportService.java)

### 2. 실시간 채팅과 관리자 알림

방문이 확정되면 담당 요양보호사와 보호자가 채팅할 수 있습니다. 방문 1건이 채팅방 1개입니다.

```mermaid
sequenceDiagram
    participant A as 보호자
    participant S as 서버
    participant D as MySQL
    participant B as 요양보호사

    A->>S: /ws-chat 연결 (쿠키의 토큰 검증)
    B->>S: /ws-chat 연결 (쿠키의 토큰 검증)
    A->>S: /sub/chat/room/{roomId} 구독 (당사자인지 검사)
    B->>S: /sub/chat/room/{roomId} 구독 (당사자인지 검사)
    A->>S: /pub/chat/message 전송
    S->>D: 메시지 저장
    S-->>A: 저장된 메시지 전달
    S-->>B: 저장된 메시지 전달
```

- 보낸 사람은 화면에서 받은 값이 아니라 연결할 때 토큰에서 확인한 회원 번호로 저장합니다.
- 새 신청, 새 문의, 결원이 생기면 `/sub/admin/notify`를 구독한 시스템 관리자에게 알림을 보냅니다.

관련 코드: [WebSocketConfig](src/main/java/oncare_backend/config/WebSocketConfig.java), [ChatHandshakeInterceptor](src/main/java/oncare_backend/config/ChatHandshakeInterceptor.java), [ChatSubInterceptor](src/main/java/oncare_backend/config/ChatSubInterceptor.java)

### 3. AI 문의 상담

- 일반 질문에는 관리자가 승인한 FAQ와 공통 안내 자료를 우선 참고해 답합니다.
- 일정 변경이나 담당자 교체처럼 사람이 처리해야 하는 요청은 AI가 처리하지 않고, 일정 변경 요청이나 센터 문의로 안내합니다.
- 답변이 끝난 문의로 FAQ 질문 초안을 만들 수 있고, 관리자가 승인해야 공개됩니다.
- 후기 감정 분석 결과는 저장해 두고, 후기 내용이 바뀌지 않으면 다시 분석하지 않습니다.

관련 코드: [AiInquiryService](src/main/java/oncare_backend/service/AiInquiryService.java), [AiFaqService](src/main/java/oncare_backend/service/AiFaqService.java), [ReviewSentimentService](src/main/java/oncare_backend/service/ReviewSentimentService.java)

### 4. 로그인과 토큰 재발급

- 액세스 토큰(30분)과 리프레시 토큰(7일)을 HttpOnly 쿠키로 발급합니다.
- 재발급할 때 Redis에 저장한 리프레시 토큰과 비교하고, 두 토큰을 모두 새로 발급합니다.
- 값이 다르면 저장된 토큰을 지워 다시 로그인하게 합니다.

## 트러블슈팅

### 한 번에 신청한 여러 날짜에 담당자가 제각각 배정되는 문제

- **문제**: 보호자가 여러 날짜를 한 번에 신청해도 DB에는 날짜마다 따로 저장됩니다. 어떤 날짜가 함께 신청됐는지 알 수 없어 날짜마다 배정해야 했고, 담당자도 달라질 수 있었습니다.
- **해결**: 함께 신청한 날짜에 같은 묶음 번호(`requestGroup`)를 저장했습니다. 추천할 때는 아직 배정되지 않은 모든 날짜에 갈 수 있는 사람을 먼저 찾습니다. 관리자가 한 명을 선택하면 같은 묶음에서 그 사람이 갈 수 있는 나머지 날짜도 함께 배정합니다.
- **예외 처리**: 모든 날짜에 가능한 사람이 없으면 선택한 날짜에 가능한 사람을 추천합니다. 갈 수 없는 날짜는 신청 상태로 남겨 따로 배정합니다.
- **결과**: 한 번의 선택으로 여러 날짜를 배정할 수 있고, 가능한 범위에서 같은 요양보호사가 계속 방문합니다.

## ERD

주요 테이블의 관계입니다.

```mermaid
erDiagram
    usercategory ||--o{ user : "회원 유형"
    user ||--o| guardians : "보호자 정보"
    user ||--o| careworkers : "요양보호사 정보"
    center ||--o{ careworkers : "소속"
    guardians ||--o{ carerecipients : "수급자 등록"
    carerecipients ||--o{ requests : "방문 신청"
    requests ||--o{ careworkersreport : "배정 기록"
    careworkers ||--o{ careworkersreport : "근무"
    careworkers ||--o{ caregiveravailability : "근무 가능 시간"
    careworkersreport ||--o| careworkerreview : "후기"
    guardians ||--o{ careworkerreview : "작성"
    careworkerreview ||--o| review_sentiment : "감정 분석"
    guardians ||--o{ guardianinquiry : "문의"
    inquirycategory ||--o{ guardianinquiry : "문의 유형"
    requests ||--o{ guardianinquiry : "관련 방문"
```

`chatmessage`는 근무 기록 번호를 채팅방 번호로, `ai_faq`는 원본 문의 번호를 값으로 저장합니다. 두 테이블에는 외래키가 없어 그림에서 뺐습니다.

## 주요 API

| 구분 | 메서드 | 주소 | 설명 |
|---|---|---|---|
| 회원 | POST | `/user/login` | 로그인 |
| 회원 | POST | `/user/reissue` | 토큰 재발급 |
| 회원 | POST | `/user/email/send` | 인증번호 발송 |
| 신청 | POST | `/request` | 방문 신청 |
| 배정 | GET | `/careworkerreport/candidates` | 추천 후보 상위 3명 조회 |
| 배정 | POST | `/careworkerreport/assign` | 요양보호사 배정 |
| 배정 | PUT | `/careworkerreport/accept` | 배정 수락 |
| 배정 | PUT | `/careworkerreport/reject` | 배정 거절 |
| 배정 | PUT | `/careworkerreport/cancel` | 확정된 방문 취소 |
| 배정 | PUT | `/careworkerreport/complete` | 방문 완료 |
| 결원 | GET | `/vacancy` | 결원 목록 조회 |
| 채팅 | GET | `/chat/messages` | 이전 메시지 조회 |
| 채팅 | STOMP | `/pub/chat/message` | 메시지 전송 |
| AI | POST | `/api/ai/inquiries/consult` | 문의 상담 |
| AI | POST | `/api/ai/reviews/analyze` | 후기 감정 분석 |

## 실행 방법

### 준비
- JDK 21
- MySQL (3306 포트)
- Redis (6379 포트)
- 카카오 REST API 키, Gemini API 키, Gmail 앱 비밀번호

### 1. 데이터베이스 생성

```sql
CREATE DATABASE oncare;
```

### 2. 설정 파일 작성

`src/main/resources/application.properties`는 저장소에 올리지 않으므로 직접 만들어야 합니다.

```properties
spring.application.name=oncare_backend
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/oncare
spring.datasource.username=<MySQL 아이디>
spring.datasource.password=<MySQL 비밀번호>
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# 테이블을 만든 뒤 샘플 데이터를 넣습니다.
spring.jpa.hibernate.ddl-auto=update
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
spring.sql.init.data-locations=classpath:sql/oncare.sql
spring.sql.init.encoding=UTF-8

spring.data.redis.host=localhost
spring.data.redis.port=6379

jwt.secret=<32자 이상의 임의 문자열>
kakao.rest-api-key=<카카오 REST API 키>
api.gemini-key=<Gemini API 키>

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<Gmail 주소>
spring.mail.password=<Gmail 앱 비밀번호>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

`oncare.sql`은 샘플 계정이 없는 DB의 기존 데이터를 지우므로, 새로 만든 DB에서 실행해 주세요. 샘플 계정은 [oncare.sql](src/main/resources/sql/oncare.sql) 맨 위에 있습니다. 샘플 일정은 2026년 10월 기준입니다.

### 3. 백엔드 실행

```bash
# Windows
gradlew.bat bootRun

# macOS, Linux
sh gradlew bootRun
```

### 4. 프론트엔드 실행

```bash
git clone https://github.com/limjunhee/oncare_frontend.git
cd oncare_frontend
npm install
npm run dev
```

브라우저에서 `http://localhost:5173`으로 접속합니다.
