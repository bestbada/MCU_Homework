# HW3. RCC 제어 (SYSCLK 변경)

마이크로컴퓨터구조 수업(2026년 1학기) 과제(개인)입니다. 스위치 입력에 따라 RCC 레지스터를 바꿔 시스템 클럭(SYSCLK)의 소스와 주파수를 바꾸고, 그 결과를 LED가 이동하는 속도로 확인했습니다.

## 하드웨어 구성

- 입력: SW3~SW6 (PH11~PH14)
- 출력: LED0~LED7 (PG0~PG7), Buzzer (PF9), GLCD

## 동작

- **초기 상태:** HSE를 이용한 PLL로 SYSCLK 168MHz. `while(1)` 한 바퀴마다 LED를 한 칸씩 이동(`GPIOG->ODR <<= 1`)하고 `DelayMS(100)`을 실행합니다.
- **스위치 입력:** 누른 스위치에 맞게 SYSCLK을 바꾸고 부저를 1회 울립니다. GLCD에서 선택한 클럭 소스만 빨간색으로, 나머지는 파란색으로 표시합니다.

| 스위치 | SYSCLK 소스 | 주파수 |
|---|---|---|
| SW3 | HSI | 16MHz |
| SW4 | HSE | 8MHz |
| SW5 | PLL (소스 HSI) | 50MHz |
| SW6 | PLL (소스 HSE) | 100MHz |

- **결과:** `DelayMS(100)`은 같아도 CPU 동작 속도가 달라져서, 클럭을 바꿀 때마다 LED가 이동하는 속도가 바뀝니다.

## 구현 포인트

- 클럭 소스별로 `RCC_HSI_16M()`, `RCC_HSE_8M()`, `RCC_PLL_HSI_50M()`, `RCC_PLL_HSE_100M()`, `RCC_PLL_HSE_168M()` 함수를 나눠 작성했습니다.
- 각 함수에서 `RCC->CFGR`의 SW 비트로 SYSCLK 소스(HSI / HSE / PLL)를 고르고, PLL을 쓸 때는 PLL 소스와 분주·배수 값을 설정했습니다.
