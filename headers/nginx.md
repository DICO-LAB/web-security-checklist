# nginx 보안 헤더

`server` 블록 안에 넣습니다. `always`를 붙여야 4xx, 5xx 응답에도 헤더가 붙습니다.

## 설정

```nginx
server {
    listen 443 ssl;
    http2 on;            # nginx 1.25.1 이상. 그보다 낮으면 이 줄을 빼고 listen 443 ssl http2; 로 씁니다.
    server_name example.com;

    ssl_certificate     /etc/ssl/example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/example.com/privkey.pem;

    # HTTPS만 쓰도록 브라우저에 알립니다. 1년.
    add_header Strict-Transport-Security "max-age=31536000" always;

    # 허용할 출처를 제한합니다. 처음에는 Report-Only로 시작합니다.
    add_header Content-Security-Policy-Report-Only "default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'" always;

    # 다른 사이트가 내 페이지를 프레임에 넣지 못하게 합니다.
    add_header X-Frame-Options "SAMEORIGIN" always;

    # 브라우저가 파일 형식을 추측하지 못하게 합니다.
    add_header X-Content-Type-Options "nosniff" always;

    # 다른 사이트로 이동할 때 보내는 주소 정보를 줄입니다.
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # 쓰지 않는 브라우저 기능을 끕니다.
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # 선택: 다른 출처 창과 브라우징 컨텍스트를 분리합니다.
    add_header Cross-Origin-Opener-Policy "same-origin" always;
}
```

설정 후 `nginx -t`로 문법을 확인하고 `nginx -s reload` 합니다.

## CSP를 Report-Only로 시작하기

`Content-Security-Policy-Report-Only`는 차단하지 않고 위반만 콘솔에 기록합니다. 브라우저 개발자 도구의 Console에서 위반 내용을 보고 정책을 고칩니다. 며칠 지켜본 뒤 문제가 없으면 헤더 이름을 `Content-Security-Policy`로 바꿉니다.

## 외부 자원을 쓸 때

외부 스크립트, 폰트, 지도를 쓰면 해당 출처를 허용해야 합니다. 쓰는 것만 추가하세요.

```nginx
add_header Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' https://cdn.example.net; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https://maps.example.org; connect-src 'self'; frame-ancestors 'self'" always;
```

- `script-src`: 스크립트 출처
- `style-src`: CSS 출처
- `font-src`: 폰트 파일 출처
- `img-src`: 이미지 출처. 지도 타일도 여기에 포함됩니다.
- `connect-src`: fetch, XHR, WebSocket 대상
- `frame-src`: 내 페이지에 넣는 iframe 출처
- `'unsafe-inline'`은 가능하면 피합니다. 인라인 스크립트는 nonce나 해시로 허용하는 방법이 있습니다.

## X-Frame-Options와 frame-ancestors

둘 다 프레임 삽입을 제한합니다. 최신 브라우저는 CSP의 `frame-ancestors`를 우선합니다. 오래된 브라우저를 위해 `X-Frame-Options`도 같이 둡니다. 다른 출처에 의도적으로 프레임을 허용할 때는 `frame-ancestors https://partner.example.com`처럼 적습니다.

## 적용 전 주의

- CSP는 사이트를 깨뜨릴 수 있습니다. 인라인 스크립트, 외부 위젯, 결제창, 채팅 위젯이 막힐 수 있습니다. 반드시 Report-Only부터 시작하세요.
- HSTS는 한 번 적용하면 브라우저가 기간 동안 기억합니다. 처음에는 `max-age=300` 정도로 시험하고 점차 늘리세요.
- `includeSubDomains`와 `preload`는 모든 하위 도메인이 HTTPS일 때만 씁니다. preload 목록에서 빼는 일은 오래 걸리고 되돌리기 어렵습니다.
- `add_header`는 하위 블록(`location`)에 `add_header`가 하나라도 있으면 상위 블록 값을 물려받지 않습니다. `location` 안에서 헤더를 따로 쓴다면 필요한 헤더를 다시 적으세요.
- 프록시 뒤에 있는 앱이 같은 헤더를 이미 보내면 중복됩니다. `curl -I`로 확인하세요.

## 공식 문서

- [nginx ngx_http_headers_module](https://nginx.org/en/docs/http/ngx_http_headers_module.html)
- [MDN Content-Security-Policy](https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Security-Policy)
- [MDN Strict-Transport-Security](https://developer.mozilla.org/docs/Web/HTTP/Headers/Strict-Transport-Security)
