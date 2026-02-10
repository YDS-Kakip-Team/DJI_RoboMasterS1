# DJI RoboMaster S1 on kakip

This document describes how to implement kakip to DJI RoboMaster S1 to controlled by kakip.
To enjoy with RoboMaster S1, It is highly recommended to add the USB wifi module(using telnet) such as EP-AC1686 refer to EP-AC1686_Guide of kakip_docs repository.

## CONTENTS

1. RoboMaster S1 modification
2. Build source
3. Run

![kakipRobo](README_image/kakipRobo.jpg)

## 1. RoboMaster S1 modification
### 1\-1\. Remove inteligent controller and camera
### 1\-2\. Modify(cut and assemble) a cable which is connected to intelligent controller with following table.

##### \< Cable wires assinment table \>
| inner wires color | connect to             |
|:-----------------:|:----------------------:|
| green             | kakip CANH pin of CAN2 |
| white             | kakip CANL pin of CAN2 |
| black             | kakip GND pin of CAN2  |
| red               | no use                 |

[Refer to CAN2(CN9) connector specification](https://yds-kakip-team.github.io/techdoc/en/3/3-1/3-1-5/)

![calbe](README_image/cable.jpg)




### 1\-3\. Set a kakip same location insted of inteligent controller and connect to CAN2 conector with modified cable(see 1-2).
### 1\-4\. Set a USB PD battery for kakip's power.(using a USB PD trigger module to input DC 12V to kakip)


## 2. Build source
### 2\-1\. Install Required Packages
```
$ sudo apt update
$ sudo apt install -y build-essential
```
### 2\-2\. Download source

```
wget https://raw.githubusercontent.com/YDS-Kakip-Team/DJI_RobomasterS1/main/kakipRoboSrc.tar.gz
tar xf kakipRoboSrc.tar.gz
```

### 2\-3\. Build
```
cd kakipRobo/bin
./build.sh clean all
```

## 3. Run
RoboMaster S1 control menu showed after run the program, it can contorol to move(forward/backward/left/rigt),gimbal(yow/pitch) and blaster functions.
```
cd kakipRobo/bin
./kakipRobo
```



