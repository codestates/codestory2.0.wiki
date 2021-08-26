# 어떤 일을 하였나요?

토글을 클릭해주세요!

>
<details>
<summary>강래준 Position : Back-end</summary>
<div markdown="1">

- [ruleBased848](https://github.com/ruleBased848/)
- Position: Back-End
- Stack: HTML, CSS, JavaScript, Next.js, sequelize, mysql
- Contributions
  * 서버 배포 자동화
  * EC2 instance 생성
  * 로드 밸런서에 EC2 연결
  * 코드빌드와 코드 파이프라인을 이용한 서버 배포 자동화

- api 구현 (아래의 api는 김정빈님과 함께 기여하였음.)
  * signin api
  * follow api
  * userinfo api
  * answer api
  * unregister api
  * unfollow api
  * following_list api
  * ranking api
  * word api
 - 게임 CLI 구성
</div>
</details>

<br>

<details>
<summary>김정빈 Position : Back-end</summary>
<div markdown="1">

- [candyroom136](https://github.com/Candyroom136/)<br>
- Position: Back-End
- Stack: node.js, aws-amplify, sequelize, next.js, mysql, javascript, multer, aws-sdk
- Contributions
  * 배포
  * linux game 기능보완
  	- js를 이용하여 linux 명령어 중 sudo, sudo rm, ls, ls -a, cp, mv, clear, tocuh, pwd 기능 구현
  	- js를 이용하여 linux 게임 창 크기에 따른 게임 내부 반응형 구현
  	- js를 이용하여 linux 게임 Checklist 구성 및 답안 체크 로직 구성
  	- js를 이용하여 linux 게임 커맨드 창에 깜빡이는 커서 추가
  	- linux게임에서 playagain버튼 누를시 js파일이 재실행 되도록 useEffect를 사용
  * multer, aws-sdk를 이용한 유저 이미지 s3 업로드 기능 구성(codestory1.0과 같음)
  * crypto와 sha512를 이용한 유저 비밀번호 암호화 기능 구성
  * sequelize를 이용하여 rds 데이터베이스 연결
  * aws-amplify, amplify-cli를 이용한 next.js 배포
  	- amplify-cli configure
  	- aws-amplify사이트에서 배포환경설정 (환경변수 및 amplify-cli, next.js 버전설정)
  	- 웹사이트 도메인 설정
  	- 
  * 게임파일을 getStaticProps와 fs를 이용해 build과정에서 정적파일에 삽입하도록 하여 속도 향상
  * jsonWebToken과 google oauth를 이용하여 JWT TOEKN, OAUTH함수 기능 구성(codestory1.0과 같음)
  	- jwt생성함수, jwt를 클라이언트에 보내는 함수, jwt가 유효한지 검사하는 함수 구성
  	- google인증기관에서 accessToken을 받아오는 함수, googleToken을 이용하여 사용자정보를 받아오는 함수 구성
  * 유저 정보 업데이트 api(user/patch, imageupload/patch) 구성 및 리팩토링(codestory1.0에서 기능보완)
  	- user/patch에서 나의 한마디와 점수 업데이트를 동시에 하도록 구성
  	- imageupload api리팩토링
  * 랭킹 리스트 제공기능 api(ranking/get) 기능 보완
  	- 랭킹리스트를 로그인하지 않아도 볼 수 있도록 기능 보완
  * oauth사용자가 다음 기능 사용시 api반응 구성
  	- 팔로우 기능 (팔로우하지 못하도록 구성)
  	- 팔로잉리스트 제공 기능 (dummy 팔로잉리스트를 받도록 구성)
  	- 유저정보 제공 기능 (google사용자 정보를 받도록 구성)
  	- 프로필 사진 업데이트 기능 (사진 정보를 바꿀시 dummy 사진 정보를 받도록 구성)

</div>
</details>


>
<br>

<details>
<summary>이서용 Position : Front-end</summary>
<div markdown="1">

- [seoyong-lee](https://github.com/seoyong-lee)<br>
- Position: Front-End
- Stack: React, Scss, GSAP, CSS Modules, Google Analytics
- Contributions
  * React State와 Props를 이용한 페이지 이동 구현
  * flexbox를 이용한 CSS 레이아웃 구성
  * Scss를 이용한 반응형 레이아웃 구성
  * GSAP을 이용한 랜딩페이지 페이드 인/아웃 효과 구현
  * 네비게이션(drawer menu) 애니메이션 효과 구현
  * NProgress를 이용한 로딩 인디케이터 구현
  * Swiper를 이용한 슬라이더 랜딩페이지 구현
  * React Transition Group을 이용한 페이지 이동 효과 구현
  * favicon 및 로그인 슬라이더 등 관련 이미지 제작
  * Google Analytics를 이용한 이벤트 추적 설정 및 사용자 분석
</div>
</details>

>
<br>
<details>
<summary>조경일 Position : Front-end</summary>
<div markdown="1">

- [satoshi25](https://github.com/satoshi25)<br>
- Position: Front-End
- Stack: React, SCSS, HTML, JavaScript, Swiper
- Contributions
  * 네비게이션 메뉴 외형과, CSS 구성
  * Footer 외형과 CSS 구성
  * HTML의 canvas 엘리먼트 안의 Linux Game을 DOM API를 이용해서 CSS 구성
  * Scss 를 이용해 LinuxGame 의 CheckList CSS와 반응형 구성
  * 게임에 있는 Play Tips 외형과 이벤트를 구성하 
  * Play Tips 안에 Swiper를 이용해서 여러 Tips를 볼 수있게 구성
  * Scss를 이용해 LinuxGame의 반응형 구성
  * React Hooks의 useEffect를 이용해 
    Login, Mypage, Ranking 정보를 axios로 서버에 연결
  * 게임 완료 페이지 외형, CSS 구성과 클릭 이벤트 로직 구성

</div>
</details>