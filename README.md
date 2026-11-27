# 웹사이트 보안 설정 체크리스트

홈페이지를 열기 전에, 또는 지금 운영 중인 사이트를 손볼 때 확인할 기본 보안 설정을 모았습니다. HTTPS, 보안 헤더, 쿠키, TLS, 메일 DNS 설정을 서버별로 복사해 쓸 수 있게 정리했고, 설정마다 적용 전 주의점을 함께 적었습니다.

웹사이트를 직접 운영하는 개발자와 관리자, 외주로 만든 사이트를 넘겨받은 담당자를 위해 썼습니다.

## 먼저 확인할 것

아래 항목을 하나씩 확인하고, 막히는 항목은 표 아래 문서에서 설정 방법을 찾아 적용합니다.

**HTTPS와 인증서**

- [ ] 모든 페이지가 `https://`로 열리나요?
- [ ] `http://`로 들어오면 `https://`로 301 이동하나요?
- [ ] 인증서가 유효하고 자동 갱신이 걸려 있나요?
- [ ] TLS 1.0, 1.1을 끄고 TLS 1.2, 1.3만 허용하나요?

**보안 헤더**

- [ ] `Strict-Transport-Security`(HSTS)가 있나요?
- [ ] `Content-Security-Policy`가 있나요? 처음이라면 `Report-Only`부터 시작합니다.
- [ ] `X-Frame-Options` 또는 CSP `frame-ancestors`로 프레임 삽입을 막나요?
- [ ] `X-Content-Type-Options: nosniff`가 있나요?
- [ ] `Referrer-Policy`, `Permissions-Policy`가 있나요?

**쿠키**

- [ ] 로그인·세션 쿠키에 `Secure`, `HttpOnly`, `SameSite`가 붙어 있나요?

**노출되면 안 되는 것**

- [ ] `.env`, `.git`, DB 백업 파일이 주소로 열리지 않나요?
- [ ] 운영 서버에서 디버그 모드와 상세 오류 화면이 꺼져 있나요?
- [ ] `Server`, `X-Powered-By` 헤더에 버전 번호가 드러나지 않나요?
- [ ] 관리자 화면이 기본 주소, 기본 계정으로 열려 있지 않나요?

**메일 도메인**

- [ ] 메일을 보내는 도메인이라면 SPF, DKIM, DMARC를 설정했나요?

## 바로 쓰는 예시 (nginx)

`server` 블록 안에 넣습니다. `always`를 붙여야 오류 응답에도 헤더가 붙습니다.

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

CSP는 사이트마다 허용할 출처가 달라서 위 예시에 넣지 않았습니다. [headers/nginx.md](headers/nginx.md)에서 `Report-Only`로 시작하는 방법을 보세요.

## 문서

| 문서 | 내용 |
|---|---|
| [headers/nginx.md](headers/nginx.md) | nginx 보안 헤더 |
| [headers/apache.md](headers/apache.md) | Apache 보안 헤더 |
| [headers/laravel.md](headers/laravel.md) | Laravel 미들웨어로 보안 헤더 붙이기 |
| [headers/nextjs.md](headers/nextjs.md) | Next.js `headers()` 설정 |
| [headers/cloudflare.md](headers/cloudflare.md) | Cloudflare에서 헤더 붙이기 |
| [cookies.md](cookies.md) | `Secure`, `HttpOnly`, `SameSite` 설정 (PHP, Laravel, Express, Next.js) |
| [tls.md](tls.md) | TLS 버전, 암호 스위트, 인증서 자동 갱신 |
| [email-dns.md](email-dns.md) | SPF, DKIM, DMARC를 단계별로 적용하기 |
| [check-items.md](check-items.md) | 바깥에서 확인할 수 있는 점검 항목 목록 |

읽는 순서는 쓰는 서버의 `headers/` 문서 → `cookies.md` → `tls.md` → 메일을 보내면 `email-dns.md`입니다.

## 적용하기 전에

- 운영 서버에 바로 넣지 말고 시험 환경에서 먼저 확인하세요. CSP와 HSTS는 잘못 넣으면 사이트가 열리지 않거나 되돌리기 어렵습니다.
- 설정 문법은 서버와 프레임워크 판에 따라 다릅니다. 각 문서 끝의 공식 문서 링크를 함께 확인하세요.
- 예시 도메인 `example.com`은 실제 주소로 바꿔 쓰세요.

## 적용한 뒤 확인

`curl -I https://example.com`으로 응답 헤더를 직접 볼 수 있습니다. 인증서, https 연결, 보안 헤더, 쿠키 설정을 한 화면에서 보고 싶다면 [디코가드](https://guard.dicolab.co.kr)에 주소를 넣어 점검할 수 있습니다. 공개된 응답만 읽으며 공격적인 점검은 하지 않습니다.

## 고칠 곳이 보이면

틀린 설정, 판이 바뀐 문법, 빠진 서버 예시는 이슈나 풀 리퀘스트로 알려 주세요.

## 라이선스

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko). 출처를 밝히면 복사, 수정, 재배포할 수 있습니다.

---

[디코랩](https://dicolab.co.kr)이 관리합니다. 홈페이지 제작과 운영에 관한 글은 [홈페이지 제작 가이드](https://guide.dicolab.co.kr)에 모아 두었습니다.
