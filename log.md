# 작업 로그

## [2026-11-27] init | 위키 구조 생성
- raw/, wiki/, templates/, CLAUDE.md, index.md, log.md 초기화

## [2026-11-27] ingest | 화이트보드 사진 5장 (세금·연금계좌·20억 운용)
- 원본: raw/data/20261127_*.jpg (동일 화이트보드 다각도 촬영 5장)
- 생성: wiki/concepts/account-tax-comparison.md, wiki/strategies/cash-20eok-tax-strategy.md
- 갱신: index.md
- 손글씨 판독 불확실 항목은 페이지에 "미확인"으로 표기

## [2026-11-27] ingest | 사용자 보충 설명 (해외($)/국내(원), 법인, 가수금, 할인채)
- 원본: raw/articles/20261127-user-supplement.md
- 갱신: wiki/concepts/account-tax-comparison.md, wiki/strategies/cash-20eok-tax-strategy.md
- 생성: raw/reports/finance-tax-slides.html (표지 + 2쪽)

## [2026-11-27] ingest | 사용자 보충 설명 2 (계좌별 해외 투자, 납입·인출 한도)
- 원본: raw/articles/20261127-user-supplement-2.md
- 갱신: wiki/concepts/account-tax-comparison.md, wiki/strategies/cash-20eok-tax-strategy.md
- 이동: 슬라이드 raw/reports/finance-tax-slides.html → reports/finance-tax-slides.html (내용 갱신)

## [2026-11-27] ingest | 사용자 보충 설명 3 (ISA 총 한도 1억, 최대 적립 3~4억)
- 원본: raw/articles/20261127-user-supplement-3.md
- 갱신: wiki 2개 페이지, reports/finance-tax-slides.html

## [2026-12-03] query | 매크로 관점 ETF 자산배분 오픈소스 조사
- 원본: raw/data/20261203-oss-asset-allocation-search.tsv
- 생성: wiki/strategies/macro-etf-asset-allocation-oss.md (112개)
- 갱신: index.md
