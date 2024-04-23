# 목차       
* IP 주소
    * IPv4 / IPv6
* 도메인
* DNS
* 포트
* 공유기
* 포트 포워딩
* 동기 / 비동기 방식   
* LED control web server
    * 실습코드
    * 실습결과   
* DHT control
    * 실습회로도    
    * 실습코드
    * 실습결과       
* DHT control web server
    * 실습회로도    
    * 실습코드
    * 실습결과    
* 마치며
- - -
#### IP 주소 (Internet Protocol Address):    
> 컴퓨터나 네트워크 장치를 식별하기 위해 사용되는 숫자로 된 주소입니다.     
인터넷에서 정보를 주고 받을 때 발신지와 목적지를 식별하는 데 사용됩니다.     
IPv4와 IPv6 두 가지 주소 체계가 있습니다.    
##### IPv4 (Internet Protocol version 4):    
> IPv4는 현재까지 가장 널리 사용되는 인터넷 프로토콜입니다.     
 이 주소 체계는 32비트로 이루어져 있어, 대략 43억개의 주소를 제공합니다.     
 그러나 인터넷 사용자 및 연결된 장치가 급증함에 따라 IPv4 주소의 고갈 문제가 발생했습니다.    
##### IPv6 (Internet Protocol version 6):    
 > IPv6는 IPv4 주소 고갈 문제를 해결하기 위해 개발된 새로운 주소 체계입니다.     
 IPv6 주소는 128비트로 구성되어 있어, 거의 무한한 수의 주소를 제공합니다.     
이는 현대적인 인터넷의 요구사항을 충족시키기 위한 것입니다.     
IPv6는 또한 보안, 효율성, 품질 등 다양한 면에서 IPv4보다 우수합니다     
#### 도메인 (Domain):    
> 인터넷에서 사용되는 웹사이트나 네트워크를 식별하는 데 사용되는 문자열입니다.     
 일반적으로 사람이 이해하기 쉬운 형태로 웹사이트 주소를 나타냅니다. 
 도메인 이름은 IP 주소로 매핑됩니다.     
#### DNS (Domain Name System):
> 도메인 이름을 해당하는 IP 주소로 변환하는 시스템입니다. 
 이는 사람이 기억하기 쉬운 도메인 이름을 입력하여 인터넷에 연결되는 데 사용됩니다.
#### 포트 (Port):
> 컴퓨터 내에서 프로그램이나 서비스를 식별하는 데 사용되는 숫자입니다. 
 네트워크 통신에서 데이터가 전송되는 방법을 지정합니다. 
 예를 들어, 웹 브라우저는 일반적으로 HTTP 요청을 전송하는데 사용되는 포트 80을 사용합니다.
#### 공유기 (Router):
> 여러 컴퓨터나 네트워크 장치 간에 데이터를 전송하기 위해 사용되는 장치입니다. 
 공유기는 네트워크에 연결된 각 장치에게 고유한 IP 주소를 할당하고 데이터를 전달하는 역할을 합니다.
#### 포트 포워딩 (Port Forwarding):
> 네트워크에서 공유기 설정을 통해 특정 포트로 들어오는 데이터 패킷을 특정한 컴퓨터나 서버로 전달하는 프로세스를 의미합니다. 
 이는 외부에서 내부 네트워크의 특정 서비스에 접속하기 위해 사용됩니다. 
 예를 들어, 웹 서버를 호스팅하는 컴퓨터에 대한 HTTP 요청을 받기 위해 공유기에서 포트 80을 해당 컴퓨터로 포워딩할 수 있습니다.
#### 동기 방식 (Synchronous):
> 동기 방식은 순차적으로 작업을 수행하고, 한 작업이 완료될 때까지 다음 작업을 기다립니다.     
즉, 작업이 시작되면 결과가 도착할 때까지 대기하며, 다른 작업을 수행하지 않습니다.     
이는 작업의 순서와 타이밍을 정확하게 제어할 수 있으며, 코드의 간결성과 읽기 쉬운 특성을 가집니다.     
그러나 작업이 완료될 때까지 기다려야 하므로 일부 시간이 소요될 수 있습니다.    
#### 비동기 방식 (Asynchronous):
> 비동기 방식은 작업을 동시에 수행하고, 작업이 완료되기를 기다리지 않고 다른 작업을 계속합니다.     
작업이 시작되면 결과를 기다리지 않고 다음 코드를 실행하며, 결과가 나중에 도착할 때 해당 결과를 처리합니다.     
이는 대기 시간을 최소화하고 시스템의 확장성을 향상시킬 수 있습니다.     
그러나 작업의 순서와 결과를 정확하게 제어하기 어려울 수 있으며, 코드가 복잡해질 수 있습니다.    
- - -
### LED control web server
#### 실습코드   
* 람다함수를 포함한 코드

![스크린샷 2024-04-24 오전 12 08 52](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d5b7b3db-4e0e-40ac-a21a-6f27cc6b0327)

![스크린샷 2024-04-24 오전 12 08 59](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9c8a9cbc-350f-447e-8907-ce5c3fa146e2)

* 람다함수를 포함하지 않은 코드

![스크린샷 2024-04-24 오전 12 09 55](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a771d15c-c06a-4a2c-baf4-da3b5c9be763)

![스크린샷 2024-04-24 오전 12 10 02](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/5de1674a-c01c-4af2-9a85-e1e4cb192db2)



#### 실행 전 라이브러리 설치   

![6-1-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8344fb32-7f6c-4a47-8158-6e273ac9d094)

* 라이브러리 매니저 -> ESPAsyncWebsrv 설치

#### 실습결과
<img width="1366" alt="6-1-2,4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/666efb94-f28b-417d-81db-5d02a99b2940">

<img width="1174" alt="6-1-3,5" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a4b2c01a-b036-4f89-8965-1963dd68152b">

### DHT control
#### 실습회로도

<img width="332" alt="6-2,3-1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a0b52753-f8b6-4597-97de-e26cf466c309">

#### 실습코드

![스크린샷 2024-04-24 오전 12 12 44](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f92ab596-abc0-433b-a3ae-7b0ba2c5ba00)

#### 실습 전 라이브러리 설치

![6-2-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cab0bd19-25a1-4489-825e-20efa93bf8b6)

* 라이브러리 매니저 -> DHT sensor library 설치

#### 실습결과

![6-2-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b2ed6dba-8ccf-4ce8-9f8b-23598e48ebca)

![6-2-3](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/124ea289-720d-4250-b9d6-30eac1989e87)

 
### DHT control web server
#### 실습회로도

<img width="332" alt="6-2,3-1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a20a1f53-931a-4d4b-b589-14d68393b048">

#### 실습코드    

<img width="1268" alt="6-3-코드1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a1548263-d007-46d5-bf2e-03132d0d40ae">

<img width="1279" alt="6-3-코드2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/2c13cb76-fc1c-4ced-b881-bae1624152a6">


#### 실습결과

![6-3-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d85493c3-312d-423a-8315-9f440a21377b)

- - -
# 마치며.   
* 공부를 하면서 많이 들어본 용어도 있었고 포트 포워드 처럼 생소한 단어도 있었다.    
이번에 실습과 공부를 하면서 이해하고 실습을 해보며 공부하는 시간을 가질 수 있었다.