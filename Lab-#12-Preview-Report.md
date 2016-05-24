# Topic
1. OpenCV or image processing libraries
2. QT or GUI framework

## Introduce OpenCV 
  OpenCV的全稱是Open Source Computer Vision Library，是一個跨平台的電腦視覺庫。OpenCV可用於開發實時的圖像處理、電腦視覺以及模式識別程式。
  OpenCV用C++語言編寫，它的主要介面也是C++語言，但是依然保留了大量的C語言介面。該庫也有大量的Python, Java and MATLAB/OCTAVE (版本2.5)的介面。這些語言的API介面函式可以通過線上文件獲得。[4]現在也提供對於C#, Ch,[5] Ruby的支援。

**OpenCV's application areas include:**

2D and 3D feature toolkits

Egomotion estimation

Facial recognition system

Gesture recognition

Human–computer interaction (HCI)

Mobile robotics

Motion understanding

Object identification

Segmentation and recognition


## Introduce QT or GUI framework
  Qt（英語發音：/ˈkjuːt/，發音同「cute」[4][5][6]）是一個跨平台的C++應用程式開發框架。廣泛用於開發GUI程式，這種情況下又被稱為部件工具箱。也可用於開發非GUI程式，比如控制台工具和伺服器。
經過多年發展，Qt不但擁有了完善的C++圖形函式庫，而且近年來的版本逐漸整合了資料庫、OpenGL函式庫、多媒體函式庫、網路、指令碼函式庫、XML函式庫、WebKit函式庫等等，其核心函式庫也加入了行程間通信、多執行緒等模組，極大的豐富了Qt開發大規模複雜跨平台應用程式的能力，真正意義上實作了其研發宗旨「Code Less; Create More; Deploy Anywhere.」。

由於各家編譯器良莠不齊。Qt本身為了跨平台相容性，只能以「最低相容規格」來設計。因此Qt必須具備RTTI、動態建立、Persistence/Serialization的基礎建設，以及建構出自己的容器元件。


## Related parts of our lab

The term “embedded vision” refers to the use of computer vision technology in embedded systems. Stated another way, “embedded vision” refers to embedded systems that extract meaning from visual inputs.
 OpenCV, a library of computer vision software algorithms originally designed for vision applications and research on PCs has recently expanded to support embedded processors and operating systems.
## Question of our lab
OpenCV 演算法在有限容量的嵌入式系統中的計算速度會不會因為容量限制而變得太慢？