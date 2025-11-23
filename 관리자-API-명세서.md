<h1>4. 관리자 API (Admin API)</h1>
<h2>4-1. API 목록</h2>

API 명 | Method | URL | 설명
-- | -- | -- | --
관리자 로그인 | POST | /api/admin/auth/login | 로그인 및 JWT 발급
관리자 로그아웃 | POST | /api/admin/auth/logout | 로그아웃
토큰 재발급 | POST | /api/admin/auth/refresh | Refresh Token 검증 후 재발급
전체 관리자 조회 | GET | /api/admin/users | 모든 관리자 조회
관리자 생성 | POST | /api/admin/users | 관리자 생성
단일 관리자 조회 | GET | /api/admin/users/{userId} | 특정 관리자 조회
관리자 비밀번호 수정 | PATCH | /api/admin/users/{userId} | 비밀번호 수정
관리자 삭제 | DELETE | /api/admin/users/{userId} | 관리자를 삭제 (비밀번호 확인 필요)


<hr>
<h2>4-3. 관리자 로그인</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;id&quot;: &quot;관리자1&quot;,
  &quot;password&quot;: &quot;비밀번호1&quot;
}

</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;accessToken&quot;: &quot;eyJhbGciOi...&quot;,
  &quot;refreshToken&quot;: &quot;eyJhbGciOi...&quot;
}

</code></pre>
<hr>
<h2>4-4. 관리자 로그아웃</h2>
<h3>Response</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;로그아웃 되었습니다.&quot;
}

</code></pre>
<hr>
<h2>4-5. 토큰 재발급</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;refreshToken&quot;: &quot;eyjdsjflajglhaslkfldksajfl...&quot;
}

</code></pre>
<h3>Response</h3>
<pre><code class="language-json">{
  &quot;accessToken&quot;: &quot;newAccessToken123&quot;,
  &quot;refreshToken&quot;: &quot;newRefreshToken456&quot;
}

</code></pre>
<hr>
<h2>4-6. 전체 관리자 조회</h2>
<h3>Response</h3>
<pre><code class="language-json">[
  {
    &quot;userId&quot;: 1,
    &quot;id&quot;: &quot;관리자1&quot;,
    &quot;name&quot;: &quot;관리자명&quot;,
    &quot;email&quot;: &quot;newadmin@sesac.com&quot;,
    &quot;role&quot;: &quot;MASTER&quot;
  },
  {
    &quot;userId&quot;: 2,
    &quot;id&quot;: &quot;관리자2&quot;,
    &quot;name&quot;: &quot;관리자명2&quot;,
    &quot;email&quot;: &quot;newadmin2@sesac.com&quot;,
    &quot;role&quot;: &quot;ADMIN&quot;
  }
]

</code></pre>
<hr>
<h2>4-7. 관리자 생성</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;id&quot;: &quot;관리자1&quot;,
  &quot;password&quot;: &quot;비밀번호1&quot;,
  &quot;name&quot;: &quot;관리자명&quot;,
  &quot;email&quot;: &quot;newadmin@sesac.com&quot;
}

</code></pre>
<hr>
<h2>4-8. 단일 관리자 조회</h2>
<h3>Response</h3>
<pre><code class="language-json">{
  &quot;userId&quot;: 1,
  &quot;id&quot;: &quot;관리자1&quot;,
  &quot;password&quot;: &quot;비밀번호1&quot;,
  &quot;name&quot;: &quot;관리자명&quot;,
  &quot;email&quot;: &quot;newadmin@sesac.com&quot;,
  &quot;role&quot;: &quot;MASTER&quot;
}

</code></pre>
<hr>
<h2>4-9. 관리자 비밀번호 수정</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;password&quot;: &quot;새로운비밀번호&quot;
}

</code></pre>
<hr>
<h2>4-10. 관리자 삭제</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;password&quot;: &quot;비밀번호&quot;
}
</code></pre>
<!-- notionvc: bd44e12c-07f0-4674-acaa-4606a010ee22 -->