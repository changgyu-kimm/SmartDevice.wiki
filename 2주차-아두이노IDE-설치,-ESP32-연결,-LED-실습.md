# 목차
* 아두이노IDE 설치    
    * 아두이노 설치 경로
    * 아두이노 실행 모습
* 드라이버 설치
    * 드라이버 설치 경로    
* ESP32 연결    
* LED 실습  
    * 실습코드    
    * 에러 수정  
* 마치며...    

## 아두이노 설치 
* 아두이노 설치 경로 
https://www.arduino.cc/en/software
![아두이노 설치 1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4576a3b7-54a1-46aa-916e-ab8d29988d0b)    

* 아두이노 실행 모습    
![아두이노 설치 후 모습](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a3bdb8e7-d699-443e-9ba7-69b46529506c) 

## 드라이버 설치
    * 설치 경로 : https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads    
![드라이버 설치경로](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3b7bfc95-3123-4b0f-95a5-eb8dc9cbdafa)    
    * 드라이버는 드라이버에 관한 오류 발생 시 설치!!!    

## ESP32 연결
1. 아두이노 설정 (단축기 : command + , )    
![아두이노 설정](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/61d521c0-8df5-4cdd-9667-4c998cf765a6)    
2. 추가보드관리자 URL 입력    
![아두이노 추가보드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0d8b2b0d-f03b-44c0-a87f-5c2cec244e0c)
![추가보드 url](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/7a28224c-06e0-4fea-a2d4-49bd09c4ac50)    
* 추가보드 URL : https://dl.espressif.com/dl/package_esp32_index.json,
http://arduino.esp8266.com/stable/package_esp8266com_index.json﻿    
3. 보드매니저에서 ESP32 다운로드    
![보드매니저](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6a537b01-743d-4df5-9f17-be5708f5a391)    
4. 컴퓨터와 esp32 연결    
* 보드와 포트 설정    
![보드선택](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/df33c429-7616-4be5-9feb-9c1392144e60)    
![포트선택](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/109c5c8d-5bb1-4875-bb3a-cb8376723fb2)    

# LED 실습
* LED 점멸 실습    
![LED 점멸 실습](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d6ee1a71-0770-4db9-b39b-ed4bb18fd8fc)    
* 실습 코드 컴파일   
![컴파일](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c1158e91-5c01-4714-80f2-885af148869d)    
* 컴파일 완료 후 모습    
![컴파일완료](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/81ac52f0-e8d9-42f0-bb0e-ce99a7fe06d3)    
* 코드 업로드    
![업로드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/99b6bfc6-1392-4aa7-a132-ed8d744ffbb5)
* 업로드 전 ESP32의 모습    
![실습전 모습](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9ed7a519-0db8-477d-bf9b-d4e70da10d58)    
* 업로드 후 ESP32의 모습    
![실습결과1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/da8a36e8-2792-4f47-ab10-e1ef951281ab)

## 실습코드    
int LED_BUILTIN = 2;  // LED_BUILTIN 변수 선언, 값 할당

void setup() {
  
  pinMode(LED_BUILTIN, OUTPUT);  // pinMode() 함수사용
}


void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // digitalWrite() 함수 사용 으로 지정된에 신호 전송 , HIGHT 는 LED를 킨다.
  delay(1000);  // 프로그램을 1000밀리초(1초) 지연                     
  digitalWrite(LED_BUILTIN, LOW);    // digitalWrite() 함수 사용 으로 지정된에 신호 전송 , LOW 는 LED를 끈다.
  delay(1000);                      
}    

## 에러 발생과 해결    
![예제 오류 발생](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4e209fe3-fccf-4624-95bb-330d4950110c)    
* 코드 컴파일 에러 발생    
![에러발생코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/04aa0813-6377-45ae-9943-9e5ca68bee6b)    
* 문제의 에러 코드    
![에러수정코드](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/82d9a1d7-d246-4c19-b470-52da924ca01b)    
* 에러 코드 수정    
![컴파일](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c7eb8597-2927-42d1-99ba-93edc8fd8b88)
* 에러 코드 수정 후 컴파일    

# 마치며...   
* 처음으로 다루어보는 기계와 프로그램에 당황했지만, 스스로 그 문제를 해결해 가며 그 문제를 해결하고 마지막에는 결과물을 확인할 수 있었다.   
   많은 시행착오를 겪으며 많은 것을 배웠다고 생각한다.








