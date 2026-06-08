
<img width="240" height="240" alt="image" src="https://github.com/user-attachments/assets/45f00911-284b-4049-9960-1ef321a5af88" />

<html>
<body>
<!--StartFragment--><h1>GitHub Rules</h1>
<h3><strong>깃허브 규칙</strong></h3>
<ul>
<li>
<p>Commit의 단위, 메세지 작성 템플릿(제목 포함)</p>

작업 타입 | 작업내용
-- | --
🎉 feat | 없던 파일을 생성함, 초기 세팅
🩹 fix | 코드 수정
♻️ refactor | 코드 리팩토링
🍻 test | 테스트 코드를 작성
📄 docs | 문서 작성


<pre><code>commit 단위는 자유롭게 한다.
템플릿은 위의 작업 타입 명시 하고 커밋 내용을 작성한다.
ex) feat: 본인 프로필 조회, 수정 기능 추가
</code></pre>
</li>
<li>
<p>PR단위, PR 메세지 템플릿(제목 포함)</p>
<pre><code class="language-java">

## 작업 내용

- 

## 테스트 및 확인

- [ ] 로컬 실행 확인
- [ ] API 동작 확인 (Postman / 브라우저)
- [ ] 기존 기능 영향 여부 확인
- [ ] 테스트 확인

## 참고 사항

-

## AI 활용

- 


</code></pre>
</li>
<li>
<p>Github Branch 관리전략</p>
<ul>
<li>main
<ul>
<li>branch rules
<ul>
<li>Restrict creations</li>
<li>Restrict updates</li>
<li>Restrict deletions</li>
<li>Require linear history</li>
<li>Require a pull request before merging
<ul>
<li>Required approvals : 2</li>
<li>Dismiss stale pull request approvals when new commits are pushed</li>
<li>Require conversation resolution before merging</li>
</ul>
</li>
<li>Block force pushes</li>
</ul>
</li>
</ul>
</li>
<li>dev
<ul>
<li>branch rules
<ul>
<li>Restrict creations</li>
<li>Restrict updates</li>
<li>Restrict deletions</li>
<li>Require a pull request before merging
<ul>
<li>Required approvals : 1</li>
<li>Dismiss stale pull request approvals when new commits are pushed</li>
<li>Require conversation resolution before merging</li>
</ul>
</li>
<li>Block force pushes</li>
</ul>
</li>
</ul>
</li>
<li>기능 관련
<ul>
<li><code>작업타입</code>/<code>기능명</code></li>
<li>feat/<code>**</code></li>
<li>fix/<code>**</code></li>
<li>refactor/<code>**</code></li>
<li>…</li>
</ul>
</li>
</ul>
</li>
<li>
<p>코드리뷰 진행</p>
<ul>
<li>Repository 설정 규칙 - PR이 Merge되기 전에 반드시 리뷰 진행한 경우에만 Merge 되도록 설정
<ul>
<li>main : 2명 이상</li>
<li>dev : 1명 이상</li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: f4580776-18ca-4707-865f-f9dcede46aa1 --><!--EndFragment-->
</body>
</html>