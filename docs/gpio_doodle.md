# 레퍼런스 메뉴얼 정리

이 문서에는 타겟 MCU인 STM32F767ZI의 레퍼런스 메뉴얼인 RM0410을 읽고 GPIO 인터페이스 구현에 필요한 내용들을 정리함.

## GPIO란?

GPIO는 General Purpose Input/Output의 약자로, 한국말로 하면 '범용 입출력' 정도로 표현할 수 있음.

왜 'General Purpose'냐? 미리 고정된 기능 없이, 사용자가 프로그램을 통해 입력(Input) 또는 출력(Output)으로 정의할 수 있기 때문임.

보통 '버퍼'나 '레벨 시프터' 같은 IC의 경우에는 입출력 방향이 고정되어 있어 'DIR' 핀이 있는 경우에는 이를 수정할 수 있지만, 컨트롤러에 연결하여 제어하거나 납땜으로 회로를 수정해야하기 때문에 상당히 불편하다.

## 소개

레퍼런스 메뉴얼에 따르면 타겟 MCU에서, 각각의 GPIO 포트는 4개의 32bit configuration registers(MODER, OTYPER, OSPEEDR, PUPDR), 2 개의 32bit data registers(IDR, ODR), 마지막으로 32bit set/reset register(BSRR)로 이뤄져 있다고 한다.

지금 이것만 딱 봤을 땐 GPIO 구조체를 다음과 같이 정의하면 될 것 같다!

```C
```C
typedef struct Halft_GPIOStruct
{
	volatile uint32_t MODER;	/* GPIO port mode register */
	volatile uint32_t OTYPER;	/* GPIO port output type register */
	volatile uint32_t OSPEEDR;	/* GPIO port output speed register */
	volatile uint32_t PUPDR;	/* GPIO port pull-up/pull-down register */

	volatile uint32_t IDR;		/* GPIO port input data register */
	volatile uint32_t ODR;		/* GPIO port output data register */

	volatile uint32_t BSRR;		/* GPIO port bit set/reset register */
} Halft_GPIOTypeDef;
```


대충 이런 식으로?? 각각의 레지스터들이 무슨 역할을 하는지는 주석으로 간략하게 적어놨다. (이건 ST Micronics에서 제공하는 HAL의 설명을 그대로 적었다... 어차피 STM거니까...)

여기에 나중에 추가되어야할 레지스터들이 있지만, 너무 앞서가지는 말자.

