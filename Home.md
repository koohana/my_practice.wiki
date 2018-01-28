<div class="file-content wiki">
<h6 dir="auto">
<a id="user-content-html5-canvas" class="anchor" href="#html5-canvas" aria-hidden="true"></a>HTML5 Canvas</h6>

<h2 dir="auto">
<a id="user-content-캔버스-그래픽-애니메이션" class="anchor" href="#%EC%BA%94%EB%B2%84%EC%8A%A4-%EA%B7%B8%EB%9E%98%ED%94%BD-%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98" aria-hidden="true"></a>캔버스 그래픽 × 애니메이션</h2>

<p dir="auto"><a class="no-attachment-icon" href="https://s3.amazonaws.com/media-p.slid.es/uploads/760612/images/4500036/html5-canvas.png" target="_blank" rel="nofollow noreferrer noopener"><img align="right" src="https://s3.amazonaws.com/media-p.slid.es/uploads/760612/images/4500036/html5-canvas.png" width="150" class="js-lazy-loaded"></a></p>

<h3 dir="auto">
<a id="user-content-목표" class="anchor" href="#%EB%AA%A9%ED%91%9C" aria-hidden="true"></a>목표</h3>

<p dir="auto">1주차 학습은 Canvas × ECMAScript 2015(ES6) 입니다.<br>
ES6 문법을 사용하여 Canvas를 학습해봅시다.</p>

<ul dir="auto">
<li><a href="http://slides.com/yamoo9/es6/fullscreen#/" rel="nofollow noreferrer noopener" target="_blank">ECMAScript 2015(ES6)</a></li>
<li><a href="http://slides.com/yamoo9/canvas/fullscreen#/" rel="nofollow noreferrer noopener" target="_blank">Canvas</a></li>
</ul>

<p dir="auto"><br></p>

<h4 dir="auto">
<a id="user-content-캔버스-2d-랜더링-컨텍스트canvas-context" class="anchor" href="#%EC%BA%94%EB%B2%84%EC%8A%A4-2d-%EB%9E%9C%EB%8D%94%EB%A7%81-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8canvas-context" aria-hidden="true"></a>캔버스 &amp; 2D 랜더링 컨텍스트(Canvas Context)</h4>

<p dir="auto">캔버스에 무언가를 그리기 위해서는<br>
캔버스 요소로부터 렌더링 컨텍스트를 추출해야 합니다.</p>

<h4 dir="auto">
<a id="user-content-드로잉drawing" class="anchor" href="#%EB%93%9C%EB%A1%9C%EC%9E%89drawing" aria-hidden="true"></a>드로잉(Drawing)</h4>

<p dir="auto">캔버스 위에 컨텍스트를 사용해 다양한 도형 및 그래픽을 그릴 수 있습니다.</p>

<ol dir="auto">
<li>사각형(Rectangle)</li>
<li>패스(Path)</li>
<li>삼각형(Triangle)</li>
<li>아치/원(Arch &amp; Circle)</li>
<li>라인 속성(Line Properties)</li>
<li>선/원형 그레디언트(Linear &amp; Radial Gradient)</li>
<li>이미지(Image)</li>
<li>패턴(Pattern)</li>
<li>비디오(Video)</li>
<li>텍스트(Text)</li>
<li>그림자(Shadow)</li>
</ol>

<h4 dir="auto">
<a id="user-content-트랜스폼transformations" class="anchor" href="#%ED%8A%B8%EB%9E%9C%EC%8A%A4%ED%8F%BCtransformations" aria-hidden="true"></a>트랜스폼(Transformations)</h4>

<p dir="auto">캔버스를 이동, 회전, 크기 조정할 수 있습니다.</p>

<ul dir="auto">
<li>이동(Translate)</li>
<li>회전(Rotate)</li>
<li>크기(Scale)</li>
</ul>

<h4 dir="auto">
<a id="user-content-상태states" class="anchor" href="#%EC%83%81%ED%83%9Cstates" aria-hidden="true"></a>상태(States)</h4>

<p dir="auto">컨텍스트 상태를 저장하거나, 복구할 수 있습니다.</p>

<ul dir="auto">
<li>저장(Save)</li>
<li>복구(Restore)</li>
</ul>

<h4 dir="auto">
<a id="user-content-플러그인plug-in" class="anchor" href="#%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8plug-in" aria-hidden="true"></a>플러그인(Plug-In)</h4>

<p dir="auto">캔버스를 그리는데 도움이 되는 플러그인입니다.</p>

<ul dir="auto">
<li><a href="https://github.com/mikeswanson/Ai2Canvas" rel="nofollow noreferrer noopener" target="_blank">Ai2Canvas</a></li>
</ul>

<h4 dir="auto">
<a id="user-content-데이터-추출data-url" class="anchor" href="#%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B6%94%EC%B6%9Cdata-url" aria-hidden="true"></a>데이터 추출(Data URL)</h4>

<p dir="auto">캔버스 그래픽을 데이터 코드로 추출할 수 있습니다.</p>

<ul dir="auto">
<li>데이터 코드 추출</li>
<li>데이터 다운로드</li>
</ul>

