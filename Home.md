# Virtual Reality Video Field of View Collector (VVFC)
가상현실 영상(이하 VR 영상)의 스트리밍 기술이 발전함에 따라 다양한 방식이 발표, 개발되고 있다. 해당 프로젝트는 사용자로 하여금 영상별 시청 중인 부분에 대한 시야각 값(yaw, pitch)을 입력받아 저장하며, 해당 값을 dashboard를 통해 시각화 하는 것을 도와준다.

수집한 시야각을 활용하여 VR 영상을 스트리밍할 때, 일부 타일만 고화질로 전송하는 방식을 통해 더 효율적인 스트리밍을 할 수 있을 것으로 기대한다.

***

## 1. 소개
### 목적
Android OS 기반의 모바일 기기를 사용하여 VR 영상을 시청할 때, VrVideoViewer는 사용자는 현재 시선에 대한 시야각 값을 반환한다. 이 때, yaw, pitch라는 두 가지의 값을 반환하며, 해당 값은 기기와 독립적이며, 영상과 연관되어있다. 이는 사용자가 어떻게 기기를 기울여서 영상을 보든, 특정 영상 위치에 대해서 고정적인 시야각 값을 반환한다는 의미이다.

결과적으로 사용자는 자신이 시청하는 위치에 대한 시야각 값을 서버에 보냄으로써, 영상 별 시야각 수집을 도와줄 수 있으며,  서버는 사용자가 가장 많이 본 부분을 확인하여 해당 부분만 고화질로 인코딩하는 시스템을 추가할 수 있을 것이다.

### 특징

- Android OS 기반 클라이언트
  - 해당 프로젝트의 클라이언트는 Android OS를 기반으로 제작되었다. 이는 Google에서 제공하는 VR SDK를 더욱 효율적으로 활용하기 위함이다.
- EdgeX를 통한 손쉬운 데이터 교환
  - 해당 프로젝트의 백엔드 서버는 EdgeX를 기반으로 제작되었다. 영상 스트리밍 특성상 다양한 위치에서 다양한 사용자가 하나의 영상을 보낸 경우가 많은데, 엣지 컴퓨팅 시스템을 쉽게 설계할 수 있도록 도와주는 EdgeX 플랫폼을 활용하여, 시스템의 확장성을 염두에 두고 설계를 진행할 수 있다.
- Python을 통한 간단하고 깔끔한 Dashboard
  - 해당 프로젝트의 프론트엔드 dashboard 서버는 Python과 Plotly를 기반으로 제작되었다. 간단한 문법 및 사용법으로 많은 개발자에게 사랑 받고 있는 Python을 사용하였기에, 다른 개발자가 해당 프로젝트를 쉽고 간단하게 수정할 수 있을 것으로 기대되며, 이는 오픈소스 생태계의 활성화에 대한 영향을 미칠 수도 있을 것이다.

