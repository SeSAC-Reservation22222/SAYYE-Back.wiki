<h1>2. 클래스 API (Class API)</h1>
<h2>2-1. API 목록</h2>

API 명 | Method | URL | 설명
-- | -- | -- | --
클래스 생성 | POST | /classes | 클래스를 생성합니다.
클래스 목록 조회 | GET | /classes | 전체 클래스 목록 조회
클래스 상세 조회 | GET | /classes/{classId} | 특정 클래스 조회
클래스 수정 | PUT | /classes/{classId} | 클래스 정보 수정
클래스 삭제 | DELETE | /classes/{classId} | 클래스 삭제


<hr>
<h2>2-3. 클래스 생성</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;웹 개발 부트캠프&quot;,
  &quot;startDate&quot;: &quot;2025-03-01&quot;,
  &quot;endDate&quot;: &quot;2025-06-01&quot;
}

</code></pre>
<h3>Response (201 Created)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;웹 개발 부트캠프&quot;,
  &quot;startDate&quot;: &quot;2025-03-01&quot;,
  &quot;endDate&quot;: &quot;2025-06-01&quot;
}

</code></pre>
<hr>
<h2>2-4. 클래스 목록 조회</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">[
  {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;웹 개발 부트캠프&quot;,
    &quot;startDate&quot;: &quot;2025-03-01&quot;,
    &quot;endDate&quot;: &quot;2025-06-01&quot;
  },
  {
    &quot;id&quot;: 2,
    &quot;name&quot;: &quot;웹 개발 심화 과정&quot;,
    &quot;startDate&quot;: &quot;2025-03-01&quot;,
    &quot;endDate&quot;: &quot;2025-08-01&quot;
  }
]

</code></pre>
<hr>
<h2>2-5. 클래스 상세 조회</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;웹 개발 부트캠프&quot;,
  &quot;startDate&quot;: &quot;2025-03-01&quot;,
  &quot;endDate&quot;: &quot;2025-06-01&quot;
}

</code></pre>
<hr>
<h2>2-6. 클래스 수정</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;웹 개발 심화 과정&quot;,
  &quot;startDate&quot;: &quot;2025-03-01&quot;,
  &quot;endDate&quot;: &quot;2025-08-01&quot;
}

</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;웹 개발 심화 과정&quot;,
  &quot;startDate&quot;: &quot;2025-03-01&quot;,
  &quot;endDate&quot;: &quot;2025-08-01&quot;
}

</code></pre>
<hr>
<h2>2-7. 클래스 삭제</h2>
<h3>Response (204 No Content)</h3>
<!-- notionvc: b8598a77-09f9-460a-8c4f-a38f04423a2d -->