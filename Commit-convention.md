<html>
<body>
<!--StartFragment-->
<h1>Commit convention</h1>
<p>참고 링크 : <a href="https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13">https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13</a></p>
<h2>커밋 메시지 컨벤션</h2>
<p>
✅  가독성을 위해 커밋 유형 이후 제목과 본문은 한글로 작성하여
내용이 잘 전달될 수 있도록 할 것</p>
<h3>커밋 메시지 형식</h3>
<pre><code>&lt;type&gt;(&lt;optional scope&gt;):&lt;description&gt;

&lt;optional body&gt;

&lt;optional footer&gt;
</code></pre>
<h3><em>Type (필수)</em></h3>
<ul>
<li>
<p>커밋 유형은 영어 대문자로 작성하기</p>

커밋 유형 | 의미
-- | --
Feat | 새로운 기능 추가/제거
Fix | 버그 수정
Refactor | 코드 리팩토링 (API 동작은 변경되지 않음)
Style | 코드 자체의 변경이 없는 커밋
(코드 formatting, 공백, 서식, 세미콜론 누락) |  
Test | 테스트 코드, 리팩토링 테스트 코드 추가
Docs | 문서에만 영향을 미치는 커밋
Build | 빌드 도구, CI 파이프라인, 종속성, 프로젝트 버전 등과 같은 빌드 구성 요소에 영향을 미치는 커밋
Chore | 기타 커밋  ex) .gitignore 수정
Comment | 필요한 주석 추가 및 변경
Rename | 파일 또는 폴더 명 수정하거나 옮기는 작업만의 커밋
Remove | 파일을 삭제하는 커밋


</li>
</ul>
<h3><em>Scope (선택)</em></h3>
<ul>
<li>추가적인 정보를 제공</li>
</ul>
<h3><em>Description (필수)</em></h3>
<ul>
<li>변경 사항에 대한 간략한 설명을 포함</li>
<li>명령형 현재 시제를 사용</li>
<li>끝에 점(.)이 없음</li>
</ul>
<h3><em>Body (선택)</em></h3>
<ul>
<li>이전 코드와 비교하며 변경의 내용과 이유를 작성 (어떻게보다는 무엇 &amp; 왜를 설명)</li>
<li>명령형 현재 시제를 사용</li>
</ul>
<h3><em>Footer (선택)</em></h3>
<ul>
<li>Breaking Changes(중요한 변경)을 포함</li>
<li>ID로 reference Issues를 참조
&lt;/aside&gt;</li>
</ul>
<h3>한 커밋에는 한 가지 문제만!</h3>
<ul>
<li>너무 많은 문제를 한 커밋에 담으면 추적하기 어려움</li>
<li>추적 가능하도록 유지하기</li>
</ul>

</body>
</html>