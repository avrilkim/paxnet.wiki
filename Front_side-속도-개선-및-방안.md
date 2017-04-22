
## 속도 개선 방안
* Image meta tag제거, JS/CSS 압축
* window.load 후 Bic Image load
* 사이드 영역 비동기 처리
<br/><br/>
### 1. Image, meta-tag제거, JS/CSS 압축 ##
 > Load되는 요소의 용량을 줄임으써  DOMContentLoaded와 Load의 속도는 줄일수 있었지만 CSS/JS의 압축율이 28%미만이라 전체적인 효과는 미미할 수 있음 
 * CSS압축   : [http://csscompressor.com/](http://csscompressor.com/)
 * JS압축    : [http://javascriptcompressor.com/](http://javascriptcompressor.com/)
 * MetaTag  : 포토샵에서 메타태그 적용하지 않음 선택


### 2. window.load 후 Bic Image load
 > Bic Image를 Window.load가 발생후 로드하도록 적용 DOMContentLoaded의 속도차이는 없었지만 Load의 속도차이는 확연히 확인할 수 있었음
 > src란을 공백으로 두고 data-src에 실제 Image URL를 넣고 Window.load완료 후 스크립트에서 data-src데이터를 src에 추가함

```
<img src="" data-src="../../common/images/test/bg-visual-winner1.png" alt="test img" width="100" height="100">  
```

### 3. 사이드영역 비동기처리
 > htmlLoad클래스 추가후 data-html에 HTML URL 추가 Window.load완료 후 Load함
```
<div class="footer htmlLoad" data-html="./test_guide_layout5_ff.html">
```
<br/>

## 참조할 사이트 
* google insight : [https://developers.google.com/speed/pagespeed/insights/?hl=ko](https://developers.google.com/speed/pagespeed/insights/?hl=ko)







