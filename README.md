# DeepLabV3 기반 차선 검출 프로젝트

DeepLabV3 기반 의미론적 분할(Semantic Segmentation) 모델을 활용하여 도로 이미지에서 차선 영역을 픽셀 단위로 검출하고, 다양한 도로 환경에서의 성능을 비교·분석한 프로젝트입니다.

본 프로젝트는 자율주행 환경에서 차선 인식 성능이 조명, 노면 상태, 장애물, 차선 가림 등 외부 조건에 따라 크게 달라질 수 있다는 점에 주목하여 진행되었습니다. 단순히 전체 성능을 측정하는 데 그치지 않고, 도로 환경을 여러 조건으로 구분하여 모델의 강점과 한계를 분석하는 데 초점을 두었습니다.

## 프로젝트 개요

* DeepLabV3 기반 차선 검출 모델 구현
* AIHub 도로 주행 이미지 데이터 활용
* JSON 라벨 데이터를 이용한 Ground Truth Mask 생성
* 차선/배경 이진 세그멘테이션(Binary Segmentation) 수행
* Dice Score, Recall, Precision, Accuracy 기반 성능 평가
* 환경별 예측 결과 시각화 및 오류 사례 분석

## 데이터셋

본 프로젝트에서는 AIHub에서 제공하는 **「차선 및 횡단보도 인지를 위한 수도권 지역 도로 주행 영상 및 이미지 데이터」**를 활용했습니다.

총 3,067장의 차선 이미지를 사용하였으며, 데이터는 다음과 같은 비율로 분할했습니다.

```text
Train : Validation : Test = 70 : 20 : 10
```

이미지는 모두 960×540 크기로 통일하였으며, JSON 라벨 데이터를 기반으로 차선 영역만 표시한 Ground Truth Mask를 생성했습니다.

데이터셋은 저장소에 포함되어 있지 않으며, 실행 시 아래와 같은 구조로 배치해야 합니다.

```text
data/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── masks/
    ├── train/
    ├── val/
    └── test/
```

## 모델

본 프로젝트에서는 PyTorch에서 제공하는 **DeepLabV3-ResNet50** 모델을 사용했습니다.

DeepLabV3는 Semantic Segmentation을 위한 CNN 기반 모델로, Atrous Convolution과 ASPP(Atrous Spatial Pyramid Pooling)를 활용하여 다양한 스케일의 특징을 효과적으로 추출할 수 있습니다. 이를 통해 얇고 길게 이어지는 차선 영역을 픽셀 단위로 정밀하게 검출할 수 있습니다.

모델은 차선과 배경을 구분하는 이진 분할(Binary Segmentation) 문제로 설정하였으며, 출력 채널 수를 2개로 수정하여 학습을 진행했습니다.

## 학습 환경

* 플랫폼: Google Colaboratory Pro
* GPU: NVIDIA T4
* Python: 3.11.12
* PyTorch: 2.6.0
* Torchvision: 0.21.0
* Backbone: ResNet50
* Optimizer: Adam
* Scheduler: ReduceLROnPlateau
* Loss Function: CrossEntropy Loss + Dice Loss
* Epochs: 50
* Batch Size: 4
* Learning Rate: 0.0001

## 저장소 구조

```text
lane-segmentation-deeplabv3/
├── README.md
├── notebooks/
│   ├── lane_segmentation_deeplabv3.ipynb
│   └── lane_segmentation_evaluation_visualization.ipynb
├── results/
│   ├── evaluation_metrics.png
│   ├── best_case_visualization.png
│   └── worst_case_visualization.png
├── docs/
│   ├── paper.pdf
│   └── presentation.pdf
├── requirements.txt
└── .gitignore
```

## 노트북 구성

### `lane_segmentation_deeplabv3.ipynb`

모델 학습을 위한 노트북입니다.

주요 내용

* Google Drive 데이터셋 로드
* 이미지 및 마스크 데이터셋 구성
* Train / Validation / Test 데이터 분할
* DeepLabV3-ResNet50 모델 설정
* CrossEntropy Loss와 Dice Loss 기반 학습
* 학습 결과 저장

### `lane_segmentation_evaluation_visualization.ipynb`