<h4 dir="auto">
<a id="user-content-애니메이션animation" class="anchor" href="#%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98animation" aria-hidden="true"></a>애니메이션(Animation)</h4>

<p dir="auto">시간을 컨트롤하여 캔버스 드로잉을 연속해서 그리게 되면 애니메이션이 됩니다.</p>

<ol dir="auto">
<li>지우기</li>
<li>상태 저장</li>
<li>그리기</li>
<li>상태 복구</li>
</ol>

<h4 dir="auto">
<a id="user-content-인터랙션interaction" class="anchor" href="#%EC%9D%B8%ED%84%B0%EB%9E%99%EC%85%98interaction" aria-hidden="true"></a>인터랙션(Interaction)</h4>

<p dir="auto">마우스/터치 이벤트를 사용해 애니메이션을 컨트롤할 수 있습니다.</p>

<hr>

<h3 dir="auto">
<a id="user-content-참고자료" class="anchor" href="#%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C" aria-hidden="true"></a>참고자료</h3>

<ul dir="auto">
<li><a href="http://www.w3.org/TR/2015/REC-2dcontext-20151119/" rel="nofollow noreferrer noopener" target="_blank">W3C Canvas 사양</a></li>
<li>
<a href="https://caniuse.com/#feat=canvas" rel="nofollow noreferrer noopener" target="_blank">caniuse.com - Canvas 브라우저 지원 검토</a>: IE 9+</li>
<li><a href="https://simon.html5.org/dump/html5-canvas-cheat-sheet.html" rel="nofollow noreferrer noopener" target="_blank">Canvas 치트시트(Cheat Sheet)</a></li>
<li><a href="http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf" rel="nofollow noreferrer noopener" target="_blank">Ecma-262 DPF</a></li>
<li><a href="https://kangax.github.io/compat-table/es6/" rel="nofollow noreferrer noopener" target="_blank">ECMAScript 2015 호환성 표(Compatibility Table)</a></li>
<li><a href="https://github.com/tipjs/javascript-style-guide" rel="nofollow noreferrer noopener" target="_blank">Airbnb javaScript 스타일 가이드</a></li>
</ul>

<hr>

<h3 dir="auto">
<a id="user-content-영상-강의-총-55편" class="anchor" href="#%EC%98%81%EC%83%81-%EA%B0%95%EC%9D%98-%EC%B4%9D-55%ED%8E%B8" aria-hidden="true"></a>영상 강의 (총 55편)</h3>

<p dir="auto">토요일 오프라인 수업 후, 6일간(일~금) 매일 10편씩 공개합니다.<br>
공개된 영상은 당일 시청하신 후, 복습하시면 됩니다.</p>

