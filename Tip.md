## 데이터
- 데이터 key point(joint) 변경시 데이터 csv 파일을 변경하는데, 이때는 `deeplabcut.convertcsv2h5(path_config_file)` 실행해줘야함.

- 영상 데이터는 1080p 이면 extract_frame에서 에러남. 720p 이하 화질이어야 하는듯. 온라인에서 화질 변환해주는거 있으니 [여기](https://video.online-convert.com/convert-to-mp4)서 하면 됨

- 데이터 수는 얼마나 되어야 하는가? [Ref](https://forum.image.sc/t/poor-performance-issue/36938/2) => 논문에서는 1080장, 최소 iter는 20만
![](https://user-images.githubusercontent.com/26498433/81250199-5161a980-905b-11ea-9870-9b5c3369f19d.png)

## 라벨링
- input 이미지는 png 형식이어야함(최신 버전에서는 JPG도 지원한다고 함)

- 만약에 body part(key point 찍을 부위)가 안보이면 라벨링하면 안됨(DeepLabCut 논문의 **D.Label Frames** 참고)

- key point 순서는 왼쪽 오른쪽을 왔다갔다 안하는게 좋음

- Pairwise한 prediction을 지원하지 않는 이유 [Ref](https://github.com/AlexEMG/DeepLabCut/issues/219)

## 학습
- 특정 step(checkpoint)부터 학습시키고싶으면 pose_config.yaml의 init_weights값에 해당 checkpoint 파일의 경로를 추가해주면 됨. [Ref](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/functionDetails.md#g-train-the-network)
```
init_weights: /home/petpeotalk/Desktop/DeepLabCut/examples/DeepLabCut Test-zzanzu-deeplabcut-2020-04-28/dlc-models/iteration-0/DeepLabCut TestApr28-trainset95shuffle1/train/snapshot-80000
```

## 테스트
- 새로운 영상에 학습시킨 모델로 skeleton을 확인하고 싶은 경우, [add_video], [analyze_video]후 [create_labeled_video]를 실행시키면됨. 

- loss 값의 의미 [Ref](https://github.com/AlexEMG/DeepLabCut/issues/562)

## config.yaml
- `p-cutoff` : This specifies the threshold of the likelihood and helps distinguisheing likely body parts from uncertain ones. The default is set to 0.1

## 여러 객체 검출?
- 현재 작업중이라고 함. [Ref1](https://forum.image.sc/t/multiple-animals-tracking-and-real-time-tracking/29205/5) [Ref2](https://www.youtube.com/watch?v=_qbEqNKApsI&app=desktop)
- [뭔가 영감을 주는 영상](https://www.youtube.com/watch?time_continue=107&v=LgaHoFBpE2k&feature=emb_title)
- [실제 쥐 영상](https://www.youtube.com/watch?v=6zDh7E0F8IY)