모델 평가 및 시각화를 위한 노트북입니다.

주요 내용

* 학습된 모델 불러오기
* 환경별 테스트 데이터 평가
* Dice Score, Recall, Precision, Accuracy 계산
* 원본 이미지, 정답 마스크, 예측 마스크 비교
* TP, FP, FN 기반 오버레이 시각화 생성

## 성능 평가

모델 성능은 전체 데이터뿐만 아니라 환경별 데이터셋으로 구분하여 평가했습니다.

평가 환경은 다음 네 가지로 구성했습니다.

1. 차선이 선명하게 보이는 양호한 환경
2. 과도하게 밝은 환경
3. 어두운 환경
4. 차량, 장애물 또는 다양한 색상의 차선이 포함된 복잡한 환경

주요 평가지표는 Dice Score이며, 보조 지표로 Recall, Precision, Accuracy를 함께 사용했습니다.

## 실험 결과

| 환경     | Dice Score | Recall | Precision | Accuracy |
| ------ | ---------- | ------ | --------- | -------- |
| 전체 데이터 | 87.35      | 87.75  | 87.94     | 99.13    |
| 양호한 환경 | 92.56      | 93.39  | 92.27     | 99.51    |
| 과노출 환경 | 47.77      | 45.60  | 61.71     | 98.29    |
| 어두운 환경 | 67.80      | 65.90  | 74.82     | 98.20    |
| 복잡한 환경 | 62.71      | 61.12  | 71.13     | 98.16    |

실험 결과, 차선이 명확하게 보이는 환경에서는 높은 성능을 보였지만 과노출, 저조도, 복잡한 도로 환경에서는 성능이 크게 감소하는 것을 확인할 수 있었습니다.

특히 과노출 환경에서는 Dice Score가 가장 낮게 나타났으며, 이는 강한 빛으로 인해 차선 특징이 흐려져 모델이 차선을 제대로 인식하지 못했기 때문으로 분석됩니다. 또한 시각화 결과에서도 어려운 환경일수록 False Negative 영역이 증가하는 경향을 확인할 수 있었습니다.

## 시각화

평가 노트북에서는 다음 요소를 포함한 비교 이미지를 생성합니다.

* 원본 이미지 (Original Image)
* 정답 마스크 (Ground Truth Mask)
* 예측 마스크 (Predicted Mask)
* 오버레이 이미지 (Overlay Image)

오버레이 이미지의 색상은 다음과 같이 표시됩니다.

```text
TP: 빨간색
FP: 초록색
FN: 파란색
```

이를 통해 모델이 차선을 정확히 검출한 영역, 잘못 검출한 영역, 그리고 놓친 영역을 직관적으로 확인할 수 있습니다.

## 주요 분석 결과

* 차선이 선명한 환경에서는 DeepLabV3가 높은 성능을 보였다.
* 조명 변화는 차선 검출 성능에 큰 영향을 미쳤다.
* 과노출 환경에서는 False Negative가 크게 증가하였다.
* 어두운 환경과 복잡한 도로 환경에서도 성능 저하가 발생하였다.
* 차선 영역은 이미지 내 비중이 작기 때문에 Accuracy만으로는 성능을 평가하기 어렵다.
* Dice Score, Recall, Precision 및 시각화 분석이 모델 성능을 보다 정확하게 평가하는 데 효과적이었다.

## 향후 연구

어려운 도로 환경에서의 성능 향상을 위해 다음과 같은 방향을 고려할 수 있습니다.

* 밝기 및 대비 변화에 대한 데이터 증강(Data Augmentation)
* 과노출 및 저조도 환경 데이터 추가 확보
* 차선 연속성을 개선하기 위한 후처리(Post-processing)
* 가려지거나 흐려진 차선 복원을 위한 Diffusion 기반 Inpainting 기법 적용

## 기술 스택

* Python
* PyTorch
* Torchvision
* OpenCV
* NumPy
* Matplotlib
* scikit-learn
* Google Colab

## 참여자

* 안혜민
* 장현수

## 감사의 말

본 연구는 서울여자대학교 소프트웨어중심대학사업단의 지원을 받아 수행되었습니다.