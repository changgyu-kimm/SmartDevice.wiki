# 목차
* ESP32 Devkit
    * ESP32 Devkit 에 대하여
* External LED Blink Practice     
    * 회로사진        
    * 실습코드    
    * 실습결과    
* analogWrite Practice    
    * 회로사진            
    * 실습코드    
    * 실습결과    
* Button Control Practice    
    * 회로사진        
    * 실습코드    
    * 실습결과    
* potValue Practice     
    * 회로사진         
    * 실습코드      
    * 실습결과    
* 마치며...   


# ESP32 Devkit    
## ESP32 Devkit 에 대하여    
* ESP32 Devkit은 EN, VIN, 3V3, GND 핀 입력 전용핀(34,35,36,39) 제외한 모든 핀을 디지털 출력으로 사용할 수 있다.    
<img width="903" alt="스크린샷 2024-03-20 오후 6 47 23" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6f525d38-e0eb-4ea7-a0df-916c5a6985aa">    
 
* EN:    
    * 활성화(Enable) 핀은 ESP32 모듈의 전원을 활성화 또는 비활성화하는데 사용. 
    * 이 핀이 활성화되면 모듈이 동작하고, 비활성화되면 모듈이 꺼진다.

* POWER(전원) :     
    * ESP32 모듈에 전원을 제공.     
    * 주로 3.3V 전원 공급이 필요.       
    * 3V3:     
        * 3.3V 핀은 모듈의 내부 전압을 나타냄.     
        * 주로 외부 장치에 3.3V 전원을 제공하는데 사용.    
    * VIN:    
        * 전원 입력(Voltage Input) 핀은 모듈에 외부 전원을 제공하는데 사용.     
        * 일반적으로 외부 전원 공급원이나 배터리 등으로부터 전원을 공급할 때 사용.    
        * 주로 외부 장치에 5V 전원을 제공하는데 사용.    

* GND (접지):     
    * 전원의 접지(ground)를 제공. 
    * 회로의 안정성을 위해 사용.   

* GPIO (General Purpose Input/Output, 일반용도 입출력):    
    * 디지털 입력 또는 출력으로 사용.     
    * 주로 센서를 읽거나 외부 장치와 통신하는데 사용.    

* I2C (Inter-Integrated Circuit, I2C 통신):    
    * I2C 통신 프로토콜에 사용.    
    * 다른 장치들과의 직렬 통신에 사용되며, 데이터를 전송하고 제어하는데 사용.    

* UART (Universal AsynchronousReceiver-Transmitter, UART 통신):     
    * UART 통신을 위해 사용.   
    * 시리얼 통신을 통해 데이터를 다른 장치와 송수신하는데 사용.    

* Analog input (아날로그 입력):    
    * 아날로그 값을 읽기 위해 사용됩니다.    
    * 주로 센서의 아날로그 출력을 읽거나, 주변 환경의 아날로그 신호를 측정하는데 사용.    

* DAC (Digital-to-Analog Converter, 디지털-아날로그 변환):     
    * 디지털 입력을 아날로그 신호로 변환하는데 사용.    
    * 주로 오디오 출력이나 센서 조정 등에 사용.    

* Input/Output (입력/출력):     
    * 주로 디지털 입력 또는 출력으로 사용되며, 외부 장치와의 상호작용을 허용.   

* PWM (Pulse Width Modulation, 펄스 폭 변조):    
    * PWM 신호를 생성하고 제어하는데 사용.     
    * 주로 LED의 밝기 제어나 모터 속도 제어 등에 사용.    

# External LED Blink Practice       
<img width="604" alt="스크린샷 2024-03-25 오후 9 00 13" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/a8ff3585-f092-41bd-9324-c9c2655b251e">    

 
*회로사진     
![외부 led 실습전 준비물](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/91c05a70-4956-4e09-8a16-3717996418e0)    
* 실습 준비물    

![외부 led 업로딩 전](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/8cfdb763-93a4-4fda-8994-7ba866808af0)    
* 코드 업로드 전    



https://github.com/changgyu-kimm/SmartDevice/assets/163235099/62a0ca3d-452d-467e-905c-aaf936178dc3    
* 실습 결과
     
## 코드    
const int ledPin = 4;    // led 핀 번호 설정

