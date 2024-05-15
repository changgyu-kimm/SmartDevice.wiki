# 목차
* MQTT(Message Queuing Telemetry Transport) 
    * 정의    
    * 특징     
    * 구성요소    
* 실습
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