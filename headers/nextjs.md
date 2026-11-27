# Next.js 보안 헤더

`next.config.js`의 `headers()`로 설정합니다. Vercel 등 호스팅 설정이나 앞단 서버에서 이미 헤더를 붙이고 있다면 중복을 확인하세요.

## 설정

```js
// next.config.js
const securityHeaders = [
  // HTTPS만 쓰도록 브라우저에 알립니다. 1년.
  { key: 'Strict-Transport-Security', value: 'max-age=31536000' },

  // 처음에는 Report-Only로 시작합니다.
  {
    key: 'Content-Security-Policy-Report-Only',
    value:
      "default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'",
  },

  // 프레임 삽입을 같은 출처로 제한합니다.
  { key: 'X-Frame-Options', value: 'SAMEORIGIN' },

  // 파일 형식 추측을 막습니다.
  { key: 'X-Content-Type-Options', value: 'nosniff' },

  // 다른 사이트로 보내는 주소 정보를 줄입니다.
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },

  // 쓰지 않는 브라우저 기능을 끕니다.
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },

  // 선택
  { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
];

/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: securityHeaders,
      },
    ];
  },
};

module.exports = nextConfig;
```

`next.config.mjs`를 쓴다면 `export default nextConfig;`로 바꾸세요. 설정을 바꾼 뒤에는 개발 서버를 다시 시작해야 합니다.

## CSP와 Next.js

Next.js는 페이지에 인라인 스크립트를 넣습니다. 그래서 위 예시의 `script-src 'self'`만으로는 개발 모드나 일부 페이지에서 위반이 날 수 있습니다. 이 경우 두 가지 방법이 있습니다.

- 위반 보고를 보면서 필요한 항목만 추가합니다.
- 미들웨어(`middleware.ts`)에서 요청마다 nonce를 만들어 CSP에 넣습니다. 자세한 방법은 Next.js 공식 문서의 Content Security Policy 항목을 따르세요.

개발 모드(`next dev`)는 `eval`을 쓰므로 CSP 시험은 `next build` 후 `next start`로 하는 편이 정확합니다.

## 외부 자원을 쓸 때

쓰는 출처만 추가합니다.

```js
"default-src 'self'; script-src 'self' https://cdn.example.net; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https://maps.example.org; connect-src 'self'; frame-ancestors 'self'"
```

`next/font`를 쓰면 폰트가 빌드 때 자기 출처로 복사되어 `font-src` 외부 허용이 필요 없습니다.

## 적용 전 주의

- CSP는 사이트를 깨뜨릴 수 있습니다. Report-Only로 먼저 보고, 로그인과 결제 흐름까지 눌러 보세요.
- HSTS는 되돌리기 어렵습니다. 처음에는 `max-age=300`으로 시험하세요. `includeSubDomains`와 `preload`는 모든 하위 도메인이 HTTPS일 때만 씁니다.
- `headers()`는 정적 파일과 페이지에 모두 적용됩니다. 특정 경로만 다르게 하려면 `source`를 나누세요.

## 공식 문서

- [Next.js headers](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers)
- [Next.js Content Security Policy](https://nextjs.org/docs/app/guides/content-security-policy)
- [MDN Content-Security-Policy](https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Security-Policy)
