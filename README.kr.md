<p align="right"><a href="README.md">English</a> | <b>한국어</b></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="ReMe 앱 아이콘" />
</p>

<h1 align="center">ReMe</h1>

<p align="center">
  <b>식단, 운동, 수분, 체중을 한곳에서 챙기는 다이어트 플래너</b>
</p>

<p align="center">
  <a href="https://hello-reme.web.app"><b>▶ 앱 열기</b></a> ·
  <a href="https://yejiyeo.github.io/reme-showcase/assets/guide-ko.mp4"><b>사용 가이드 영상</b></a>
</p>

<p align="center">
  <a href="https://yejiyeo.github.io/reme-showcase/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="ReMe 사용 가이드 영상 보기" /></a>
</p>

---

## 한눈에 보기

| | |
|---|---|
| **기간** | 2026.10.29 시작, 계속 개선 중 (1인 개발) |
| **형태** | 개인 포트폴리오 프로젝트 · 기획 · 설계 · 개발 · 배포 전부 |
| **플랫폼** | 웹 앱(PWA) · PC와 모바일 브라우저에서 설치해 사용 |
| **스택** | Flutter Web · Dart · Provider · Firebase Auth / Firestore · WebCrypto · Cloudflare Workers · Google Gemini |
| **소스 코드** | 비공개 저장소입니다. 요청하시면 리뷰용으로 열람 권한을 드립니다. |

## 무엇을 만들었나

식단 프로그램은 주차마다 먹을 수 있는 것과 시간이 달라서 따라가기가 번거롭습니다.
ReMe는 시작일만 정하면 **오늘이 몇 주 차인지, 무엇을 언제 먹는지**를 보여 주고 하루 기록을 한 화면에 모읍니다.

4주 리셋, 4주 유지, 그 뒤의 일상 관리로 이어지고, 예시 일정은 자유롭게 고칠 수 있습니다.

| <img src="assets/today.png" width="180" alt="오늘"/> | <img src="assets/records.png" width="180" alt="하루 기록"/> | <img src="assets/fridge.png" width="180" alt="냉장고 재료"/> | <img src="assets/fridge-result.png" width="180" alt="추천 결과"/> | <img src="assets/voice.png" width="180" alt="AI와 대화하기"/> |
|:---:|:---:|:---:|:---:|:---:|
| 오늘 | 하루 기록 | 냉장고 재료 | 추천 결과 | AI와 대화하기 |

<sub>예시 데이터로 만든 화면입니다. 냉장고 추천 내용도 예시입니다. 앱은 영어로도 쓸 수 있습니다.</sub>

## 주요 기능

| 기능 | 설명 |
|---|---|
| **주차별 안내** | 시작일에 맞춰 현재 단계와 식단 시간표를 보여 줍니다. |
| **하루 기록** | 식사, 운동, 물, 체중을 기록합니다. 24시간 단식과 생리 달력은 원하는 사람만 씁니다. |
| **냉장고 사진 분석** | 사진을 올리면 AI가 재료를 알아보고, 살 식재료와 만들 수 있는 식단을 제안합니다. |
| **AI와 대화하기** | "물 한 잔 마셨어"처럼 말하면 기록합니다. 잘못 기록했으면 되돌릴 수 있습니다. |
| **예약 알림** | 앱을 닫아 두어도 식사와 물 알림이 옵니다. |
| **한국어 · 영어** | 설정 → 언어에서 바꾸면 알림까지 앱 전체가 바로 바뀝니다. 처음 방문하면 브라우저 언어를 따릅니다. |

## 신경 쓴 부분

- **건강 기록은 통째로 암호화** — 값뿐 아니라 기록의 종류와 날짜까지 기기에서 AES-256-GCM으로 암호화합니다. 문서 이름도 HMAC으로 만들어, 서버의 데이터만 보고는 무엇을 언제 기록했는지 알 수 없습니다. 저장한 시각과 기록 개수는 서버에 남습니다.
- **민감한 정보는 따로 동의** — 생리 기록처럼 민감한 정보는 별도로 동의를 받습니다.
- **알림 서버는 최소한만** — 무료 Cloudflare Workers 크론이 예약 웹 푸시를 보냅니다. 서버에는 알림 시각과 종류만 두고 건강 기록은 보내지 않습니다.
- **사진은 저장하지 않음** — 크기를 줄이고 위치 등 촬영 정보(EXIF)를 지운 뒤 분석에만 씁니다. 사진은 서버를 거쳐 Google Gemini로 전송되고 서버에도 남기지 않으며, 올리기 전에 화면에서 알립니다.
- **건강을 단정하지 않는 문구** — 의료기기가 아니며 효과를 보장하지 않습니다. 만 18세 이상을 대상으로 하고, 시작 전에 주의 사항을 확인합니다.

## 구조

```mermaid
flowchart LR
  U[화면] --> D[도메인 규칙<br/>순수 Dart]
  U --> C[기기에서 암호화]
  C -->|암호문| F[(Firestore)]
  U -->|알림 시각과 종류| F
  W[Cloudflare Workers 크론] --> F
  W -->|웹 푸시| P[내 기기]
  U <-->|음성, 사진 분석| G[Google Gemini]
```

## 이용해 보기

- **웹:** https://hello-reme.web.app — Google 계정으로 로그인합니다. 설정 → 언어에서 English를 고를 수 있습니다.
- **AI 기능(대화, 냉장고 사진):** 열람 코드가 있어야 합니다. 필요하시면 연락 주세요. 음성 대화는 앱 언어로 답하고, 냉장고 추천은 아직 한국어로만 나옵니다.
- **소스 코드 열람:** 필요하시면 연락 주세요.

## 연락

Yeji Yeo · yejiyeo@gmail.com
