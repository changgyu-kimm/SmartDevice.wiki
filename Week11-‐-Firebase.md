# 목차 
* 데이터베이스
* Firebase
* 실습
    * Firebase 프로젝트 만들기    
    * ESP32_LED
    * 빛 감지 센서값 읽기    
    * 빛 센서값 데이터 로깅    
    * Firebase의 데이터 활용
- - -
## 데이터베이스(DataBase)
* 정의    
    * 데이터베이스(Database)는 데이터를 체계적으로 저장하고 관리하는 시스템 또는 구조.     
    * 이는 데이터의 효율적인 저장, 검색, 수정, 삭제 등을 가능하게 하며, 데이터의 무결성과 일관성을 유지하도록 도와줌.     
    * 데이터베이스는 다양한 형태의 데이터를 관리할 수 있으며, 여러 응용 프로그램에서 데이터를 공유하고 사용할 수 있도록 함.    
* 특징
    * 데이터 저장: 대량의 데이터를 구조적으로 저장하여 필요할 때 쉽게 접근하고 사용할 수 있도록 함.    
    * 데이터 무결성: 데이터의 정확성과 일관성을 유지하며, 오류나 중복을 방지.    
    * 데이터 보안: 데이터에 대한 접근 권한을 제어하여 민감한 정보를 보호.    
    * 동시성 제어: 여러 사용자가 동시에 데이터를 접근하고 수정할 수 있도록 하면서도 데이터의 일관성을 유지.    
    * 백업 및 복구: 데이터 손실에 대비한 백업 기능과 데이터 복구 기능을 제공.     
* 종류
    > 관계형 데이터베이스(Relational Database):     
      데이터가 테이블 형태로 저장되며, SQL(Structured Query Language)을 사용하여 데이터를 관리.     
      예: MySQL, PostgreSQL, Oracle, SQL Server.    

    > NoSQL 데이터베이스: 
      비정형 데이터나 대규모 데이터를 처리하는 데 최적화된 데이터베이스로, 키-값 저장소, 문서 저장소,    
      열 가족 저장소, 그래프 데이터베이스 등이 포함.     
      예: MongoDB, Cassandra, Redis, Neo4j.     

    > 메모리 내 데이터베이스(In-memory Database):      
      데이터를 디스크 대신 메모리에 저장하여 매우 빠른 데이터 액세스 속도를 제공.     
      예: Redis, SAP HANA.    

    > 객체 지향 데이터베이스(Object-oriented Database): 
      객체 지향 프로그래밍에서 사용하는 객체를 데이터베이스에 저장하는 방식.    
      예: db4o, ObjectDB.   

## Firebase   
* 구글이 운영하는 백엔드 서비스    
* Firebase는 애플리케이션에서 공통적으로 사용하는 백엔드 기능을 모아둠.     
> 프론트엔드(Frontend)     
프론트엔드는 사용자가 직접 볼 수 있고 상호작용하는 웹 애플리케이션의 부분을 의미.     
사용자 인터페이스(UI)와 사용자 경험(UX)에 중점을 두며, 웹 브라우저에서 실행되는 코드와 관련.    
프론트엔드 개발자는 웹사이트의 외형과 동작을 구현.     

> 백엔드 (Backend)    
백엔드는 사용자가 직접 접근할 수 없는 서버 측의 부분으로, 데이터베이스, 서버, 애플리케이션 로직 등을 관리.     
백엔드 개발자는 데이터 처리, 비즈니스 로직 구현, 서버 설정 및 관리 등을 담당.    

* Authentication - 사용자 인증에 대한 서비스 -> 로그인, 회원가입, 비밀번호 찾기, 전화 인증과 같은 인증 관련 서비스를 간단하게 개발 가능
* Firestore, Realtime database - 사용자의 데이터를 저장하거나 조회, NoSQL 기반으로 사용자의 데이터 빠르게 저장할 수 있도록 지원
* Storage - 파일 저장
* Functions - 백엔드 서비스 함수 형태로 실행, Rest API 개발 가능, 트리거 함수(특정 이벤트가 발생 시 자동으로 실행되는 코드) 실행 가능

