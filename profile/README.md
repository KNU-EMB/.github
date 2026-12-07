# KNU-EMB

Embedded Elevator Control System  
국립공주대학교 임베디드 시스템 Term Project · 2026

KNU-EMB는 Raspberry Pi 4 Model B를 기반으로 실제 엘리베이터의 동작을 구현하는 **임베디드 엘리베이터 제어 시스템(Embedded Elevator Control System)** 프로젝트입니다.

Linux 커널 디바이스 드라이버를 직접 구현하여 GPIO 기반의 하드웨어를 제어하며, 사용자 영역의 응용 프로그램과 커널 영역의 디바이스 드라이버를 연동하여 2층 엘리베이터의 층 선택, 호출, 운행 방향 표시, 문 개폐 및 도착 알림 기능을 구현하는 것을 목표로 합니다.

## Team Members

KNU-EMB는 국립공주대학교 임베디드 시스템 Term Project를 위해 구성된 3인 개발팀입니다.

각 구성원은 하드웨어 회로 설계, 커널 디바이스 드라이버 개발, 응용 프로그램 구현 및 시스템 통합 과정에 참여하며 협업을 통해 시스템을 완성해 나가고 있습니다.

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://github.com/ondacloud">
        <img src="https://github.com/ondacloud.png" width="110" alt="ondacloud"/><br/>
        <b>ondacloud</b>
      </a><br/>
      <sub>Button & Application</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/irnchk">
        <img src="https://github.com/irnchk.png" width="110" alt="irnchk"/><br/>
        <b>irnchk</b>
      </a><br/>
      <sub>Dot Matrix</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/hambeau014-design">
        <img src="https://github.com/hambeau014-design.png" width="110" alt="hambeau014-design"/><br/>
        <b>hambeau014-design</b>
      </a><br/>
      <sub>7 Segment & Buzzer</sub>
    </td>
  </tr>
</table>

## 기술 스택 (Tech Stack)

| Layer | Technologies |
| --- | --- |
| Hardware | Raspberry Pi 4 Model B, BCM2711, GPIO |
| Operating System | Linux, Custom Linux Kernel 6.18 |
| Kernel Space | Linux Kernel Module, Character Device Driver, MMIO |
| User Space | C, POSIX System Call |
| Hardware Control | GPIO Register, Interrupt, High Resolution Timer |
| Communication | `open()`, `read()`, `write()`, `ioctl()` |
| Synchronization | Semaphore, Spinlock, FIFO |
| Build & Test | GCC, Makefile, Bash Script |

## 프로젝트 저장소 (Repositories)