<details open="">
  <summary>시청하기</summary>

  <br>

  <ol>
    <li><a href="https://youtu.be/oGR3aG6ZxCE" target="_blank" rel="nofollow noreferrer noopener">HTML5 캔버스</a></li>
    <li><a href="https://youtu.be/8VpO1v4QHbg" target="_blank" rel="nofollow noreferrer noopener">에디터 설정(실습)</a></li>
    <li><a href="https://youtu.be/u4lTpDisnSY" target="_blank" rel="nofollow noreferrer noopener">캔버스 요소</a></li>
    <li><a href="https://youtu.be/c2AlHMBfiBk" target="_blank" rel="nofollow noreferrer noopener">캔버스 크기 설정</a></li>
    <li><a href="https://youtu.be/74AMuZw-pQY" target="_blank" rel="nofollow noreferrer noopener">캔버스 크기 설정(실습)</a></li>
    <li><a href="https://youtu.be/vkTuu3AJo_4" target="_blank" rel="nofollow noreferrer noopener">캔버스 사용 시 주의할 점</a></li>
    <li><a href="https://youtu.be/zjQhJQ_q63U" target="_blank" rel="nofollow noreferrer noopener">캔버스 2D 렌더링 컨텍스트</a></li>
    <li><a href="https://youtu.be/QOEOmqDlFno" target="_blank" rel="nofollow noreferrer noopener">캔버스 2D 렌더링 컨텍스트(실습)</a></li>
    <li><a href="https://youtu.be/IOUMH2tYyt4" target="_blank" rel="nofollow noreferrer noopener">면 사각형(fillRect) 그리기(실습)</a></li>
    <li><a href="https://youtu.be/JSFzFH8Lrco" target="_blank" rel="nofollow noreferrer noopener">선 사각형(strokeRect) 그리기(실습)</a></li>
    <li><a href="https://youtu.be/YcoEIDQ9AGk" target="_blank" rel="nofollow noreferrer noopener">고해상도 대응 캔버스 설정(실습)</a></li>
    <li><a href="https://youtu.be/eK80cSoKkIQ" target="_blank" rel="nofollow noreferrer noopener">캔버스 영역 지우기(실습)</a></li>
    <li><a href="https://youtu.be/9Kw5HKzxyuU" target="_blank" rel="nofollow noreferrer noopener">패스 그리기</a></li>
    <li><a href="https://youtu.be/vVRQxCXZkmM" target="_blank" rel="nofollow noreferrer noopener">패스 그리기(실습)</a></li>
    <li><a href="https://youtu.be/9iExda3C8DQ" target="_blank" rel="nofollow noreferrer noopener">선 도형 그리기(실습)</a></li>
    <li><a href="https://youtu.be/Qj8OQH1Y6pw" target="_blank" rel="nofollow noreferrer noopener">면 도형 그리기(실습)</a></li>
    <li><a href="https://youtu.be/7vksdwEBI6E" target="_blank" rel="nofollow noreferrer noopener">면, 선 도형 모두 그리기(실습)</a></li>
    <li><a href="https://youtu.be/PNfgKUfRGw0" target="_blank" rel="nofollow noreferrer noopener">Adobe Aniate CC 도구에서 도형 그리기(실습)</a></li>
    <li><a href="https://youtu.be/LflD9Zx3EEw" target="_blank" rel="nofollow noreferrer noopener">원 도형 그리기</a></li>
    <li><a href="https://youtu.be/Gx6BCT-y9VQ" target="_blank" rel="nofollow noreferrer noopener">원 도형 그리기(실습)</a></li>
    <li><a href="https://youtu.be/LidQJ_cJh9Q" target="_blank" rel="nofollow noreferrer noopener">선 원 도형 그리기(실습)</a></li>
    <li><a href="" target="_blank">아치 도형 그리기(실습)</a></li>
    <li><a href="" target="_blank">선 아치 도형 그리기(실습)</a></li>
    <li><a href="" target="_blank">컬러박스 6×6 나열</a></li>
    <li><a href="" target="_blank">컬러원 6×6 나열</a></li>
    <li><a href="" target="_blank">선 두께(lineWidth) 설정</a></li>
    <li><a href="" target="_blank">선 끝점 모양(lineCap) 설정</a></li>
    <li><a href="" target="_blank">연결된 선 모양(lineJoin) 설정</a></li>
    <li><a href="" target="_blank">선 스타일(lineDash) 설정</a></li>
    <li><a href="" target="_blank">선형 그레디언트(Linear Gradient) 그리기</a></li>
    <li><a href="" target="_blank">원형 그레디언트(Radial Gradient) 그리기</a></li>
    <li><a href="" target="_blank">글로벌 알파(Global Alpha) 설정</a></li>
    <li><a href="" target="_blank">Adobe Animate CC에서 손쉽게 드로잉 하기</a></li>
    <li><a href="" target="_blank">캔버스에 이미지 그리기</a></li>
    <li><a href="" target="_blank">캔버스에 패턴 그리기</a></li>
    <li><a href="" target="_blank">캔버스에 비디오 그리기</a></li>
    <li><a href="" target="_blank">캔버스에 텍스트 그리기</a></li>
    <li><a href="" target="_blank">캔버스에 그림자 적용하기</a></li>
    <li><a href="" target="_blank">캔버스 변형(Transformations)</a></li>
    <li><a href="" target="_blank">캔버스 상태 저장 &amp; 복구</a></li>
    <li><a href="" target="_blank">Ai2Canvas 플러그인 - 설치 및 기본 사용법</a></li>
    <li><a href="" target="_blank">Ai2Canvas 플러그인 - 래스터라이즈(Rasterize) 이미지화</a></li>
    <li><a href="" target="_blank">캔버스 데이터 파일 추출(getDataURL) &amp; 추출 데이터 파일 다운로드</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 기초 Part 1 - 원 그리기 &amp; 갱신</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 기초 Part 2 - 벽에 부딪히면 반대로 이동</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 기초 Part 3 - 코드 리팩토링</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 기초 Part 4 - 인터랙션(Interaction)</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 중급 Part 1 - 클래스 생성 &amp; 드로잉 메서드 추가</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 중급 Part 2 - 업데이트 메서드 &amp; 애니메이션 함수 활용</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 중급 Part 3 - 마우스 인터랙션 &amp; 컬러 파티클</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 스프라이트(Sprite) Part 1 - 가로형 이미지</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 스프라이트(Sprite) Part 2 - 가로×세로 이미지</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 스프라이트(Sprite) Part 3 - 키보드 인터랙션</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 스프라이트(Sprite) Part 4 - Sprite 클래스 &amp; draw() 메서드</a></li>
    <li><a href="" target="_blank">캔버스 애니메이션 스프라이트(Sprite) Part 5 - update() 메서드</a></li>
  </ol>

</details>

<p dir="auto"><br></p>

<p dir="auto"><a class="no-attachment-icon" href="https://scontent.ficn1-1.fna.fbcdn.net/v/t31.0-8/20424327_10211060978813714_7348418801803570149_o.jpg?oh=33e3b6dbc99afb302c1b69d7d266cef3&amp;oe=5B20E2FF" target="_blank" rel="nofollow noreferrer noopener"><img src="https://scontent.ficn1-1.fna.fbcdn.net/v/t31.0-8/20424327_10211060978813714_7348418801803570149_o.jpg?oh=33e3b6dbc99afb302c1b69d7d266cef3&amp;oe=5B20E2FF" width="740" class="js-lazy-loaded"></a></p>
</div>``