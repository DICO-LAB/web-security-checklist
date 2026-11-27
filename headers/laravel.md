# Laravel 미들웨어로 보안 헤더 붙이기

앱에서 헤더를 붙이는 방법입니다. 웹 서버(nginx, Apache) 설정을 바꿀 수 없을 때 씁니다. 같은 헤더를 서버와 앱 양쪽에서 보내면 중복되므로 한쪽에서만 설정하세요.

## 미들웨어 만들기

```bash
php artisan make:middleware SecurityHeaders
```

`app/Http/Middleware/SecurityHeaders.php`

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class SecurityHeaders
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        // HTTPS만 쓰도록 브라우저에 알립니다. 1년.
        if ($request->isSecure()) {
            $response->headers->set('Strict-Transport-Security', 'max-age=31536000');
        }

        // 처음에는 Report-Only로 시작합니다.
        $response->headers->set(
            'Content-Security-Policy-Report-Only',
            "default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'"
        );

        // 프레임 삽입을 같은 출처로 제한합니다.
        $response->headers->set('X-Frame-Options', 'SAMEORIGIN');

        // 파일 형식 추측을 막습니다.
        $response->headers->set('X-Content-Type-Options', 'nosniff');

        // 다른 사이트로 보내는 주소 정보를 줄입니다.
        $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');

        // 쓰지 않는 브라우저 기능을 끕니다.
        $response->headers->set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');

        // 선택
        $response->headers->set('Cross-Origin-Opener-Policy', 'same-origin');

        return $response;
    }
}
```

## 등록하기

Laravel 11 이상은 `bootstrap/app.php`에 등록합니다.

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->append(\App\Http\Middleware\SecurityHeaders::class);
})
```

Laravel 10 이하는 `app/Http/Kernel.php`의 `$middleware` 배열에 클래스를 추가합니다.

```php
protected $middleware = [
    // ...
    \App\Http\Middleware\SecurityHeaders::class,
];
```

전역 미들웨어로 등록하면 API와 정적 응답에도 붙습니다. 웹 화면에만 붙이려면 `web` 그룹에 추가하세요.

## 프록시 뒤에서 HTTPS 판단하기

로드밸런서나 Cloudflare 뒤에서는 `$request->isSecure()`가 `false`일 수 있습니다. `TrustProxies` 설정으로 `X-Forwarded-Proto`를 신뢰하도록 해야 HSTS가 붙습니다.

## 외부 자원을 쓸 때

쓰는 출처만 추가합니다.

```php
"default-src 'self'; script-src 'self' https://cdn.example.net; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https://maps.example.org; connect-src 'self'; frame-ancestors 'self'"
```

Vite나 Blade 인라인 스크립트를 쓰면 nonce가 필요할 수 있습니다. 위반 보고를 보고 단계적으로 맞추세요. Report-Only가 문제 없이 지나간 뒤 `Content-Security-Policy`로 바꿉니다.

## 적용 전 주의

- CSP는 사이트를 깨뜨릴 수 있습니다. 관리자 화면, 결제창, 외부 위젯을 꼭 확인하세요.
- HSTS는 되돌리기 어렵습니다. 처음에는 `max-age=300`으로 시험하세요. `includeSubDomains`와 `preload`는 모든 하위 도메인이 HTTPS일 때만 씁니다.
- 로컬 개발 환경(HTTP)에서는 HSTS를 붙이지 않도록 `isSecure()` 조건을 유지하세요.

## 공식 문서

- [Laravel Middleware](https://laravel.com/docs/middleware)
- [MDN Content-Security-Policy](https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Security-Policy)
- [MDN Strict-Transport-Security](https://developer.mozilla.org/docs/Web/HTTP/Headers/Strict-Transport-Security)
