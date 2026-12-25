# 04. 멀티팩터 백테스트 & 과적합·거래비용 검증 (4월 캡스톤)

## 이 프로젝트가 푸는 현실 질문
> "가치주(싼 주식), 모멘텀(최근 잘 오르는 주식), 퀄리티(돈 잘 버는 우량주)를 섞으면 정말 시장을 이길까? 그리고 실제 매매 수수료·슬리피지(Turnover)와 과적합 페널티(Deflated Sharpe)를 빡세게 적용해도 살아남을까?"

## 이번 달에 배우고 직접 구현할 것
- **팩터 투자 이론**: 규모·가치 3팩터(`M38`), 모멘텀 4팩터(`M39`), 퀄리티·저변동성(`M40`), 팩터 동물원(`M41`)
- **실전 검증 (IQC 직결)**: Spearman Rank IC, 워크포워드 검증, **Deflated Sharpe Ratio(`M58`)**, **거래비용·Turnover 민감도(`M60`)**

## GitHub에 올릴 최종 결과물 (4월 말)
1. `factor_backtest_validation.ipynb` — Ken French 팩터 회귀 & 멀티팩터 워크포워드 백테스트
2. `figures/factor_cumulative_returns.png` — 팩터별 누적 성과 & 시장 대비 알파 분해
3. `figures/turnover_cost_decay.png` — 거래비용(bps) 증가에 따른 전략 Sharpe 감소 곡선
4. `README.md` 요약 (살아남은 팩터 vs 비용에 녹은 팩터 비교)
