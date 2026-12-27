# 김관우

반도체 관련 프로젝트 정리

2026년 반도체 설계 및 검증 교육을 이수했습니다. Verilog/SystemVerilog로 회로를 설계하고, UVM과 SVA로 검증한 뒤 FPGA 보드에서 동작을 확인하는 프로젝트를 주로 진행했으며, STM32 기반 임베디드 프로젝트도 함께 했습니다.

- Contact: xyzcad00@naver.com

---

## 설계·검증 프로젝트

### [Zynq 기반 FIR 필터 하드웨어 가속기](https://github.com/gwanwoo-kim00/zynq-fir-accelerator)
`Verilog` `AXI4-Lite` `AXI4-Stream` `DMA` `Zynq` `Vivado/Vitis` · 개인

- 8탭 FIR 필터 RTL을 설계하고 AXI DMA로 ARM과 연결, 보드에서 100만 샘플 오류 0
- 4단 파이프라인으로 필터 최대 클럭 74.2MHz → 211.7MHz (배치·배선 후)
- 캐시 처리 병목을 찾아 ARM 단일 코어 대비 속도 2.19배 → 5.76배
- 무작위 백프레셔 시뮬레이션에서 데이터 손실 0

### [AXI4-Lite Peripheral UVM 검증 & MicroBlaze SoC 통합](https://github.com/gwanwoo-kim00/axi4lite-uvm-verification)
`SystemVerilog` `UVM` `SVA` `RAL` `VCS/Verdi` `Vivado/Vitis`

- 주입한 버그 5/5 검출, 기능 커버리지 100%
- 실제로 검사되지 않던 assertion을 찾아 ASSERT 커버리지 45.45% → 81.82%
- RAL 예상 모델을 도입해 스코어보드 오판 44건 → 0건
- 검증한 RTL을 MicroBlaze SoC에 통합해 Basys3에서 폴링·인터럽트 드라이버로 동작 확인

### [비동기 FIFO: CDC 설계, UVM 검증, FPGA 구현](https://github.com/gwanwoo-kim00/async-fifo-cdc)
`SystemVerilog` `UVM` `SVA` `CDC` `VCS/Verdi` `Vivado` `Basys3` · 개인

- Gray 포인터와 2단 동기화기를 사용한 비동기 FIFO RTL 설계
- 클럭 도메인별 agent 2개로 UVM 테스트벤치 구성, 회귀 20/20 PASS
- 코드·기능 커버리지 100% (Toggle 98.31%), 주입한 버그 3/3 검출 (1개는 SVA로만 검출)
- Basys3에서 50MHz/37.5MHz 두 클럭으로 동작 확인, report_cdc로 동기화기 인식 확인

### [RV32I Multi-Cycle CPU + AMBA APB SoC](https://github.com/gwanwoo-kim00/RV32I-APB-SoC)
`SystemVerilog` `RISC-V` `AMBA APB` `Basys3` · 4인 팀

- RV32I 명령어 37개를 처리하는 Multi-Cycle CPU, Load 경로 타이밍 문제를 해결해 100MHz에서 WNS 1.16ns 확보
- 담당: APB 인터페이스 (Requester FSM, 주소 디코딩, RAM·GPIO Completer)
- C 코드(1~10 누적합)를 보드에서 실행해 결과를 LED로 출력

### [FPGA 센서·스톱워치·시계 통합 시스템 (UART 제어)](https://github.com/gwanwoo-kim00/FPGA.Sensor_Stopwatch.UART)
`Verilog` `UART` `FSM` `Basys3` · 2인 팀

- 스톱워치, 시계, 초음파·온습도 센서를 하나의 보드에 통합하고 PC와 UART로 명령·응답
- 담당: UART ASCII 송신부와 명령 디코더

---

## 임베디드 프로젝트

| 프로젝트 | 내용 |
|---|---|
| [자율주행 미로 RC카](https://github.com/gwanwoo-kim00/stm32-rc-maze-freertos) | STM32 + FreeRTOS, Task 5개로 센서·통신·제어·모터 분리, 3인 팀 |
| [3층 스마트 엘리베이터](https://github.com/gwanwoo-kim00/stm32-smart-elevator) | STM32, 엘리베이터 FSM과 호출 스케줄링, Web Serial PC GUI, 3인 팀 |
| [스텝모터 아날로그 시계](https://github.com/gwanwoo-kim00/STM32-Stepper-Analog-Clock) | STM32, RTC 기반 바늘 구동, 계층형 SW 구조 |

---

## Skills

| 분야 | 기술 |
|---|---|
| HDL | Verilog, SystemVerilog |
| 검증 | UVM, SVA, RAL, 기능/코드 커버리지, 회귀 테스트 자동화 |
| 설계 | FSM, 파이프라인, valid/ready 백프레셔, 비동기 FIFO, CDC(클럭 도메인 교차) |
| 툴 | Synopsys VCS · Verdi · URG, Xilinx Vivado · Vitis |
| 버스 / 프로토콜 | AMBA AXI4-Lite / AXI4-Stream / AHB / APB, UART, I2C, SPI |
| 하드웨어 | Zynq-7020 (Puzhi PZ7020-StarLite), Basys3 (Artix-7), MicroBlaze, STM32F411 |
| 언어 | C, C++, Python |
