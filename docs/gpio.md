# GPIO 구현 문서

## 구현할 것들

1. `halft_gpio_init()`
2. `halft_gpio_write()`
3. `halft_gpio_read()`
4. `halft_gpio_toggle()`

## 내부적으로 설정해야할 것들

1. GPIO 포트 클럭 활성화
2. 핀 모드 설정: input / output / alternate / analog
3. 출력 타입 설정: push-pull / open-drain
4. pull-up / pull-down 설정
5. 출력 속도 설정
6. IDR로 입력 읽기
7. BSRR 또는 ODR로 출력 제어

