## 스크립트 공통추가부분
* `script.add.css / vender.js / common.ui.js / ui.js` 를 html상단에 외부로드 해주세요

 ``````
 <link rel="stylesheet" href="../../common/css/script.add.css"/>
 <script src="../../common/js/vender.js"></script>
 <script src="../../common/js/common.ui.js"></script>
 <script src="../../common/js/ui.js"></script> <!--추후에 삭제될 스크립트-->
 ``````

## Category
1. [Layer Pop-up](#layer-pop-up)
2. [Window pop-up](#window-pop-up)
3. [Document.cookie](#documentcookie)
4. [Toggle](#toggle)
5. [Tab](#tab)
6. [Calendar](#calendar)


## Layer Pop-up
_**Notice!! 해당 레이어 팝업은 종합편에서 모두 볼수 있으며, 작업시 간소하게 보시기 편하게 나눠진것입니다.**_

* sample page 종합편 (정확한 이슈 체크를 위해 모바일 버전으로 확인바람) :  [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script.html)

   1. 샘플 기본형 : [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample1.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample1.html)

   2. 모바일 스크롤 : [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample2.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample2.html)

   3. 버튼이 아닌 a 태그에 걸 경우 : [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample3.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample3.html)

   4. 동적 레이어 생성인 경우 : [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample4.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup_script_sample4.html)

* 팝업 레이아웃을 실행할 버튼과 열리게 될 팝업에 _**'# 원하는아이디'**_를 지정해 줍니다.
 ``````
 <button type="button" href="#원하는아이디" class="open_modal">레이어 팝업보기</button>
 
 <div class="pop-layer" id="원하는아이디">
     <button class="cla-close">닫기</button>
 </div>
 ``````
> 1. 버튼에는 `open_modal` 클라스와 레이어 팝업의 아이디를 링크걸어줍니다.
> 2. 열리게 될 레이어 팝업에는 버튼에 걸어준 링크 아이디를 넣어준 후, 취소와 같은 기존 x버튼 이 외에 닫힘 기능을 하는 버튼에 `.pop-close`을 넣습니다.

> **팝업은 퍼블세팅으로 처음에 닫혀있다는 전제 조건을 갖는다.**

* 개발사용시 : 클릭이벤트 없이 팝업열고자 할 경우
``````
// custom_open_layer : 동적오픈
$('#원하는아이디').trigger('custom_open_layer');

// 동적닫기
$('#lay07 .cla-close').trigger('click');

// 취소버튼이외에 닫기를 추가하고 싶을시
버튼에 '.pop-close'클라스를 추가해 주세요.

``````
> 선택자를 해당버튼 영역에 넣어 click 혹은 custom_open_layer로 실행한다.

## Window Pop-up
* html미리보기 : [http://paxnet.devtree.co.kr/rpan/html/guide/guide_script_01.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_script_01.html)
* 새창으로 열리는 윈도우팝업을 실행할수 있습니다.
* 3개의 변수가(String Type) 전달 가능하다. 

 ``````
 util.winPopup(url, title, option)
 util.winPopup('http://www.naver.com', 'naver', 'width=500, height=500')
 ``````
>  1. url //열리는창 URL
>  2. title // popUp title
>  3. option // width=800 , height=700, toolbar=no, menubar=no, scrollbars=no, resizable=yes 
>     - width // window popUp의 너비
>     - height // window popUp의 높이
>     - toolbar // 툴바 사용여부
>     - menubar // 메뉴바 사용여부
>     - scrollbars //스크롤링 사용여부
>     - resizable //사이즈조정 가능여부  

>  **닫히는 버튼엔 onClick="window.open('','_self').close();" 넣어준다**


## Document.cookie
* setcookie 함수를 호출하여, 쿠키를 저장할 수 있습니다.
 ``````
 //쿠키를 생성하는 함수 설정
 _public.setCookie(strCkName, strCkValue, strCkOption)
 //생성한 쿠키 반환
 _public.getCookie(strCkName)
 ``````
> 1. 생성 - `쿠키명(strCkName), 쿠키값(strCkValue), 쿠키만료날짜(strCkOption)`
> 2. 반환 - `쿠키명(strCkName)`

<br/>

## Toggle
>  예제 사이트 [http://paxnet.devtree.co.kr/rpan/html/guide/guide_script_02.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_script_02.html)
*  [4.1](4.1) Single Toggle

    >  열고/닫힘의 default 설정이 가능하게 한다.( Toggle 열림설정 - .toggle_area.open )

   ![toggle type1](https://github.com/avrilkim/avrilkim.github.io/blob/master/images/toggle_type1.png?raw=true)

   >  cont-area에 `.toggle_wrap`추가 , 열려지는 영역에 `.toggle_area` 추가

   ``````
    <div class="toggle_wrap">   //클라스추가
       <div>
          <button type="button" class="toggle"><span class="">조건검색</span></button>
       </div>
       <div class="toggle_area">  //클라스추가
       </div>
    </div>
   ``````

<br/>

*  [4.2](4.2) Step Toggle

    >  accordion_toggle 클라스추가 / toggle_area 제거

    ``````
       <ul class="step_toggle">
           <li class="opener">
                 <a>
                 <div>
                 </div>
           </li>
           <li>
                 <a>
                 <div>
                 </div>
           </li>
       </ul>
    ``````



  ![toggle type2](https://github.com/avrilkim/avrilkim.github.io/blob/master/images/toggle_type2.png?raw=true)


<br/>

*  [4.3](4.3) Accordion Toggle

    >  accordion_toggle 클라스추가 / toggle_area 제거

    ``````
       <ol class="accordion_toggle">
           <li class="opener">
                 <button>
                 <ol>
                 </ol>
           </li>
           <li>
                 <button>
                 <ol>
                 </ol>
           </li>
       </ol>
    ``````



  ![toggle type3](https://github.com/avrilkim/avrilkim.github.io/blob/master/images/toggle_type3.png?raw=true)



## Tab
>  예제 사이트 [http://paxnet.devtree.co.kr/rpan/html/pne/pnetre100.html](http://paxnet.devtree.co.kr/rpan/html/pne/pnetre100.html)
*  [5.1](5.1) Simple Toggle

    >  열고/닫힘의 default 설정이 가능하게 한다.( Tab 열림설정 - .selected )


   ``````
    <ul class="nav_tablist">   //클라스추가
       <li class="nav_tab">첫번째탭</li> // 기본탭클라스
       <li class="nav_tab selected">두번째탭</li> // 열림설정 
       <li class="nav_tab">세번째탭</li>
       <li class="nav_tab">네번째탭</li>
    </ul>

    <div class="tab_body_pane">
    ///contents
    </div>
    <div class="tab_body_pane">
    ///contents
    </div>
    <div class="tab_body_pane">
    ///contents
    </div>
    <div class="tab_body_pane">
    ///contents
    </div>
   ``````

<br/>


## Calendar
*  bootstrap-datepicker 사용 : [참조] https://bootstrap-datepicker.readthedocs.io/en/latest/
*  Single Calendar : 예제 사이트 [http://paxnet.devtree.co.kr/rpan/html/pne/pneall100.html](http://paxnet.devtree.co.kr/rpan/html/pne/pneall100.html)

    >  기존데이터 날짜 검색용 calendar | 미래의 날은 검색이 불가하다. today를 클릭할경우, console을 통해 오늘 날짜 확인이 가능하다.


   ``````
    <span class="issue-date"> //달력 popup열리는 클라스
       <button class="add-on"></button>
    </span>
    <button class="btn-s"></button> //오늘클릭

   ``````


   > 하단 스크립트 추가 : 옵션 설정을 위해, 페이지 하단에 추가된 스크립트를 통해 속성을 변경할수 있다. 


   ``````
        $(".issue-date").datepicker({
            format:'yyyy.mm.dd.DD',
            endDate: '+0d',
            autoclose: true
	});
        $(".issue-date").on('changeDate', function(ev){
            $(this).datepicker('hide');
            var getnDate = $(this).data('date');
            var	ndate = getnDate.substring(0,10);
            var nweek = getnDate.substring(11,12);
	    var dateInsert = ndate + ' <span>' + nweek + '</span>';

	    $('.date > strong').html(dateInsert);
	});

        $('.date .btn-s').on('click', function(){
            var today = new Date();
            var dd = today.getDate();
            var mm = today.getMonth()+1; //January is 0!
            var yyyy = today.getFullYear();
            today = yyyy+ '.' + mm+ '.'+ dd;
	    console.log('todayDate : ' + today);
        })

   ``````
<br/>




  ![calendar type1](https://github.com/avrilkim/avrilkim.github.io/blob/75ff411d7d5f12b4744daddfba6edcb8c6d1a6a2/images/calendar_type1.png?raw=true)



*  Double Calendar : 예제 사이트 [http://paxnet.devtree.co.kr/rpan/html/pne/pnenew101.html](http://paxnet.devtree.co.kr/rpan/html/pne/pnenew101.html)

    >  퍼블리싱 클라스 추가부분


   ``````
    <span class="startdate"> //달력 popup열리는 클라스
       <button class="add-on"></button>
    </span>
    <span class="enddate"> //달력 popup열리는 클라스
       <button class="add-on"></button>
    </span>

   ``````


   > 하단 스크립트 추가 : 옵션 설정을 위해, 페이지 하단에 추가된 스크립트를 통해 속성을 변경할수 있다. 


   ``````
        $(".startdate,.enddate").datepicker();
        $(".startdate,.enddate").on('changeDate', function(ev){
            $(this).datepicker('hide');
        });

   ``````
<br/>




  ![calendar type1](https://raw.githubusercontent.com/avrilkim/avrilkim.github.io/0a11db9cc3ba961ce67b34ed4bfe9f7819a96923/images/calendar_type2.png)
