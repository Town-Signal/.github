# 타운시그널 (TownSignal)

> 내 조건과 받을 수 있는 지원금으로, 어디서 창업하면 유리한지 거꾸로 찾아주는 서비스

영남대학교 'AI서비스프로젝트' 수업 팀 프로젝트입니다.

**서비스** — https://town-signal.vercel.app

---

## 무엇을 만드나요?

서울 지역 청년 예비창업자가 나이·자격증·경력·자본금·희망 업종을 입력하면, 정부·서울시·자치구 청년 창업 지원사업 요건과 매칭해 **받을 수 있는 지원금을 계산**하고, 자본금과 합쳐 25개 자치구별 **가용 예산**을 구합니다. 그 예산으로 자치구 평균 임대비용을 감당할 수 있는 곳의 행정동을 골라, (행정동 × 업종) 조합별 **점포당 예상 매출과 영업 유지 확률**을 순위로 보여줍니다.

핵심은 '조회'가 아니라 **'역산'** 입니다. 위치를 먼저 정하는 것이 아니라, 지원금을 예산으로 환산해 지역을 거꾸로 찾습니다.

## 왜 필요한가요?

- 예비창업자는 지원사업이 자신에게 얼마나 해당하는지, 받으면 최종 예산이 얼마가 되는지 스스로 계산하기 어렵습니다.
- 지원사업 검색과 상권분석이 서로 다른 서비스로 나뉘어 있어, 지원금을 확인한 뒤 지역을 다시 찾아야 하는 이중 작업이 필요합니다.
- 기존 상권분석 서비스는 창업 위치를 이미 정했다는 전제라, 어디서 시작할지 모르는 예비창업자와 맞지 않습니다.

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

## 성과

- **2026 Y.A.B 해커톤**(2026. 11. 29., 영남대학교) 최종 발표
- 매출 예측 — 학습에 쓰지 않은 최근 두 분기(30,024건)에서 R² 0.94, 지난 분기 값을 그대로 쓸 때보다 오차 13% 작음
- 영업 유지 예측 — C-index 0.67(운영 기준 0.65), 1 · 2 · 3년 영업 유지 확률이 실제와 3%p 이내
- 지원사업 공고 551건 수집, LLM이 뽑은 조건의 원문 일치율 93%(무작위 표본 30건), 사람이 확인한 공고만 계산에 사용
- 시연 조건(29세 · 자본금 3천만 원 · 커피)에서 지원금을 더하면 갈 수 있는 자치구가 13곳 → 24곳, 추천 1~3위가 모두 지원금으로 후보에 들어옴

## 활용 데이터

| 구분 | 데이터 소스 |
|---|---|
| 상권·매출·유동인구 | 서울시 상권분석서비스 (서울 열린데이터광장) |
| 개업·폐업 | 서울시 상권분석서비스, 지방행정 인허가(LOCALDATA) |
| 임대료 | 한국부동산원 소규모상가 임대료 (자치구 단위로 집계) |
| 지원사업 | 기업마당 지원사업 API, 서울시·자치구 청년창업 지원사업 공고 |

## 저장소

- [TownSignalServer](https://github.com/Town-Signal/TownSignalServer) — API · 배치(데이터 수집 · AI 모델 학습) · 공통 로직 (Python · FastAPI)
- [TownSignalFE](https://github.com/Town-Signal/TownSignalFE) — 프론트엔드 (React)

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
