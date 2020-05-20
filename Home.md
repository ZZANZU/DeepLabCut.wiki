## 긴급(05/14)
- 강아지 포즈 인식이 가능한 모델 weight가 공개되었다...! 곧 가이드가 더 나올 예정인듯 하다! 
- [링크1](http://www.mousemotorlab.org/dlc-modelzoo)
- [링크2 - release note](https://github.com/AlexEMG/DeepLabCut/releases/tag/v2.1.8.1)

## 개요
- 전체적인 과정에 대한 가이드는 [이곳](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/UseOverviewGuide.md#how-to-guides)을 참고하기

- DeepLabCut이란? [한글 Ref](http://hugrypiggykim.com/2019/08/31/markerless-tracking-of-user-defined-features-with-deep-learning/)

> DeepLabCut is a software package for markerless pose estimation of animals performing various tasks. The software can manage multiple projects for various tasks. Each project is identified by the name of the project (e.g. TheBehavior), name of the experimenter (e.g. YourName), as well as the date at creation. This project folder holds a config.yaml (a text document) file containing various (project) parameters as well as links the data of the project.

- 곧 출시되는 2.2 버전(maDeepLabCut)에서는 multi-animal에 대한 pose estimation도 지원할 예정.

## 과정 ([link](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/UseOverviewGuide.md#option-3-using-the-program-terminal-start-ipython))
### 프로젝트 생성 및 설정
- 프레임 추출용 영상은 따로 한 곳에 모아두고, 프로젝트 생성시 해당 경로를 지정해놓으면 자동으로 프로젝트 폴더의 videos 폴더에 복사됨(자동으로 config.yaml의 video_set에 추가됨)

### 라벨링할 프레임 선정
### 라벨링
- 라벨링할 이미지는 .png 파일이어야함!

### Check Annotated Frames
### 학습 데이터셋 생성
### 모델 학습
### 학습된 모델 테스트
- evaluate_network()를 통해 미리 나눠놨던 validation 데이터에 대해서 inference를 진행한다.
- inference 결과 실제 key point의 위치와의 pixel 차이 정도를 가지고 최적의 step을 선정한다. [Ref](http://marketology.co.kr/google-ads/%EA%B5%AC%EA%B8%80-%EA%B4%91%EA%B3%A0-%EC%86%8C%EA%B0%9C-%EC%95%A0%EB%93%9C%EC%9B%8C%EC%A6%88%EB%9E%80/)
### Video Analysis and Plotting Results
