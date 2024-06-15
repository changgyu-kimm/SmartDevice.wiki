# 목차 
* OAuth
* Rest API
* 카카오톡 개발자 사이트 설정
* 토양 센서 값을 카카오톡으로 전송
- - -
## OAuth    
> OAuth(오픈 인증)는 사용자의 비밀번호를 노출하지 않고 제3자 애플리케이션이 사용자 데이터를 제한된 범위 내에서 접근할 수 있도록 허용하는 데 사용되는 개방형 표준.     
주로 웹사이트나 애플리케이션이 다른 서비스의 사용자 데이터에 접근할 수 있도록 권한을 부여하는 방식으로 사용.   

> 주요개념.   
리소스 소유자: 데이터의 소유자로서 접근 권한을 부여하는 사용자.    
클라이언트: 사용자의 데이터에 접근하기 위해 권한을 요청하는 애플리케이션.    
리소스 서버: 사용자의 데이터를 호스팅하는 서버.    
인증 서버: 사용자를 인증하고 접근 토큰을 발급하는 서버.     

> 작동방식.   
권한 요청: 클라이언트가 리소스 소유자에게 접근 권한을 요청.    
권한 부여: 리소스 소유자가 클라이언트의 접근 요청을 승인.    
토큰 발급: 인가 서버가 클라이언트에게 접근 토큰을 발급.     
토큰 사용: 클라이언트는 발급받은 접근 토큰을 사용해 리소스 서버에 접근하여 데이터를 요청.    

## Rest API

> REST API(Representational State Transfer API)는 웹 서비스의 설계를 위한 아키텍처 스타일.     
REST는 네트워크 상에서 자원을 정의하고 자원에 대한 상태를 주고받는 방식을 정의.    
REST API는 이러한 REST 원칙을 따르는 애플리케이션 프로그래밍 인터페이스를 의미.    

> 주요개념.   
자원 (Resource): URI(Uniform Resource Identifier)로 식별되는 데이터.     
예를 들어, 사용자 정보, 상품 목록 등이 자원에 해당.    

> 메서드 (Method): 자원에 대한 작업을 정의하는 HTTP 메서드.    
GET: 자원의 표현을 요청.    
POST: 서버에 자원을 새로 생성하도록 요청.    
PUT: 자원을 업데이트.    
DELETE: 자원을 삭제.    
상태 표현 (Representation): 자원의 현재 상태를 표현한 것. 보통 JSON이나 XML 형식으로 표현.    
엔드포인트 (Endpoint): API가 제공하는 자원에 접근할 수 있는 URL.    

REST의 원칙.        
* 클라이언트-서버구조:     
    * 클라이언트와 서버는 서로 독립적으로 작동.    
* 무상태 (Stateless):     
    * 각 요청은 독립적이며, 요청 간에 상태를 저장하지 않음.    
     즉, 서버는 요청을 보낸 클라이언트의 이전 요청을 기억하지 않음.        
* 캐시 처리 가능 (Cacheable): 
    * 응답 데이터는 캐시될 수 있어야 하며, 이는 클라이언트. 성능을 향상.    
* 계층화 시스템 (Layered System): 
    * 클라이언트는 중간 서버를 통해서도 요청을 보낼 수 있으며,     
      중간 서버는 보안, 로드 밸런싱 등을 담당할 수 있음.    
인터페이스 일관성 (Uniform Interface): 
    * 특정한 규칙에 따라 일관된 인터페이스를 제공. 이는 시스템 전체의 단순성을 높임.   
- - -
## 카카오톡 개발자 사이트 설정. 
1. [카카오톡 개발자 사이트](https://developers.kakao.com/) 가입.   

<img width="1032" alt="1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/16cb548e-5b86-4ba6-924b-11c2b20d69dc">
 
2. 애플리케이션 추가.   

<img width="1000" alt="2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/824ec23b-3515-484f-b817-eb1ae37a0d64">

<img width="655" alt="3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c6d623a7-10fd-4859-90b8-e5bfa59ea39d">

3. 정보 설정.   

* REST API 키 복사.   

<img width="1282" alt="4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c8b4009d-81e5-40b5-9a1c-4f6cf70b106c">

* 플랫폼 -> web 플랫폼 등록.   

<img width="845" alt="5" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/5ac31c31-8c5c-4dbb-924e-1c5265dd557d">

* 사이트 도메인 -> http://localhost 입력.   

<img width="667" alt="6" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f9f7dbfe-a5d6-4e73-83a5-369399c9a928">

* 카카오 로그인 -> 활성화     

<img width="1261" alt="7" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/93113077-6422-4e1c-a804-4b35b5da11a2">

<img width="661" alt="8" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6b1d8121-e1f9-4a1e-84aa-267190b96cd1">

* Redirect URL 입력.    

<img width="914" alt="9" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c75ca8dc-cc1f-41e3-bd1d-8a53871dbf54"> 

* "https://example.com/oauth" 입력.    

<img width="667" alt="10" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f6c45ce8-c22a-4dc5-b856-eb387ad8bf54">

* 동의항목 -> 메세지 전송 -> 선택동의    

<img width="1262" alt="11" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/e04b15a4-7905-4560-bed4-439ebf65aaa8">

<img width="668" alt="12" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/c7daba3e-ba22-4161-b509-277022197533">

4. Access 토근 발급.   

` https://kauth.kakao.com/oauth/authorize?client_id=[REST_API_KEY]&redirect_uri= [REDIRECT_URI]&response_type=code`

* 대괄호 안의 부분은 자신의 코드로 수정. 
  
<img width="612" alt="13" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/4c78321c-930a-41f1-a5cb-8646b4eb0204">

* code = 이후 부분 복사. 

<img width="697" alt="14" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/6a0baf4d-47fe-43e1-a5a5-06ac18cce02e">

* 파이썬 파일로 access_token / refresh_token 확인하기

<img width="737" alt="스크린샷 2024-06-15 오후 8 08 58" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/d6303638-201f-4329-9190-bd668203e267">

<img width="1102" alt="15" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/fdf97480-c0d9-4a54-bac5-f6bc42cf5dfe">

## 토양 센서 값을 카카오톡으로 전송

* 회로도.   

<img width="1303" alt="회로도" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ed71ccaf-a5a3-41de-8fd9-b0ddaa269d6b">

* 실습 전 라이브러리 설치.   

<img width="207" alt="16" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/5b846a62-018b-4bf9-ae2c-dab93e2106e9">

* 실습 코드.   

<img width="738" alt="코드1" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/cb7b5480-a1a1-43cf-b25f-da94692554fb">

<img width="750" alt="코드2" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/ebebe317-3ace-4c53-a931-af5d856d1296">

<img width="678" alt="코드3" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f35c6b35-7474-405e-ba18-9abb6f7523be">

<img width="845" alt="코드4" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/3f91ce23-f3fa-4170-91c6-59c1ecd24fe9">


* 실습 결과.   

<img width="374" alt="결과" src="https://github.com/changgyu-kimm/SmartDevice/assets/163235099/f55c099e-e46a-4dec-8ffd-899ead94bb80">

> 토양에 직접 설치를 못해 결과가 0 으로 출력 됨. 
  차후 업데이트 예정.



