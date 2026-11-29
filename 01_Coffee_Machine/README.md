# HW2. 커피 자동판매기 제어 (GPIO)

마이크로컴퓨터구조 수업(2026년 1학기) 과제(개인)입니다. STM32F407의 GPIO만으로 커피 자판기의 동작 순서를 LED와 부저로 표현했습니다.

## 하드웨어 구성

| 구분 | 핀 | 역할 |
|---|---|---|
| 입력 | SW0 (PH8) | Coin 주입 |
| 입력 | SW5 / SW6 / SW7 (PH13 / PH14 / PH15) | Black / Sugar / Mix 커피 선택 |
| 출력 | LED0 (PG0) | Coin 상태 |
| 출력 | LED5 / LED6 / LED7 | 선택한 커피 표시 |
| 출력 | LED4 / LED3 / LED2 / LED1 | Cup / Sugar / Cream / Water·Coffee 솔레노이드·밸브 동작 |
| 출력 | Buzzer (PF9) | 상태 알림 |

## 동작 순서

1. 처음에는 모든 LED가 꺼진 채 Coin 입력을 기다립니다. Coin 없이 누른 커피 스위치는 무시합니다.
2. Coin을 넣으면 Coin LED가 켜지고 부저가 1회 울립니다. 이미 Coin이 들어간 상태에서 다시 누르면 무시합니다.
3. 커피를 고르면 해당 LED가 켜지고 부저가 1회 울립니다. 제조가 끝날 때까지 다른 입력은 무시합니다.
4. 1초 뒤 0.5초 간격으로 재료 LED가 차례로 점멸합니다.

| 커피 | 점멸 순서 |
|---|---|
| Mix | Cup 1회 → Sugar 2회 → Cream 2회 → Water/Coffee 3회 |
| Sugar | Cup 1회 → Sugar 2회 → Water/Coffee 3회 |
| Black | Cup 1회 → Water/Coffee 3회 |

5. 제조가 끝나면 부저가 3회 울리고, 1초 뒤 모든 LED를 끄고 처음 상태로 돌아갑니다.

## 구현 포인트

- Coin(SW0)은 `while(1)` 안에서 `GPIOH->IDR`을 직접 읽어 입력받고, 커피 선택은 `switch(KEY_Scan())`으로 처리했습니다.
- LED는 다른 핀에 영향을 주지 않도록 `ODR |=`, `ODR &= ~`로 한 비트씩만 바꿨습니다.
- Coin LED만 과제 조건에 따라 `BSRRL`/`BSRRH` 레지스터로 켜고 껐습니다.
