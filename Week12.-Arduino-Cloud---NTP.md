# 목차    
* OLED    
* NTP    
* Arduino Cloud 실습
* OLED 실습    
* NTP 실습    
- - -
## OLED
* OLED는 "Organic Light Emitting Diode"의 약자로, 유기 발광 다이오드를 의미.    
>  OLED는 유연하고 얇은 필름으로 만들어진 디스플레이 기술로, 전통적인 LCD(Liquid Crystal Display)와는 다른 원리를 사용.    
   OLED 디스플레이는 전원이 공급되면 유기 발광 소자에서 직접 빛을 방출하여 화면을 형성.     
   이로써 밝은 화면, 광범위한 시야각, 낮은 전력 소비 등의 장점을 제공.    

## NTP(Network Time Protocol)

* NTP는 Network Time Protocol의 약어로, 네트워크 상에서 시간을 동기화하기 위해 사용되는 표준 프로토콜.     
* 컴퓨터 네트워크를 통해 시간 정보를 정확하고 신뢰할 수 있게 전송하고 동기화하기 위해 설계.    

> NTP는 일반적으로 인터넷 상의 원격 서버에서 시간 정보를 가져와 로컬 시스템의 시계를 조정.    
이를 통해 네트워크 내의 다양한 시스템이 동일한 시간을 유지.      
네트워크 시스템, 서버, 클라이언트 컴퓨터, 라우터 등에서 널리 사용.    
NTP는 일반적으로 UDP(User Datagram Protocol)를 사용하여 통신하며, 여러 계층의 NTP 서버가 계층적으로 구성.    
NTP는 네트워크에서 발생하는 지연과 불규칙성을 보정하여 시간 동기화를 수행.    
네트워크 시스템 및 서비스에서 정확한 시간 동기화는 보안, 로깅, 시간 기반 이벤트 처리 등에 필수적.    
 
_ _ _ 
## Arduino Cloud 실습   

<img width="1185" alt="실습1_회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/2b251a7d-73d5-4659-a68b-da3c36f0571e">

* 회로도    

![실습1_코드1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/579ae824-15db-4237-8a79-ec36049f9731)

* 실습코드 

### 아두이노 클라우드 설정

![설정1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1c149bd6-0811-4453-a062-fb982dbcce39)

* [Arduino Cloud](https://cloud.arduino.cc/) 에 로그인

![설정2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/011c3907-c4e9-45e9-89aa-ea117fac3a15)

* 오른쪽 메뉴를 통해 아두이노 클라우드 사이트로 이동.   

![설정3](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/db6b76af-4d0e-4608-9ed6-bae2200fabb2)

![설정4](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/daf175cd-f280-46ee-a459-b699f3ffa118)

* Things' 탭에서 CREATE THING 클릭.     

![설정5](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/7e65624c-736b-4784-8e7a-b9f61acc279f)

![설정6](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0b090b0f-e7fb-4767-9d65-7acf560bf375)

![설정7](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f3073f2b-71d8-46fc-899f-32412de6ea0f)

* 프로젝트 이름 설정.   
* 'ADD VARIABLE' -> led_state 변수 추가.   
* 'ADD VARIABLE' -> temperature 변수 추가.   

![설정8](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/eb8d662e-c1aa-4959-bdd1-5949d91d2f21)

* 'Associated Device'에서 Select Device 클릭

![설정9](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/798e0289-0851-4e3c-973a-3939427e6c68)

![설정10](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ce9741a6-bc9e-4257-83c2-555454fe285b)

* Third party device 클릭.   

![설정11](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cad53c36-174f-44fc-b723-8f6ce46b945d)

* ESP32, DOIT ESP32 DEVKIT V1 선택.   

![설정12](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9876eb6a-6dfc-47eb-96a6-73677a31f1ea)

* 디바이스 이름 설정.   

![설정13](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cc90d0e5-acaf-4c2d-99f1-bde7011800f6)

* Security Key 복사해두기.   

![설정14](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4af875e7-b813-4f76-9a93-2e57f65542e3)

![설정15](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b57d4bd5-7579-47a5-8f1b-6269893df9b7)

* 'Network'에서 Configure 클릭.   

![설정16](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e8a3e217-6d47-459a-b478-434866aee862)

* Wi-Fi 이름, 비밀번호, Secret Key 입력.   

![설정17](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b94e6b03-270b-41fd-a785-32641dfd8d0e)

* Sketch 클릭.   

<img width="1116" alt="설정18_0" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/871e67d7-b290-4961-adab-6dd5f2807e24">

* 업로드 시 Create Agent 설치 필요

![설정18](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/acded1da-1c70-44b6-a6ab-72df71b54032)

* Create Agent 설치.   

![설정19](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1785d3b5-3565-433c-bb30-479755bbe61d)

* 업로드 후 Dashboards 클릭.   

![설정20](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c3b289db-952c-41c5-a461-1e877c9b7459)

* Dashboards 생성.   

![설정21](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4708a732-2f53-4392-b918-5fd4dbb2f6e9)

* 위젯 ADD 클릭.   

![설정22](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1fab9cc7-fa0f-44e8-9cf5-25003701222c)

![설정23](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c9566897-ac04-4a82-ab79-34336b935f0f)

![설정24](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/bebf095c-ced7-4f2d-8c7c-0a2218b18d73)

![설정25](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/86eb65ce-7c5b-4f31-8f14-05a019a9cd0b)

* 위젯 추가.   
> switch 위젯 : led      
  chart 위젯 : 온도    


https://github.com/changgyu-kimm/SmartDevice/assets/163235099/379c3e3a-357a-4a83-8556-97718872f2c8

* 실습 결과    

## OLED 실습    

<img width="1158" alt="실습2_회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/474b763a-90df-4b45-bdc9-13b1c1049a11">

* 회로도    

![실습2_라이브러리](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3439c7c4-45b1-4372-8bf4-aa377944c18f)

* Adafruit_SSD1306 설치.   

![실습2_종속성](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ae96c73c-dee9-4a84-b607-2441f51f7527)

* 모두 설치 클릭.   

![실습2_라이브러리2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1fd67bc4-a324-4cf7-85e7-5080e2adaaaf)

* Adafruit_GFX 설치.    

![실습2_코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b1620810-75c3-4d3d-a971-0e4b982cbbbf)

![실습2_코드2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f4bb537b-a042-489a-b133-366fba15b699)

* 실습 코드    

![실습2_결과](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ad4f55ac-6f59-4da1-a7b4-3ad6ed2c080b)

## NTP 실습  

![실습3_코드1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c900e9d7-4e87-446e-8f35-833cc39ec257)

![실습3_코드2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/674c0031-9e9c-472b-9ac1-01fec5b97dec)

* 실습 코드    

![실습3_결과](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0ac6145c-64f0-44ce-a24d-35eca74ca9fe)    

* 실습 결과

