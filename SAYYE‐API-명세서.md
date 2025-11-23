<html><head>SAYYE API 명세서</head>
<hr>
<h1>본 문서는 회의실 예약 시스템에서 사용되는 전체 API 명세서를 정의합니다.</h1>
API는 <strong>Room(회의실)</strong>, <strong>Class(클래스)</strong>, <strong>Reservation(예약)</strong>, <strong>Admin(관리자)</strong> 영역으로 구성됩니다.</p>
<hr>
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
<h2>4-3. 관리자 로그인</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  "id": "관리자1",
  "password": "비밀번호1"
}
</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "eyJhbGciOi..."
}
</code></pre>
<hr>
<h2>4-4. 관리자 로그아웃</h2>
<h3>Response</h3>
<pre><code class="language-json">{
  "message": "로그아웃 되었습니다."
}
</code></pre>
<hr>
<h2>4-5. 토큰 재발급</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  "refreshToken": "eyjdsjflajglhaslkfldksajfl..."
}
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">{
  "accessToken": "newAccessToken123",
  "refreshToken": "newRefreshToken456"
}
</code></pre>
<hr>
<h2>4-6. 전체 관리자 조회</h2>
<h3>Response</h3>
<pre><code class="language-json">[
  {
    "userId": 1,
    "id": "관리자1",
    "name": "관리자명",
    "email": "newadmin@sesac.com",
    "role": "MASTER"
  },
  {
    "userId": 2,
    "id": "관리자2",
    "name": "관리자명2",
    "email": "newadmin2@sesac.com",
    "role": "ADMIN"
  }
]
</code></pre>
<hr>
<h2>4-7. 관리자 생성</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  "id": "관리자1",
  "password": "비밀번호1",
  "name": "관리자명",
  "email": "newadmin@sesac.com"
}
</code></pre>
<hr>
<h2>4-8. 단일 관리자 조회</h2>
<h3>Response</h3>
<pre><code class="language-json">{
  "userId": 1,
  "id": "관리자1",
  "password": "비밀번호1",
  "name": "관리자명",
  "email": "newadmin@sesac.com",
  "role": "MASTER"
}
</code></pre>
<hr>
<h2>4-9. 관리자 비밀번호 수정</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  "password": "새로운비밀번호"
}
</code></pre>
<hr>
<h2>4-10. 관리자 삭제</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  "password": "비밀번호"
}
</code></pre>
<hr></body></html>
