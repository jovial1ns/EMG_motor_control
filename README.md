# EMG 기반 실시간 모터 제어 (EMG Controlled Game / Motor Control)

근전도(EMG) 신호로 이동 로봇(차량)의 방향·속도를 실시간 제어하는 HMI 시스템.
아날로그 신호 조절 회로와 LabVIEW(NI DAQ)를 결합해, 근육의 힘만으로 장치를 조종합니다.

## 문제

- EMG 신호는 크기가 매우 작고(µV~mV) DC offset·움직임 잡음이 많아 그대로는 제어에 못 씀
- 이를 안정적으로 증폭·정제해 **근육 활성도 → 장치 동작**으로 실시간 변환하는 것이 목표

## 시스템 구성 (신호 체인)

`Muscle → EMG → 계측 증폭 → 아날로그 필터 → 정류(Rectifier) → [NI DAQ] ADC → 신호 처리 → Command → Mouse/Car Motors`

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/5fd5cc93-6458-43fa-9872-89427a802ee7" />

크게 세 부분으로 나뉩니다.

**① Transducer / 아날로그 회로 (Signal Conditioning)**
- **계측 증폭기(INA128)**: 작은 EMG를 차동 증폭으로 잡음 억제하며 증폭 (게인 ≈ 1065)
- **아날로그 밴드패스 필터(LM741)**: DC offset·저주파 드리프트와 고주파 잡음 제거 (통과대역 ≈ 4.82–482 Hz), 총 게인 ≈ 3226
- **정류(Rectifier)**: 양·음으로 진동하는 신호를 한쪽 극성으로 정류

**② Computation Unit (NI DAQ + Computer + MCU)**
- **NI DAQ / ADC**: 아날로그 신호를 디지털로 취득
- **신호 처리(LabVIEW)**: RMS로 신호 강도 계산 → **이중 임계값(히스테리시스)** 으로 출력 떨림(chattering) 방지 → 좌우 **채널별 임계값 차등**으로 신호 불균형 보정
- **Command**: 처리 결과를 "무엇을 할지" 제어 명령으로 변환 (Display & Control)

**③ 실행 (MCU)**
- **Motors**: 명령에 따라 마우스·차량 모터를 구동
- **PWM + 모터 드라이버(DRV8833)**: duty cycle로 2모터의 방향·속도 제어

## 결과

- 근육 힘만으로 **직진·좌회전·우회전·U턴·후진(Backup)** 실시간 구현
- 장애물(Obstacles)이 배치된 **Loop·U-Turn·Backup 구간을 포함한 복합 경로**를 주행 (Start → End)
- 정해진 경로를 **1분 33초**에 완주

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/8ac0691f-b85d-4ede-92d6-af68ddbe9ac5" />

## 기술 스택 / 도구

`아날로그 회로 설계` · `LabVIEW` · `NI DAQ` · `신호처리(정류·RMS·필터링)` · `히스테리시스 제어` · `PWM` · `INA128` · `LM741` · `DRV8833`

## 파일

- `EMG_Final project.pdf` — 프로젝트 상세 문서 (IEEE 논문 형식)
- `EMG_Final project.vi` — LabVIEW 소스 (실행에는 LabVIEW 환경 필요)

## 배운 점

- 센서 → 증폭 → 필터 → 정류 → 디지털 판단 → 구동까지 **신호 체인 전체를 직접 설계**
- 히스테리시스·채널별 임계값 등 **노이즈에 강인한 실시간 제어** 설계 경험
