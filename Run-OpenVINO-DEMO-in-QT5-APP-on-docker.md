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

Qt是一個跨平台的 C++ 開發庫，主要用來開發圖形用戶界面（Graphical User Interface，GUI）程序，當然也可以開發不帶界面的命令行（Command User Interface，CUI）程序。<br>

Qt Quick是Qt5中使用的使用者介面技術，Qt Quick的本身是多種技術的集合：<br>
1.QML - 標記語言使用者介面<br>
2.JavaScript - 動態指令碼語言<br>
3.Qt C++ - 高度便攜增強的C++庫<br>
與HTML類似，QML是一種標記性語言。元素被標記在QtQuick的花括號Item{}中。它為建立使用者介面、開發人員高效性、易於閱讀性而設計。使用者介面可以使用JavaScript程式碼來增強。QtQuick能夠很容易使用QtC++來擴充套件自己的本地功能。簡而言之UI被稱為前端，本地部分稱為後端。這可以讓你從使用者介面部分分割應用程式的密集計算和本地操作。
## 3. Docker
Docker 是開放原始碼專案，將應用程式自動化部署為可攜式且可自足的容器，在雲端或內部部署上執行。<br>
![avatar](https://github.com/joywork00/images/blob/master/docker.png?raw=true)
如上圖所示，Docker 容器可以在客戶資料中心的本地、外部服務提供者或雲中、Azure 上運行。 Docker 映射容器也可以在 Linux 和 Windows 上本機運行。 不過，Windows 映像只能在 Windows 主機上執行，而 Linux 映像可以在 Linux 主機和 Windows 主機上執行 (目前是使用 Hyper-V Linux VM)，其中主機是指伺服器或 VM。<br>
開發人員可以使用 Windows、Linux 或 macOS 上的開發環境。 在開發電腦上，開發人員執行的 Docker 主機是 Docker 映像部署所在，包括應用程式及其相依性。 在 Linux 或 Mac 上工作的開發人員會使用 Linux 型的 Docker 主機，他們只能建立適用於 Linux 容器的映像。 （在 Mac 上工作的開發人員可以從 macOS 編輯代碼或運行 Docker CLI，但截至本文編寫時，容器不會直接在 macOS 上運行。在 Windows 上工作的開發人員可以為 Linux 或 Windows 容器創建映射。
# 三.實做過程
## 一.
首先須先撰寫一隻QT5 APP，並將OPENVINO DEMO與其結合，本文使用的方法是將OPENVINO inference code 移植進QT裡運行，以達到在QT中呈現OPENVINO影像之目的。<br>
此作法易遇到下列問題： <br>
1.移植C++程式容易缺少引用library與.so檔 <br>
2.原生OPENVINO g++版本與QT5 g++版本不相同，編譯上可能出現錯誤 <br>
在搬動程式碼的過程中容易出現多個Error，此時需適時修改部份OPENVINO原生程式碼，這部份可能佔用整個實做較為大部份的時間。 <br>
在QT中使用pushButton、label作出簡易的UI界面。<br> 
![avatar](https://github.com/joywork00/images/blob/master/qt_UI.png?raw=true)
## 二.
開始製作Docker images，開始製作可運行QT5與Openvino Demo的docker image，該步驟的重點在於撰寫Dockerfile，在建構Dockerfile時必須盡量簡化image的大小，本次選擇的方法是修改Openvino安裝腳本，將一些多餘不需要的安裝包和範例去掉，使他在安裝時只安裝所需的東西，並將Openvino範例與QT5 APP事先在封裝前建構好，即可只將結果打包進去，可減少在建構過程中還要安裝c++依賴項，這可縮減許多空間。
## 三.

