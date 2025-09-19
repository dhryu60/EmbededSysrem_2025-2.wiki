# 실습1 : LED


## 목차

> 1. [전기 전자 이론](#전기-전자-이론)
> 2. [인터페이스 규격](#인터페이스-규격)
> 3. [PCIe (Peripheral Component Interconnect Express)](#pcie-peripheral-component-interconnect-express)
> 4. [실습 부품 정보](#실습-부품-정보)
> 5. [LED 실습 1 GPIO 라이브러리 사용](#led-실습-1-gpio-라이브러리-사용)
> 6. [LED 실습 2 Pull-up 저항 예시](#led-실습-2-pull-up-저항-예시)
> 7. [LED 실습 3 Pull-down 저항 예시](#led-실습-3-pull-down-저항-예시)
> 8. [LED 실습 후기](#led-실습-후기)

## 전기 전자 이론

### 전압과 전류

<img width="600" alt="Untitled (20)" src="https://github.com/user-attachments/assets/144c050f-e005-4bbb-8080-daf03c89b299">

- 전압: 전기를 공급하기 위해 사용되는 전기적 차이 [단위: 볼트(V)]
- 전류: 흐르는 전기의 양을 나타내고 전압에 의해 유도됨 [단위: 암페어(A)]

### 옴의 법칙

<img width="300" alt="Untitled (20)" src="https://github.com/user-attachments/assets/43b74ae4-7013-42d8-8450-d01f3a978f7c">

- 전압은 전류와 저항을 곱한 값이다. (전류가 증가하면 전압도 증가함)
- 전류는 저항과 반비례한다. (저항이 증가하면 전류가 감소함)
- 저항은 전압과 비례한다. (저항이 증가하면 전압도 증가함)

### 아날로그와 디지털신호

<img width="600" alt="Untitled (20)" src="https://github.com/user-attachments/assets/8748200a-b6a9-4034-b517-a2980ddad8d8">

- 아날로그 신호: 연속적인 값으로 표현되는 신호, 실제 환경에서 얻은 데이터를 처리
- 디지털 신호: 이산적인 값으로 표현되는 신호로 0과 1로 구성된 bit형태로 정보 전달, 컴퓨터 휴대폰 데이터를 처리하는데 사용

### 직류(DC)와 교류(AC)

<img width="600" alt="Untitled (20)" src="https://github.com/user-attachments/assets/2f481c18-bdc2-4b06-9bfa-9a7b808b6859">

- 직류(Direct Current): 전압의 크기와 방향이 일정하게 유지되는 전류의 형태. 건전지 배터리에 해당. 라즈베리파이에서 사용하는 전류 또는 직류
- 교류(Alternating Current): 시간에 따라 전압의 크기와 방향이 주기적으로 변하는 전류의 형태. 가정에서 사용하는 전기가 교류이고 단상 220V 60Hz이다.

### AC와 DC의 차이 및 사용 이유

1. 왜 AC(교류)를 사용하는가?
   - **전력 손실 문제**: 낮은 전압으로 전력을 전송하면 전선에서 손실이 큽니다. 이를 줄이기 위해 높은 전압으로 전송.
   - **교류의 장점**: 변압기를 사용해 전압을 쉽게 조절 가능. 송전할 때는 전압을 높이고, 가정에선 낮은 전압으로 변환하여 안전하게 사용.

2. 왜 DC(직류)는 가정에서 많이 쓰이는가?
   - **전자기기 사용**: 컴퓨터, 스마트폰, TV 등의 전자기기는 직류로 작동. 가정에 들어오는 AC 전원을 DC로 변환하여 사용함.

3. 왜 AC로 나누어서 쓰는가?
   - **전력 전송 효율성**: AC로 높은 전압을 이용해 전력을 멀리 전송한 후, 가정 내에서 낮은 전압으로 변환해 사용.
   - **변환 용이성**: AC는 변압기를 통해 전압을 쉽게 조정할 수 있음.

결론적으로, **AC는 전력 전송에서 효율적**이며, **DC는 가정 내 전자기기에 적합한 전원**을 제공합니다.

## 인터페이스 규격

Raspberry Pi는 다양한 인터페이스 규격을 지원하여 외부 장치와의 데이터 교환을 가능하게 합니다.

### I2C (Inter-Integrated Circuit)
- **특징**: 마스터-슬레이브 방식의 양방향 통신
- **핀**: SDA (데이터), SCL (클럭)
- **속도**: 기본 100kHz, 최대 3.4MHz
- **활용**: 온도 센서, RTC, LCD 디스플레이 등

### SPI (Serial Peripheral Interface)
- **특징**: 마스터-슬레이브 방식의 동기식 통신
- **핀**: MOSI, MISO, SCK, CS
- **속도**: MHz 단위의 빠른 데이터 전송
- **활용**: 고해상도 디스플레이, SD 카드, DAC 등

### UART (Universal Asynchronous Receiver-Transmitter)
- **특징**: 비동기식 직렬 통신
- **핀**: TX (전송), RX (수신)
- **활용**: 시리얼 콘솔, GPS 모듈, 블루투스 모듈

### 비교:
| 프로토콜 | 속도 | 복잡성 | 필요 핀 수 |
|----------|------|--------|------------|
| SPI      | 빠름 | 높음   | 4+         |
| I2C      | 중간 | 중간   | 2          |
| UART     | 느림 | 낮음   | 2          |

## PCIe (Peripheral Component Interconnect Express)

- 고속 데이터 전송을 위한 직렬 통신 인터페이스
- Raspberry Pi 4 및 그 이상의 모델에서 PCIe 레인 제공
- Raspberry Pi Compute Module 4 (CM4)에서 PCIe 2.0 x1 레인 사용 가능 (최대 5Gbps)

### 플로팅(floating) 현상

- 라즈베리파이에서 택트(Tact) 스위치를 연결할 때 저항을 사용하지 않고 연결한다면 스위치를 누를때와 누르지 않을때 차이가 없게된다.
- 이유 : 플로팅 현상때문인데, 떠 있는 상태로 신호가 0(LOW)과 1(HIGH)사이에 애매한 위치에 떠 있기 때문에 발생함.

## 실습 부품 정보

### GPIO (General Purpose Input/Output) PIN MAP

<img width="600" alt="Untitled (20)" src="https://github.com/user-attachments/assets/f10ab12a-7dd3-48b0-956c-8dd75f0510cc">

GPIO는 Raspberry Pi의 핵심 기능으로, 다양한 전자 장치와의 상호작용을 가능하게 합니다.

### GPIO 핀의 주요 기능:
- **입력**: 스위치 등 외부 장치로부터 신호 수신
- **출력**: LED 같은 장치 제어
- **PWM**: 서보 모터와 같은 장치의 속도 및 위치 제어

### GPIO 제어 방식:
- Python의 RPi.GPIO 라이브러리 사용
- C/C++, Scratch, Node.js 등 다양한 언어로 제어 가능

## 기타 부품(브래드보드, LED, 저항)

<img width="600" alt="Untitled (23)" src="https://github.com/user-attachments/assets/98ef947d-4987-4721-917f-0dbedb36d891">

* * *

## LED 실습 1 GPIO 라이브러리 사용

<details>
<summary><h2>Python in Raspberry Pi 5</h2><span style="color:gray;">(OS에서 파이썬 에디터 사용을 알아보려면 클릭하세요!)</span></summary>

라즈베리파이5는 최신 os를 설치하면 자체적으로 파이썬이 설치되어있음!

> Thonny IDE 편집기

- 사용방법 참고 [Raspberry Pi OS - Get Started with Thonny IDE (in 7 steps)](https://www.youtube.com/watch?v=GssM7hkwJrc)

<img width="400" alt="thonny" src="https://github.com/user-attachments/assets/971af7e6-729d-493e-a5a7-66b56bfa2c0f">

좌측 상단 메뉴에 개발탭 살펴보면 Thonny 편집기는 자체적으로 설치되어 있음.

> Nano 편집기
- 사용방법 참고 [Raspberry Pi - Use Nano to Edit Files on the Terminal](https://www.youtube.com/watch?v=CWmWowTfZds)

```
sudo nano [파일이름].py
```
Nano 편집기 사용방법은 위 명령어로 파일 생성 후, 편집기에 내용을 추가하면 됩니다.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4780da7b-a4fc-413f-8c38-3b8ef8060a1a">


</details>

### 코드

```
from gpiozero import LED

led = LED(12)

while True:
   number_input = int(input("Enter 0 or 1: "))
   if number_input ==1:
       led.on()
       print('P1 on -> led1 on')
   elif number_input == 0:
       led.off()
       print('P1 off -> led1 off')
```

<img width=400px src="https://github.com/user-attachments/assets/8f9ffc82-90a6-4625-9775-edb75551cb41">

### 연결 구조

<img width="400" alt="image" src="https://github.com/user-attachments/assets/20c849cb-8a38-41e0-980c-acc2044b8ea6">


#### 연결방법

| 라즈베리파이 | LED |
|:---:|:---:|
| GPIO 12 | VCC |
| GND | GND |

### 실습 결과

<img width=500px src="https://github.com/user-attachments/assets/670edd16-9cf5-4dfb-837b-518e3d252609">

* * *

## LED 실습 2 Pull-up 저항 예시

<img width="500" alt="embedded-led (1)" src="https://github.com/user-attachments/assets/1c6ce506-f49a-47c4-aa94-b8bca9537abb">

- 풀업 저항(Pull-up) : 저항을 전원쪽에 붙여줘서, 플로팅 현상을 해결하는 방법
- 스위치가 off로 열려있을 때 전류의 방향은 전원에서 IO핀으로 진행함.
- IO핀의 값은 HIGH(1)
- 스위치가 on 닫혀있을 때 전류의 방향은 SWITCH 그라운드로 진행함.
- IO핀의 값은 LOW(0)
- 참고: 라즈베리파이는 외부에 풀업 저항을 달지 않고 자체적으로 내부 풀업 저항을 소프트웨어로 사용할 수도 있음.

### 연결 구조

<img width=400px src="https://github.com/user-attachments/assets/465502c2-551d-413f-927d-7b58e8220904">

### 코드

<img width=500px src="https://github.com/user-attachments/assets/489ebf48-df98-46ee-912e-ff14241341e0">
<br>

- GPIO 16번, 21번은 OUTPUT으로 사용 GPIO 20번은 INPUT으로 사용함.
- GPIO16번은 풀업으로 사용함.
- pullup.on()을 통해 1상태를 유지. 항상 업 된 상태를 유지함.
- 스위치 입력이 없을땐 GPIO20번으로 1 신호가 들어감.
- 스위치를 누르게 되면 GPIO 20번으로 0이 들어감. GPIO 21번으로 1을 내보내서 LED를 ON 시킴.
- 플로팅 현상을 풀업 GPIO로 잡을 수 있음

#### 연결방법

| 라즈베리파이 | LED |
|:---------:|:---------:|
| GPIO 16 (PULL DOWN) | SWITCH 1 |
| GPIO 20 (IN) | SWITCH 1 |
| GPIO 11 (OUT) | LED VCC |
| GND | SWITCH 2 |
| GND | LED GND |

### 실습 결과

<img width=500px src="https://github.com/user-attachments/assets/d35d8566-2992-4602-b3e1-d7a5a1df2084">


* * *

## LED 실습 3 Pull-down 저항 예시

<img width="500" alt="embedded-led (2)" src="https://github.com/user-attachments/assets/27b96bb7-0c5b-4b0b-bcec-37020211d589">

- +) 오른쪽그림 틀림!!! 저건 풀업그림임~
- 풀다운 저항(Pull-down) : 풀업 저항과 반대로 저항을 그라운드쪽에 붙여서 플로팅 현상을 해결하는 방법
- 스위치가 off로 열려있을 때 전류의 방향은 IO핀에서 그라운드으로 진행함.
- INPUT핀의 값은 LOW(0)
- 스위치가 on 닫혀있을 때 전류의 방향은 전원에서 IO핀으로 진행함.
- INPUT핀의 값은 HIGH(1)

### 연결 구조

<img width=400px src="https://github.com/user-attachments/assets/bf93c8b6-7554-44f1-af9b-85d62ae9c0b8">

- GPIO 포트를 이용한 방법으로, Tact 스위치로 입력받고 led를 on off 하는 예제. GPIO는 플로팅 현상을 차단하기 위해 사용됨.
- 택트 스위치는 누르기 전에는 세로줄로 각각 연결되어 있다가 스위치를 누르고 있을 때는 4개의 핀이 모두 연결됨.

#### 연결방법

| 라즈베리파이 | LED |
|:---------:|:---------:|
| GPIO 16 (PULL DOWN) | SWITCH 1 |
| GPIO 20 (IN) | SWITCH 1 |
| 5V | SWITCH 2 |
| GPIO 21 (OUT) | LED + |
| GND | LED - |

### 코드

<img width=500px src="https://github.com/user-attachments/assets/cd6a9826-c95a-4298-901f-927d2796d2fd">

- GPIO 16번, 21번은 OUTPUT으로 사용하고 GPIO 20번은 INPUT으로 사용함.
- GPIO 16번은 풀다운으로 사용함.
- pulldown.off()을 통해 항상 0상태를 유지함. 항상 다운된 상태를 유지함
- 스위치 입력이 없을땐 GPIO 20번으로 0신호가 들어감 = 아무리 플로팅 해도 0이 들어옴.
- 스위치를 누르게 되면 GPIO 20번으로 1이 들어감 = GPIO 21번으로 1을 내보내 LED를 ON시킴
- 플로팅 현상을 풀다운 GPIO를 잡게 된다!

###  결과

<img width=500px src="https://github.com/user-attachments/assets/a45e9959-e234-496c-85c7-0719c8e6327d">

* * *

# 실습2 : DHT11


### 실습 환경

```
sudo apt-get update
sudo apt-get upgrade
```
> 먼저 운영체제를 업그레이드 해준다.

git clone https://github.com/adafruit/Adafruit_Python_DHT.git 으로 라이브러리 설치 (홈 디렉터리에 설치)

1. ls 명령어로 설치한 라이브러리 폴더 이름을 클릭!
2. ```cd Adafruit_Python_DHT``` 입력해서 해당 폴더로 이동
3. ```sudo python setup.py install``` 명령어 실행

- 다시 home 으로 이동해서 ```sudo apt-get install –y libgpiod-dev``` 명령어로 libgpiod 설치
- libgpiod는 파이썬 패키지가 아니라 시스템 패키지로 설치해야 하는 라이브러리 입니다.
- 라즈베리 파이의 패키지 관리 도구인 apt를 사용해야 합니다.

> libgpiod을 수동으로 설치해서 에러 해결함

#### 오류 메세지
```
raise RuntimeError("DHT sensor not found, check wiring")
RuntimeError: DHT sensor not found, check wiring
Lost access to message queue
```

1. 필수 패키지 설치
먼저 libgpiod를 수동으로 컴파일하기 위해 필요한 필수 패키지를 설치합니다.

```
sudo apt-get update
sudo apt-get install -y git build-essential autoconf automake libtool pkg-config
```

2. libgpiod 소스 코드 다운로드
이제 libgpiod 소스 코드를 GitHub에서 다운로드합니다.

```
git clone https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git
cd libgpiod
```
3. 소스 코드 컴파일 및 설치
소스 코드 디렉터리로 이동한 후, 아래 명령어를 사용해 libgpiod를 컴파일하고 설치합니다.

```
./autogen.sh
./configure
make
sudo make install
```
이 명령어는 libgpiod를 수동으로 컴파일하고 설치하는 과정입니다. 설치가 완료되면 libgpiod가 라즈베리 파이에서 정상적으로 사용 가능해집니다.

4. 설치 확인
설치가 완료되면 libgpiod가 제대로 설치되었는지 확인하기 위해 다음 명령어를 실행하세요.

```
gpiodetect
```
이 명령어가 작동하면, libgpiod가 정상적으로 설치되었음을 의미합니다.


GPIO 접근 권한 문제
라즈베리 파이에서 GPIO 핀을 제어할 때 권한 문제가 발생할 수 있습니다. gpio 그룹에 사용자가 추가되어 있는지 확인하고, 추가 후 라즈베리 파이를 재부팅합니다.

```
sudo usermod -aG gpio pi
sudo reboot
```

```
sudo pip3 install adafruit-circuitpython-dht
```
> 이 명령어는 dht11 실습을 위한 파이썬 라이브러리를 설치하는건데, 사용하니까 다음과 같은 오류가 떴다.

#### 오류 메세지

> 오류
```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
```
- 가상환경을 사용하지 않은 상태일때, 가상환경을 먼저 생성했다.

> 가상환경 생성

```
python3 -m venv ~/dht11_env
```

> 가상환경 활성화

```
source ~/dht11_env/bin/activate
```

- python 가상환경을 사용해서 가상환경내에서 라이브러리를 깔았다.

```
pip3 install adafruit-circuitpython-dht
```

> 가상환경에 라이브러리를 다운로드하기 위해 sudo를 빼고 이렇게 입력했더니 성공.

<br>
이제 adafruit를 import해서 파이썬에서 dht11 데이터를 받을수있다.
<br>

### 코드

```
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

### 하드웨어 연결

<img width="400" alt="07" src="https://github.com/user-attachments/assets/71d295e0-9169-40e9-838a-1cabb5a5841c">

vcc는 그대로꼽아서 문제되지않지만 gnd는 -연결단자에 꼽아야함! 실수.
- 온습도 센서 VCC : 1번 핀 (3.3v) - 3.3v 전압 핀

- 온습도 센서 GND : 6번 핀 (Ground) - ground

- 온습도 센서 DAT : GPIO 4 (7번핀)

### 결과화면

<img width="600" alt="07" src="https://github.com/user-attachments/assets/edda7195-a5ea-4924-ac93-bc36ce0aef15">


### 참고   
[reference](https://intotherealworld.tistory.com/54)

***

