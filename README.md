# Quant Research Portfolio (2027)

2026.12 ~ 2027.06 (27주) 동안 진행하는 정량 투자·통계·거시경제·알파 리서치 공개 포트폴리오 저장소입니다.  
모든 프로젝트는 **공개 시장 데이터(ETF · FRED · SEC EDGAR · Ken French)**만 사용하여 누구나 100% 재현 가능하도록 구성합니다.

> **보안 원칙**: 개인 증권 계좌 정보 및 WorldQuant BRAIN/IQC 제출 알파 수식 원문은 본 공개 저장소에 포함하지 않습니다.

---

## 월간 캡스톤 프로젝트 (6종)

| 월 | 폴더 | 핵심 질문 (이 프로젝트가 푸는 문제) | 핵심 산출물 | 상태 |
|---|---|---|---|---|
| **1월** | [`01-portfolio-monte-carlo/`](./01-portfolio-monte-carlo/) | "내 포트폴리오가 1년 뒤 최악의 경우 얼마나 깨질 수 있고, 어떻게 섞어야 덜 흔들릴까?" | ETF 상관행렬 · 효율적 프론티어 · 몬테카를로 10,000경로 VaR | ⬜ 예정 |
| **2월** | [`02-signal-validation-stats/`](./02-signal-validation-stats/) | "백테스트 수익률이 진짜 실력일까, 아니면 100번 돌려서 우연히 걸린 운일까?" | 다중가설검정(p-hacking) 시뮬 · OLS 팩터 회귀 · 장단기금리차 분석 | ⬜ 예정 |
| **3월** | [`03-pairs-garch-pca/`](./03-pairs-garch-pca/) | "시장 방향을 안 맞추고도(시장 중립) 수익을 내고, 폭락장 변동성을 미리 감지할 수 있을까?" | 공적분 페어 트레이딩 · GARCH 변동성 예측 · 섹터 PCA 분해 | ⬜ 예정 |
| **4월** | [`04-factor-backtest-ic/`](./04-factor-backtest-ic/) | "가치·모멘텀·퀄리티 전략에 실제 수수료와 과적합 페널티를 매겨도 살아남을까?" | Ken French 회귀 · 멀티팩터 워크포워드 · Deflated Sharpe & Turnover | ⬜ 예정 |
| **5월** | [`05-macro-regime-hmm/`](./05-macro-regime-hmm/) | "지금 경제 날씨가 맑음(골디락스)인지 폭풍(스태그플레이션)인지 데이터로 자동 판별할 수 있을까?" | FRED 6대 지표 4국면 지도 · HMM 레짐 스위칭 · 국면별 자산 성과표 | ⬜ 예정 |
| **6월** | [`06-risk-parity-stress-test/`](./06-risk-parity-stress-test/) | "2008 금융위기·2020 코로나·2022 금리 쇼크가 다시 와도 버티는 포트폴리오는?" | Shrinkage 공분산 · 리스크 패리티 · 역사적 위기 스트레스 테스트 | ⬜ 예정 |

---

## 리서치 아카이브 (월 2편 · 총 12편)
- [`reports/macro/`](./reports/macro/) — 월간 FRED 6대 지표 & 거시 4국면 1페이지 브리프 (6편)
- [`reports/equity/`](./reports/equity/) — SEC EDGAR 10-K / DART 기반 기업 1페이지 정량 리포트 & 역DCF 분석 (6편+)

## 외부 공식 활동
- **WorldQuant IQC 2027** — Stage 1 / Stage 2 진행 현황 및 방법론 요약 *(추후 업데이트)*
