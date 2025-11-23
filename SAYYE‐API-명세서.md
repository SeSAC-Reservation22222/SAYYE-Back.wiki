<h1 data-start="193" data-end="210">📘 SAYYE API 명세서</h1>
<p data-start="212" data-end="340">본 문서는 회의실 예약 시스템에서 사용되는 전체 API 명세서를 정의합니다.<br data-start="254" data-end="257">
API는 <strong data-start="262" data-end="275">Room(회의실)</strong>, <strong data-start="277" data-end="291">Class(클래스)</strong>, <strong data-start="293" data-end="312">Reservation(예약)</strong>, <strong data-start="314" data-end="328">Admin(관리자)</strong> 영역으로 구성됩니다.</p>
<hr data-start="342" data-end="345">
<h1 data-start="347" data-end="370">1. 회의실 API (Room API)</h1>
<h2 data-start="372" data-end="386">1-1. API 목록</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
API 명 | Method | URL | 설명
-- | -- | -- | --
회의실 생성 | POST | /rooms | 회의실을 생성합니다.
단일 회의실 조회 | GET | /rooms/{id} | 단일 회의실 정보를 조회합니다.
전체 회의실 조회 | GET | /rooms | 모든 회의실 정보를 조회합니다.
회의실 수정 | PUT | /rooms/{id} | 회의실 정보를 수정합니다.
회의실 삭제 | DELETE | /rooms/{id} | 회의실을 삭제합니다.
회의실 활성/비활성 상태 변경 | PATCH | /rooms/{id} | 회의실 사용 여부를 변경합니다.

</div></div>
<hr data-start="6869" data-end="6872">
<h2 data-start="6874" data-end="6889">4-3. 관리자 로그인</h2>
<h3 data-start="6891" data-end="6902">Request</h3>
<pre class="overflow-visible!" data-start="6904" data-end="6957"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"password"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"비밀번호1"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="6959" data-end="6980">Response (200 OK)</h3>
<pre class="overflow-visible!" data-start="6982" data-end="7065"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"accessToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"eyJhbGciOi..."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"refreshToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"eyJhbGciOi..."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7067" data-end="7070">
<h2 data-start="7072" data-end="7088">4-4. 관리자 로그아웃</h2>
<h3 data-start="7090" data-end="7102">Response</h3>
<pre class="overflow-visible!" data-start="7104" data-end="7146"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"로그아웃 되었습니다."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7148" data-end="7151">
<h2 data-start="7153" data-end="7167">4-5. 토큰 재발급</h2>
<h3 data-start="7169" data-end="7180">Request</h3>
<pre class="overflow-visible!" data-start="7182" data-end="7247"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"refreshToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"eyjdsjflajglhaslkfldksajfl..."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="7249" data-end="7261">Response</h3>
<pre class="overflow-visible!" data-start="7263" data-end="7355"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"accessToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newAccessToken123"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"refreshToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newRefreshToken456"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7357" data-end="7360">
<h2 data-start="7362" data-end="7379">4-6. 전체 관리자 조회</h2>
<h3 data-start="7381" data-end="7393">Response</h3>
<pre class="overflow-visible!" data-start="7395" data-end="7650"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">[</span></span><span>
  </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자명"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newadmin@sesac.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"role"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MASTER"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">2</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자2"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자명2"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newadmin2@sesac.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"role"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"ADMIN"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7652" data-end="7655">
<h2 data-start="7657" data-end="7671">4-7. 관리자 생성</h2>
<h3 data-start="7673" data-end="7684">Request</h3>
<pre class="overflow-visible!" data-start="7686" data-end="7790"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"password"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"비밀번호1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자명"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newadmin@sesac.com"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7792" data-end="7795">
<h2 data-start="7797" data-end="7814">4-8. 단일 관리자 조회</h2>
<h3 data-start="7816" data-end="7828">Response</h3>
<pre class="overflow-visible!" data-start="7830" data-end="7969"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"password"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"비밀번호1"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리자명"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"newadmin@sesac.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"role"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MASTER"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7971" data-end="7974">
<h2 data-start="7976" data-end="7995">4-9. 관리자 비밀번호 수정</h2>
<h3 data-start="7997" data-end="8008">Request</h3>
<pre class="overflow-visible!" data-start="8010" data-end="8049"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"password"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"새로운비밀번호"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="8051" data-end="8054">
<h2 data-start="8056" data-end="8071">4-10. 관리자 삭제</h2>
<h3 data-start="8073" data-end="8084">Request</h3>
<pre class="overflow-visible!" data-start="8086" data-end="8122"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"password"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"비밀번호"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span></span></code></div></div></pre>
