# 목차    
* HTML
* HTTP
* Web
* Server
* SSID
* DHCP
* IDC
* OSI7 Layer
* Web Server    
    * 소스코드    
    * 실습결과    
* 폰트 변경 실습    
* 마치며...
- - -
### HTML(HyperText Markup Language)
* HTML는 웹 페이지를 만들기 위해 사용되는 마크업 언어로, 웹 페이지의 구조와 콘텐츠를 정의하는데 사용.    
    #### Markup Language
    * 문서의 구조를 정의하고 표시하기 위해 사용되는 언어.
    * 컴퓨터가 문서를 이해하고 처리하는데 도움이 되며, 보통 텍스트 기반의 문서를 태그나 다른 특정 표시 요소를 사용하여 표시
    * 각 요소를 표시하기 위한 태그를 사용
### HTTP(HyperText Transfer Protocol)
* 클라이언트와 웹 서버 간에 데이터를 전송하기 위한 프로토콜로, 웹 페이지 요청 및 응답을 처리하는데 사용.
### Web(World Wide Web)
* 인터넷을 통해 전 세계적으로 연결된 웹 페이지와 웹 애플리케이션을 포함하는 정보 공간.
* 웹은 하이퍼텍스트로 연결된 문서들의 집합체로 이루어져 있음.
    #### Hypertext
    * 문서나 데이터를 비순차적으로 연결하는 방식을 가리키는 용어.
    * 특정 단어나 구문을 클릭하면 관련된 문서, 이미지, 비디오 등으로 이동할 수 있는 링크를 포함하는 문서 형식을 말한다.
    * 비선형적인 구조, 링크, 사용자 중심적 이라는 핵심적인 특징이 있다.
### Server
* 클라이언트로부터 요청을 받아 웹 페이지나 파일 등을 전송하는 컴퓨터 또는 프로그램.
* 서버는 클라이언트 - 서버 모델에서 중앙 집중식으로 작동하며, 클라이언트의 요청에 응답.
### SSID(Service Set Identifier)
* 무선 네트워크에서 네트워크를 식별하는데 사용되는 이름으로, 사용자가 무선 네트워크에 연결할 때 필요한 식별자.
### DHCP(Dynamic Host Configuration Protocol)
* 네트워크에서 IP주소, 서브넷 마스크, 기본 게이트웨이 등의 네트워크 구성 정보를 동적으로 할당하는 프로토콜
* DHCP는 네트워크 관리자가 직접 주소를 할당하는 것보다 자동화된 방식으로 IP주소를 관리.
### IDC(Internet Data Center)
* 대규모 서버 및 네트워크 인프라를 호스팅하고 관리하는 시설로, 웹 호스팅, 클라우드 서비스를 제공.
* IDC는 대량의 데이터 스토리지, 네트워크 연결 및 시스템 관리를 포함한 다양한 서비스를 제공.
### OSI7 Layer
#### 1) 물리 계층 (Physical Layer)
* 데이터를 전송하는 물리적인 매체와 관련된 계층.
* 전압, 주파수, 광 신호 등을 이용하여 비트를 전송.
#### 2) 데이터 링크 계층 (Data Link Layer)
* 인접한 노드 간의 직접 통신을 제공.
* 물리적인 매체를 통해 안정적인 데이터 전송을 담당하고, 오류 감지 및 수정을 수행.
#### 3) 네트워크 계층 (Network Layer)
* 여러 개의 노드를 거칠 때마다 패킷을 전달하는 역할.
* 최적의 경로를 설정하고, 패킷 전달을 보장.
#### 4) 전송 계층 (Transport Layer)
* 종단 간의 신뢰성 있는 데이터 전송을 제공.
* 데이터의 분할 및 재조립, 오류 복구 및 흐름 제어를 담당.
#### 5) 세션 계층 (Session Layer)
* 통신 세션을 설정, 유지, 종료하고 동기화를 관리.
* 통신 중에 발생할 수 있는 오류나 중단을 처리.
#### 6) 표현 계층 (Presentation Layer)
* 데이터의 형식을 변환, 암호화, 압축하여 응용 계층으로 전달.
* 데이터의 표현 방식을 정의하고 암호화 및 압축을 수행.
#### 7) 응용 계층 (Application Layer)
* 최종 사용자나 응용 프로그램이 네트워크와 상호 작용할 수 있도록 서비스를 제공.
* 사용자 인터페이스 기능을 포함하며, 다양한 응용 프로토콜을 지원.

- - -
### Web Server    
* 소스코드    
![스크린샷 2024-04-04 오후 12 55 48](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1991d24d-fedb-4bdc-b883-639bec716aef)

* 실습결과    
![5-1-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8a15108d-4740-4296-a0b2-5f60eb03d53f)

![5-1-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/278e7475-70d6-4b81-ac14-779989056c0a)    

- - -
## 폰트 변경 실습
### 1) 글씨 크기 변경하기    
* 수정한 코드    
![과제1-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/eed94c24-7ce7-44fe-96bb-a7d786232b6f)    
* 결과    
![과제1-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/79d02321-1039-4c49-a4b1-4d4a1618b713)    
### 2) 글씨 색상 변경하기    
* 수정한 코드    
![과제2-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/41ebb86f-3584-4944-8aee-f61c66371307)

* 결과    
![과제2-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/457b27b1-2e91-4b03-9bac-16e800628199)

### 3) 글씨체 변경하기       
* 수정한 코드    
![과제3-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/44b3f076-52fd-425f-8429-5393d0ff03c6)

* 결과    
![과제3-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/28253931-d484-47c2-9599-0f71d45ed4f5)

- - -
## 마치며...
* 웹과 서버에 대한 기본 지식을 공부하는 시간이었으며,    
마크업 언어의 구조인 HTML의 태그를 사용하며 웹을 다양하게 바꾸어보며 많은 것을 알아가는 시간이었다.

 