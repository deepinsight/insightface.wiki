# InsightFace Model Zoo

## 1. Face Detection models.

SSH model_v1 on [BaiduDrive](https://pan.baidu.com/s/1AoNAIq2pD1H58xuzoOIrIw) and [Dropbox](https://www.dropbox.com/s/ra203akvfnqtek8/ssh-model.zip?dl=0)

SSH model_v2 on [BaiduDrive](https://pan.baidu.com/s/1wjgc227L-pPhdwunk948DA)

Evaluation on WIDER FACE:

| Impelmentation     | Easy-Set | Medium-Set | Hard-Set | Speed    |
| ------------------ | -------- | ---------- | -------- | -------- |
| MTCNN              | 0.851    | 0.820      | 0.607    | CPU realtime |
| Original Caffe SSH | 0.93123  | 0.92106    | 0.84582  | GPU realtime |
| Our SSH Model_v1      | 0.93394  | 0.92187    | 0.83682  | GPU realtime |
| Our SSH Model_v2      | 0.93489  | 0.92281    | 0.84525  | GPU realtime |

##  2. Face Alignment models.

### 2.1 2D Face Alignment

### 2.2 3D Face Alignment

### 2.3 Dense Face Alignment

##  3. Face Recognition models.

### 3.1 LResNet100E-IR,ArcFace@ms1m-refine-v2

[BaiduDrive](https://pan.baidu.com/s/1wuRTf2YIsKt76TxFufsRNA) and [Dropbox](https://www.dropbox.com/s/tj96fsm6t6rq8ye/model-r100-arcface-ms1m-refine-v2.zip?dl=0)

Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.77      | 98.27     | 98.28       | 98.47         |

### 3.2 LResNet50E-IR,ArcFace@ms1m-refine-v1

[BaiduDrive](https://pan.baidu.com/s/1mj6X7MK) and [Dropbox](https://www.dropbox.com/s/ou8v3c307vyzawc/model-r50-arcface-ms1m-refine-v1.zip?dl=0)

Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.80      | 92.74     | 97.76       | 97.64         |


### 3.3 LResNet34E-IR,ArcFace@ms1m-refine-v1

[BaiduDrive](https://pan.baidu.com/s/1jKahEXw) and [Dropbox](https://www.dropbox.com/s/yp7y6jic464l09z/model-r34-arcface-ms1m-refine-v1.zip?dl=0)

Performance:

| Method  | LFW(%) | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------ | --------- | ----------- | ------------- |
|  Ours   | 99.65  | 92.12     | 97.70       | 96.70         |

### 3.4 MobileFaceNet,ArcFace@ms1m-refine-v1

[BaiduDrive](https://pan.baidu.com/s/1If28BkHde4fiuweJrbicVA) and [Dropbox](https://www.dropbox.com/s/akxeqp99jvsd6z7/model-MobileFaceNet-arcface-ms1m-refine-v1.zip?dl=0)

Performance:

| Method  | LFW(%)     | CFP-FP(%) | AgeDB-30(%) | MegaFace(%)   |
| ------- | ------     | --------- | ----------- | ------------- |
|  Ours   | 99.50      | 88.94     | 95.91       | -----         |

## 4. Face Attribute models.

### 4.1 Gender&Age 
ResNet50x2 trained on Asian dataset.
[BaiduDrive](https://pan.baidu.com/s/1f8RyNuQd7hl2ItlV-ibBNQ)
[Dropbox](https://www.dropbox.com/s/2xq8mcao6z14e3u/gamodel-r50.zip?dl=0)

### 4.2 Expression