### 필요한 도구 및 프로그램
1. [Python](https://www.python.org/downloads/) (> 3.5.x)
2. [EdgeX Platform](https://wiki.edgexfoundry.org/display/FA/Get+EdgeX+Foundry+-+Users)
3. [MongoDB](https://www.mongodb.com/)_(If **only** you choose the **Developer version of EdgeX** Platform)_
4. Some IDEs or Tools to run or edit the source codes([Pycharm](https://www.jetbrains.com/pycharm/), [Eclipse](https://www.eclipse.org/))


### 설치 방법
1. [필요한 도구 및 프로그램](#필요한-도구-및-프로그램)을 설치한다.
2. 프로젝트를 `clone` 한다.
 > `git clone https://github.com/Team-PYL/CapstoneDesign-VVFC.git`
3. 클라이언트의 res/values 중 EdgeX 서버에 대한 IP를 본인의 EdgeX 서버 컴퓨터 IP로 수정한다.
4. 서버의 Dashboard 프로젝트 중, IP와 관련된 부분을 본인의 EdgeX 서버 컴퓨터 IP로 수정한다.

***

## 2. Server Side
### 목적
client로부터 전달받은, 사용자가 본 시각 데이터를 받아 처리하여 분석하고 홈페이지에 시각화함

### 개발 및 수정 시 필요한 프로그램
- Python (> 3.5.x)
- Pycharm

### 파일 및 클래스
- `app.py`
  - 기본적인 Dashboard 실행 파일이며, 서버로부터 받은 시야각을 타일 넘버로 mapping하여 출력해주는 역할을 수행함
- `Helper/DataHelper/EdgeXInitHelper.py`
  - EdgeX는 데이터를 입력하기 전에 어떠한 데이터를 입력할건지에 대한 rule interface를 작성해야하는데, 해당 작성을 도와주는 역할을 수행함
- `Helper/RestHelper/EdgeXRestHelper.py`
  - 작성된 rule interface에 따라 수집된 FoV 데이터를 불러올 수 있도록 도와주는 역할을 수행함
- `Helper/RestHelper/item/EdgeXRestItem.py`
  - EdgeX 서버에 REST API를 보낼 때, 각 상황에 맞는 Body값에 대한 Item Interface를 구현해둔 파일

***

## 3. Client Side
### 목적
사용자가 해당 어플리케이션을 통해 영상을 시청하며 FoV를 서버로 전송할 수 있도록 도와준다.

### 개발 및 수정 시 필요한 프로그램
- [Android Studio(SDK)](https://developer.android.com/studio/)
- [Google VR SDK](https://github.com/googlevr/gvr-android-sdk)
- [Retrofit2](http://square.github.io/retrofit/)

### 파일 및 클래스
- `ui/Home/MainActivity.java`
  - 어플리케이션의 제일 초기 화면에 나타나는 Activity로 영상의 리스트를 보여준다. 아이템을 클릭하면 VideoViewActivity를 호출하며, 이를 통해 영상을 시청할 수 있다.
- `ui/VideoViewer/VideoViewActivity.java`
  - 영상을 시청할 수 있도록 도와주는 Activity이며, 추가적인 Thread를 통해 일정 간격마다의 FoV 값을 기록한다. 영상이 모두 실행되었다면 FoV 정보를 묶어, EdgeX 서버로 전송한다. 전송은 Retrofit2를 사용했다.
- `restapi/EdgexRestInterface.java`
  - EdgeX 서버로 정보를 전송할 때 사용하는 REST API EndPoint를 작성해둔 Interface이며, 해당 interface에서부터 URL를 불러와 REST API를 호출하는 형태를 따르고 있다.
- `base`
  - 기본적인 안드로이드 어플리케이션의 Boiler Plate 코드이다.

***

## 4. 부가 정보
### 마케팅 플랜
현재 마케팅 시장의 SWOT를 분석해보면 :
- Strengths : 현재 스트리밍 시장에서 FoV를 적극적으로 활용하는 새로운 시스템이며, Android OS 기반의 기기와 완벽한 호환성을 가진다.
- Weaknesses : VR 영상 스트리밍 시장은 현재 발전하고 있기에, 많은 수요가 없다.
- Opportunities : 많은 수의 VR 영상이 스트리밍 서비스를 기다리고 있지만, 효율적으로 개발하여 사용할 수 있는 서비스가 없다.
- Threats : 다른 스트리밍 서비스 또한 마찬가지로 빠른 속도로 발전할 것이다.


## [0. Credits](https://github.com/Team-PYL/CapstoneDesign-VVFC/wiki/0.-Credits)
### [1. Introduction](https://github.com/Team-PYL/CapstoneDesign-VVFC/wiki/1.-Introduction)
### [2. Server Side](https://github.com/Team-PYL/CapstoneDesign-VVFC/wiki/2.-Server-Side)
### [3. Client Side](https://github.com/Team-PYL/CapstoneDesign-VVFC/wiki/3.-Client-Side)