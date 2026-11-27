# 쿠키 보안 속성

세션 쿠키와 로그인 쿠키에는 세 가지 속성을 기본으로 붙입니다.

| 속성 | 의미 |
|---|---|
| `Secure` | HTTPS 연결에서만 쿠키를 보냅니다. |
| `HttpOnly` | JavaScript(`document.cookie`)에서 읽지 못하게 합니다. |
| `SameSite` | 다른 사이트에서 시작된 요청에 쿠키를 보낼지 정합니다. `Lax`, `Strict`, `None`이 있습니다. |

- `Lax`: 일반 링크 이동에는 보내고, 다른 사이트의 POST 등에는 보내지 않습니다. 대부분의 사이트에 알맞습니다.
- `Strict`: 같은 사이트에서 시작한 요청에만 보냅니다. 외부 링크로 들어오면 로그인이 풀린 것처럼 보일 수 있습니다.
- `None`: 항상 보냅니다. 반드시 `Secure`와 함께 써야 하며, 다른 사이트 안에 넣는 위젯 등에만 씁니다.

## 응답 헤더 형태

```text
Set-Cookie: session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

## PHP

세션 쿠키는 `php.ini`에서 설정합니다.

```ini
session.cookie_secure = 1
session.cookie_httponly = 1
session.cookie_samesite = "Lax"
```

코드에서 직접 설정할 때(PHP 7.3 이상):

```php
session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
session_start();

setcookie('theme', 'dark', [
    'expires' => time() + 86400,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

## Laravel

`config/session.php`에서 설정하거나 `.env`로 지정합니다.

```php
'secure' => env('SESSION_SECURE_COOKIE', true),
'http_only' => true,
'same_site' => 'lax',
```

```env
SESSION_SECURE_COOKIE=true
```

개별 쿠키를 만들 때:

```php
return response('ok')->cookie(
    'theme', 'dark', 60, '/', null, true, true, false, 'lax'
);
```

인자 순서는 이름, 값, 분, 경로, 도메인, secure, httpOnly, raw, sameSite 입니다.

## Express

`express-session`을 쓰는 경우:

```js
app.set('trust proxy', 1); // 프록시 뒤에서 secure 쿠키를 쓰려면 필요

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,
    httpOnly: true,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 24,
  },
}));
```

일반 쿠키:

```js
res.cookie('theme', 'dark', {
  secure: true,
  httpOnly: true,
  sameSite: 'lax',
});
```

## Next.js

Route Handler 또는 Server Action에서 `cookies()`를 씁니다.

```ts
import { cookies } from 'next/headers';

export async function POST() {
  const token = 'example-session-id'; // 예시 값. 실제로는 로그인 처리에서 만든 값을 씁니다.
  const store = await cookies();
  store.set('session', token, {
    secure: true,
    httpOnly: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 24,
  });
  return Response.json({ ok: true });
}
```

Next.js 14 이하는 `cookies()`를 `await` 없이 호출합니다.

## 적용 전 주의

- `Secure`를 붙이면 HTTP로 접속하는 개발 환경에서 쿠키가 저장되지 않습니다. 개발 환경에서는 환경 변수로 값을 나누세요.
- 프론트엔드 JavaScript가 읽어야 하는 쿠키에는 `HttpOnly`를 붙일 수 없습니다. 읽을 필요가 없는지 먼저 확인하세요.
- `SameSite=Strict`는 외부 링크로 들어온 첫 요청에 로그인 쿠키가 빠집니다. 일반적으로는 `Lax`를 권장합니다.
- 이미 발급된 쿠키는 속성을 바꿔도 바로 바뀌지 않습니다. 재로그인 후 확인하세요.

## 공식 문서

- [MDN Set-Cookie](https://developer.mozilla.org/docs/Web/HTTP/Headers/Set-Cookie)
- [PHP 세션 설정](https://www.php.net/manual/en/session.configuration.php)
- [Laravel Session](https://laravel.com/docs/session)
- [Next.js cookies](https://nextjs.org/docs/app/api-reference/functions/cookies)
