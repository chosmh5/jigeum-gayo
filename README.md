# 지금 가볼까

서울시 공공시설(물품 보관함)의 **혼잡도를 예측**하는 웹 서비스입니다.
공공 API를 10분 주기로 수집해 시계열을 쌓고, 시설 유형별로 분류 모델을 학습해 카카오맵 위에 표시합니다.

> 코드는 AI 코딩 도구(Claude)를 활용해 작성했습니다. 문제 정의와 결과를 보고 다음 방향을 정하는 판단을 맡았습니다.

## 결과 (물품 보관함)

학습에 한 번도 나오지 않은 시설만 모아 테스트했습니다 (leave-facility-out).

| 항목 | 결과 |
|---|---|
| 최종 모델 | XGBoost + SMOTE |
| 교차검증 F1 (macro) | 0.488 |
| 미등장 시설 정확도 | 0.81 |
| '혼잡' recall | 0.55 |

| 모델 | CV F1 (macro) |
|---|---|
| RF (class_weight=balanced) | 0.460 |
| XGBoost | 0.466 |
| **XGBoost + SMOTE ✓** | **0.488** |
| XGBoost + ADASYN | 0.471 |
| XGBoost + BorderSMOTE | 0.462 |

자세한 수치: [`ml/reports/locker_model_comparison.md`](ml/reports/locker_model_comparison.md)

## 데이터

| 출처 | 행정안전부 한국지역정보개발원 공공데이터포털 |
|---|---|

| 레이블 | 기준 (잔여율) |
|---|---|
| 여유 (0) | 50% 초과 |
| 보통 (1) | 20% ~ 50% |
| 혼잡 (2) | 20% 이하 |

### 피처 (보관함)

| 피처 | 설명 |
|---|---|
| `hour` / `day_of_week` | 수집 시각의 시, 요일 |
| `capacity_bin` | 시설 규모 구간: 0=소형(≤10) / 1=중형(11~25) / 2=대형(26+) |
| `nearby_event_count` / `_seats` | 당일 반경 1km 내 공연 수 및 총 좌석 수 (하루치 배경 정보) |
| `show_window_count` / `_seats` | 현재 시각이 '공연 시작 2시간 전 ~ 종료' 구간에 걸치는 공연 수·좌석 수 |
| `is_show_window` | 위 구간에 걸치는 공연이 하나라도 있으면 1 |
| `nearest_subway_km` | 최근접 지하철역 거리(km), Kakao API |

## 검증 방식

처음에는 무작위로 나눠 검증했지만, 같은 시설의 데이터가 학습과 테스트에 함께 들어가 모델이 이미 본 시설을 기억하는 문제가 있었습니다. 그래서 시설 단위로 나눠(`GroupShuffleSplit`, `GroupKFold`) **처음 보는 시설**에서의 성능을 측정했습니다.

## 프로젝트 구조

```
.
├── data-collector/
│   ├── collector.py         # 열람실·보관함 실시간 수집
│   ├── kopis_collector.py   # KOPIS 공연 정보 수집
│   ├── scheduler.py         # 10분 주기 자동 수집
│   └── data/                # 수집 CSV (gitignore)
├── ml/
│   ├── enrich_locker.py     # KOPIS 공연 피처 생성
│   ├── enrich_subway.py     # 지하철 거리 피처 추가
│   ├── train.py             # 시설 유형별 모델 학습 (5종 비교)
│   ├── analyze_event_impact.py
│   ├── models/              # 학습된 pkl (gitignore)
│   └── reports/             # 모델 비교 리포트
├── backend/
│   └── main.py              # FastAPI 서버
└── frontend/
    ├── kakaomap.html        # 카카오맵 UI (standalone)
    └── src/                 # React 버전
```

## 실행 방법

각 폴더의 README에 설치·실행 방법이 있습니다.

1. [`data-collector`](data-collector/README.md) — API 키 입력 후 `python scheduler.py`로 수집
2. [`ml`](ml/README.md) — `python train.py`로 모델 학습
3. [`backend`](backend/README.md) — `uvicorn main:app --reload --port 8000`
4. [`frontend`](frontend/README.md) — `npm install && npm run dev`