| Repository | Description |
| --- | --- |
| [Modules](https://github.com/KNU-EMB/Modules) | 커널 디바이스 드라이버, 하드웨어 제어 및 통합 응용 프로그램 |

### 모듈 구성 (Modules)

| Module | Description |
| --- | --- |
| [Button](https://github.com/KNU-EMB/Modules/tree/main/button) | GPIO 인터럽트 기반 버튼 입력 및 이벤트 처리 |
| [7-Segment](https://github.com/KNU-EMB/Modules/tree/main/7-segment) | 엘리베이터의 현재 층 정보 표시 |
| [Dot-Matrix](https://github.com/KNU-EMB/Modules/tree/main/dot-matrix) | 운행 방향 및 문 개폐 상태 표시 |
| [Buzzer](https://github.com/KNU-EMB/Modules/tree/main/buzzer) | 목적 층 도착 시 알림음 출력 |
| [Application](https://github.com/KNU-EMB/Modules/tree/main/application) | 각 디바이스 드라이버를 연동하는 통합 제어 프로그램 |

## 주요 기능 (Key Features)

| 기능 | 설명 |
| --- | --- |
| 층 선택 | 엘리베이터 내부에서 1층 또는 2층 선택 |
| 외부 호출 | 1층의 상행 호출 및 2층의 하행 호출 |
| 운행 방향 표시 | 8×8 Dot Matrix를 이용한 상행·하행 방향 표시 |
| 현재 층 표시 | 7-Segment를 이용한 현재 층 정보 표시 |
| 문 열림 | 내부 버튼을 통한 문 열림 상태 제어 |
| 문 닫힘 | 내부 버튼을 통한 문 닫힘 상태 제어 |
| 도착 알림 | 목적 층에 도착하면 Buzzer를 통해 알림음 출력 |
| 이벤트 처리 | GPIO 인터럽트 및 FIFO 기반 버튼 이벤트 처리 |
| 상태 관리 | 현재 층, 목적 층, 운행 방향 및 문 개폐 상태 관리 |
| 모듈 검증 | 디바이스 드라이버별 테스트 프로그램 및 점검 스크립트 |

## 하드웨어 구성 (Hardware Configuration)

### 주요 하드웨어 (Hardware Components)

| Component | Model | Description |
| --- | --- | --- |
| Single Board Computer | Raspberry Pi 4 Model B | 전체 시스템 제어 |
| SoC | Broadcom BCM2711 | GPIO 레지스터 및 인터럽트 제어 |
| Push Button | Tactile Switch | 층 선택, 외부 호출 및 문 개폐 입력 |
| 7-Segment | 5161AS | 현재 층 표시 |
| Dot Matrix | 788BS | 운행 방향 및 문 개폐 상태 표시 |
| Shift Register | 74HC595N | GPIO 출력 확장 및 디스플레이 제어 |
| Active Buzzer | TMB12A05 | 목적 층 도착 알림 |
| Resistor | - | 전류 제한 및 회로 보호 |
| Breadboard | - | 하드웨어 회로 구성 |

### 엘리베이터 제어 패널 (Control Panel)

엘리베이터 내부(IN)와 각 층의 외부 호출 패널(OUT1, OUT2)을 구분하여 하드웨어를 구성합니다.

| 구분 | 입력 장치 | 출력 장치 |
| --- | --- | --- |
| IN | 1층, 2층, 문 열림, 문 닫힘 버튼 | 7-Segment, Dot Matrix, Buzzer |
| OUT1 | 상행 호출 버튼 | 7-Segment, Dot Matrix |
| OUT2 | 하행 호출 버튼 | 7-Segment, Dot Matrix |

## 시스템 아키텍처 (System Architecture)

### 전체 시스템 구성 (System Architecture)

```mermaid
flowchart TB
    subgraph userspace["User Space"]
        app["Elevator Control Application"]
        state["Elevator State Management"]
        event["Button Event Processing"]
        
        app <--> state
        event --> app
    end

    subgraph interface["System Call Interface"]
        syscall["open · read · write · ioctl · close"]
    end

    subgraph kernel["Kernel Space · Linux Kernel"]
        button["Button Driver"]
        fnd["7-Segment Driver"]
        dot["Dot Matrix Driver"]
        buzzer["Buzzer Driver"]

        gpio["BCM2711 GPIO Registers"]
        irq["GPIO Interrupt"]
        timer["High Resolution Timer"]

        button <--> irq
        button --> gpio
        fnd --> gpio
        dot --> gpio
        timer --> dot
        buzzer --> gpio
    end

    subgraph hardware["Hardware Layer"]
        switches["Push Buttons"]
        shift["74HC595 Shift Register"]
        display["7-Segment"]
        matrix["8×8 Dot Matrix"]
        sound["Active Buzzer"]
    end

    app <--> syscall

    syscall <--> button
    syscall --> fnd
    syscall --> dot
    syscall --> buzzer

    switches --> irq
    gpio --> shift
    gpio --> sound
    shift --> matrix
    shift --> display
```

- **User Space:** 엘리베이터의 상태 관리, 버튼 이벤트 처리, 운행 판단 및 각 디바이스 드라이버 제어를 담당합니다.
- **System Call Interface:** 시스템 콜을 통해 사용자 영역과 커널 영역 간 데이터를 전달합니다.
- **Kernel Space:** 각 하드웨어에 대한 독립적인 Character Device Driver를 구성합니다.
- **GPIO Control:** BCM2711의 GPIO 레지스터를 메모리에 매핑하여 하드웨어를 직접 제어합니다.
- **Hardware Layer:** Push Button, 7-Segment, Dot Matrix, Buzzer 및 Shift Register로 구성됩니다.

### 커널 디바이스 드라이버 구성 (Device Driver Architecture)

```mermaid
flowchart LR
    app["Elevator Application"]

    subgraph dev["Character Device Interface"]
        button["Button Device"]
        fnd["7-Segment Device"]
        dot["Dot Matrix Device"]
        buzzer["Buzzer Device"]
    end

    subgraph driver["Linux Kernel Modules"]
        bd["Button Driver"]
        fd["7-Segment Driver"]
        dd["Dot Matrix Driver"]
        bz["Buzzer Driver"]
    end

    app -->|"read()"| button
    app -->|"write()"| fnd
    app -->|"write() / ioctl()"| dot
    app -->|"출력 제어"| buzzer

    button <--> bd
    fnd --> fd
    dot --> dd
    buzzer --> bz

    bd --> gpio["GPIO Register"]
    fd --> gpio
    dd --> gpio
    bz --> gpio
```

각 디바이스 드라이버는 독립적인 커널 모듈로 설계하며, 사용자 영역의 응용 프로그램에서 시스템 콜을 통해 제어합니다.

### 버튼 이벤트 처리 흐름 (Button Event Flow)

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant BTN as Push Button
    participant GPIO as BCM2711 GPIO
    participant IRQ as Interrupt Handler
    participant FIFO as Event FIFO
    participant APP as Elevator Application

    APP->>FIFO: read()를 통한 이벤트 대기
    User->>BTN: 버튼 입력
    BTN->>GPIO: Falling Edge 발생
    GPIO->>IRQ: GPIO Interrupt
    IRQ->>IRQ: 이벤트 확인 및 인터럽트 상태 초기화
    IRQ->>FIFO: 버튼 이벤트 저장
    IRQ->>IRQ: Semaphore 증가
    FIFO-->>APP: 버튼 이벤트 전달
    APP->>APP: 엘리베이터 상태 확인 및 동작 결정
```

- Push Button은 내부 Pull-up 저항을 사용합니다.
- 버튼 입력 시 HIGH에서 LOW로 변경되는 Falling Edge를 감지합니다.
- 인터럽트 핸들러에서 버튼 이벤트를 FIFO에 저장합니다.
- Spinlock을 통해 이벤트 FIFO의 동시 접근을 보호합니다.
- Semaphore를 이용하여 이벤트가 발생할 때까지 응용 프로그램의 읽기 요청을 대기시킵니다.
- 층 이동 및 문 개폐 판단은 커널 모듈이 아닌 사용자 영역의 응용 프로그램에서 수행하도록 설계합니다.

### 엘리베이터 운행 흐름 (Elevator Control Flow)

```mermaid
flowchart TD
    start["시스템 초기화"] --> idle["대기 상태"]
    idle --> input["버튼 이벤트 수신"]
    input --> type{"이벤트 종류"}

    type -->|"층 선택 / 외부 호출"| floor{"현재 층과 목적 층 비교"}
    type -->|"문 열림"| doorcheck{"정지 상태?"}
    type -->|"문 닫힘"| close["문 닫힘"]

    floor -->|"현재 층 = 목적 층"| open["문 열림"]
    floor -->|"현재 층 < 목적 층"| up["문 닫힘 후 상행 운행"]
    floor -->|"현재 층 > 목적 층"| down["문 닫힘 후 하행 운행"]

    up --> direction["Dot Matrix 운행 방향 표시"]
    down --> direction

    direction --> move["층 이동 시뮬레이션"]
    move --> display["7-Segment 현재 층 갱신"]
    display --> arrival{"목적 층 도착?"}

    arrival -->|"No"| move
    arrival -->|"Yes"| stop["운행 종료"]
    stop --> buzzer["Buzzer 도착 알림"]
    buzzer --> open

    doorcheck -->|"Yes"| open
    doorcheck -->|"No"| idle

    open --> idle
    close --> idle
```

### 엘리베이터 상태 관리 (State Management)

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> MovingUp: 상행 요청
    Idle --> MovingDown: 하행 요청
    Idle --> DoorOpen: 문 열림 요청

    MovingUp --> Arrived: 목적 층 도착
    MovingDown --> Arrived: 목적 층 도착

    Arrived --> DoorOpen: 도착 알림 및 문 열림
    DoorOpen --> DoorClosed: 문 닫힘
    DoorClosed --> Idle
```

## 디바이스 드라이버 설계 (Device Driver Design)

| Module | Implementation |
| --- | --- |
| Button | GPIO Interrupt, Falling Edge, Pull-up, FIFO, Semaphore, Spinlock |
| 7-Segment | GPIO 출력 및 숫자 패턴 제어 |
| Dot Matrix | 74HC595, Multiplexing, High Resolution Timer |
| Buzzer | GPIO 출력 기반 알림 제어 |
| Application | Event Processing, State Machine, Device Control |

### GPIO 직접 제어 (GPIO Register Control)

Raspberry Pi 4 Model B의 BCM2711 GPIO 물리 주소를 `ioremap()`으로 매핑하여 GPIO 레지스터에 접근합니다.

| Register | Description |
| --- | --- |
| GPFSEL | GPIO 입력 및 출력 기능 설정 |
| GPSET | GPIO 출력 HIGH 설정 |
| GPCLR | GPIO 출력 LOW 설정 |
| GPLEV | GPIO 입력 상태 확인 |
| GPEDS | GPIO 이벤트 상태 확인 |
| GPFEN | Falling Edge 이벤트 감지 설정 |
| GPPUPPDN | 내부 Pull-up 및 Pull-down 설정 |

기존 GPIO 제어 라이브러리에 의존하지 않고 GPIO 레지스터를 직접 제어하는 방식으로 디바이스 드라이버를 구현합니다.