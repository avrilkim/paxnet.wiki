
## Category
1. [Layer Pop-up](#Layer-pop-up)
2. window pop-up


## Layer Pop-up
* html미리보기 :  [http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup.html](http://paxnet.devtree.co.kr/rpan/html/guide/guide_popup.html)
* `vender.js` 와 `common.ui.js` 를 html상단에 외부로드 해주세요

 ``````
 <script src="../js/vender.js"></script>
 <script src="../js/common.ui.js"></script>
 ``````

* 팝업 레이아웃을 실행할 버튼과 열리게 될 팝업에 class를 지정해 줍니다.
 ``````
 <button type="button" href="#원하는아이디" class="open_modal">레이어 팝업보기</button>
 
 <div class="pop-layer" id="원하는아이디">
     <button class="close-pop">닫기</button>
 </div>
 ``````
> 1. 버튼에는 `open_modal` 클라스와 레이어 팝업의 아이디를 링크걸어줍니다.
> 2. 열리게 될 레이어 팝업에는 버튼에 걸어준 링크 아이디를 넣어준후, 닫히는 버튼에 `close-pop`을 넣습니다.
