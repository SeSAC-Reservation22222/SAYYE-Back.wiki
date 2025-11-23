<h1>3. 예약 API (Reservation API)</h1>
<h2>3-1. API 목록</h2>

API 명 | Method | URL | 설명
-- | -- | -- | --
예약 생성 | POST | /reservations | 예약을 생성합니다.
예약 조회 (사용자) | GET | /reservations?name=&phoneLastNumber= | 사용자 정보로 예약 조회
예약 조회 (전체) | GET | /reservations | 전체 예약 조회
회의실별 예약 조회 | GET | /rooms/{roomId}/reservations | 특정 회의실의 예약 조회
예약 수정(시간 변경) | PATCH | /reservations/{reservationId} | 예약 시간 수정
예약 취소 | DELETE | /reservations/{reservationId} | 예약 취소


<hr>
<h2>3-3. 예약 생성</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;classId&quot;: 1,
  &quot;roomId&quot;: 1,
  &quot;userName&quot;: &quot;최유림&quot;,
  &quot;phoneLastNumber&quot;: 1111,
  &quot;startTime&quot;: &quot;10:00&quot;,
  &quot;endTime&quot;: &quot;12:00&quot;,
  &quot;reservationDate&quot;: &quot;2025-11-21&quot;
}

</code></pre>
<h3>Response (201 Created)</h3>
<pre><code class="language-json">{
  &quot;reservationId&quot;: 1,
  &quot;classId&quot;: 1,
  &quot;roomId&quot;: 1,
  &quot;userName&quot;: &quot;최유림&quot;,
  &quot;phoneLastNumber&quot;: 1111,
  &quot;startTime&quot;: &quot;10:00&quot;,
  &quot;endTime&quot;: &quot;12:00&quot;,
  &quot;reservationDate&quot;: &quot;2025-11-21&quot;
}

</code></pre>
<hr>
<h2>3-4. 예약 조회 (사용자)</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;reservationId&quot;: 1,
  &quot;classId&quot;: 1,
  &quot;roomId&quot;: 1,
  &quot;userName&quot;: &quot;최유림&quot;,
  &quot;phoneLastNumber&quot;: 1111,
  &quot;startTime&quot;: &quot;10:00&quot;,
  &quot;endTime&quot;: &quot;12:00&quot;,
  &quot;reservationDate&quot;: &quot;2025-11-21&quot;
}

</code></pre>
<hr>
<h2>3-5. 예약 조회 (전체)</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">[
  {
    &quot;reservationId&quot;: 1,
    &quot;classId&quot;: 1,
    &quot;roomId&quot;: 1,
    &quot;userName&quot;: &quot;최유림&quot;,
    &quot;startTime&quot;: &quot;10:00&quot;,
    &quot;endTime&quot;: &quot;12:00&quot;,
    &quot;reservationDate&quot;: &quot;2025-11-21&quot;
  }
]

</code></pre>
<hr>
<h2>3-6. 예약 조회 (회의실 기준)</h2>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">[
  {
    &quot;reservationId&quot;: 1,
    &quot;classId&quot;: 1,
    &quot;roomId&quot;: 1,
    &quot;userName&quot;: &quot;최유림&quot;,
    &quot;startTime&quot;: &quot;10:00&quot;,
    &quot;endTime&quot;: &quot;12:00&quot;,
    &quot;reservationDate&quot;: &quot;2025-11-21&quot;
  }
]

</code></pre>
<hr>
<h2>3-7. 예약 수정</h2>
<h3>Request</h3>
<pre><code class="language-json">{
  &quot;startTime&quot;: &quot;11:00&quot;,
  &quot;endTime&quot;: &quot;13:00&quot;
}

</code></pre>
<h3>Response (200 OK)</h3>
<pre><code class="language-json">{
  &quot;reservationId&quot;: 1,
  &quot;classId&quot;: 1,
  &quot;roomId&quot;: 1,
  &quot;userName&quot;: &quot;최유림&quot;,
  &quot;phoneLastNumber&quot;: 1111,
  &quot;startTime&quot;: &quot;11:00&quot;,
  &quot;endTime&quot;: &quot;13:00&quot;,
  &quot;reservationDate&quot;: &quot;2025-11-21&quot;
}

</code></pre>
<hr>
<h2>3-8. 예약 취소</h2>
<h3>Response (204 No Content)</h3>
<!-- notionvc: e6f1a20c-cdc3-4ead-a3fe-3034fe49a568 -->