# AI Wearable Vision Assistant
### Raspberry Pi 5 기반 시각장애인용 멀티모달 AI 음성 보조 시스템

![제작 하드웨어](images/device.jpg)

## 1. 프로젝트 개요

기존 시각 보조기기의 높은 비용, 복잡한 조작, 연속적인 음성 안내로 인한 피로를 줄이기 위해 개발한 웨어러블 보조기기 시제품입니다. 사용자가 **물리 버튼을 눌렀을 때만** Raspberry Pi 5가 전방 사진과 질문 음성을 수집하고, 모바일 앱·클라우드 AI가 생성한 설명을 스피커로 안내합니다.

| 구분 | 내용 |
|---|---|
| 프로젝트 유형 | 3인 팀 캡스톤 디자인 |
| 개발 기간 | 2025년 2학기 |
| 담당 영역 | **Hardware / Embedded Software (Linux)** |
| 개발 환경 | Raspberry Pi 5, Raspberry Pi OS/Linux, Python |
| 주요 인터페이스 | GPIO, 카메라, USB 마이크, 스피커, TCP/IP |
| 핵심 목표 | 원터치 촬영·녹음 → 데이터 송수신 → 분석 결과 음성 안내 |

## 2. 본인 담당 업무와 팀 프로젝트의 범위

**직접 담당한 영역**
- Raspberry Pi GPIO 버튼과 카메라·마이크·스피커 연결 및 구동
- 내부 Pull-up을 통한 버튼 입력 안정화, `evdev` 기반 이벤트 입력 처리
- `subprocess.run()` 동기 촬영과 `subprocess.Popen()` 비동기 녹음 제어
- ALSA 기반 음성 재생 및 시스템 오디오 충돌 디버깅
- TCP 바이너리 데이터 송수신 처리와 모바일 앱 연동
- Systemd Headless 자동 실행, 장애 발생 시 프로세스 재시작 구성

**팀 통합 영역(개인 단독 개발 성과가 아님)**
- Flutter 앱 및 사용자 UI, Whisper STT, Faster R-CNN 기반 객체 탐지, GPT 기반 응답 생성, TTS

## 3. 사용 기술 및 하드웨어 선정 이유

| 영역 | 기술 |
|---|---|
| HW | Raspberry Pi 5, Camera Module, GPIO Button, USB Microphone, Speaker |
| Embedded / OS | Linux, Python, GPIO, `evdev`, Systemd |
| Process / Audio | `subprocess`, ALSA, DMIX, `mpg123` |
| Network | TCP/IP Socket, 바이너리 스트림, `struct` |
| 팀 통합 AI/App | Flutter, Whisper, Faster R-CNN, GPT, TTS |

Raspberry Pi 5는 카메라 촬영·녹음·네트워크 송수신 등 여러 I/O 작업을 Linux 프로세스로 제어할 수 있고, 개발·디버깅 및 주변 장치 확장이 용이하여 채택했습니다. 고성능 객체 탐지와 언어 모델 처리는 기기 외부로 분리하여 엣지 장치의 부담을 줄였습니다.

## 4. 시스템 구성 및 데이터 흐름

```mermaid
flowchart LR
    A[GPIO 버튼 입력] --> B[Raspberry Pi 5]
    B --> C[이미지 촬영 + 음성 녹음]
    C --> D[TCP 바이너리 전송]
    D --> E[Flutter App]
    E --> F[STT + 객체 탐지 + LLM]
    F --> G[TTS 음성 생성]
    G --> H[TCP 응답 수신]
    H --> I[ALSA 스피커 출력]
```

- 버튼 입력 시 커널 이벤트 감지 → 촬영 및 녹음 작업 시작
- 이미지와 오디오 길이 정보가 포함된 바이너리 통신 구조로 파일 경계 구분
- 앱에서 분석된 응답 음성 파일을 받아 로컬 스피커에서 재생
- 서비스는 디스플레이 없이 Systemd 백그라운드로 실행

