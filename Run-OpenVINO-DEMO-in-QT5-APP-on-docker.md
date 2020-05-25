# 一.概要 <br>
本文章使用OpenVINO範例加上QT5實作出Demo APP，並將其封裝成docker images，以方便後續可以快速且簡易的部屬至各項硬體上運作。

# 二.工具介紹
## 1. OpenVINO
OpenVINO的全名為Open Visual Inferencing and Neural Network Optimization，它的目的是為了加速inference任務而生，內建的Inference Engine可針對DNN模型進行最佳化處理，讓Intel系列的CPU (如PC端)、VPU (如Movidius Stick)及ARM CPU (如樹莓派)在無GPU的環境中也能快速的運行。

![avatar](https://github.com/joywork00/images/blob/master/openvino.png?raw=true)
openVINO所提供最重要的功能是Model Optimizer以及Inference Engine，這是openVINO的動作流程：

1.Train a Model：首先我們如同以往的方式，訓練出一個DL Model。<br>
2.Run Model Optimizer：執行openVINO的模型優化器，將Inference model進行優化，產出xml及bin兩種檔案，稱為IR (InfeRence) model。<br>
3.openVINO的Inference Engine可直接讀取IR model。<br>
4.使用者可透過openVINO Toolkit與Inference Engine進行溝通整合。<br>

## 2. QT5
## 3. Docker

# 三.