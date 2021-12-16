# CSS

## 1. 일반규칙

### 1-1. CSS 클래스명 네이밍은 케밥 케이스를 사용하여 표시한다.

[control + shift + 방향키]로 단어 이동 시 스네이크 케이스의 언더바(\_), 혹은 카멜케이스는 특정 단어를 선택하기 어렵기 때문에 보다 나은 단어 범위 선택을 위하여 하이픈(-)을 사용한다.

### 1-2. 시작 이름은 소문자로 작성한다.

- 하이픈(-)은 소문자 조합 시에만 사용할 수 있다.

| 표 1-1 시작 이름 예 기본형 | 잘못된 예      | 올바른 예     |
| -------------------------- | -------------- | ------------- |
| main                       | Main-bnr       | main-bnr      |
| btn                        | \_btn-next     | btn-next      |
| section                    | section-list-1 | section-list1 |

### 1-3. 영문소문자, 숫자, 하이픈 조합

- 영문 소문자, 숫자, 하이픈(-)만 사용할 수 있다.
- 하이픈(-)은 단어와 단어를 조합할 때만 사용한다.
- 하이픈(-)이 포함된 약속어는 숫자, 영문 소문자와 조합하여 사용할 수 있다.

| 표 1-2 네이밍 조합 예 기본형 | 잘못된 예   | 올바른 예    |
| ---------------------------- | ----------- | ------------ |
| section                      | sectionList | section-list |

### 1-4. 약속어

#### A. 레이아웃 약속어(id)

    #wrap : 페이지 전체
    #header : 머리글
    #container : 본문
    #content : 주요 콘텐츠
    #footer : 바닥글

#### B. popup 약속어(id)

    #pop_wrap : 페이지 전체
    #pop_header : 머리글
    #pop_container : 본문
    #pop_content : 주요 콘텐츠
    #pop_footer : 바닥글

