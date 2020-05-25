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
Qt Quick是Qt5中使用的使用者介面技術，Qt Quick的本身是多種技術的集合：<br>
1.QML - 標記語言使用者介面<br>
2.JavaScript - 動態指令碼語言<br>
3.Qt C++ - 高度便攜增強的C++庫<br>
與HTML類似，QML是一種標記性語言。元素被標記在QtQuick的花括號Item{}中。它為建立使用者介面、開發人員高效性、易於閱讀性而設計。使用者介面可以使用JavaScript程式碼來增強。QtQuick能夠很容易使用QtC++來擴充套件自己的本地功能。簡而言之UI被稱為前端，本地部分稱為後端。這可以讓你從使用者介面部分分割應用程式的密集計算和本地操作。
## 3. Docker

# 三.