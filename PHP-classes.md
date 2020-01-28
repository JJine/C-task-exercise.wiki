<br>

목차
--- 
[1. PHP 함수](#PHP-함수) <br>
[2. 정규표현식](#정규표현식) <br>
[3. 정리](#정리) <br>
[4. 기타](#기타) <br>
[5. 파일 구성](#파일-구성) <br>
<br>

# PHP 함수
* **isset()** : 배열이 있는지 없는지 여부를 확인함.
* **use** : 해당 클래스를 이 파일에 사용하겠다고 선언 
* **sql_autoload_register("")** : 실행된 이후 클래스를 호출할 때 실행되는 함수, 문자열로 들어가기 때문에 "" 큰 따음표가 존재하지 않는다면 에러남.
* **namespace** : 파일 경로를 호출하기 위해서 사용
* **extract()** : 배열의 키값을 변수로 선언
* **getFullYear()** : ~년을 가져옴
* **getfullMonth()** : ~달을 가져옴
* **getFullDay()** : ~요일을 가져옴
* **getFullDate()** : ~일을 가져옴
* **unset()** : 이전 함수들을 지워버림
* **fetch()** : 한줄 결과값 가져옴
* **hash()** : 복구가 불가능한 의미를 지님
* **mb_strlen()** : 문자열의 길이를 구함
* **preg_match()** : 정규표현식 때 사용
* **strtolower** : 강제로 소문자로 변환
* **define()** : 괄호 안에 순서대로 상수, 이름, 값(내용) 넣을 수 있는 상수 선언 함수
* **explode()** : 문자열을 분할
* **prepare()** : 실행할 SQL문을 준비하는 데 사용
* **strtotime()** : 문자열을 지연시켜준다. 예를 들어 strtotime("2020-01-17 2:57:14") +10 => 10초 뒤에 된다.
* **date()** : data()안에 **Y** : year, **m** : month, **d** : date, **i** : minute가 들어있다.
* **json_encode()** : 말그대로 json으로 인코딩을 하는 것
* **count()** : 배열의 길이를 재는 것 
* **in_array()** : 배열의 요소를 찾아주는 것 (찾을 값, 배열 이름, [엄격한 검사인가? default : false])  
 

<br>

# 정규표현식
* **.** : 모든 문자 (줄바꿈\n 제외)
* **^** : 문자의 시작
* **$** : 문자의 끝
* **?** : 0~1번만 반복
* *　: 0번 이상 반복
* **()** 시작과 끝 의미  
* **{}** : 반복되는 횟수 지정 ex) <b>[]{2,4}</b> : 2~4번 반복, <b>[]{2,}</b> : 2번 이상 무한 반복
* \ : 특수문자 무시  
<br>

# 정리
* <b>클래스</b>는 기본적으로 멤버변수와 매서드로 이루어져있다.
        <br>멤버변수 : 해당 클래스의 속성 (ex. 학생 이름, 나이, 성별 등 가지고 있는 값들을 의미함)
        <br>매서드 : 해당 클래스의 기능 (ex. 걷기, 먹기, 자기)
        <br>멤버변수 선언 순서 : 접근제어자 _ 변수이름;

* include는 실행 중에 에러가 나도 중단하지 않지만, require는 실행 중에 에러가 난다면 중단하는 차이점이 있다.
* mvc <b>M</b>은 Model, <b>V</b>는 View, <b>C</b>는 Control 
        <br>이들의 관계는 사용자의 요청을 불러와서 (REQURIRE) Control가 사용자의 요청에서 DB (= Model) 가 필요한다면 그것을 가져오고 View에서 보여준다.
  
<br>

# 기타
* **\PDO::ATTR_DEFAULT_FETCH_MODE => \PDO::FETCH_OBJ** // 객체를 가져옴 
* **.c-day{$}*30*** //div를 지닌 class = "c-day"가 1부터 30까지 생성된다.
* **[]** // 자바스크립트에서는 [] = new Array 였지만, PHP에서는 array()라는 것을 사용한다.
* **(string)(number)(object)(array)** // 형을 강제로 변형시킨다. 예로 object는 데이터 타입이다. 
* **PHP는 "." 점이라는 개념이 없다.**
* **location** : 브라우저 객체
* 이중 밑줄(__)은 **매직 메소드**라고 부르며, 대표적인 예는 __construct()가 있다. construct는 자바스크립트에서도 클래스 생성자 역할을 맡고 있으며 PHP에서도 마찬가지다. 
<br>

# 파일 구성 
### 📁 htdocs
  #### 📁 public
    📄 css
    📄 js
    📄 image
    ⚙ .htaccess
    📄 index
.htaccess는 URL 때문에 생성하였다. 
  #### 📁 src
    📁 App
      📄 DB
      📄 Router
    📁 controller
      📄 MainController
      📄 MovieController
      📄 ScheduleController
      📄 UserController
    📁 view
      📄 entry
      📄 footer
      📄 header
      📄 index
      📄 join
      📄 login
      📄 parti
      📄 schedule
      📄 search
src는 서버 파일이며, App 안에 있는 Routor가 파일 경로를 읽어서 해석한다. 
 #### 📄 autoload
 #### 📄 helper
모든 함수를 집어넣은 곳이 helper 공간이다. 각종 편의 함수들의 집합이다.
 #### 📄 web
사용할 페이지들의 집합(화면상 보여지는 웹 페이지)이며, Router랑 Controller 연결하는 역할이다. 
