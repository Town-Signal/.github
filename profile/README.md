<div align="center">

![TownSignal](https://capsule-render.vercel.app/api?type=waving&color=0:1F3F5E,100:2B5C8A&height=200&section=header&text=TownSignal&fontSize=64&fontColor=ffffff&desc=%EB%82%B4%20%EC%A1%B0%EA%B1%B4%EC%9D%B4%EB%A9%B4%2C%20%EC%96%B4%EB%8A%90%20%EB%8F%99%EB%84%A4%EB%A1%9C%20%EA%B0%80%EC%95%BC%20%ED%95%A0%EA%B9%8C%3F&descSize=20&descAlignY=72&fontAlignY=38)

**받을 수 있는 창업 지원금까지 예산으로 바꿔서, 창업할 서울 동네를 거꾸로 찾아 주는 서비스**

<a href="https://town-signal.vercel.app"><img src="https://img.shields.io/badge/%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B0%94%EB%A1%9C%EA%B0%80%EA%B8%B0-2B5C8A?style=for-the-badge&logo=vercel&logoColor=white" alt="서비스 바로가기"></a>
<img src="https://img.shields.io/badge/2026%20Y.A.B%20%ED%95%B4%EC%BB%A4%ED%86%A4-%E2%98%85%20%EC%9E%A5%EB%A0%A4%EC%83%81-C9A227?style=for-the-badge" alt="2026 Y.A.B 해커톤 장려상">
<img src="https://img.shields.io/badge/%EC%98%81%EB%82%A8%EB%8C%80%ED%95%99%EA%B5%90-AI%EC%84%9C%EB%B9%84%EC%8A%A4%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-1B8A6B?style=for-the-badge" alt="영남대학교 AI서비스프로젝트">

</div>

---

## 무엇을 만드나요?

서울 지역 청년 예비창업자가 나이·자격증·경력·자본금·희망 업종을 입력하면, 정부·서울시·자치구 청년 창업 지원사업 요건과 매칭해 **받을 수 있는 지원금을 계산**하고, 자본금과 합쳐 25개 자치구별 **가용 예산**을 구합니다. 그 예산으로 자치구 평균 임대비용을 감당할 수 있는 곳의 행정동을 골라, (행정동 × 업종) 조합별 **점포당 예상 매출과 영업 유지 확률**을 순위로 보여줍니다.

핵심은 '조회'가 아니라 **'역산'** 입니다. 위치를 먼저 정하는 것이 아니라, 지원금을 예산으로 환산해 지역을 거꾸로 찾습니다.

<table>
<tr>
<td width="50%"><img src="assets/screen_1_input.jpg" alt="조건 입력"><br><sub><b>① 조건 입력</b> — 나이 · 경력 · 자본금 · 면적 · 업종</sub></td>
<td width="50%"><img src="assets/screen_2_budget.jpg" alt="자치구별 예산"><br><sub><b>② 자치구별 예산</b> — 구마다 받을 수 있는 지원금을 더해 계산</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/screen_3_recommend.jpg" alt="추천 행정동"><br><sub><b>③ 추천 행정동</b> — 종합점수 순 · 왜 추천됐는지 항목별 점수</sub></td>
<td width="50%"><img src="assets/screen_4_detail.jpg" alt="동네 상세"><br><sub><b>④ 동네 상세</b> — 예상 매출 범위 · 영업 유지 확률 · 매출 추이 · 유동인구</sub></td>
</tr>
</table>

## 왜 필요한가요?

- 2024년 폐업 신고 사업자가 처음으로 100만 명을 넘었고, 문을 닫는 가게의 절반 이상이 3년을 버티지 못합니다.
- 예비창업자는 지원사업이 자신에게 얼마나 해당하는지, 받으면 최종 예산이 얼마가 되는지 스스로 계산하기 어렵습니다.
- 지원사업 검색과 상권분석이 서로 다른 서비스로 나뉘어 있어, 지원금을 확인한 뒤 지역을 다시 찾아야 하는 이중 작업이 필요합니다.
- 기존 상권분석 서비스는 창업 위치를 이미 정했다는 전제라, 어디서 시작할지 모르는 예비창업자와 맞지 않습니다.

## 어떻게 추천하나요?

```mermaid
flowchart LR
    A["조건 입력<br/>나이 · 경력 · 자본금<br/>면적 · 업종"] --> B["지원사업 판정<br/>LLM이 공고 조건 추출<br/>사람이 원문 검수"]
    B --> C["자치구별 예산<br/>자본금 + 지원금"]
    C --> D["거르기<br/>예산 ≥ 초기 임대비용<br/>(보증금 + 월세 3달)"]
    D --> E["점수 순 정렬<br/>매출 60 · 영업 유지 30<br/>· 성장세 10"]
    E --> F["추천 행정동"]
```

- 나이 · 경력은 **받을 수 있는 지원금**을, 자본금은 **예산**을, 면적은 **임대비용**을 정합니다. 둘을 비교해 갈 수 있는 구를 거르고, 업종으로 그 안의 동네 순위를 매깁니다.
- 예측 모델은 요청 때 돌리지 않습니다. 배치가 행정동 × 업종마다 값을 **미리 계산**해 두고, 요청 때는 조회와 계산만 해서 **평균 0.77초**에 답합니다.

## 차별성

| 서비스 | 방식 | 한계 |
|---|---|---|
| 소상공인365, 서울시 골목상권 분석 | 위치를 먼저 지정하고 현재 지표를 조회 | 예산 입력이 없고, 지원사업은 안내 수준 |
| K-Startup, 청년몽땅정보통 | 청년 창업 지원사업 정보 제공 | 상권분석과 분리되어 있음 |
| **타운시그널** | 인적 조건 → 지원금 → 가용 예산 → 지역 추천 | — |

1. 인적 조건만으로 시작해 지역을 **역으로 추천**합니다.
2. 지원금을 **예산으로 환산**합니다. 자치구마다 지원사업이 달라 가용 예산과 추천 순위도 달라집니다.
3. 추천마다 예산 여유와 항목별 점수(매출 · 영업 유지 · 성장세)를 함께 보여줘, 왜 그 동네인지 설명합니다.

## 핵심 기능

- **인적 조건 입력** — 나이, 자격증, 경력, 자본금, 희망 업종
- **지원사업 매칭 및 가용 예산 산출** — 자치구별로 각각 계산
- **예산 필터** — 가용 예산으로 자치구 평균 임대비용(보증금 + 월세 3개월)을 감당할 수 있는 곳만 통과
- **매출 · 영업 유지 예측** — 매출은 중앙값과 80% 예측구간, 영업 유지는 1 · 3년 뒤에도 영업하고 있을 확률
- **상권 성장세 반영** — 지금은 평범하지만 성장 중인 지역을 더 높게 평가
- **추천 근거 설명** — 순위가 나온 이유를 항목별로 분해하고 요약 문장 제공
- **지역 직접 검색 · 상권 상세 · 후보지 비교(최대 4곳)**
- **로그인 없이 사용** — 최근 추천과 관심 동네는 브라우저에 저장

> 예측 결과는 참고 정보이며, 최종 판단과 책임은 사용자에게 있습니다.

## AI 모델

| 모델 | 무엇을 예측하나 | 기법 | 입력 | 결과 |
|---|---|---|---|---|
| **매출** | 다음 분기 점포당 매출 (하한 · 중간 · 상한) | XGBoost 분위수 회귀 + CQR 보정, 지난 분기에서 출발해 변화만 학습 | 41개 — 과거 매출 · 가게 수 · 유동인구 · 손님 구성 · 임대료 | R² 0.94 · 지난 분기 값 그대로보다 오차 13%↓ · 범위 적중률 83% |
| **영업 유지** | 1 · 3년 뒤에도 영업 중일 확률 | XGBoost 생존분석(AFT), 아직 영업 중인 가게도 학습 | 55개 — 매출 모델 41개 + 개업 · 폐업 이력 · 가게 정보 · 반경 300m 경쟁 | C-index 0.67 · 1 · 2 · 3년 확률이 실제와 3%p 이내 |
| **지원사업 추출** | 공고문의 금액 · 지역 · 나이 · 자격 조건 | LLM(Claude) 구조화 + 사람 검수 | 공고 551건 | 원문 일치율 93%(무작위 표본 30건) |

- 평가는 **시간 순서**로 나눴습니다. 학습에 쓰지 않은 최근 자료로만 시험해, 미래 정보가 섞이지 않게 했습니다.
- 추천 점수 비율(매출 60 · 영업 유지 30 · 성장세 10)은 과거 시점을 재현한 **백테스트**로 7가지 비율을 비교해 골랐습니다.
- 영업 유지 확률은 인허가 기록이 있는 15개 업종만 있습니다. 나머지 업종은 점포 수 증감을 대신 보여 줍니다.

## 성과

<div align="center">
<table>
<tr>
<td align="center" width="520">
<br>
<sub><b>2 0 2 6 &nbsp; Y . A . B &nbsp; H A C K A T H O N</b></sub>
<h2>★ &nbsp;장 려 상&nbsp; ★</h2>
<b>팀 홈즈시그널</b> &nbsp;·&nbsp; 타운시그널<br>
<sub>2026. 11. 29. &nbsp;|&nbsp; 영남대학교 천마아트센터 이시원 컨벤션홀</sub><br>
<sub>주관 영남대학교 첨단AI산업인재양성 부트캠프사업단 · 한국산업기술진흥원(KIAT)</sub>
<br><br>
</td>
</tr>
</table>
</div>

<img src="assets/slide_13_conclusion.jpg" alt="결론 — 지원금을 더하면 갈 수 있는 구가 13곳에서 24곳으로" width="100%">

- **2026 Y.A.B 해커톤 장려상**(2026. 11. 29., 영남대학교) — 팀 홈즈시그널
- 시연 조건(29세 · 경력 2년 · 자본금 3천만 원 · 33㎡ · 커피)에서 지원금을 더하면 초기 임대비용을 감당할 수 있는 자치구가 **13곳 → 24곳**, 추천 1~3위(가회동 · 사직동 · 남영동)가 모두 **지원금이 있어야 후보에 들어옴**
- 매출 예측 — 학습에 쓰지 않은 최근 두 분기(30,024건)에서 R² 0.94, 지난 분기 값을 그대로 쓸 때보다 오차 13% 작음
- 영업 유지 예측 — C-index 0.67(운영 기준 0.65), 1 · 2 · 3년 영업 유지 확률이 실제와 3%p 이내
- 지원사업 공고 551건 수집, 사람이 원문과 확인한 공고만 계산에 사용

> 지원금은 받을 수 있는 최대치 기준이며, 실제 선정은 각 사업의 심사로 정해집니다.

## 기술 스택

| 분야 | 기술 |
|:---:|---|
| **Frontend** | ![React](https://img.shields.io/badge/React%2018-0d1117?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-0d1117?style=flat-square&logo=vite&logoColor=646CFF) ![Leaflet](https://img.shields.io/badge/Leaflet-0d1117?style=flat-square&logo=leaflet&logoColor=199900) |
| **Backend** | ![Python](https://img.shields.io/badge/Python%203.11-0d1117?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=009688) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-0d1117?style=flat-square&logo=sqlalchemy&logoColor=D71F00) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-0d1117?style=flat-square&logo=postgresql&logoColor=4169E1) |
| **AI · Data** | ![XGBoost](https://img.shields.io/badge/XGBoost-0d1117?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-0d1117?style=flat-square&logo=pandas&logoColor=ffffff) ![GeoPandas](https://img.shields.io/badge/GeoPandas-0d1117?style=flat-square) ![Claude](https://img.shields.io/badge/Claude%20API-0d1117?style=flat-square&logo=anthropic&logoColor=ffffff) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=2496ED) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0d1117?style=flat-square&logo=githubactions&logoColor=2088FF) ![AWS](https://img.shields.io/badge/AWS%20ECR%20·%20EC2-0d1117?style=flat-square&logo=amazonwebservices&logoColor=FF9900) ![Vercel](https://img.shields.io/badge/Vercel-0d1117?style=flat-square&logo=vercel&logoColor=ffffff) |

## 활용 데이터

| 구분 | 데이터 소스 |
|---|---|
| 상권·매출·유동인구 | 서울시 상권분석서비스 (서울 열린데이터광장) |
| 개업·폐업 | 서울시 상권분석서비스, 지방행정 인허가(LOCALDATA) |
| 임대료 | 한국부동산원 소규모상가 임대료 (자치구 단위로 집계) |
| 지원사업 | 기업마당 지원사업 API, 서울시·자치구 청년창업 지원사업 공고 |

## 저장소

| 저장소 | 내용 |
|---|---|
| [TownSignalServer](https://github.com/Town-Signal/TownSignalServer) | API · 배치(데이터 수집 · AI 모델 학습 · 예측표 생성) · 공통 계산 로직 (Python · FastAPI) |
| [TownSignalFE](https://github.com/Town-Signal/TownSignalFE) | 프론트엔드 (React · Vite) · [town-signal.vercel.app](https://town-signal.vercel.app) |

## 팀원

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/gyumin123"><img src="https://github.com/gyumin123.png" width="100px;" alt="규민"/><br /><b>규민</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/FAITRUEE"><img src="https://github.com/FAITRUEE.png" width="100px;" alt="성진"/><br /><b>성진</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/HanSatCode"><img src="https://github.com/HanSatCode.png" width="100px;" alt="석희"/><br /><b>석희</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/nohhyun03"><img src="https://github.com/nohhyun03.png" width="100px;" alt="현석"/><br /><b>현석</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/RohSeungmin"><img src="https://github.com/RohSeungmin.png" width="100px;" alt="승민"/><br /><b>승민</b></a>
    </td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/gyumin123">@gyumin123</a></td>
    <td align="center"><a href="https://github.com/FAITRUEE">@FAITRUEE</a></td>
    <td align="center"><a href="https://github.com/HanSatCode">@HanSatCode</a></td>
    <td align="center"><a href="https://github.com/nohhyun03">@nohhyun03</a></td>
    <td align="center"><a href="https://github.com/RohSeungmin">@RohSeungmin</a></td>
  </tr>
  <tr>
    <td align="center">백엔드 · 팀장</td>
    <td align="center">CTO · AI</td>
    <td align="center">PM · 프론트엔드</td>
    <td align="center">백엔드</td>
    <td align="center">데이터</td>
  </tr>
</table>

---
