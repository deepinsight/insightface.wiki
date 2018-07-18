# InsightFace Model Zoo

## 1. InsightFace/ArcFace recognition models.

[LResNet100E-IR|Emore@BaiduDrive](https://pan.baidu.com/s/1wuRTf2YIsKt76TxFufsRNA), Trained on insightv2/Emore dataset.
Performance:

| Method  | LFW(%)     | CFP-FF(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | --------- | ----------- | ------------- |
|  Ours   | 99.77      | -----     | 98.27     | 98.28       | 98.47         |

[MobileFaceNet@BaiduDrive](https://pan.baidu.com/s/1If28BkHde4fiuweJrbicVA)
Performance:

| Method  | LFW(%)     | CFP-FF(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | --------- | ----------- | ------------- |
|  Ours   | 99.50      | -----     | 88.94     | 95.91       | -----         |

[LResNet50E-IR@BaiduDrive](https://pan.baidu.com/s/1mj6X7MK), [@GoogleDrive](https://drive.google.com/open?id=1x0-EiYX9jMUKiq-n1Bd9OCK4fVB3a54v)
Performance:

| Method  | LFW(%)     | CFP-FF(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | --------- | ----------- | ------------- |
|  Ours   | 99.80      | 99.83     | 92.74     | 97.76       | 97.64         |

[LResNet34E-IR@BaiduDrive](https://pan.baidu.com/s/1jKahEXw)
Performance:

| Method  | LFW(%) | CFP-FF(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------ | --------- | --------- | ----------- | ------------- |
|  Ours   | 99.65  | 99.77     | 92.12     | 97.70       | 96.70         |


*`Caffe`* [LResNet50E-IR@BaiduDrive](https://pan.baidu.com/s/1ENjcACInLfBGHZ8e7Fc-XA), converted by above MXNet model.
Performance:

| Method  | LFW(%) | CFP-FF(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace1M(%) |
| ------- | ------ | --------- | --------- | ----------- | ------------- |
|  Ours   | 99.74  | -TBD-     | -TBD-     | -TBD-       | -TBD-         |

## 2. Gender&Age models.

[ResNet50x2@BaiduDrive](https://pan.baidu.com/s/1f8RyNuQd7hl2ItlV-ibBNQ), trained on Asian dataset.

## 3. Face detection models.

SSH model_v1 on [BaiduDrive](https://pan.baidu.com/s/1AoNAIq2pD1H58xuzoOIrIw) and [GoogleDrive](https://drive.google.com/open?id=1r7FjiAFTb1jbdU-iee-s5s8BMyeSewOj)

Evaluation on WIDERFACE:

| Impelmentation     | Easy-Set | Medium-Set | Hard-Set | Speed    |
| ------------------ | -------- | ---------- | -------- | -------- |
| MTCNN              | 0.851    | 0.820      | 0.607    | CPU realtime |
| Original Caffe SSH | 0.93123  | 0.92106    | **0.84582**  | GPU realtime |
| Our SSH Model_v1      | **0.93394**  | **0.92187**    | 0.83682  | GPU realtime |