자세한 기술 구조는 [ARCHITECTURE.md](docs/ARCHITECTURE.md)를 참고.

## 5. 주요 구현 내용

### 5.1 GPIO 이벤트 기반 입력
버튼의 내부 Pull-up을 설정해 Floating에 의한 오동작을 방지했습니다. 지속적인 무한 반복 폴링 대신 `evdev`를 통해 입력 이벤트를 받아 촬영·녹음 작업을 트리거했습니다.

### 5.2 동기·비동기 작업 분리
- 사진 촬영: `subprocess.run()`을 활용하여 캡처 및 파일 저장 완료를 기다림
- 음성 녹음: `subprocess.Popen()`을 이용해 백그라운드에서 수행
- 음성 재생: `mpg123`과 ALSA를 통해 수신한 응답 파일 출력

입력/촬영/전송/재생의 실행 순서를 제어하면서, 독립적으로 수행할 수 있는 작업은 별도 프로세스로 분리했습니다.

### 5.3 TCP/IP 파일 송수신
TCP는 메시지 경계를 보장하지 않는 바이트 스트림이므로, 길이 헤더를 먼저 처리한 뒤 지정된 크기만큼 파일 데이터를 복원하는 방식을 사용했습니다. 상세 구조는 [ARCHITECTURE.md](docs/ARCHITECTURE.md)에 정리했습니다.

### 5.4 Linux Headless 운영
Systemd 유닛을 등록하여 부팅 시 Python 프로그램이 자동 실행되도록 구현했습니다. `Restart=on-failure`를 적용해 비정상 종료 시 서비스 재시작이 가능하도록 구성했습니다.

## 6. 핵심 트러블슈팅: Headless 환경의 오디오 장치 충돌

| 항목 | 내용 |
|---|---|
| 증상 | 개발 환경에서는 정상이나 Systemd 서비스에서 녹음 중 비프음·TTS 재생 실패 |
| 오류 | `Device or resource busy`, `Failed to open audio device` |
| 분석 | 녹음/재생 프로세스의 ALSA 장치 점유 경합 및 GUI 환경과 다른 오디오 구성 |
| 조치 | ALSA 가상 PCM 및 DMIX 기반 오디오 출력 경로 구성, 장치 접근 경로 수정 |
| 재검증 | 보고서의 테스트 조건에서 녹음과 재생을 동시에 수행 가능 |

![오디오 오류 화면](images/audio-error.jpg)

상세 분석은 [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)에서 확인할 수 있습니다.

## 7. 테스트 결과

| 항목 | 측정·검증 결과 |
|---|---|
| 데이터 수집·전송 | 평균 **5초** |
| AI 추론·문장 생성 | 평균 **8초** (팀 통합 파이프라인) |
| 음성 합성·출력 | 평균 **1초** |
| End-to-End | 평균 **약 14초** |
| Systemd 비정상 종료 복구 | 보고서의 강제 종료·장애 시험에서 **5초 이내** 재시작 확인 |
| 오디오 동시 입출력 | DMIX 적용 전 실패 → 적용 후 해당 테스트에서 정상 동작 |

위 수치는 **캡스톤 보고서에 기재된 실험 조건의 결과**이며, 상용 환경의 성능 보장은 아닙니다. 평균 14초의 응답 시간은 긴급한 위험 경고에 적합하지 않아 개선이 필요합니다.

자세한 검증 내용은 [TEST_RESULTS.md](docs/TEST_RESULTS.md)를 참고하세요.

## 8. 한계 및 향후 개선

- 네트워크·클라우드 API 의존성 → 긴급 위험은 로컬 Edge AI로 처리, 복잡한 설명만 클라우드로 분리
- 장치 부피·무게 → 카메라·스피커와 연산·배터리 모듈을 분리한 소형 폼팩터 검토
- 물리 버튼 의존성 → 호출어 감지와 VAD 기반 핸즈프리 인터페이스 연구
- 안정성 고도화 → 장시간 테스트, 장애 원인 로깅, 통신 타임아웃/재접속 보완
