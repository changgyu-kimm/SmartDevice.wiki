# 목차
* 네임서버(Name Server)    
* NAT (Network Address Translation)
* 고정(Static) IP / 유동(Dynamic) IP
* 실습(DHT11 web server)   
- - -
### 네임서버(Name Server)    
> 네임서버는 도메인 이름을 IP 주소로 변환해주는 시스템.    
인터넷에서는 사람이 이해하기 쉬운 도메인 이름을 사용하여 웹사이트에 접속하지만, 컴퓨터는 IP 주소를 사용하여 서버를 찾는다.    
네임서버는 이러한 도메인 이름을 해당하는 IP 주소로 매핑하여 사용자가 도메인 이름을 통해 웹사이트에 접속할 수 있도록 도와줌.   

### NAT (Network Address Translation)    
> NAT는 사설 네트워크에서 외부 네트워크와 통신할 때 내부 IP 주소를 외부 IP 주소로 변환해주는 기술.     
주로 가정이나 사무실에서 하나의 공인 IP 주소를 여러 대의 컴퓨터나 장치에서 공유하여 인터넷에 접속할 수 있도록 도와줌.     

### 고정 IP / 유동 IP    
#### 고정IP
> 고정IP는 네트워크 장치나 컴퓨터에 할당된 IP 주소가 변하지 않는 것을 의미.     
이는 서버 호스팅, 원격 액세스 등의 경우에 유용.    
#### 유동 IP    
> 유동IP는 네트워크 장치나 컴퓨터에 동적으로 할당되는 IP 주소를 의미.
일반적으로 가정용 인터넷 서비스에서 많이 사용되며, 이는 인터넷 서비스 제공업체에서 IP 주소를 회전시키는 방식으로 운영.    
- - - 
## 실습 - DHT11
<img width="614" alt="회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/948cc1a6-d2cd-4a47-831c-30bb5ee1a6d7">     

* 실습 회로도

![코드1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d57d8c57-6d64-4b61-9f27-e0e5e87cb0e8)    

![코드2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9efbe3a1-0b5b-4604-a3e9-a1d55f98f555)    

* 실습 코드 (코드 입력 -> 컴파일 -> 업로드)    

<img width="700" alt="스크린샷 2024-05-02 오전 5 21 11" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ab7bf019-132e-4bbc-9d1e-c75e70acac4c">     

* 실습 결과

## 외부 접속 웹 서버 실습    
* Ngrok을 통해 웹 서버 외부에서 접속하는 것 확인    

![회원가입](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9b8111a0-fb07-46bf-97a7-403ebc82f426)    

* "https://ngrok.com" 접속하여 회원가입 / 로그인    

![다운로드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/60cb29f4-1048-419f-b303-8a864ffd0e0d)

* 로그인 후 install 명령어 복사 후 터미널에서 설치!    


![터미널](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0abbd620-5859-48a4-aca7-74c0431b3a41)    

* 설치!    

![스크린샷 2024-05-02 오전 5 27 03](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ed3e68fd-a772-4e16-b0c3-e9802f42ef1d)    

* 설치 후 터미널에 인증코드 입력    

    
![포토_서버](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/26e623e3-8513-45e0-b3e8-9b3cd17fd96d)    

* 입력 후 'grok tcp 서버IP:포드번호' 입력    

![ngrok_ter](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9273c3bc-be96-468b-8e61-11fb3a31e69b)    

* 위 명령어 입력 시 모습    


![결과](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3b919a62-a5fa-4eb5-bac2-7787ed63955a)    

* 외부 접속으로 실행한 결과    