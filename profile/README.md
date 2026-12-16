# KNU-EMB

Embedded Elevator Control System  
국립공주대학교 임베디드 시스템 Term Project · 2026

KNU-EMB는 Raspberry Pi 4 Model B에서 **2층 엘리베이터의 호출과 운행을 모의 구현한 임베디드 시스템**입니다. Linux 문자 디바이스 드라이버 4개가 버튼과 표시 장치, 부저를 제어합니다. C 응용 프로그램은 타이머와 화면 애니메이션으로 층 이동과 문 개폐를 표현합니다. 모터와 위치 센서는 사용하지 않습니다.

## Team Members

국립공주대학교 임베디드 시스템 수업의 3인 개발팀입니다. 각자 담당한 장치의 드라이버를 개발하고, 세 패널과 응용 프로그램을 하나의 회로에서 연동했습니다.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/ondacloud">
        <img src="https://github.com/ondacloud.png" width="110" alt="ondacloud"/><br/>
        <b>ondacloud</b>
      </a><br/>
      <sub>Button & Application</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/irnchk">
        <img src="https://github.com/irnchk.png" width="110" alt="irnchk"/><br/>
        <b>irnchk</b>
      </a><br/>
      <sub>Dot Matrix</sub>
    </td>
    <td align="center" width="33%">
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
| Hardware | Raspberry Pi 4 Model B, BCM2711, GPIO, 74HC595 × 9 |
| Kernel Space | Linux Kernel Module, Character Device Driver, MMIO (`ioremap`), FIFO, hrtimer |
| User Space | C, POSIX, `CLOCK_MONOTONIC`, Non-blocking I/O |
| Display & Audio | 7-Segment × 3, 8×8 Dot Matrix (788BS) × 3, Active Buzzer, NPN |
| Build & Test | GCC, Make, Bash, Python 3 |

## 프로젝트 저장소 (Repositories)

