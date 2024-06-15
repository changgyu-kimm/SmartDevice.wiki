# 목차
* 미세먼지 공공데이터 활용
* OLED display 아이콘 출력 실습
* OLED display 미세먼지 상태 표시 실습
- - -
### 미세먼지 공공데이터 활용
1.[공공 데이터 포털](https://www.data.go.kr/index.do) 접속.    

<img width="832" alt="1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/07dfc2da-d951-4055-8a05-338be33906d3">   

2. 회원가입 후 로그인.    

<img width="788" alt="2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/49b5873e-3ce0-4d5b-ba28-ce9778e10bca">

<img width="796" alt="3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/116792a7-91c1-4274-93ef-6ffd59cad663">

3. 미세먼지 검색 후 "한국환경공단_에어코리아_대기오염정보" 클릭.   

<img width="841" alt="4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/0e150210-60d9-4706-a46d-eec3dc05c903">

<img width="837" alt="5" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f16d92b6-1370-480a-a558-e3790b430810">


4. 활용신청 -> ESP32 개발(활용 목적)

<img width="837" alt="6" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/bd954802-24a7-4828-9a26-474126b7fc4c">

<img width="836" alt="7" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/23f4fcb4-6dab-4374-8ae1-f985a9d784bb">

<img width="1009" alt="8" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cb263611-8f6d-4cf7-9806-bdf87fa66952">

5. 인증키 복사
* 요청 변수 입력을 위해 인증키 복사.   

<img width="843" alt="9" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/b263868c-b81a-4a1a-bae2-6b9a82e24441">

6. 데이터 미리보기 /  요청변수 입력.   

측정소별 실시간 측정정보 조회 선택

'serviceKey'에 복사해둔 인증키 붙여넣기

'numOfRows' 100 -> 1로 변경

=> XML 파일에서 'pm10Value', 'dataTime', 'pm10Grade' 활용 예정

XML(eXtensible Markup Language): 웹에서 데이터를 공유하기 위한 마크업 언어
cf) HTML은 웹 페이지를 만드는 데 사용되는 마크업 언어

<img width="989" alt="10" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e06bad39-bcf5-4c51-8f88-e3320fc2859a">

- - -
## OLED display 아이콘 출력 실습.   
* images.h 파일 생성.   

<img width="731" alt="아이콘 코드" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/879b3d15-80c9-41f6-af4d-ac83a3a3a405">

<img width="933" alt="아이콘" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f3157df7-dd98-4ad0-a358-571a3b073086">

* 회로도.   

<img width="1385" alt="회로도1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/bc977a7a-ae38-4ae3-b259-4ea3967739aa">

* 실습 코드.    

<img width="636" alt="코드1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ee2b6595-c282-4344-bf29-0aca8e0c84d5">

<img width="767" alt="코드2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e1deeba2-eb9b-476c-bd37-2754366de8c8">

* 실습 결과.    

![결과1](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/73201dfb-bee3-4b53-aab4-e2d8b9bebe8e)

- - -
## OLED display 미세먼지 상태 표시 실습

* 실습 코드.   

<img width="952" alt="코드3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d638cb70-39ff-4329-8975-e5b05c8af0d9">

<img width="647" alt="코드4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/1a6622b1-5cea-4f1c-b7f3-d247dfa9a555">

<img width="740" alt="코드5" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/9a9a82de-ac5a-427c-b094-6cdeaf34a8ea">

<img width="677" alt="코드6" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/dd165d64-5b1c-4caf-8124-0b2580a017ec">

<img width="613" alt="코드7" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6afddb16-84bb-4b6e-8c6b-1012e5dd79b8">

<img width="495" alt="코드8" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/7ee96ea7-35ca-4fe2-8af3-2fc9991b64f8">

* 실습 결과.   

![결과2](https://github.com/changgyu-kimm/SmartDevice/assets/163235099/eef2180f-3dfb-47c8-bf18-6d5d6c8530c4)