![레이아웃 약속어 예시](https://user-images.githubusercontent.com/72370405/146324033-87b8e9c6-58a8-4635-8fb3-7f12a762cd6d.jpg)

###### 이미지 1-1. A. 레이아웃 약속어 예시

#### C. 객체 약속어

    가능하면 축약하여 쓰되, 축약할 수 없는 것을 억지로 줄여 쓰지 않는다.

    gnb(global navigation bar) : 최상위 메뉴
    lnb(local navigation bar) : 메인 메뉴
    nav : 내비게이션 요소
    tbl : 테이블
    list : 리스트
    bnr : 배너
    txt : 텍스트
    cmt : 댓글
    cate : 카테고리
    comm : 공용
    fst/mid/lst : 순서
    tit : 타이틀
    desc : 설명
    top/mid/bot/left/right : 위치
    prev/next : 이전/다음

#### D. 이미지 약속어

    h_ : 제목
    p_ : 문장
    tab_ : 탭
    btn_ : 버튼
    bu_ : 불릿
    arr_ : 화살표
    ico_ : 아이콘
    line_ : 선
    bg_ : 배경
    img_ : 이미지
    _on/_off : 활성화/비활성화
    thumb : 썸네일

##### D-1. 형태*의미*상태 순서로 조합한다. ex)ico_tel_on.gif

##### D-2. 확장자와 관계 없이 순차적으로 적용한다.

| 잘못된 예                                      | 올바른 예                                      |
| ---------------------------------------------- | ---------------------------------------------- |
| bg_main1.png<br> bg_main1.gif<br> bg_main2.png | bg_main1.png<br> bg_main2.gif<br> bg_main3.png |

###### 표 1-3 이미지 약속어 순차 적용 예시

### 1-5. 레이아웃 디자인 속성을 수정하려면 class를 사용한다.

| 잘못된 예                  | 올바른 예                  |
| -------------------------- | -------------------------- |
| #container#container_type1 | #container.container-type1 |

###### 표 1-4 레이아웃 네이밍 예시

```html
<div id="wrap" class="”wrap_type”">
	<div id="header"></div>
	<!--<div id="container container_type1"> -->
	<div id="container" class="container_type1">
		<div id="content"></div>
	</div>
	<div id="footer"></div>
</div>
```

### 1-6. 타입 선택자 (Type Selector)

- 요소(태그)와 함께 ID, Class를 지정하여 스타일링 하지 않는다.
- 불필요한 부모, 조상 선택자의 사용을 피하는 것이 성능에 좋다.

```css
/* 올바르지 않은 예 : 꼭 필요한 경우가 아니라면 요소에 ID, Class를 지정하여 사용하지 않는다. */
ul#example {
	...;
}
div.error {
	...;
}

/* 올바른 예 */
#example {
	...;
}
.error {
	...;
}
```

### 1-7. 속성 축약

- 코드의 효율과 가독성을 높이기 위하여 속성은 가능한 최대한 축약하여 작성한다.

```css
/* 올바르지 않은 예 */
.sample {
	border-top: none;
	padding-top: 0;
	padding-right: 2em;
	padding-bottom: 2em;
	padding-left: 2em;
	background-image: url('background-image.jpg');
	background-repeat: no-repeat;
	background-position: left top;
}
/* 올바른 예 */
.sample {
	border-top: 0;
	padding: 0 2em 2em;
	background: url('background-image.jpg') no-repeat left top;
}
```

- 속성의 축약은 가능한 중복을 피하여 작성한다.

```css
/* 올바르지 않은 예 */
.sample {
	padding: 4em 5em 3em 5em;
	margin: 10px 20px 10px 20px;
}
/* 올바른 예 */
.sample {
	padding: 4em 5em 3em;
	margin: 10px 20px;
}
```

### 1-8. 단위 및 생략

- 필요한 경우가 아니라면 값이 0인 경우 단위를 생략한다.

```css
/*올바르지 않은 예*/
.sample {
	margin: 0px;
	padding: 0px;
}
/*올바른 예*/
.sample {
	margin: 0;
	padding: 0;
}
```

- -1과 1사이에 값에서는 0을 생략할 수 있다.

```css
.sample {
	/*font-size:0.8rem;*/
	font-size: 0.8em;
}
```

### 1-9 헥스(HEX)코드

- 가능하다면 3자리로 표기한다.

```css
.sample {
	/*올바르지 않은 예*/
	color: #11aa77;
	/*올바른 예*/
	color: #1a7;
}
```

### 1-10 벤더 프리픽스(Vendor Prefix)

    -webkit-  :  사파리, 크롬
    -moz-     :  파이어폭스
    -o-       :  오페라
    -ms-      :  익스플로러

- ** 속성이 오는 순서에 따라 순차적으로 적용되기 때문에 접두어가 붙은 속성은 먼저 작성하고 표준 속성은 가장 마지막에 작성한다. **
- 프리픽스는 -webkit-, -moz-, -ms- , -o- 순서로 작성한다

```css
.sample {
	/*올바르지 않은 예*/
	appearance: none;
	-webkit-appearance: none;
	-moz-appearance: none;
	/*올바른 예*/
	-webkit-appearance: none;
	-moz-appearance: none;
	appearance: none;
}
```

### 1-11. 종속확장, 독립확장(class)

- 기본형 : .borard-list
- 종속확장 : 기본형 class에 종속되어 몇가지 소소한 속성 변경을 부여할 때에 사용. 언더바(\_)로 연결.

```html
<ul class="”board-list”">
	<li></li>
	<li></li>
</ul>
<ul class="”board-list" board-list_v1”>
	<li></li>
	<li></li>
</ul>
<ul class="”board-list" board-list_v2”>
	<li></li>
	<li></li>
</ul>
```

```css
<style>
	.board_list li{font-size:12px;line-height:14px;font-weight:bold}
	.board_list_v1 li{color:#aa3;}
	.board_list_v2 li{color:#808080;}
</style>

```

- 독립확장 : 완전히 다른 타입 `.board-list2`

```html
<ul class="”board-list1”">
	<li>board-list1</li>
	<li>board-list1</li>
</ul>
<ul class="”board-list2”">
	<li>board-list2</li>
	<li>board-list2</li>
</ul>
```

![img_ex_f01](https://user-images.githubusercontent.com/72370405/143794450-8d0a302f-c390-4c98-b584-1f2d50f9851b.png)

###### 이미지 1-2. 독립화장 예시

## 2. 선언 규칙

### 2-1. 선언 순서

위치선정 > 윤곽 > 외곽 디테일링 > 채색 > 타이포그래피 순서로 컨텐츠의 외곽부터 안쪽으로 스타일링 하는 흐름으로 선언을 권장한다.

    선언 우선순위

     1.display - 노출여부, 표현방식
     2.position  - 위치,좌표
     3.width/height
     4.padding,margin
     5.border
     6.background
     7.font - 텍스트 표현방식
     8.animation - 가장 마지막
     9. 기타 속성

### 2-2. 선언 블록 분리

- 선택자가 여럿일 경우 각 선택자 간 줄바꿈 하여 구분한다.

```css
/*올바르지 않은 예*/
.sample,
.sample2,
.sample {
	...;
}
/*올바른 예*/
.sample,
.sample2,
.sample3 {
	...;
}
```

### 2-3. 선언 분리

- 속성 선언이 끝나면 새로운 속성을 선언하기 전 줄바꿈 처리한다.

```css
.sample {
	background-color: #222;
	font-size: 15px;
	color: #333;
}
```

### 2-4. 들여쓰기

- 들여쓰기는 탭을 사용한다.
- 공백 문자와 탭 문자를 혼용하여 사용하지 않는다.
- 기본 탭 한 개에 해당하는 공백 수는 4로 설정한다.

### 2-5. 블록 내부 들여쓰기

- 모든 블록 내부에서는 들여쓰기 한다.

```css
.sample {
	background-color: #000;
	border: 1px solid #eee;
}
@media screen {
	.sample {
		background-color: #222;
		border: 1px solid #444;
	}
}
```

### 2-6. 선언 종료

- 마지막 속성에는 세미콜론을 제외해도 무방하지만, 일관성과 확장성을 위하여 모든 선언 종료시에는 세미콜론을 붙인다.

```css
/* 올바르지 않은 예 */
.sample {
	background-color: #000;
	border: 1px solid #eee;
}

/* 올바른 예 */
.sample {
	background-color: #000;
	border: 1px solid #eee;
}
```

## 3. 파일 및 폴더 네이밍 규칙

### 3-1. 파일 및 폴더 네이밍 규칙

| 분류   | 예제                | 설명                                                                                          |
| ------ | ------------------- | --------------------------------------------------------------------------------------------- |
| HTML   | qna.html            | '서비스 영문이름.html'                                                                        |
|        | pop\_.html          | 팝업 파일 사용                                                                                |
| CSS    | qna.css             | '서비스 영문이름.css'                                                                         |
| Folder | img, css, js        | image , css, javascript 폴더 사용                                                             |
|        | 프로젝트폴더\메뉴명 | HTML파일의 폴더 분류가 필요한 경우 사용.<br> CSS폴더 경로도 HTML폴더 경로와 동일하게 사용한다 |

###### 표 3-1 파일 및 폴더 네이밍 규칙 예시

## 4. 기타 규칙

### 4-1. 주석 규칙

- 섹션과 섹션 사이는 주석과 줄바꿈으로 그룹화한다.
- 주석에는 섹션 명을 적는다.

```css
/* Header */

.header {
	...;
}

/* Footer */

.footer {
	...;
}
```

### 4-2. 수정 및 작성

- 기존 코드와의 일관성을 유지한다.

---

##### Copyright 2021. STARLABS Co. all rights reserved.

##### 이 문서는 정보 제공의 목적으로만 제공됩니다.
