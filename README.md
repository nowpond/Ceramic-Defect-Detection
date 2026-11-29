# 세라믹 기판 결함 탐지

YOLO11s로 세라믹 기판 이미지에서 표면 결함의 종류와 위치를 탐지합니다. 입력 해상도 640·1024와 CLAHE 적용 여부를 조합해 네 가지 조건을 비교합니다.

| 조건 | 입력 해상도 | CLAHE |
|---|---:|---|
| A | 640 | 미적용 |
| B | 1024 | 미적용 |
| C | 640 | 적용 |
| D | 1024 | 적용 |

## Colab에서 학습과 평가 실행

1. [Mendeley Data의 공개 원본](https://data.mendeley.com/datasets/55yb7hh55r/1)에서 ZIP을 내려받습니다. 본인 Google Drive의 **내 드라이브**에 `fs_semiconductor` 폴더를 만들고 ZIP을 넣습니다. 노트북의 기본 ZIP 이름은 `Ceramic-defect Annotated dataset for surface defec.zip`입니다. 이름이 다르면 준비 노트북의 `ZIP_PATH`를 실제 파일명에 맞춥니다.
2. Colab에서 [데이터 준비 노트북](notebooks/00_prepare_ceramic_drive.ipynb)을 열고 본인 Drive를 연결합니다. CPU 런타임에서 실행해도 됩니다. **Drive 동기화 완료**가 표시되면 `내 드라이브/fs_semiconductor/ceramic_dataset/` 아래에 데이터가 준비됩니다.
3. Colab에서 [A–D 학습·평가 노트북](notebooks/ceramic_final_abcd_cached.ipynb)을 열고 **GPU 런타임**을 선택합니다. 처음부터 실행하면 네 조건을 각각 30에포크 학습하고 결과를 평가합니다. 필요한 패키지는 노트북에서 설치합니다. `ultralytics==8.3.200`을 사용합니다.
4. 새 결과는 본인 Drive의 `fs_semiconductor/최종/experiments/<실험 ID>/`에 저장됩니다. GPU와 소프트웨어 버전도 실험 설정에 기록되므로 실행 환경에 따라 실험 ID와 처리 시간이 달라질 수 있습니다.

기본 경로는 두 노트북에서 동일합니다. 다른 폴더를 사용한다면 데이터 준비 노트북의 `ZIP_PATH`와 `DRIVE_DATASET_DIR`, 학습 노트북의 `PROJECT`를 함께 수정하세요. 공개용 노트북은 대용량 Drive 캐시 저장을 기본으로 끄며, 작업 데이터는 Colab 런타임에 생성합니다. Colab 세션이 초기화되면 작업 데이터가 다시 생성됩니다.

## 기존 실험 결과

실험 `3863d6226aa0`의 테스트 이미지 292장에 대한 결과입니다. mAP와 F1은 서로 다른 평가 방식으로 계산했습니다. F1은 운영점 `conf=0.25`에서 측정했습니다.

| 조건 | mAP@50 | mAP@50–95 | F1 |
|---|---:|---:|---:|
| A | 56.29% | 24.37% | 51.11% |
| B | 49.41% | 22.36% | 47.60% |
| C | 50.32% | 21.89% | 45.84% |
| D | 47.87% | 21.55% | 45.81% |

- [mAP](results/3863d6226aa0/map.csv)과 [Precision·Recall·F1·추론 시간](results/3863d6226aa0/operating_metrics.csv)
- [클래스별 AP](results/3863d6226aa0/class_ap.csv), [클래스별 운영 지표](results/3863d6226aa0/class_operating_metrics.csv), [결함 크기별 Recall](results/3863d6226aa0/size_recall.csv)
- [조건별 효과 비교](results/3863d6226aa0/test_effects.csv), [모델 선택에 사용한 검증 이미지 목록](results/3863d6226aa0/val_selection.csv)

## 학습된 가중치로 추론하기

조건 A의 `best.pt`를 `A-best.pt`라는 이름으로 받아둔 경우, Python 환경에서 다음 명령으로 새 이미지에 결함 탐지를 실행할 수 있습니다.

```bash
python -m pip install ultralytics==8.3.200
yolo predict model=A-best.pt source=sample.jpg imgsz=640 conf=0.25 iou=0.7
```

## 데이터 출처

Yingjie Liang, *Ceramic-defect: Annotated dataset for surface defect detection on ceramic substrates in manufacturing*, [Mendeley Data, V1](https://doi.org/10.17632/55yb7hh55r.1), CC BY 4.0.
