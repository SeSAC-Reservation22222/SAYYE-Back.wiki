<h1>1. 회의실 API (Room API)</h1>
<h2>1-1. API 목록</h2>

API 명 | Method | URL | 설명
-- | -- | -- | --
회의실 생성 | POST | /rooms | 회의실을 생성합니다.
단일 회의실 조회 | GET | /rooms/{id} | 단일 회의실 정보를 조회합니다.
전체 회의실 조회 | GET | /rooms | 모든 회의실 정보를 조회합니다.
회의실 수정 | PUT | /rooms/{id} | 회의실 정보를 수정합니다.
회의실 삭제 | DELETE | /rooms/{id} | 회의실을 삭제합니다.
회의실 활성/비활성 상태 변경 | PATCH | /rooms/{id} | 회의실 사용 여부를 변경합니다.


<hr>
<h2>1-3. 회의실 생성</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;제1 회의실&quot;,
  &quot;location&quot;: &quot;2층&quot;,
  &quot;capacity&quot;: 8,
  &quot;description&quot;: &quot;스탠바이미 1개, 의자 8개&quot;
}

</code></pre>
<h3>Response (201 Created)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;제1 회의실&quot;,
  &quot;location&quot;: &quot;2층&quot;,
  &quot;capacity&quot;: 8,
  &quot;description&quot;: &quot;스탠바이미 1개, 의자 8개&quot;,
  &quot;state&quot;: true
}

</code></pre>
<hr>
<h2>1-4. 단일 회의실 조회</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;제1 회의실&quot;,
  &quot;location&quot;: &quot;2층&quot;,
  &quot;capacity&quot;: 8,
  &quot;description&quot;: &quot;스탠바이미 1개, 의자 8개&quot;,
  &quot;state&quot;: true
}

</code></pre>
<hr>
<h2>1-5. 전체 회의실 조회</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">[
  {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;제1 회의실&quot;,
    &quot;location&quot;: &quot;2층&quot;,
    &quot;capacity&quot;: 8
  },
  {
    &quot;id&quot;: 2,
    &quot;name&quot;: &quot;제2 회의실&quot;,
    &quot;location&quot;: &quot;3층&quot;,
    &quot;capacity&quot;: 10
  }
]

</code></pre>
<hr>
<h2>1-6. 회의실 수정</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;제1 회의실 - 수정됨&quot;,
  &quot;location&quot;: &quot;2층&quot;,
  &quot;capacity&quot;: 10,
  &quot;description&quot;: &quot;프로젝터 추가&quot;
}

</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;제1 회의실 - 수정됨&quot;,
  &quot;location&quot;: &quot;2층&quot;,
  &quot;capacity&quot;: 10,
  &quot;description&quot;: &quot;프로젝터 추가&quot;,
  &quot;state&quot;: true
}

</code></pre>
<hr>
<h2>1-7. 회의실 삭제</h2>
<h3>Response (204 No Content)</h3>
<hr>
<h2>1-8. 회의실 상태 변경</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;state&quot;: false
}

</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;id&quot;: 1,
  &quot;state&quot;: false
}

</code></pre>
<!-- notionvc: 079b962e-a23f-48c2-9697-362838326a6d -->