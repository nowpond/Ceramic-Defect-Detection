# 세라믹 기판 결함 탐지

**YOLO11s로 세라믹 기판 표면에서 결함의 위치와 종류를 탐지합니다.**

입력 해상도를 640에서 1024로 높이거나, CLAHE로 이미지의 국소 대비를 보정하면 탐지 성능이 달라질까요? 두 요소를 조합한 네 가지 조건을 비교했습니다.

[실험 결과](#실험-결과) · [Colab에서 다시 학습하기](#colab에서-다시-학습하기) · [기존 모델로 탐지하기](#기존-모델로-탐지하기)

## 실험 결과

> **조건 A (640px, CLAHE 미적용)**가 테스트 이미지 292장에서 **mAP@50 56.29%**, **F1 51.11%**로 가장 높았습니다.

| 조건 | 입력 크기 | CLAHE | mAP@50 ↑ | mAP@50–95 ↑ | F1 ↑ |
|:---:|---:|:---:|---:|---:|---:|
| **A** | 640 | 미적용 | **56.29%** | **24.37%** | **51.11%** |
| B | 1024 | 미적용 | 49.41% | 22.36% | 47.60% |
| C | 640 | 적용 | 50.32% | 21.89% | 45.84% |
| D | 1024 | 적용 | 47.87% | 21.55% | 45.81% |

실험 ID는 `3863d6226aa0`입니다. F1은 신뢰도 임계값 `0.25`에서 계산했습니다.

<details>
<summary><strong>상세 결과 CSV 보기</strong></summary>

- 전체 평가 · [mAP](results/3863d6226aa0/map.csv), [Precision·Recall·F1·추론 시간](results/3863d6226aa0/operating_metrics.csv)
- 결함별 평가 · [클래스별 AP](results/3863d6226aa0/class_ap.csv), [클래스별 운영 지표](results/3863d6226aa0/class_operating_metrics.csv), [크기별 Recall](results/3863d6226aa0/size_recall.csv)
- 실험 비교 · [조건별 효과](results/3863d6226aa0/test_effects.csv), [모델 선택에 사용한 검증 이미지 목록](results/3863d6226aa0/val_selection.csv)

</details>

## Colab에서 다시 학습하기

**1. 이미지와 라벨 준비**

[공개 데이터셋](https://data.mendeley.com/datasets/55yb7hh55r/1)을 본인 Google Drive에 준비합니다. 압축을 풀었다면 아래 구조에 맞춰 데이터를 두고 2단계로 넘어갑니다. 경로가 다르면 메인 노트북의 `SOURCE_DIR`을 실제 위치로 바꾸세요.

| 내 드라이브의 경로 | 내용 |
|---|---|
| `fs_semiconductor/ceramic_dataset/image/{train,val,test}/` | 학습·검증·테스트 이미지 |
| `fs_semiconductor/ceramic_dataset/lables/txt/{train,val,test}/` | 각 이미지에 대응하는 YOLO `.txt` 라벨 |

ZIP 파일만 있다면 `내 드라이브/fs_semiconductor/`에 넣고 [데이터 준비 노트북](notebooks/00_prepare_ceramic_drive.ipynb)을 실행하세요. 파일명이 다르면 `ZIP_PATH`를 맞추고, 마지막에 **Drive 동기화 완료** 메시지를 확인합니다.

**2. 메인 노트북 실행**

[A–D 학습·평가 노트북](notebooks/ceramic_final_abcd_cached.ipynb)을 Colab에서 열고 **GPU 런타임**을 선택합니다. 본인 Drive를 연결하고 전체 셀을 실행하면 YOLO11s를 조건별로 30에포크 학습한 뒤 평가합니다. 첫 실행에서 전처리 데이터를 생성하며, 기본 설정에서는 Drive에 전처리 캐시를 저장하지 않습니다.

**3. 새 결과 확인**

결과는 본인 Drive의 `fs_semiconductor/최종/experiments/<실험 ID>/`에 저장됩니다. GPU와 소프트웨어 버전이 실험 설정에 포함되므로 환경에 따라 실험 ID와 추론 시간이 달라질 수 있습니다.

## 기존 모델로 탐지하기

조건 A의 가중치 `best.pt`를 가지고 있다면, 이미지 한 장을 준비해 아래 명령으로 결함을 탐지할 수 있습니다. 가중치 또는 이미지가 다른 폴더에 있으면 파일 경로를 바꾸세요.

```bash
python -m pip install ultralytics==8.3.200
yolo predict model=best.pt source=sample.jpg imgsz=640 conf=0.25 iou=0.7 save=True
```

## 데이터 출처

Yingjie Liang, *Ceramic-defect: Annotated dataset for surface defect detection on ceramic substrates in manufacturing*. [Mendeley Data, V1](https://doi.org/10.17632/55yb7hh55r.1), CC BY 4.0.
