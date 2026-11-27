# Cloudflare 보안 헤더와 TLS 설정

Cloudflare 대시보드에서 설정합니다. 메뉴 이름은 시기에 따라 바뀔 수 있으니 화면과 공식 문서를 함께 확인하세요.

## 1. 최소 TLS 버전 1.2

1. 도메인을 선택합니다.
2. SSL/TLS > Edge Certificates 로 이동합니다.
3. Minimum TLS Version 을 `TLS 1.2`로 설정합니다.

TLS 1.0, 1.1은 쓰지 않습니다. 아주 오래된 기기에서 접속이 안 될 수 있지만 대부분의 환경에서는 문제가 없습니다.

SSL/TLS > Overview 에서 암호화 모드는 `Full (strict)`를 권장합니다. 원본 서버에 유효한 인증서가 있어야 합니다.

## 2. HSTS

1. SSL/TLS > Edge Certificates 로 이동합니다.
2. HTTP Strict Transport Security (HSTS) 에서 Enable HSTS 를 누릅니다.
3. 안내를 읽고 설정합니다.

| 항목 | 처음 시험 | 안정된 뒤 |
|---|---|---|
| Max Age Header | 5분 또는 1주 | 6개월 이상(1년 권장) |
| Include subdomains | 끔 | 모든 하위 도메인이 HTTPS일 때만 켬 |
| Preload | 끔 | 충분히 확인한 뒤에만 켬 |
| No-Sniff Header | 켬 | 켬 |

No-Sniff Header를 켜면 `X-Content-Type-Options: nosniff`도 함께 붙습니다.

## 3. 나머지 헤더: Transform Rules

1. Rules > Transform Rules 로 이동합니다.
2. Modify Response Header 에서 Create rule 을 누릅니다.
3. 규칙 이름을 정하고 적용 범위를 `All incoming requests`로 둡니다.
4. Modify response header 에서 Operation 을 `Set static`으로 하고 아래 헤더를 하나씩 추가합니다.

| Header name | Value |
|---|---|
| `Content-Security-Policy-Report-Only` | `default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `Cross-Origin-Opener-Policy` (선택) | `same-origin` |

5. Deploy 를 누릅니다.

## CSP를 Report-Only로 시작하기

처음에는 `Content-Security-Policy-Report-Only`로 넣고 브라우저 개발자 도구 Console 에서 위반을 확인합니다. 문제가 없으면 헤더 이름을 `Content-Security-Policy`로 바꿉니다. 외부 스크립트, 폰트, 지도를 쓰면 해당 출처를 `script-src`, `font-src`, `img-src` 등에 추가해야 합니다.

## 적용 전 주의

- 원본 서버도 같은 헤더를 보내면 중복될 수 있습니다. Transform Rule 의 `Set static`은 기존 값을 덮어씁니다.
- CSP는 사이트를 깨뜨릴 수 있습니다. Cloudflare 가 삽입하는 스크립트(분석, 봇 관련 기능 등)를 쓴다면 위반 보고에 나타나는지 확인하세요.
- HSTS 는 되돌리기 어렵습니다. Max Age 를 짧게 시작하고 `includeSubDomains`, `preload` 는 마지막에 켜세요. preload 목록에서 빼는 데는 오래 걸립니다.
- HSTS 를 켜기 전에 Always Use HTTPS 와 원본 서버 HTTPS 가 정상인지 먼저 확인하세요.

## 공식 문서

- [Cloudflare Minimum TLS version](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls/)
- [Cloudflare HTTP Strict Transport Security](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/http-strict-transport-security/)
- [Cloudflare Modify Response Header](https://developers.cloudflare.com/rules/transform/response-header-modification/)
