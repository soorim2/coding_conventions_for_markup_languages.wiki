# CSS    

## 1. 일반규칙    

### A. CSS 클래스명 네이밍은 케밥 케이스를 사용하여 표시한다.
[control + shift + 방향키]로 단어 이동 시 스네이크 케이스의 언더바(_), 혹은 카멜케이스는 특정 단어를 선택하기 어렵기 때문에 보다 나은 단어 범위 선택을 위하여 하이픈(-)을 사용한다. 

### B. 시작 이름은 소문자로 작성한다.
* 하이픈(-)은 소문자 조합 시에만 사용할 수 있다.  

|표 1-1 시작 이름 예 기본형|잘못된 예|올바른 예|
|---|---|---|
|main|Main-bnr|main-bnr|
|btn|_btn-next|btn-next|
|section|section-list-1|section-list1|  


### C. 영문소문자, 숫자, 하이픈 조합
* 영문 소문자, 숫자, 하이픈(-)만 사용할 수 있다. 
*  하이픈(-)은 단어와 단어를 조합할 때만 사용한다. 
*  하이픈(-)이 포함된 약속어는 숫자, 영문 소문자와 조합하여 사용할 수 있다.     

|표 1-2 네이밍 조합 예 기본형|잘못된 예|올바른 예|
|---|---|---|
|section|sectionList|section-list|


### D. 약속어  
#### D.1. 레이아웃 약속어(id)
    #wrap : 페이지 전체  
    #header : 머리글  
    #container : 본문  
    #content : 주요 콘텐츠  
    #footer : 바닥글  
#### D.2. popup 약속어(id) 
    #pop_wrap : 페이지 전체  
    #pop_header : 머리글
    #pop_container : 본문 
    #pop_content : 주요 콘텐츠  
    #pop_footer : 바닥글  
![ex_img](./img/img_ex01.png)
###### 이미지 1-1. a.1, a.2 레이아웃 약속어 예시 (출처: NHN Coding Convention for Markup Languages (HTML/CSS))  
#### D.3. 객체 약속어
    gnb(global navigation bar) : 최상위 메뉴 
    lnb(local navigation bar) : 메인 메뉴
    snb(sub navigation bar) : 서브 메뉴 
    nav : 내비게이션 요소
    path : 현재 페이지 경로
    _area : 그룹지을 때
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
#### D.4. 이미지 약속어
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

##### D.4-1. 형태_의미_상태 순서로 조합한다. ex)ico_tel_on.gif  
##### D.4-2. 확장자와 관계 없이 순차적으로 적용한다.  
###### 표 1-3 이미지 약속어 순차 적용 예시
|잘못된 예|올바른 예|
|---|---|
|bg_main1.png<br>  bg_main1.gif<br>  bg_main2.png|bg_main1.png<br>  bg_main2.gif<br>  bg_main3.png|  

    

### E. 레이아웃 디자인 속성을 수정하려면 class를 사용한다.   
###### 표 1-4 레이아웃 네이밍 예시
|잘못된 예|올바른 예|
|---|---|
|#container#container_type1|#container.container-type1|  

```html
<div id="wrap" class=”wrap_type”> 
	<div id="header"></div> 
	<!--<div id="container container_type1"> -->
	<div id="container" class="container_type1"> 
		<div id="content"></div>
	</div> 
	<div id="footer"></div> 
</div>
```

### F. 종속확장, 독립확장(class)  
* 기본형 : .borard-list  
* 종속확장 : 기본형 class에 종속되어 몇가지 소소한 속성 변경을 부여할 때에 사용. 언더바(_)로 연결.   
```html
<ul class=”board-list”> 
	<li></li>
	<li></li> 
</ul>
	<ul class=”board-list board-list_v1”> 
	<li></li>
	<li></li> 
</ul>
<ul class=”board-list board-list_v2”> 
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

* 독립확장 : 완전 다른 타입 `.board-list2`  
```html
<ul class=”board-list1”> 
	<li>board-list1</li>
	<li>board-list1</li> 
</ul>
<ul class=”board-list2”> 
	<li>board-list2</li>
	<li>board-list2</li> 
</ul>
```

![ex_img](./img/img_ex_f01.png)
###### 이미지 1-2. 독립화장 예시 





