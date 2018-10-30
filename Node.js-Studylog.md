#### 2018-09-24
Node.js 시작<br>
백엔드 관리를 위해 공부하기 시작했음<br>

기존의 서버는 Apache PHP MySQL 로 구축했으나 내가 만드려는 서비스와 적합하지 않아서<br>
백엔드를 Node.js와 MySQL로 재구성하려고 공부하기 시작<br>
안드로이드 스튜디오에서 Socket.io를 사용하기에 Node.js가 적절하고 <br>
프로토타입 테스트 이후 런칭을 한다면 백엔드에 Node.js를 사용하는 것이 적합하다고 판단하였기 때문<br>

#### 2018-10-25
2회독 시작<br>

Chap03. 노드 기능 알아보기

JavaScript의 내용을 보지 않고 Node.js 를 공부했더니 이해가 되지 않는 부분들이 많이 있었다.<br>
2018-10-24부터 JavaScript를 보기 시작했고, 어느 정도 궁금했던 부분들이 풀리기 시작하여 JavaScript 습득한 내용들과 Node.js 내용들을 연결시키기 위해 다시 보기 시작함.<br>

#### 2018-10-29

Chap04. http 모듈로 웹 서버 만들기

복습하는 중,
JS chap16. Http 제어와 연결되는 내용이라 JS chap16을 먼저 보고 보았다.

#### 2018-10-30
Chap05. 패키지 매니저<br>
Chap06. 익스프레스 웹 서버 만들기<br>
Chap07. MySql<br>

오늘의 목표 분량 달성.<br>
11월은 두가지 앱을 동시에 만들어야 한다. 내가 개발하는 서비스와 CEOS 팀 프로젝트.<br>
익스프레스 웹 서버의 구조는 코드에 주석으로 정리를 해 두었다. (readme.md 참고 [링크](https://github.com/MrKwon/node.js/tree/master/express-generator))<br>
두가지 앱 모두 Front와 Back, 서버까지 사용하는데 그거 만드는데 수월하고 싶어서 복습을 계속 해나가고 있다.<br>
슬슬 GitHub에 뭔가 쌓여가고 있고, 나름대로의 프로젝트 진행도 하고 있어서 뿌듯하다.<br>
예전에 GitHub을 그냥 뭐지?하는 탐험용으로 사용했을 땐 노잼이었지만, 나름대로 GitHub Desktop으로 얼추 사용법도 터득하고,<br>
뭔가 채워갈 내용이 생기니까 재미가 있다.<br>
<br>
CEOS의 팀 프로젝트인 '띱 서비스'도 기획자 2명, 디자이너 1명 과 함께 GitHub에서 협업할 계획(물론 아직 나만의 계획임)이다.<br>
코드는 내가 다 짜야하겠지만 명색이 IT 창업 동아리인데 기획자, 디자이너도 GitHub을 사용해 본다는 것이 얼마나 가치있는 일이겠는가! <br>

#### 2018-10-31 00:12
sequelize module을 사용하는데 ubuntu 환경에서 책보면서 코드 타이핑해서 했을 때는 잘 되던게<br>
지금 window에서 복습하면서 새로 코드를 타이핑해서 하고 있는데,<br>
config.json 을 sequelize 모듈이 읽어오는데 계속 문제가 생기는 것 같다.<br>
<br>
처음엔, password property가 없다는 SequelizeConnectionError가 나오길래 로컬서버니까<br>
그냥 mysql의 root 비밀번호를 null 로 없애버렸더니 <br>
이제는 
```
Unhandled rejection SequelizeConnectionError: Unknown database 'database_production'
```
라는 에러가 뜨기 시작했다.<br>
이건 추측하건데 config.json 을 불러오는데 문제가 생긴거라고 밖에 안보이는데,,,,<br>
방금 생각난 것데 package.json 의 dependencies를 책과 일치시켜서 한번 시도해 봐야겠다.<br>
