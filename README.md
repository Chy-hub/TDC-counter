# TDC-counter
* 主要功能：对 TDC 的数据进行采集与处理
* 实际效果图：
![捕获1](https://user-images.githubusercontent.com/44578389/196106119-fd9da0a8-fd7d-4e06-afcc-d686a0568cc7.PNG)
![捕获2](https://user-images.githubusercontent.com/44578389/196106153-ee4e9df8-33cc-42fc-953e-46e0508ec6b6.PNG)
![捕获3](https://user-images.githubusercontent.com/44578389/196106165-5cf4e69a-e54c-46d1-8791-3bc89d1d9cbc.PNG)
* 项目 exe 发行地址：[Github](https://github.com/WhiteChimney/TDC-counter/releases)

## 硬件信息
* 仪器型号：Agilent Acqiris TC890 U1051A（详见 resources/Acqiris\ Manuals）
* 系统支持：Windows x86, x64

## Features
* 可视化配置，实时数据处理与显示
* 可同时显示单道计数、自定义符合计数，以及信号到达时间的统计直方图
* 参数均可调，且配置自动保存
* 单道计数与符合计数的数据可保存
* 可通过统计面板进行长时间数据累计分析（实时给出平均值与标准差），支持单击复制数据
* 符合、直方图算法可以跨 Start (COM) 周期来寻找计数
* 支持外部扩展功能，与电压源、温湿度计等串口、VISA 仪器进行通信

## 项目信息
* 版本：Qt5.12.12 ，Qwt-6.2.0
* 编译项目时，lib 文件夹下的 dll 需要放置在运行目录下，或者确保其在系统环境变量目录中

## 项目结构
* `main.cpp`：Qt 应用入口，创建并显示主窗口 `Widget`
* `TDC-counter.pro`：工程文件，声明依赖的 Qt 模块、Qwt 库与硬件驱动，收录全部源码、表单和资源
* `include/`：硬件厂商与第三方接口头文件（Acqiris TDC、VISA、Qwt、Thorlabs）以及项目公共头
* `lib/`：随项目分发的二进制依赖（AqDrv4、VISA、TLTSP、Qwt 库及相关 dll），需放在运行目录或系统路径
* `sources/`：核心算法与数据处理函数（TDC 配置、单道/符合计数、直方图、数据合并等）
* `tools/`：硬件通信与通用组件（采集线程、仪器控制封装、统计通道、可复制数码管、状态指示灯等）
* `ui/`：Qt 窗口实现与 .ui 表单（主窗口与测试、符合计数、直方图、统计、外部扩展等子界面）
* `resources/`：图标与 Qt 资源清单 `pic.qrc`，以及 Acqiris 设备手册等附件

### UI Classes
* Widget: 主窗口
* TestWidget: 测试窗口
* CoincidenceWidget: 符合计数窗口
* HistogramWidget: 直方图窗口
* StatisticsWidget: 统计窗口
* extAppWidget: 外部扩展功能窗口

### 功能 Classes
* AcquisitionThread: 采集线程
* StatisticsChannel: 进行统计的通道
* QSimpleLed: 自定义状态指示灯（来自 [CSDN 网友](https://blog.csdn.net/weixin_37818081/article/details/119803320)）
* cliplcdnumber: 自定义可复制数字的 LcdNumber
* dp832a、tsp01: 仪器通信

### 子函数
* configTDC: 配置 TDC 参数
* computeSingleChannelCount: 计算单道计数
* computeCoincidenceCount: 计算符合计数
* computeHistogramCounts: 计算直方图的数据
* mergeDataFiles: 合并并生成最终数据文件

> *Copyright Agilent Technologies, Inc. 2006-2008*
