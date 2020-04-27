## 데이터
- 데이터 key point(joint) 변경시 데이터 csv 파일을 변경하는데, 이때는 `deeplabcut.convertcsv2h5(path_config_file)` 실행해줘야함.

## 학습
- 특정 step(checkpoint)부터 학습시키고싶으면 pose_config.yaml의 init_weights값에 해당 checkpoint 파일의 경로를 추가해주면 됨. [Ref](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/functionDetails.md#g-train-the-network)