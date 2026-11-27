# Apache 보안 헤더

`mod_headers`가 켜져 있어야 합니다. `a2enmod headers`로 켤 수 있습니다. 가상 호스트 설정이나 `.htaccess`에 넣습니다.

## 설정

```apache
<IfModule mod_headers.c>
    # HTTPS만 쓰도록 브라우저에 알립니다. 1년.
    Header always set Strict-Transport-Security "max-age=31536000"

    # 허용할 출처를 제한합니다. 처음에는 Report-Only로 시작합니다.
    Header always set Content-Security-Policy-Report-Only "default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'"

    # 다른 사이트가 내 페이지를 프레임에 넣지 못하게 합니다.
    Header always set X-Frame-Options "SAMEORIGIN"

    # 브라우저가 파일 형식을 추측하지 못하게 합니다.
    Header always set X-Content-Type-Options "nosniff"

    # 다른 사이트로 이동할 때 보내는 주소 정보를 줄입니다.
    Header always set Referrer-Policy "strict-origin-when-cross-origin"

    # 쓰지 않는 브라우저 기능을 끕니다.
    Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"

    # 선택: 다른 출처 창과 브라우징 컨텍스트를 분리합니다.
    Header always set Cross-Origin-Opener-Policy "same-origin"
</IfModule>
```

HSTS는 HTTPS 가상 호스트(`<VirtualHost *:443>`)에만 넣으세요. 설정 후 `apachectl configtest`로 확인하고 `systemctl reload apache2`(또는 `httpd`) 합니다.

## CSP를 Report-Only로 시작하기

`Content-Security-Policy-Report-Only`는 차단 없이 위반만 기록합니다. 브라우저 개발자 도구 Console에서 위반을 확인해 정책을 고칩니다. 문제가 없으면 헤더 이름을 `Content-Security-Policy`로 바꿉니다.

## 외부 자원을 쓸 때

쓰는 출처만 해당 지시어에 추가합니다.

```apache
Header always set Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' https://cdn.example.net; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https://maps.example.org; connect-src 'self'; frame-ancestors 'self'"
```

- `script-src`, `style-src`, `font-src`, `img-src`, `connect-src`는 각각 스크립트, CSS, 폰트, 이미지(지도 타일 포함), 통신 대상입니다.
- `'unsafe-inline'`은 가능하면 피하고 nonce나 해시를 씁니다.

## X-Frame-Options와 frame-ancestors

둘 다 프레임 삽입을 제한합니다. 최신 브라우저는 `frame-ancestors`를 우선합니다. 오래된 브라우저를 위해 `X-Frame-Options`도 함께 둡니다.

## 적용 전 주의

- CSP는 사이트를 깨뜨릴 수 있습니다. 인라인 스크립트, 외부 위젯, 결제창이 막힐 수 있으니 Report-Only부터 시작하세요.
- HSTS는 되돌리기 어렵습니다. 처음에는 `max-age=300`으로 시험하고 점차 늘리세요.
- `includeSubDomains`와 `preload`는 모든 하위 도메인이 HTTPS일 때만 씁니다. preload 목록에서 빼는 데는 오래 걸립니다.
- `Header set`은 기존 값을 덮어쓰고 `Header add`는 값을 추가합니다. 앱이 이미 같은 헤더를 보내면 `set`을 쓰세요.
- `.htaccess`에 넣으면 `AllowOverride`가 허용되어 있어야 동작합니다.

## 공식 문서

- [Apache mod_headers](https://httpd.apache.org/docs/2.4/mod/mod_headers.html)
- [MDN Content-Security-Policy](https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Security-Policy)
- [MDN Strict-Transport-Security](https://developer.mozilla.org/docs/Web/HTTP/Headers/Strict-Transport-Security)
