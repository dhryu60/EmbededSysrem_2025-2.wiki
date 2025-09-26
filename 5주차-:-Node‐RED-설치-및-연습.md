
## 1\. Node-RED 소개 (Introduction)

Node-RED는 **로우 코드(Low-Code) 프로그래밍 환경**으로, 주로 사물인터넷(IoT) 장치, API 및 온라인 서비스를 연결하는 데 사용되는 **시각적 프로그래밍 도구**입니다.

  * **특징:**
      * **시각적 프로그래밍:** 브라우저 기반 편집기에서 노드(Node)를 끌어다 놓고 와이어(Wire)로 연결하여 프로그램의 흐름(Flow)을 구성합니다. 복잡한 코딩 없이도 애플리케이션을 빠르게 개발할 수 있습니다.
      * **Flow-Based Programming:** 데이터 메시지가 노드를 통해 전달되면서 처리됩니다.
      * **Node.js 기반:** 런타임은 Node.js 위에서 실행되어, 클라우드부터 라즈베리파이 같은 경량 하드웨어까지 다양한 환경에서 실행 가능합니다.
      * **다양한 연동:** MQTT, HTTP, 데이터베이스, 각종 API 등 광범위한 디지털 서비스 및 하드웨어 장치와 쉽게 연결할 수 있습니다.
      * **대시보드:** `node-red-dashboard` 모듈을 통해 데이터 모니터링 및 장치 제어를 위한 웹 기반 UI를 쉽게 만들 수 있습니다.


참고 : https://youtu.be/kRBf5IxNTRs
-----

## 2\. 라즈베리파이에 Node-RED 설치 (Installation on Raspberry Pi)

참고 : https://www.youtube.com/watch?v=BWyEHOdsyn8

라즈베리파이 OS에는 Node-RED가 기본으로 설치되어 있는 경우가 많지만, 최신 버전 설치 또는 확인을 위해 다음 스크립트 사용을 권장합니다.

1.  **Node-RED 설치 스크립트 실행:** 터미널을 열고 다음 명령어를 실행합니다. 이 스크립트는 Node.js와 Node-RED를 설치하고, 필요한 Pi-특정 노드를 설치할지 묻습니다.

    ```bash
    bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
    ```

      * 설치 중 나오는 질문("Are you really sure you want to do this?", "Would you like to install the Pi-specific nodes?")에는 \*\*'y'\*\*를 입력하여 진행합니다.

2.  **부팅 시 자동 시작 설정 (선택 사항):**

    ```bash
    sudo systemctl enable nodered.service
    ```

      * 이 명령을 한 번 실행하면 다음 부팅부터 Node-RED가 자동으로 시작됩니다.

3.  **Node-RED 수동 시작/재시작/중지:**

      * 시작: `node-red-start`
      * 중지: `node-red-stop`
      * 재시작: `node-red-restart`

4.  **Node-RED 편집기 접속:**

      * Node-RED가 실행된 후, 라즈베리파이와 같은 네트워크에 있는 PC의 웹 브라우저에서 다음 주소로 접속합니다.
        ```
        http://[라즈베리파이의_IP_주소]:1880
        ```
      * 라즈베리파이 자체에서 접속하는 경우: `http://localhost:1880`

-----

## 3\. Node-RED 연습 및 예제 (Practice and Examples)

### 3.1. 기본 실습: Hello World 출력 (Debug Node 활용)

참고 : https://youtu.be/lXie_30qJqM

1.  **Inject 노드 배치:** 팔레트에서 **`inject`** 노드를 중앙 편집 영역으로 드래그합니다.
2.  **Debug 노드 배치:** 팔레트에서 **`debug`** 노드를 배치합니다.
3.  **노드 연결:** `inject` 노드의 출력 포트(오른쪽)와 `debug` 노드의 입력 포트(왼쪽)를 마우스로 드래그하여 연결합니다.
4.  **Inject 노드 설정:**
      * 노드를 더블클릭합니다.
      * `Payload` 유형을 \*\*`string`\*\*으로 변경하고, 값에 \*\*`Hello Embedded System!`\*\*을 입력합니다.
      * `Name`을 **`Start Button`** 등으로 설정합니다.
5.  **배포 (Deploy):** 오른쪽 상단의 **`Deploy`** 버튼을 클릭하여 플로우를 배포합니다.
6.  **실행 및 확인:** `inject` 노드 좌측의 사각형 버튼을 클릭하면, 오른쪽 사이드바의 **`디버그`** 탭에 설정한 문자열이 출력되는 것을 확인합니다.

### 3.2. 함수 노드 활용: 간단한 데이터 처리

1.  **Inject 노드 추가:** `timestamp`를 출력하는 `inject` 노드를 배치합니다.
2.  **Function 노드 추가:** 팔레트에서 **`function`** 노드를 배치하고 `inject` 노드와 연결합니다.
3.  **Function 노드 설정:**
      * 노드를 더블클릭하고 다음 JavaScript 코드를 작성하여 현재 시간을 읽기 쉬운 형태로 변환합니다.
        ```javascript
        var now = new Date(msg.payload);
        msg.payload = "현재 시간: " + now.toLocaleTimeString();
        return msg;
        ```
4.  **Debug 노드 연결:** `function` 노드의 출력 포트와 새로운 **`debug`** 노드를 연결합니다.
5.  **배포 및 확인:** 플로우를 배포하고 `inject` 노드를 클릭하면, `디버그` 탭에 변환된 형태의 현재 시간이 출력됩니다.

참고 : https://youtu.be/pI6U3EteClU

### 3.3. 대시보드 (Dashboard) 예제: 버튼으로 LED 상태 시뮬레이션

1.  **대시보드 노드 설치:**
      * 오른쪽 상단 메뉴(≡) $\\rightarrow$ `팔레트 관리` $\\rightarrow$ `노드 설치` 탭에서 \*\*`node-red-dashboard`\*\*를 검색하여 설치합니다.
2.  **UI 노드 배치:**
      * 팔레트에 생성된 **`dashboard`** 그룹에서 **`button`** 노드와 **`ui_text`** 노드를 배치합니다.
3.  **플로우 구성:**
      * `button` $\\rightarrow$ **`change`** 노드 $\\rightarrow$ `ui_text` 노드를 연결합니다.
4.  **Change 노드 설정:**
      * `change` 노드를 더블클릭하고, 다음 규칙을 추가합니다.
          * `msg.payload`를 **`ON`** (또는 `LED ON`)으로 **`set`** 합니다.
5.  **UI Text 노드 설정:**
      * `ui_text` 노드를 더블클릭하고, `Group`과 `Tab`을 설정하여 대시보드에 표시될 위치를 지정합니다. `Label`은 **`LED Status`** 등으로 설정합니다.
6.  **배포 및 대시보드 접속:**
      * 플로우를 배포합니다.
      * 웹 브라우저에서 다음 주소로 접속하여 대시보드를 확인합니다.
        ```
        http://[라즈베리파이의_IP_주소]:1880/ui
        ```
      * 대시보드에서 **버튼**을 클릭하면 **텍스트**가 `ON`으로 바뀌는 것을 확인합니다.

-----

[라즈베리파이4 Node-RED 설치](https://www.youtube.com/watch?v=BWyEHOdsyn8) 