void setup(){ // setup함수는 리셋을 누르거나 보드에 전원을 공급할 때 한 번 실행    
 
    pinMode(ledPin, OUTPUT); // ledPin을 출력으로 설정    

}    

void loop(){ // loop함수는 전원이 꺼질때까지 계속해서 실행         

    digitalWrite(ledPin, HIGH); // ledPin에 HIGH 값 쓰기       
 
    delay(1000); // 1초 기달리기    

    digitalWrite(ledPin, LOW); // ledPin에 LOW 값 쓰기    

    delay(1000);    
}     

# analogWrite Practice     
<img width="604" alt="스크린샷 2024-03-25 오후 9 00 13" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1284fa3c-bcf9-4a5f-b8be-7a70b013a670">    

  
*회로사진
![외부 led 실습전 준비물](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1e95e5ba-a00c-4e7d-a4aa-f061604ad9b8)    
* 실습전 준비물    

![외부 led 업로딩 전](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4ed3f3a2-bc10-45e5-a667-29520a45f44d)    
* 코드 업로드 전    


https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0d5e61b8-e158-4353-beb1-c083dc4a57b9    
* 실습 결과

## 코드
const int ledPin = 4; // 4는 GPIO에 해당    

void setup(){     

    pinMode(ledPin, OUTPUT);    

}    

void loop(){    

    // led 밝기 증가.   

    for(int i = 0; i <= 255; i++){    

        analogWrite(ledPin,i);    

        delay(15);    
    }
    // led 밝기 감소    

    for(int i = 255; i >=0 ; i--){    

        analogWrite(ledPin,i);    

        delay(15);    
    }        
}    

# Button Control Practice    
<img width="789" alt="스크린샷 2024-03-25 오후 9 00 33" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/7fc70e13-9fc3-47e4-a4d9-6d1599855456">

   
*회로사진       
![버튼 실습전 준비물](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/be7816e1-c988-4b49-86d4-f50ceb4cab93)

* 실습 준비물    
![버튼 업로딩 전](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/7e362c04-7bff-40ea-b266-58c9892b10c8)

* 코드 업로드 전    

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3e9b51a0-4181-4309-b69b-1a31e7a6ba74


* 결과    

## 코드   
const int buttonPin = 33;// 버튼 핀의 번호    
const int ledPin = 4;// LED 핀 번호    
int buttonState = 0; // 버튼 상태를 읽기 위한 변수    

void setup() {
    
    // LED 핀을 출력으로 초기화     

    pinMode (ledPin, OUTPUT);     

    // 푸시버튼 핀을 입력으로 초기화    

    pinMode (buttonPin, INPUT);    

}    

void loop(){    

    buttonState = digitalRead(buttonPin);    

    if(buttonState == LOW){    
   
    digitalWrite(ledPin, HIGH);    
   
    }else{    
   
    digitalWrite(ledPin, LOW);    
    }            
}     

# potValue Practice      

<img width="803" alt="스크린샷 2024-03-25 오후 9 00 48" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/daf04a24-3723-40e1-91aa-75519dd05036">    

*회로사진     
![밝기제어 실습전 준비물](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/94e1fc7f-e1a6-4412-91dc-062c39580742)

* 실습 준비물    
![밝기제어 업로딩 전](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/2e23d15b-6112-4d49-9472-04173ac3085b)

* 코드 업로드 전    

https://github.com/changgyu-kimm/SmartDevice/assets/163235099/523b9905-43c0-419f-8ca1-94c6a09c1819


* 결과    

## 코드    
const int potPin = 34; // 가변저항 모듈은 GPIO 34(아날로그 ADC1_CH6)에 연결    
const int ledPin = 4; // led 모듈은 GPIO 4번에 연결    
int potValue = 0; // 가변저항 값을 저장하기 위한 변수    

void setup() {    

    pinMode(potPin, INPUT);    

    pinMode(potPin, OUTPUT);      
}    

void loop() {    

    // 가변저항 값을 읽음    

    potValue = analogRead(potPin);    

    analogWrite(ledPin, map(potValue,0,4095,0,255));    

    delay(500);    
}    

# 마치며...    
* ESP32 Devkit에 대해 알아보고 공부하는 시간이 된 거 같다.