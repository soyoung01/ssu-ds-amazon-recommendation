# SSU Data Science Amazon Top-K Recommendation

Kaggle 대회 [SSU-DataScience Amazon top-k recommendation](https://www.kaggle.com/competitions/ssu-data-science-amazon-top-k-recommendation) 팀 과제 코드입니다. 유저별 Top-20 아이템을 추천하고 Recall@20으로 평가합니다.

- 팀명: byebye
- 최종 성능: CV Recall@20 0.0781 / Public LB 0.08163 (ART on), ART off 시 CV 0.0675 / LB 0.07099

## 파일 구성

```
ssu-ds-amazon-recommendation
ㄴ final_model.ipynb          최종 제출 모델. 데이터 로드부터 submission.csv 생성까지 노트북 하나로 실행
ㄴ exp1_eda.ipynb             탐색적 데이터 분석
ㄴ exp2_baseline_rerank.ipynb 베이스라인 (인기도, LightGCN, EASE, ItemKNN, RP3beta) → 후보 생성 → 앙상블 → LambdaRank 재정렬 → ART 도입
ㄴ exp3_improve.ipynb         재정렬 개선 실험 (랭커 정규화, 텍스트 후보원, 메타 및 리뷰 특성, 랭커 앙상블 등)
ㄴ exp3-1_stabilize.ipynb     exp3 1절(안정화)에 표로 요약한 실험의 코드와 원본 출력
ㄴ README.md
```

실험 노트북의 출력은 원래 실행 기록을 옮긴 것입니다.

## 규칙 준수

- 대회 데이터만 사용.
- Dataset Ordering Artifact는 주최 측 공지에 따라 이번 대회에 한해 사용했고, ART off 결과를 함께 보고했습니다.