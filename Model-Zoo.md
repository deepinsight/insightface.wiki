# InsightFace Model Zoo

## 1. Face Detection models.

SSH model_v1 on [BaiduDrive](https://pan.baidu.com/s/1AoNAIq2pD1H58xuzoOIrIw) and [Dropbox](https://www.dropbox.com/s/ra203akvfnqtek8/ssh-model.zip?dl=0)

Evaluation on WIDER FACE:

| Impelmentation     | Easy-Set | Medium-Set | Hard-Set | Speed    |
| ------------------ | -------- | ---------- | -------- | -------- |
| MTCNN              | 0.851    | 0.820      | 0.607    | CPU realtime |
| Original Caffe SSH | 0.93123  | 0.92106    | **0.84582**  | GPU realtime |
| Our SSH Model_v1      | **0.93394**  | **0.92187**    | 0.83682  | GPU realtime |

## 2. Face Alignment models.

### 2.1 2D Face Alignment

### 2.2 3D Face Alignment

### 2.3 Dense Face Alignment

## 3. Face Recognition models.

[LResNet100E-IR|Emore@BaiduDrive](https://pan.baidu.com/s/1wuRTf2YIsKt76TxFufsRNA), Trained on MS1Mv2/Emore dataset.
Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.77      | 98.27     | 98.28       | 98.47         |

[MobileFaceNet@BaiduDrive](https://pan.baidu.com/s/1If28BkHde4fiuweJrbicVA)
Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.50      | 88.94     | 95.91       | -----         |

[LResNet50E-IR@BaiduDrive](https://pan.baidu.com/s/1mj6X7MK), [@GoogleDrive](https://drive.google.com/open?id=1x0-EiYX9jMUKiq-n1Bd9OCK4fVB3a54v)
Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.80      | 92.74     | 97.76       | 97.64         |

[LResNet34E-IR@BaiduDrive](https://pan.baidu.com/s/1jKahEXw)
Performance:

| Method  | LFW(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------ | --------- | ----------- | ------------- |
|  Ours   | 99.65  | 92.12     | 97.70       | 96.70         |


*`Caffe`* [LResNet50E-IR@BaiduDrive](https://pan.baidu.com/s/1ENjcACInLfBGHZ8e7Fc-XA), converted by above MXNet model.
Performance:

| Method  | LFW(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace1M(%) |
| ------- | ------ | --------- | ----------- | ------------- |
|  Ours   | 99.74  | -TBD-     | -TBD-       | -TBD-         |

## 4. Face Attribute models.

### 4.1 Gender&Age 
ResNet50x2 trained on Asian dataset.
[BaiduDrive](https://pan.baidu.com/s/1f8RyNuQd7hl2ItlV-ibBNQ)
[Dropbox](https://pan.baidu.com/s/1f8RyNuQd7hl2ItlV-ibBNQ)

### 4.2 Expression

