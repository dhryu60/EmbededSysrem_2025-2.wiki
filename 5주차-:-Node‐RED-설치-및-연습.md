

- 설치 과정
1. nodejs 설치
2. npm으로 node-red 설치
***

> 첫 시도는 sudo apt-get를 통해 설치했지만 비추천, 이유는 gpio nod를 읽어오지 못함.

> 최신버젼의 nodejs와 node-red 설치를 하려면 [해결과정](#설치-명령어) 참고

<img width="600" alt="02" src="https://github.com/user-attachments/assets/e79fa86f-0af2-4ad4-a2ee-040d0e6c8bdc">

> node-red가 설치 된 화면이다. 설치가 완료되면 한번 실행해주자.

- directory 주소창에 ~/.node-red를 작성하면 생성된 node-red 폴더를 볼수있음.

<img width="500" alt="666" src="https://github.com/user-attachments/assets/f15ee0da-782e-46e1-8c46-d676d72a61fe">
<br>
<img width="500" alt="08" src="https://github.com/user-attachments/assets/b64c251f-c515-4c71-9a51-07ad47973763">

> 필요한 node-red 모듈이 설치되면 modules폴더 안에 해당 패키지 이름의 폴더가 생긴다!

- gpio 모듈 설치를 위해 npm을 사용했다.
- npm은 노드 패키지 매니저로 nodejs를 설치하면 사용할수있다.

<img width="600" alt="05" src="https://github.com/user-attachments/assets/47d30095-84d4-4e9f-a18b-d08f698629cd">

> http://127.0.0.1:1880/에 접속해서 node-red 플로우 창을 열었다.

- 명령어 node-red 를 입력하면 서버가 열리고 위 이미지처럼 주소를 알려준다.
- node-red는 플로우 페이지에서 drag & drop으로 하드웨어 기능을 제어할 수 있다.

<img width="600" alt="09" src="https://github.com/user-attachments/assets/42861e4f-d5a9-407f-baf1-53ad629088c0">

- flow page에서 새로운 node를 추가하고 싶다면 햄버거모양의 네비게이션바를 클릭
- Manage palette (팔레트 관리)에 들어가서 검색하면 됨.

## Node-RED GPIO led practice

<img width="800" alt="13" src="https://github.com/user-attachments/assets/624e0827-cb34-4c67-bbd9-c0bff3315135">

> 플로우를 위 사진처럼 구현함.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3da951f4-f9ff-4a3c-8153-ba3de2616ace">

- 설정방법: inject payload를 booleon type으로 해야 0, 1에 따라 true, false로 불을 켜고 끄는 기능이 잘 동작합니다.

https://github.com/user-attachments/assets/7929d5b2-b341-4cef-998f-b7ea0db7ee28

## 오류

노드 conetcing 오류가 뜨면 빨간색 점이 찍히면서 0, 또는 1을 출력했을때 아래의 오류가 찍힌다.

```
14 Oct 02:46:06 - [error] [rpi-gpio out:4f9480a235312ea2] nrgpio python command not running
```
오류를 구글에 검색해서 해결법이 적힌 글을 발견!
[참고글](https://groups.google.com/g/node-red/c/EMkevIN_u08?pli=1)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a6ef4b20-3c0d-4bcf-ad4a-ffa2a90cec78">

> "sudo apt-get update -y" 또는 "sudo apt-get upgrade -y" 를 사용하지 않았고

### 설치 명령어

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
위 명령어로 최신버전의 node-js와 node-red를 설치했더니 gpio노드 정상작동했습니다

[reference1](https://blaxsior-repository.tistory.com/m/285)

[reference2](https://blaxsior-repository.tistory.com/m/283)

* * *

## node-red dht11 practice


> dht11 센서 정보를 노드로 불러오기는 실패함. /dev/gimem이 raspberry5에서 호환이안되서...

> exec 노드로 파이썬 가상환경을 실행하고 온습도데이터를 json파싱함.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a29cd363-c162-43bd-802b-cd8d9917c81c">

> node-red 콘솔에 데이터가 출력되는 모습

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c37ed8d9-1a59-4733-bd0c-dd6762e426da">

> debug 노드에 데이터가 출력되는 모습

### 코드

```
import time
import board
import adafruit_dht
import json

def read_sensor():
    try:
        dhtDevice = adafruit_dht.DHT11(board.D4)
        temperature_c = dhtDevice.temperature
        temperature_f = temperature_c * (9 / 5) + 32
        humidity = dhtDevice.humidity
        
        return json.dumps({
            "temperature_c": round(temperature_c, 1),
            "temperature_f": round(temperature_f, 1),
            "humidity": humidity
        })
    except RuntimeError as error:
        return json.dumps({"error": str(error)})
    except Exception as error:
        return json.dumps({"error": f"Unexpected error: {str(error)}"})
    finally:
        dhtDevice.exit()

print(read_sensor())

```

> 브래드보드를 쓰지 않고 연결, 내부 풀업 저항을 사용함.