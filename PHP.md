목차
--- 
[1. PHP 함수](#PHP-함수-매서드) <br>
[2. 정규표현식](#정규표현식) <br>
[3. 정리](#정리) <br>
[4. 기타](#기타) <br>
[5. 파일 구성](#파일-구성) <br>
<br>

# PHP 함수와 매서드 
* **isset()** : 배열이 있는지 없는지 여부를 확인함.
* **use** : 해당 클래스를 이 파일에 사용하겠다고 선언 
* **spl_autoload_register("")** : 실행된 이후 클래스를 호출할 때 실행되는 함수, 문자열로 들어가기 때문에 "" 큰 따음표가 존재하지 않는다면 에러남.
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
* **prepare()** : 실행할 SQL문을 준비하는데 사용
* **strtotime()** : 문자열을 지연시켜준다. 예를 들어 strtotime("2020-01-17 2:57:14") +10 => 10초 뒤에 된다.
* **date()** : data()안에 **Y** : year, **m** : month, **d** : date, **i** : minute가 들어있다.
* **json_encode()** : 말그대로 json으로 인코딩을 하는 것
* **count()** : 배열의 길이를 재는 것 
* **in_array()** : 배열의 요소를 찾아주는 것 ``(찾을 값, 배열 이름, [엄격한 검사인가? default : false]) `` 
* **static** :  변수로 할당시킨다.
* **parent** : 부모 메소드를 호출하기 위해 쓰인다.
* **session_start()** : GET 또는 POST 요청 통해 혹은 쿠키를 통해 전달되어 세션을 생성하거나 현재 세션을 다시 시작할 수 있다.
* **include(), require() : 함수가 실행할 때마다 파일의 위치를 지정한다. 
* **dirname()** : 부모 디렉토리를 가져온다. 
* **exeute()** : 준비된 문(prepare statement)을 실행하는 역할을 한다.
* **filemtime()** : 파일 내용의 마지막 수정 시간을 가져온다.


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
        <br>멤버변수 : 해당 클래스의 속성 ``(ex. 학생 이름, 나이, 성별 등 가지고 있는 값들을 의미함)``
        <br>매서드 : 해당 클래스의 기능 ``(ex. 걷기, 먹기, 자기)``
        <br>멤버변수 선언 순서 : 접근제어자 _ 변수이름;
        <br>매서드 선언 순서 :  접근제어자 _function_ 매서드 이름(파라메터) [:리턴타입]

* <b>include</b>는 실행 중에 에러가 나도 중단하지 않지만, <b>require</b>는 실행 중에 에러가 난다면 중단하는 차이점이 있다.
* mvc <b>M</b>은 Model, <b>V</b>는 View, <b>C</b>는 Control 
        <br>이들의 관계는 사용자의 요청을 불러와서 (REQUIRE) Control가 사용자의 요청에서 DB (= Model) 가 필요한다면 그것을 가져오고 View에서 보여준다. 
* 자바스크립트에서는 typeof랑 object는 같은 개념이며 참조하고 있다. php에서는 typeof는 gettype이다. c언어에서 heap에서는 동적할당, 참조기반으로 하고 있다. 마찬가지로 object도 참조기반으로 만들어졌다.
* 인스턴스와 클래스의 차이점은 인스턴스는 값을 넣을 수 있는데, 클래스는 <b>static</b>을 이용하여 값을 만들어내야한다. 
* <b>autoload</b>의 파일 역할은 만약 없는 클래스를 입력했을 때 그것을 저장해주는 역할을 하는 것이다.
* include(require)와 include_once(require_once)의 차이점은 말 그대로 여러 번 포함할 수 있느냐 혹은 한 번만 포함할 수 있냐에 차이다. 하지만 지정하는 파일이 없을 경우 include는 치명적인 오류를 발생시키며 실행을 중단시킨다. include_once는 경고만 표시한다.
<br>

# 기타
* **PDO**는 PHP Data Object의 약자다.
* **\PDO::ATTR_DEFAULT_FETCH_MODE => \PDO::FETCH_OBJ** // 객체를 가져온다. 
* **\PDO::ATTR_ERRMODE //PDO 객체가 에러를 처리하는 방식이다.
* **.c-day{$}*30*** //div를 지닌 class = "c-day"가 1부터 30까지 생성된다.
* **[]** // 자바스크립트에서는 [] = new Array 였지만, PHP에서는 array()라는 것을 사용한다.
* **(string)(number)(object)(array)** // 형을 강제로 변형시킨다. 예로 object는 데이터 타입이다. 
* **PHP는 "." 점이라는 개념이 없다.** 왜냐하면 PHP는 c언어 기반으로 다져진 언어이기 때문이다.
* **location** : 브라우저 객체
* 이중 밑줄(__)은 **매직 메소드**라고 부르며, 대표적인 예는 __construct()가 있다. construct는 자바스크립트에서도 클래스 생성자 역할을 맡고 있으며 PHP에서도 마찬가지다. 
* **pre** 태그는  예쁘게 보여주며, 엔터 및 들여쓰기가 먹힌다.
* <b>public, private, protected, default</b>가 있는데 대부분 앞에 있는 2개를 쓰며 <b>public</b>는 외부적으로 사용이 가능하고 <b>private</b>는 내부적으로 사용이 가능한데, 1인 개발자라면 public만 사용한다면 문제가 없겠지만은 여럿이 사용할 경우에는 private를 사용하여 문제가 터졌을 때 내부가 전체적으로 터지지않게 방지를 위해 쓰인다.
* <b>echo</b>은 배열 읽을 수 없다.
* **__DIR__** 현재 이 파일 경로를 의미한다.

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
<br>
<pre><code>{RewriteEngine On
RewriteCond ${REQUEST_FILENAME} !-d
RewriteCond ${REQUEST_FILENAME} !-f
RewriteRule ^ index.php/$1 [QSA,L]}</code></pre>
한 글자라도 틀리면 URL에 대한 정보를 가져올 수가 없다.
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
src는 서버 파일이며, App 안에 있는 Router가 파일 경로를 읽어서 해석한다. 
 #### 📄 autoload
 #### 📄 helper
모든 함수를 집어넣은 곳이 helper 공간이다. 각종 편의 함수들의 집합이다.
 #### 📄 web
사용할 페이지들의 집합(화면상 보여지는 웹 페이지)이며, Router랑 Controller 연결하는 역할이다. 
