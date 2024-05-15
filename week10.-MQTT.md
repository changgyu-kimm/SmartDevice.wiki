# 목차
* MQTT(Message Queuing Telemetry Transport) 
    * 정의    
    * 특징     
    * 구성요소    
* 실습
    * 초음파 센서 거리 측정 실습     
    * 초음파 센서 데이터 발행 Pub    
    * 능등 부저 제어 실습    
    * 능동 부저 Sub    
- - - 
### MQTT란
> MQTT는 Message Queuing Telemetry Transport의 약자로, Machine-to-Machine(M2M) 및     
  Internet of Things(IoT) 응용 프로그램을 위해 설계된 경량 프로토콜.     

> 2016년 국제 표준화된 Publish - Subscribe 기반의 메시지 송수신 프로토콜.    

> Pub - Sub 모델 기반의 구조이며, Tcp/Ip 위에서 동작하며, 굉장히 가볍고 효율적이다. 하지만 서비스 품질(QoS)은 떨어질 수 있음.

<img width="708" alt="스크린샷 2024-05-14 오후 7 27 53" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f3d33183-ca9d-4541-8c05-2123f7af7403">

### MQTT 특징
* 연결지향적(Connection Oriented)
> connectionless 한 HTTP 프로토콜과는 달리, MQTT에서 클라이언트는 연결 후 명시적으로 연결을 끊기 전까지 연결 상태를 유지합니다.   

* broker를 통한 통신    
> 여기서는 broker가 서버 역할을 대신합니다    
>> 즉, 모든 Pub-Sub 패턴은 오직 broker를 통해서만 일어납니다.   
   Subscriber가 구독을 요청할 때에도 broker에 요청.   
   Publisher가 메시지를 발행할 때에도 broker에 발행.   
   Subscriber가 구독한 메시지를 받을 때에도 broker를 통해 전달받음.    

* QoS (Quality of Service)    
> 0: 최대 1회 전송. Topic을 통해 메시지를 한 번만 전송하고, 보장은 하지 않는다. (보낸 다음 잊어버림)    
1: 최소 1회 전송. (적어도 1번 전송) 해당 메시지는 받을 때까지 발신자에 의해 여러 번 다시 시도됨    
2: 정확히 한 번. 구독하는 클라이언트가 요구된 메시지를 정확히 한 번 수신할 수 있도록 보장.    
메시지의 2단계 handshaking 과정을 추적 (보장된 전달)   
0에 가까울수록 메시지 처리에 대한 부하가 줄어들고, 메시지 손실의 위험이 높아진다 
/ 2에 가까울수록 메시지 손실 위험은 줄어들지만,     
메시지 처리 부하가 급격히 늘어난다    
주로 0~1 정도의 QoS를 사용하며, 메시지 손실의 위험은 상위 애플리케이션 차원에서 관리하는 방법을 채택    

### MQTT 구성요소
* Publisher    
> 정보를 만들어 내는 곳, 센서.     
* Broker    
> 정보를 중계하는 곳.    
* Subscriber    
> 정보를 사용하는 곳, 센서 데이터를 사용하는 어플리케이션.     
* topic
> MQTT에서 topic은 메시지 발행하거나 구독할 때 사용되는 주제를 나타냄.    
 토픽은 메시지 대상이나 카테고리를 정의하는데 사용.    
 Publisher는 특정 토픽에 대한 메시지를 발행하고, 해당 토픽을 구독하는 Subscriber는 해당 토픽에서 발행된 메시지를 수신.   
 토픽은 일반적으로 슬래시<"/">를 사용하여 계층구조로 구성.   
- - -
# 실습
### 초음파 센서 거리 측정 실습

<img width="1129" alt="실습1 회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/93a6ec46-ac0a-4aa3-a694-a5d92ab22cb0">    

* 회로도 
> Echo 는 Gnd 연결!   

![실습1 코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d4610893-13cb-46df-a53d-3cc0195c3dcf)    

* 코드    


![실습_결과1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ef6a6769-2d8f-4f80-b183-e1c5480fc2fd)     

* 실습결과    
> 시리얼모니터에서 확인가능!    

### 초음파 센서 데이터 발행 Pub    

![실습2 코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/47a4a545-a698-44bb-b474-2fd487752d3e)    

* 코드    

![실습2_라이브러리](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f3624a91-2b0f-46c1-9dd8-730dc266ea72)

* 라이브러리 설치
> 라이브러리 매니저 -> PubSubClient 검색 -> 설치

![실습3 설치](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4ca562b1-f5cd-4511-b2af-bd257be3342b)      

* IoT MQTT Panel 검색하여 설치       

![실습2  (1)connection](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1cce6d8c-f160-4275-b00e-39f9981b0f26)    

* (1) Connection 설정    
> Broker Web/IP address : mqtt.mosquitto.org / port : 1883     
  Dashboard 추가하여 설정         

![실습2 (2) panel](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b51309b7-d65c-450d-afa8-ec1bf58259d1)     

* (2) Add Panel 선택하여 추가    

![실습2 (3) panel](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/fc1e7a18-6f09-43df-a677-bc922f30ffd7)       

* (3) Text Log 클릭    

![실습2 (4) 정보입력](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/87945a15-b4eb-4324-9027-0007f8c08f35)    

* (4) Text Log 설정    
> Topic : user_1/esp32/ultra    
 
![실습2 (5) 결과](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/563bc040-f5b1-448a-9f22-3a3c39221df5)    

* 코드 업로드 후 확인 가능

![실습2_시리얼모니터](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/98d71eb8-2ce4-4de5-b4b8-faec3b661772)

* 시리얼모니터 출력 화면     

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a92c0ea1-3005-4421-8b62-3e171545ddb3

* 초음파 거리에 따른 변화 확인 가능    

### 능등 부저 제어 실습    

<img width="1094" alt="실습3_회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e525db49-1f03-4077-9c53-82f0817dfb1a">    

* 회로도    

![실습3_코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b4d501c4-a3b0-44b0-ba6a-f0f9938802b4)    

* 코드    

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/73c89593-d02e-4017-b3a4-5a6f6c353386

* 실행 결과    

### 능동 부저 Sub    

![실습4부저mqtt 코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/078c703e-6e10-4202-9664-a1e6dd2b89ad)

* 코드     

* IoT MQTT Panel 앱에서 결과 확인    

![실습4 (1) 대쉬보드 추가](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/11a57c7f-0d04-49c1-ad9d-d6817e9e3303)    

* Add a new dashboard 클릭    

![실습4 (2) 대쉬보드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a077c08f-d64c-419e-8eb5-6ae42a7fa3aa)    

* Dashboard 이름 설정 후 생성.    

![실습4 (3) 패널추가](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cbda968f-420a-4d82-a36c-4aef668725ee)     

* Add Panel 클릭    

![실습4 (4) 패널 타입](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3aeb233f-3179-4520-a50f-a9355e5f3ce7)    

* Switch 선택    

![실습4 (5) 패널 정보 입력](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4168745c-5715-4d49-95df-f086a7b7e3e7)     

* Panel 정보 입력    
> Topic : user1/esp32/buzzer    
  Payload on : 1 / Payload off : 0
  Use icon switch 체크    

![실습4 (6) 모습](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a8020209-e9f4-4e90-8158-f6cb6d643324)    

* 설정 후 모습    

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/87e9e645-a370-45eb-bc1c-2d4553dc962c

* 실행 결과     

![실습4시리얼모니터](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/48591da8-18d6-4585-b06f-7093f4cd2603)

* 앱에서의 on/off 실행 시 시리얼모니터 출력 모습.    