# ⚙️ Dual DC Motor Driver — 듀얼 DC 모터 드라이버 통합 제어 시스템

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/WinForms-5C2D91?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%20Framework%204.8-512BD4?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white"/>
</p>

<p align="center">
  Arduino Uno 1개 + IRLZ44N MOSFET 2개로 DC 모터 2대를 구동하고<br/>
  C# WinForms HMI 하나에서 수동 PWM 제어와 자동 가속·감속 패턴을 함께 제어하는 2인 프로젝트입니다.
</p>

---

## 📌 프로젝트 개요

하나의 Arduino Uno에서 두 개의 저전압 MOSFET(IRLZ44N) 로우사이드 스위치로 DC 모터 2대를 PWM 구동하고, PC의 WinForms HMI에서 시리얼 통신으로 각 드라이버를 제어하는 시스템입니다.

- **드라이버 A** : 슬라이더와 프리셋으로 듀티비(0~100%)를 직접 정하는 **수동 PWM 속도 제어**
- **드라이버 B** : 20→80% 가속, 80→20% 감속, 둘을 번갈아 하는 반복 모드의 **자동 PWM 패턴**

HMI는 300ms마다 PING 하트비트를 보내고, 보드는 응답이 끊기면 워치독으로 두 모터를 모두 멈추고 빨강 LED를 점멸합니다. 비상 정지, 모의 오류/해제, 최근 30초 PWM 그래프, 상태 LED 표시를 제공합니다.

---

## ⚙️ 주요 기능

### 드라이버 A — 수동 PWM 속도 제어 (담당 파트)

| 기능 | 설명 |
|------|------|
| **듀티비 설정** | 슬라이더로 0~100% PWM 듀티비 설정, 운전 중이면 즉시 반영 |
| **프리셋** | 30% / 50% / 70% 버튼으로 빠르게 설정 |
| **START / STOP** | 드라이버 A 운전 · 정지 |
| **PWM 그래프** | 최근 30초 듀티비 변화 그래프 |
| **상태 LED** | 초록 LED(D4)로 A 운전 명령 상태 표시 |
| **펌웨어** | `MotorA.ino` — 명령 수신 후 D9 PWM 출력 |

### 드라이버 B — 자동 가속·감속·반복

| 기능 | 설명 |
|------|------|
| **자동 패턴** | 가속(ACCEL) · 감속(DECEL) · 반복(REPEAT) |
| **패턴 설정** | 하한 · 상한 · 단계(%) · 간격(ms) 설정 (기본 20, 80, 5, 200) |
| **상태 머신** | `millis()` 기반 비차단 상태 머신 (`MotorB.ino`) |
| **상태 LED** | 파랑 LED(D5) |

### 공통

| 기능 | 설명 |
|------|------|
| **시리얼 연결** | COM 포트 선택, 줄 단위 수신, PING 하트비트 · 응답 감시 |
| **비상 정지** | A, B 모두 즉시 정지 |
| **오류 처리** | 모의 오류 시 전체 정지 + 운전 잠금, 통신 끊김 시 워치독 정지 + 빨강 LED 점멸 |

---

## 🔄 시스템 구조

```
[C# WinForms HMI] ──USB Serial 115200──▶ [Arduino Uno] ──D9 PWM──▶ [IRLZ44N A] ──▶ [DC 모터 A]
   MainForm                                 공통 파서·워치독 ──D10 PWM─▶ [IRLZ44N B] ──▶ [DC 모터 B]
   DriverAControl / DriverBControl          D4·D5·D6 상태 LED
```

### 시리얼 프로토콜 (115200bps, 8N1, ASCII, 한 줄 = 명령 1건)

| PC → Arduino | 의미 |
|---|---|
| `PING` / `BYE` | 하트비트 / 정상 종료 |
| `ALL,STOP` | 비상 정지 |
| `ERR,SIM` · `ERR,RESET` | 모의 오류 / 해제 |
| `A,START` · `A,STOP` · `A,PWM,<0~100>` | 드라이버 A 운전 · 정지 · 듀티비 |
| `B,START,<ACCEL\|DECEL\|REPEAT>` · `B,STOP` · `B,CFG,...` | 드라이버 B 패턴 · 정지 · 설정 |

