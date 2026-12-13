# 이상치 추가에 따른 ML 모델 성능 비교

기계학습실습 기말 개별 프로젝트 | 25010154 강태윤

이상치를 제거하는 대신 **학습 데이터에 이상치를 계속 추가**하면, KNN / Random Forest / CatBoost 중 어떤 모델이 성능(F1-score)을 가장 잘 유지하는지 비교한 프로젝트입니다.

## 바로 실행하기 (Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/taeyun3250/MLproject/blob/main/outlier_experiment.ipynb)

1. 위 **Open In Colab** 버튼을 클릭합니다.
2. Colab 상단 메뉴에서 **런타임 → 모두 실행**을 클릭합니다.
3. 끝입니다. 별도의 파일 업로드나 경로 설정은 필요 없습니다.
   - 데이터는 이 저장소의 `data/ai4i2020.csv`를 코드가 자동으로 읽어옵니다.
   - CatBoost는 노트북 중간의 `!pip install catboost` 셀에서 자동 설치됩니다. (약 20~30초)
   - 전체 실행 시간은 약 1~2분입니다.

> 버튼이 안 보이면 Colab에서 **파일 → GitHub에서 노트북 열기**를 선택하고
> `taeyun3250/MLproject`를 입력한 뒤 `outlier_experiment.ipynb`를 선택하세요.

## 폴더 구조

```
MLproject/
├── outlier_experiment.ipynb   # 실험 코드 (주석 포함)
├── README.md                  # 설명 및 실행 방법
└── data/
    └── ai4i2020.csv           # AI4I 2020 Predictive Maintenance Dataset
```

## 데이터

- AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository)
- 10,000개 샘플, 14개 컬럼, 타깃: `Machine failure` (정상 약 96.6%로 불균형)
- 사용한 피처: `Type`(범주형) + 연속형 센서 5개 (공기 온도, 공정 온도, 회전 속도, 토크, 공구 마모)
- 클래스가 불균형하므로 accuracy 대신 **F1-score**로 평가했습니다.

## 실험 방법

1. train/test 분리 (8:2, `random_state=0`)
2. 범주형 `Type`에 LabelEncoder 적용
3. **train 데이터에만** `Rotational speed [rpm]`을 0으로 바꾼 이상치를 100 / 200 / 500 / 1000 / 1500 / 2000개 주입 (test는 원본 유지)
4. StandardScaler 적용 (train 기준 fit)
5. KNN, Random Forest, CatBoost 학습 후 F1-score 비교

## 결과

| 이상치 개수 | 0 | 100 | 200 | 500 | 1000 | 1500 | 2000 |
|---|---|---|---|---|---|---|---|
| KNN | 0.4554 | 0.4272 | 0.4118 | 0.4118 | 0.4118 | 0.4078 | 0.4000 |
| Random Forest | 0.7023 | 0.7121 | 0.7031 | 0.6769 | 0.7077 | 0.7031 | 0.6929 |
| CatBoost | 0.6387 | 0.6167 | 0.6207 | 0.5965 | 0.5983 | 0.5739 | 0.5862 |

- **KNN**: 거리 기반이라 이상치 주입 직후부터 F1이 계속 하락
- **Random Forest**: 가장 안정적으로 성능 유지
- **CatBoost**: 예상과 달리 KNN처럼 하락

## 실행 환경

- Google Colab (Python 3)
- pandas, numpy, scikit-learn, matplotlib (Colab 기본 설치)
- catboost (노트북 안의 `!pip install catboost` 셀에서 설치)
