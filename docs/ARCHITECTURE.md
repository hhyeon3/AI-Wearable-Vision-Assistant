# Architecture — AI Wearable Vision Assistant

## 1. 개발 요구사항
- 저비용 범용 SBC 기반 웨어러블 프로토타입
- 모니터 없이 버튼과 음성만으로 주요 기능 실행
- 카메라·마이크·스피커와 모바일 앱 간 안정적인 데이터 전송
- 장애 발생 후 서비스 재시작이 가능한 Headless 구동

## 2. 하드웨어
- **Raspberry Pi 5**: Linux 애플리케이션과 주변 장치 제어
- **GPIO 버튼**: 사용자 요구 시 촬영 및 녹음 시작, 내부 Pull-up 적용
- **카메라**: 전방 이미지 캡처
- **USB 마이크**: 사용자 질문 오디오 수집
- **스피커**: 안내음·TTS 응답 재생

## 3. 프로그램 실행 구조

```mermaid
sequenceDiagram
    participant U as 사용자
    participant P as Raspberry Pi
    participant A as Flutter App
    participant C as Cloud AI
    U->>P: 버튼 입력
    P->>P: 촬영 + 녹음
    P->>A: TCP 파일 헤더 / 이미지 / 음성
    A->>C: STT + 객체 탐지 + 문장 생성
    C-->>A: 분석 결과
    A-->>P: TTS 오디오 파일
    P-->>U: 스피커 안내
```

### 입력 이벤트와 프로세스 제어
- 입력: 커널 이벤트 노드(`evdev`) 기반 버튼 감지
- 사진: 동기 `subprocess.run()` 호출
- 녹음: 비동기 `subprocess.Popen()` 호출
- 음성: ALSA/`mpg123`을 이용한 재생

### 파일 통신
원본 발표 자료에는 **8바이트 헤더에 오디오 파일 길이(4B)와 이미지 파일 길이(4B)** 정보를 포함한 바이너리 프로토콜이 소개되어 있습니다. `struct`를 이용해 길이를 송수신하고, TCP `recv` 결과가 임의 길이로 반환될 수 있으므로 수신 측에서 누적 처리해 경계를 복원했습니다.

실제 구현 코드 및 헤더 엔디언 등의 세부 설정은 코드 공개 시 함께 보강할 예정입니다.

## 4. Headless 서비스
- Python 프로그램을 Systemd 유닛으로 등록
- 부팅 후 서비스 자동 시작
- `Restart=on-failure` 기반 비정상 종료 복구
- 오디오 장치 사용 시 ALSA 가상 PCM 경로 설정

## 5. 설계상 트레이드오프
클라우드 기반 분석을 활용해 엣지 장치의 부하를 낮췄으나, 전체 응답은 평균 약 14초로 나타났습니다. 이 구조는 상황 설명 서비스에는 적합하나 긴급 사고 회피 시스템으로 사용하기에는 지연이 큽니다.
