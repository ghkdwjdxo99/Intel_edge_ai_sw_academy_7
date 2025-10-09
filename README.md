# Intel_edge_ai_sw_academy_7

## 프로젝트 목표
일정 주기로 Green, Yellow, Red LED가 점등하는 신호등 만들기.

## 개발 일정
2025.08.05 ~ 2025.08.12

## 구성
- STM32 (Nucleo-F411re)

**노션 페이지**
https://www.notion.so/24bcc4afbf7480e7b062fdcaac4b0227?source=copy_link

**아래 기능을 사용하여 구현**
- Timer
- Interrupt
- ADC
- PWM

**조건**
- 3색 LED
- 가변저항으로 밝기 조절
- 타이머로 색 변경
- 버튼 2개(+, -)로 신호등 주기(타이머) 설정

**핀 설정**
- 3색 LED  
  - R → PA8 → TIM1_CH1  
  - G → PA9 → TIM1_CH2  
  - B → PA10 → TIM1_CH3  
- 가변 저항  
  - Output → PA0 → ADC1_IN0  
- 버튼 1 (UP)  
  - PA6 → GPIO_EXTI6  
- 버튼 2 (DOWN)  
  - PA7 → GPIO_EXTI7  

---

<div align="center">

<img src="https://github.com/user-attachments/assets/e16cb666-f932-409b-a6d6-bebea59ab47d" width="30%" />
<img src="https://github.com/user-attachments/assets/b08053cd-07af-4329-87e3-e19b7bf67c61" width="30%" />
<img src="https://github.com/user-attachments/assets/30f55833-7971-4056-b2e4-98b50c9ddaf3" width="30%" />

</div>