| Repository | Description |
| --- | --- |
| [modules](https://github.com/KNU-EMB/modules) | 커널 드라이버 4개, 통합 응용 프로그램, 빌드 및 점검 스크립트 |

### 모듈 구성 (Modules)

| 구성 요소 | BCM GPIO | 처리 방식 |
| --- | --- | --- |
| [Button](https://github.com/KNU-EMB/modules/blob/main/button/README.md) | 5, 6, 12, 16, 13, 26 | 약 5ms마다 입력을 읽고 30ms 이상 안정된 누름을 한 번만 기록합니다. FIFO에는 이벤트를 최대 32개 저장합니다. |
| [7-Segment](https://github.com/KNU-EMB/modules/blob/main/7-segment/README.md) | DS 17, SH 27, ST 18 | 74HC595 3개에 같은 층의 숫자 패턴을 전송해 세 표시기를 함께 갱신합니다. |
| [Dot-Matrix](https://github.com/KNU-EMB/modules/blob/main/dot-matrix/README.md) | DS 23, SH 24, ST 25 | 74HC595 6개로 8×8 매트릭스(788BS) 3개를 구동합니다. 고해상도 타이머가 약 1ms마다 표시할 행을 바꿉니다. |
| [Buzzer](https://github.com/KNU-EMB/modules/blob/main/buzzer/README.md) | 22 | 응용 프로그램이 보낸 1바이트 값으로 NPN 트랜지스터에 연결된 능동 부저를 켜고 끕니다. |
| [Application](https://github.com/KNU-EMB/modules/blob/main/application/README.md) | 직접 접근 없음 | 네 장치 파일을 통해 버튼 이벤트를 읽고 운행 상태에 맞춰 화면과 부저를 갱신합니다. |

## 주요 기능 (Key Features)

| 기능 | 설명 |
| --- | --- |
| 층 선택 및 외부 호출 | 내부에서 목적 층을 선택하거나 1층 상행·2층 하행 버튼으로 호출합니다. |
| 대기 호출 관리 | 이동 중에도 층 요청을 저장하고 같은 층의 중복 요청을 하나로 합칩니다. |
| 층 이동 | 문이 완전히 닫힌 뒤 출발합니다. 이동하는 3초 동안 열림·닫힘 버튼은 무시합니다. |
| 현재 층 표시 | 이동 중에는 출발 층을 표시하고 도착하면 세 패널의 숫자를 동시에 바꿉니다. |
| 문 개폐 | 문을 1초 동안 열고 3초간 유지한 뒤 1초 동안 닫습니다. |
| 재열림 | 열림 버튼이나 현재 층 호출을 받으면 열림 유지 시간을 다시 셉니다. 닫히는 중이면 그 위치에서 다시 엽니다. |
| 도착 알림 | 목적 층에 도착하면 부저가 0.5초간 울립니다. |

### 제어 패널 (Control Panels)

| 패널 | 버튼과 이벤트 번호 | 도트 매트릭스 표시 |
| --- | --- | --- |
| 내부(IN) | `1` 1층 · `2` 2층 · `3` 열림 · `4` 닫힘 | 이동 방향과 문 개폐 애니메이션 |
| 1층(OUT1) | `5` 상행 호출 | 이동 중에는 방향, 정지 중에는 1층 문 상태 |
| 2층(OUT2) | `6` 하행 호출 | 이동 중에는 방향, 정지 중에는 2층 문 상태 |

## 시스템 아키텍처 (System Architecture)

### 장치 및 응용 프로그램 구성 (Device Architecture)

```mermaid
flowchart LR
    keys["버튼 6개"] --> btn["/dev/button"]
    btn -->|"read()"| app["응용 프로그램<br/>호출 대기열과 운행 상태 관리"]
    app -->|"write()"| seg["/dev/7-segment"]
    app -->|"write()"| dot["/dev/dot-matrix"]
    app -->|"write()"| buzz["/dev/buzzer"]
    seg --> floor["현재 층 × 3"]
    dot --> panels["방향과 문 상태 × 3"]
    buzz --> sound["도착 알림"]
```

[응용 프로그램](https://github.com/KNU-EMB/modules/blob/main/application/README.md)은 20ms마다 타이머를 갱신한 뒤 비차단 방식으로 버튼 이벤트를 최대 32개 읽습니다. 네 드라이버는 `ioremap()`으로 BCM2711의 GPIO 레지스터에 직접 접근합니다.

### 호출 및 운행 흐름 (Elevator Control Flow)

1층에서 2층으로 이동하는 중에 1층 호출이 들어오면 다음 순서로 처리합니다.

```mermaid
sequenceDiagram
    participant IN as 내부 패널
    participant APP as 제어 프로그램
    participant OUT as 1층 패널
    participant DEV as 표시기와 부저
    IN->>APP: 2층 선택 (이벤트 2)
    APP->>DEV: 1층 표시 유지, 상행 화살표
    OUT->>APP: 1층 호출 (이벤트 5)
    APP->>APP: 1층 요청 저장
    APP->>DEV: 2층 표시, 도착음, 문 열림
    APP->>APP: 문 닫힘 완료 후 대기 요청 처리
    APP->>DEV: 하행 화살표
    APP->>DEV: 1층 표시, 도착음, 문 열림
```

## 검증 근거 (For Reviewers)

| 확인할 것 | 위치 |
| --- | --- |
| GPIO 배치, 전원, 실제 회로 검증 기록 | [modules README](https://github.com/KNU-EMB/modules/blob/main/README.md) |
| 호출 대기열, 문 상태 및 부저 타이머 | [elevator.c](https://github.com/KNU-EMB/modules/blob/main/application/src/elevator.c) |
| 세 패널의 화살표와 문 애니메이션 | [display.c](https://github.com/KNU-EMB/modules/blob/main/application/src/display.c) |
| 장치 열기, 입력 및 출력 처리 | [devices.c](https://github.com/KNU-EMB/modules/blob/main/application/src/devices.c) |
| 독점 열기, FIFO, poll 및 출력 인터페이스 검사 | [application_integration_check.sh](https://github.com/KNU-EMB/modules/blob/main/application/scripts/application_integration_check.sh) |

2026년 12월 13일 실제 회로에서 버튼 6개, 세 패널(IN·OUT1·OUT2), 도착 부저를 연동한 운행을 확인했습니다. 핀 점유 충돌과 `SIGKILL` 종료 후 소등은 별도 확인이 필요합니다.

[커널 모듈 통합 검사](https://github.com/KNU-EMB/modules/blob/main/application/README.md#실제-커널-모듈-통합-확인)는 가상 버튼 입력으로 FIFO, `poll()`, 장치 독점 열기를 점검합니다. 출력 장치는 실제 GPIO를 사용하므로 모든 장치 접근을 생략하는 `--mock`과 실행 환경이 다릅니다.

## 빌드 및 실행 (Build & Run)

### Linux 모의 운행 (Mock Run)

Linux에서 Git, Make, C 컴파일러가 있으면 Raspberry Pi 없이 왕복 운행을 확인할 수 있습니다.

```sh
git clone https://github.com/KNU-EMB/modules.git
cd modules/application
make
printf '25\n' | ./elevator --mock
```

첫 입력 `2`는 내부의 2층 버튼이고, 다음 입력 `5`는 1층 승강장의 상행 호출입니다. 엘리베이터는 1층에서 출발해 2층에서 문을 열고 닫은 뒤, 대기 중인 호출에 따라 1층으로 돌아옵니다.

직접 조작하려면 `./elevator --mock`을 실행하고 위 제어 패널 표의 이벤트 번호를 입력한 뒤 Enter를 누르세요. `q`를 입력하면 종료합니다.

### Raspberry Pi 통합 실행 (Hardware Integration)

[배선과 빌드 안내](https://github.com/KNU-EMB/modules/blob/main/README.md)에 따라 **3.3V 전원**과 GPIO 핀 사용 상태를 확인하세요. 드라이버가 핀을 커널에 예약하지 않으므로 다른 장치와 핀을 공유하지 마세요.

1. Pi에서 실행 중인 커널에 맞춰 드라이버 4개와 앱을 빌드하고 전송합니다.
2. Pi의 저장소 루트에서 `bash application/scripts/application_check.sh`를 실행합니다. 모듈은 Buzzer → Button → Dot-Matrix → 7-Segment 순서로 적재합니다.
3. 버튼 6개를 눌러 세 패널의 표시와 도착음을 확인합니다. 각 장치는 한 번에 하나의 프로그램만 열 수 있으므로 개별 점검 스크립트는 앱 종료 후 실행합니다.