| Arduino → PC | 시점 |
|---|---|
| `HELLO,DUAL_DRV,1` | 부팅 직후 (HMI가 설정값 재전송) |
| `A,STATE,<RUN\|STOP>,<듀티>` | 200ms마다 + 변경 시 |
| `B,STATE,<RUN\|STOP>,<모드>,<UP\|DOWN\|HOLD>,<듀티>` | 200ms마다 + 단계 변경 시 |
| `ERR,STATE,<NONE\|COMM\|SIM>` | 200ms마다 + 변경 시 |
| `NAK,<사유>` | 명령 거부 시 |

---

## 🔌 하드웨어 · 배선

| Arduino | 연결 |
|---|---|
| D9 | 220Ω → MOSFET A Gate (Gate–GND 10kΩ 풀다운) |
| D10 | 220Ω → MOSFET B Gate (Gate–GND 10kΩ 풀다운) |
| D4 / D5 / D6 | 220Ω → 초록(A) / 파랑(B) / 빨강(오류) LED |
| GND | 외부 모터 전원 GND와 공통 |

- 각 모터에 플라이백 다이오드 병렬 연결, 단방향 구동(H-브리지 없음), RPM 센서 없는 개루프 PWM
- D9/D10은 같은 Timer1(약 490Hz) 사용 → Servo 라이브러리와 함께 쓰지 않음

---

## 🎬 시연 영상

[![시연 영상](https://img.youtube.com/vi/NmNoJmzi81k/0.jpg)](https://youtu.be/NmNoJmzi81k)

> 클릭하면 영상으로 이동합니다.

---

## 📁 프로젝트 구조

```
DualMotorDriver/
├── Arduino/DualMotorDriver/
│   ├── DualMotorDriver.ino   # 공통: 핀, 시리얼 파서, 워치독, 오류, LED, 상태 보고
│   ├── MotorA.ino            # ★ A: 수동 PWM (담당)
│   └── MotorB.ino            # B: 자동 패턴 상태 머신
├── DualMotorHmi.sln
└── DualMotorHmi/             # C# WinForms (.NET Framework 4.8)
    ├── MainForm              # 연결, 보드 LED 표시, 비상 정지, 모의 오류, 로그
    ├── Controls/
    │   ├── DriverAControl    # ★ A 탭: 슬라이더, 프리셋, START/STOP, PWM 그래프 (담당)
    │   ├── DriverBControl    # B 탭: 가속/감속/반복/STOP, 패턴 설정
    │   ├── LedIndicator      # 원형 LED 컨트롤
    │   └── DutyGraph         # 최근 30초 PWM 그래프
    ├── Comm/SerialLink.cs    # 시리얼 연결, PING 하트비트, 응답 감시
    └── Protocol/             # 명령 문자열 / 수신 메시지 파싱
```

탭 화면을 UserControl로 나눠 각자 자기 Control만 수정하도록 구성해, `MainForm.Designer.cs` 충돌 없이 협업했습니다.

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **HMI** | C#, WinForms, .NET Framework 4.8, System.IO.Ports |
| **펌웨어** | Arduino (C++), millis() 기반 상태 머신 |
| **하드웨어** | Arduino Uno, IRLZ44N MOSFET × 2, DC 기어드 모터 × 2, 플라이백 다이오드, LED |
| **통신** | USB Serial 115200bps (ASCII 줄 단위 프로토콜) |
| **IDE** | Visual Studio 2022, Arduino IDE |

---

## ▶️ 실행 방법

1. `Arduino/DualMotorDriver/DualMotorDriver.ino`를 Arduino IDE로 열고 Arduino Uno에 업로드합니다.
2. 시리얼 모니터를 닫은 뒤 `DualMotorHmi.sln`을 Visual Studio 2022로 열고 실행합니다.
3. COM 포트를 선택하고 [연결]을 누릅니다. 약 2초 뒤 "통신 정상"으로 바뀝니다.

---

## 👥 팀 구성 (2인)

| 이름 | 담당 |
|------|------|
| **장서진** | **드라이버 A — 수동 PWM 속도 제어 (WinForms A 탭 · MotorA 펌웨어 · 초록 LED)** |
| 팀원 **[확인필요]** | 드라이버 B — 자동 가속·감속·반복 패턴 |

> 공통 부분(`DualMotorDriver.ino`, `Protocol/`, `Comm/SerialLink.cs`, `MainForm`)은 두 사람이 함께 관리했습니다.
