# 목차    
* 무선통신    
    * 무선통신의 기초
* Bluetooth
    * 블루투스 기본 개념    
    * 블루투스 버전과 기능    
    * 블루투스 보안    
    * 블루투스 응용 및 최신 동향    
* Data transmission and reception Practice    
    * 클래식 방식 실습    
        * 실습코드    
        * 실습과정 
        * 실습결과      
    * BLE 방식 실습    
        * 실습코드    
        * 실습과정
        * 실습결과      
    * RGB 실습     
        * 실습코드    
        * 실습결과     
* 마치며...     
- - -
# 무선통신    
### 무선통신의 개요    
* 무선 통신은 전기 전도체의 연결 없이 정보를 전송하는 방법으로, 전자기파나 초음파를 이용하여 일반 신호를 고주파로 변환하여    
  전파를 통해 전송하고, 수신 측에서 이를 다시 원래의 신호로 변환한다. 다양한 형태로 발전하며 적외선, 광무선통신, 음향통신 등이 있다.    

### 무선통신의 역사    
* 무선 통신의 시초는 모스 부호를 이용한 무선 전신으로, 이후 무전기를 통한 발전이 있었고,    
  이동통신 등의 등장으로 무선 통신 이용자가 급증하였다. 다양한 기술 발전으로 음성뿐만 아니라 영상과 데이터까지 전송이 가능해졌다.  
  
- - - 
# Bluetooth    
### 블루투스 기본 개념    
* 블루투스는 짧은 거리에서 데이터를 주고받을 수 있는 무선 통신 기술로, 스마트폰, 노트북, 헤드셋 등의 장치 간에 널리 사용.     
* 주로 약 10m 이내에서 통신하며, 다양한 프로필을 사용하여 오디오 전송부터 키보드 연결까지 다양한 용도로 활용.     
* 블루투스는 주파수를 자동으로 변경하고 간섭을 피하기 위한 매핑을 사용하여 통신하며, 많은 사용자들에게 편의를 제공하는 편리한  
  무선 통신 기술.
### 블루투스 버전과 기능    
* Bluetooth Classic은 2.4GHz 무선 주파수에서 79개의 채널을 통해 데이터를 전송하는 저전력 라디오로,    
  주로 무선 오디오 스트리밍에 사용.       
  무선 스피커, 헤드폰 및 차량 내 엔터테인먼트 시스템에서 표준 무선 프로토콜로 사용,또한 데이터 전송 애플리케이션에도 사용될 수 있음.   
* Bluetooth LE는 매우 낮은 전력으로 작동하여 2.4GHz 무선 주파수에서 40개 이상의 채널을 통해 데이터를 전송.    
  이는 개발자가 시장의 다양한 연결 요구를 충족하는 제품을 만들 수 있도록 유연성을 제공.    
  Bluetooth LE는 무선 통신을 지원하며, 최근에는 mesh 기능을 통해 대규모 장치 네트워크를 생성하는 기술로 발전하고 있습니다.   
  또한 Bluetooth LE는 장치 위치 추적 및 실내 위치 서비스에 사용되며, 한 장치가 다른 장치의 존재, 거리 및 방향을 확인할 수 있는         기능도 포함.   
![스크린샷 2024-04-01 오전 12 51 34](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4ebf74b8-672f-4a2e-9335-116a28970c79)    
   
### 블루투스 보안   
* 보안 취약점 및 공격 사례
    : 블루투스는 보안 취약점을 가지고 있어 블루투스 기기 간의 데이터 탈취나 중간자 공격 등의 위협에 취약.    
* 보안 메커니즘 및 방어 기술       
    : 보안을 강화하기 위해 블루투스는 암호화 및 인증 메커니즘을 사용하며, 보안 패치와 업데이트를 통해 보안을 강화하고 있다.     
### 블루투스 응용 및 최신 동향  
* 응용 사례    
    : 블루투스는 스마트 홈, 헬스케어, 위치 기반 서비스 등 다양한 분야에서 활용되고 있으며, IoT 기기와의 통합이 증가하고 있습니다.        
* 새로운 기능과 잠재적 응용 분야         
    : 최신 버전인 5.0 이상의 블루투스는 도달 거리의 확장과 메쉬 네트워킹 기능 등을 제공하여 다양한 새로운 응용 분야를 개척    

- - -

# Data transmission and reception Practice
### 클래식 방식 실습    
* 실습코드     
![스크린샷 2024-03-31 오후 11 36 16](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/db33e27a-6c71-4407-8a3b-a53b7ac17382)    

* 실습과정    
![Screenshot_20240331-233730](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d1f671c3-0d4f-4fd1-b660-b6f25d0a66cf)    

![3-1-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/060220d2-050e-4a60-87b9-4716d3f9a765)    

![3-1-2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8110714b-e9ee-4847-aa4b-1feda79e0719)

![3-1-3](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cd67da14-6074-497d-a7e9-0c7fb2c96745)

![3-1-4](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0500b72d-4d52-4d53-96d9-489d26d5d822)

![3-1-5](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a92f2863-6adf-4fe2-a71f-c68fcbbbcded)

![3-1-6](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6e220a3c-1d1e-4724-95cd-2b785901f3aa)

* 실습결과    
![3-1-7](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/5a0ae5ae-acf7-4427-a3ac-6e1c65a51122)

![3-1-8](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c1a5438c-3afa-4c6e-ba73-2ef7184e23a6)

![3-1-9](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4bef5779-2737-45ab-a424-ee7ec0129b11)

### BLE 방식 실습    
* 실습코드    
![스크린샷 2024-03-31 오후 11 45 30](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c76f1d8b-8325-47de-a156-a2f6a2c8b19c)

* 실습과정    
 
![Screenshot_20240331-233736](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c0681eb0-b328-4a72-9744-370509cc75f4)

![3-2-1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/16b82eae-8ca8-4751-a357-9ed8ccd01cc6)

![3-2-3](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0b2cb91c-afc9-4462-89f3-b68bd7a2ae4b)

![3-2-4](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4ec1096b-e197-4f03-b108-78fb56c3311e)

![3-2-5](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/04bad625-ebd3-4c47-8e14-989432d179e5)

* 실습결과     

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c3e43e95-e212-4287-9a1a-4fe3d736cf70

### RGB 실습    
* 실습코드    
![스크린샷 2024-03-31 오후 11 50 51](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/aae30499-5e3d-46c0-84dc-1357c2dedcbe)

* 실습결과   
  
https://github.com/changgyu-kimm/SmartDevice/assets/163235099/5db8aa64-f6e1-45c6-8514-404cd6b72efd

- - -
# 마치며...    
* 무선통신과 블루투스의 개요와 역사에 대해 공부하는 시간이었으며, 블루투스의 기술이 다양한 형태로 발전하고 있음을 알 수 있었다.    