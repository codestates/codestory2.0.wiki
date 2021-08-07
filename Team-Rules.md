## Team Rule
---

<br/>

### 코드 작업 시간 9:00 ~ 18:00

- 이후 시간은 Optional
- 점심 : 12:00 ~ 13:00
- 저녁 : 퇴근 이후 1시간
- 코드리뷰와 master Merge 는 18: 00 상의 후 결정
- 회의는 기본적으로 모든 사람의 의견이 필요할때 요청할 수 있다.
- merge는 모든 팀원이 자리에 없다면 진행하지 않는다.

<br/>

### **PR 형식**

예시) <br />
```
#88 / [Client] / Edit readme (& 여러작업을 했을때)
```
- Client인지 Server인지 표기한다.
- 숫자는 Client와 Server를 통합한 숫자로 정한다.
- 숫자 뒤에는 어떤 작업을 했는지 동사로 명시하고 뒤에 대표적인 작업내용을 표기한다.
- 본문에 pr 에 담겨있는 상세한 변경사항을 기재한다.
- pr은 작업단위로 한다.
- 한번에 너무 많은 작업을 넣지않는다.
- 피치 못할 사정에는 & 뒤에 작업을 표기한다.

<br />

### Commit 규칙

예시) <br />
```
Add Login component 

로그인 컴포넌트 구성
CSS 구성
```

- 제목은 영어 본문은 한글
- 제목과 본문을 한 줄 띄워 분리하기
- 제목은 영문 기준 50자 이내로 
- 제목 첫글자를 대문자로
- 제목 끝에 `.` 금지
- 제목은 `명령조`로 동사로 적고 제목과 본문에 : 쓰지 않기 <br>
- 본문은 `어떻게`보다 `무엇을`, `왜`에 맞춰 작성하기 <br>

참고예시)
```
Fix authentication method

* CABVerification.java: 15번째 줄 인증 메소드의 인자를 현 정책에 맞게 고쳤다.
* JSONFormat.java: 이 커밋은 이 파일에 적절한 로깅 메소드를 추가한다.
* MainView.java: 약간의 리팩토링.
```

<br/>

### **Issue 형식**

- [title] / body
- Issue Card

```
### ISSUE
- Group:  클라이언트, 서버
- Type:  버그수정, 기능추가, 기능보완, 기능 삭제, 리팩토링
- Detail: 로그인 화면 구현

### TODO
1. [ ] Job1
2. [ ] Job2
3. [ ] Job3

### Estimated time
> Pick one
### `0.5h`
### `1h`
### `1.5h`
### `2h`
### `2.5h`
### `3h`
```

<br/>

### **branch 이름 형식 -**

ex) feat_login
- 브랜치 명은 snake_case 로 작성 
- feat을 앞에 뒤에는 구별하는 단어로 작성

<br/>

### **변수 이름 - camelCase**

- clientLogin

<br/>

### **CSS 변수규칙**
- background(모달일때) - container(display flex) - wrapper - box
- 자주 쓰는 설정들은 변수로 지정해서 사용
- button - btn
- 글자 - word
- image - img
- id는 사용하지 않고 classname 만 사용
- css 속성 배치<br>
  1  flex 관련, 위치<br>
  2  width, height 크기<br>
  3  border 관련<br>
  4  margin, padding<br>
  5  background-color<br>
  6  font<br>
  7  기타<br>

<br/>

### **파일 & 생성자 이름 - PascalCase**

Client
- ClientSide - 컴포넌트만 PascalCase
- 컴포넌트 제외는 camelCase

Server
- server-side - 폴더명과 파일명 모두 kebab-case


<br/>

### **node & npm 버전 통일 -**

- Node v15.14.0
- NPM v7.20.3 (최신버전)
```
nvm install-latest-npm
```

<br/>

### **lint -**

- recommended
```
{  
   "rules": {
      "semi": ["error", "always"],
      "quotes": ["error", "single"],
      "indent": ["error", 2],
      "react/prop-types": "off"
   }
}
```
props는 lint 관리하에 두지 않는다.

<br />

### **통일할 문법**

- 변수 할당 앞뒤에는 공백을 넣는다.
- 함수의 parameter가 여러 개일 때 콤마 뒤에 공백을 넣는다.
- 중괄호 안에는 양옆에 공백을 넣는다.
- 화살표 함수에서 parameter와 block 범위의 중괄호 {} 사이에 공백을 넣는다.
- if-else 문에서 else는 if 의 닫는 중괄호 라인에 적는다.
- try-catch 문에서 catch는 try 의 닫는 중괄호 다음 라인에 적는다.
- 컴포넌트 안의 함수는 되도록 실행 순서대로 위치한다.
- 공통으로 사용하는 중요도가 높은 state를 위에 위치한다.