- - -
# Firebase 프로젝트 만들기    
* [Firebase](https://console.firebase.google.com) 구글 아이디로 로그인.   

<img width="816" alt="설정1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/16f7e516-55b3-4128-bbf9-d327622850e8">

* 로그인 후 프로젝트 만들기 클릭.    

<img width="735" alt="설정2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ebaec375-ee58-4a19-b87a-8ec911de512c">


<img width="770" alt="설정3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6684cbd5-97f5-440f-902f-b372b1938b78">


<img width="773" alt="설정4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d9b8faf9-f5cb-4a09-bb6d-ba8f85a9aab4">

  
<img width="633" alt="설정5" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/80820346-e2f9-48e6-9fda-edad9f70900e">

*  프로젝트 이름을 입력한 후, 안내에 따라 계속 진행  

<img width="833" alt="설정6" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e97aface-6ff1-48ea-9c6a-6e1b50b6f11e">

* "빌드 >Realtime Database" 섹션으로 이동 후, "데이터베이스 만들기"를 클릭.   

<img width="829" alt="설정7" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/2c983a94-3502-4b3c-8086-a2a9726aebb5">

* 데이터베이스 만들기 클릭.    

<img width="807" alt="설정8" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1c5a5b84-4c6d-429f-9549-de98df85c48e">

<img width="795" alt="설정9" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/dff92332-4534-406d-968f-ba0aa4da0b8a">

*  데이터베이스 서버의 위치를 설정하고 테스트 모드로 사용 설정.   

<img width="820" alt="설정10" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1f6e450b-e9d1-424a-926f-ce99a3c010d8">

* 데이터베이스의 URL을 확인하고 복사.   

<img width="835" alt="설정11" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8762ecc1-2539-486e-8588-4594407b15dc">

* Database의 읽기, 쓰기 규칙을 설정

<img width="837" alt="설정12" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/628f332b-415f-4186-8bce-e1fde1570abf">

*  Firebase 콘솔의 “빌드 → Authentication” 섹션으로 이동.   

<img width="840" alt="설정13" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d0e6a210-cb0e-4f94-82f2-fea57bd259ac">

* 시작하기를 클릭.   

<img width="832" alt="설정14" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/77b1126a-f438-44ab-a0f2-50860d9d125f">

* 익명(Anonymous) 방식을 선택   

<img width="823" alt="설정15" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/782d3e37-97d7-4396-81f9-bb94e76b76e7">

* 사용 설정 On.

<img width="532" alt="설정16" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/bb341778-0e2d-4508-b31a-10c2932b0e99">

* “프로젝트 설정”으로 이동.   

<img width="825" alt="설정17" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e24f30a8-0561-42d3-a8d6-6ce06c0bc4f3">

* 탭에서 웹 API키를 확인하고 복사. 

## ESP32_LED

* “Firebase ESP32 Client by Mobizt”를 검색하고 설치.   

<img width="264" alt="설정18" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/46a3b17a-2cc7-4911-8539-4f54904b05e4">

* 실습코드 

<img width="631" alt="실습1_코드1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/995f6912-56be-4981-b9a8-505b9040daad">

<img width="593" alt="실습1_코드2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/2654194b-55c3-410a-9f26-e033c846ce10">

<img width="503" alt="실습1_코드3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c94c1ba2-72e9-4fc9-9c57-1c6cc995e343">

* 실행 결과    
   
<img width="378" alt="실습1_시리얼모니터" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3d1fad84-fb8f-4d5e-8b7b-f7838d9b2dc5">

* 시리얼모니터    

<img width="514" alt="실습1_LED0" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/dcb6b525-ce4a-424c-bddf-bb7318c1c3c1">

<img width="521" alt="실습1_LED1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/525597b7-a61c-42f5-9dc3-42f9c7adf550">

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e4820444-24f7-4709-b767-81c910ba5d58

* Firebase의 ledState 값에 따라 ESP32 내장 LED 점멸 확인 가능.   

## 빛 감지 센서값 읽기

* 회로도    

<img width="735" alt="실습2_회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8b787803-5616-4f0f-8803-e80bb88d6efb">

* 조도 센서(CdS)

    * 빛의 양에 따라 저항이 달라짐.   
    * ESP32가 저항값을 읽을 수 없기 때문에 저항을 전압으로 바꿔주는 회로 필요.    
    * 아날로그 값인 전압을 ESP32에 내장된 ADC 모듈을 통해 디지털 값으로 변환 (34번 핀이 ADC 지원)    
    * -> analogRead 함수로 디지털 값을 읽어옴.   


<img width="410" alt="실습2_코드" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/00ab9eb2-db23-4a1b-875d-a797c95fbf94">

* 실습 코드    

<img width="406" alt="실습2_ 시리얼모니터" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/802178e0-497b-4634-97c4-4fab3783373a">

* 실행결과 - 시리얼모니터    

<img width="790" alt="실습2_시리얼플로터" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/834dda3f-88fe-4674-bdd9-d90a3dfc888a">

* 실행결과 - 시리얼플로터    

## 빛 센서값 데이터 로깅    

![실습3_코드1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cf808b4a-a237-40f4-ad8c-d4eecb40342c)

![실습3_코드2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cb4e8636-597f-49f8-b14a-3b188cb53268)

![실습3_코드3](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9603c748-3651-4618-b0e3-888f3bb6249a)

* 실습코드    

![실습3_시리얼모니터](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e2558bfd-0a9a-4843-9f74-6ae8e8de16dc)

* 실습결과 - 시리얼모니터    

![실습3_Firebase](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cbcf60aa-1751-4632-b615-13f1aaa21d22)

* 실습결과 - Firebase 화면

## Firebase의 데이터 활용    
- 코드오류 문제로 추후 업데이트 하겠습니다.    








