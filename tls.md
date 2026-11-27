# TLS 설정

HTTPS 연결에서 쓸 프로토콜 버전과 암호 방식을 정합니다. 기본 원칙은 두 가지입니다.

- TLS 1.2 이상만 허용합니다. SSLv3, TLS 1.0, 1.1은 끕니다.
- 오래된 암호 스위트(RC4, 3DES, CBC 계열 일부, 익스포트급)를 쓰지 않습니다.

## nginx

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;

ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
```

- `ssl_ciphers`는 TLS 1.2에만 적용됩니다. TLS 1.3 암호는 자동으로 안전한 것만 쓰입니다.

OCSP stapling(선택): 인증서에 OCSP 주소가 있을 때만 켭니다. Let's Encrypt 인증서는 2025년에 OCSP를 끝내서 켜도 쓰이지 않고 경고만 남습니다.

```nginx
ssl_stapling on;
ssl_stapling_verify on;
resolver 1.1.1.1 8.8.8.8 valid=300s;
resolver_timeout 5s;
```

## Apache

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
SSLHonorCipherOrder off
SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
SSLSessionTickets off
```

`SSLProtocol`의 `+TLSv1.3`은 OpenSSL 1.1.1 이상, Apache 2.4.36 이상에서 동작합니다.

설정 후 문법을 확인하고 다시 불러옵니다.

```bash
nginx -t && nginx -s reload
apachectl configtest && systemctl reload apache2
```

## Cloudflare

Cloudflare를 앞에 쓰면 방문자와 맺는 TLS는 Cloudflare가 처리합니다. 대시보드 SSL/TLS > Edge Certificates 에서 Minimum TLS Version 을 `TLS 1.2`로 올리세요. 원본 서버까지의 구간도 위 설정을 따로 적용하고, SSL/TLS 모드는 `Full (strict)`를 권장합니다. 자세한 단계는 [headers/cloudflare.md](headers/cloudflare.md)를 보세요.

## 인증서 자동 갱신 확인

인증서 만료는 가장 흔한 HTTPS 장애입니다. 자동 갱신이 실제로 동작하는지 확인하세요.

Let's Encrypt(certbot) 사용 시:

```bash
# 갱신 예행 연습 (실제 갱신하지 않음)
sudo certbot renew --dry-run

# 갱신 예약 확인
systemctl list-timers | grep certbot
```

현재 인증서 만료일 확인:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates
```

확인할 것:

- `--dry-run`이 오류 없이 끝나는지
- 갱신 후 웹 서버가 새 인증서를 다시 불러오는지 (`--deploy-hook "systemctl reload nginx"` 등)
- 만료 알림 메일을 받을 수 있는 주소가 등록되어 있는지
- 인증서에 `www`와 하위 도메인이 모두 포함되어 있는지

## 적용 전 주의

- 오래된 기기나 오래된 앱(예: 구형 안드로이드, 오래된 결제·연동 시스템)이 TLS 1.0/1.1만 지원하면 접속이 끊깁니다. 접속 로그로 영향을 먼저 확인하세요.
- 암호 스위트 목록은 시간이 지나며 권장이 바뀝니다. 적용 전에 Mozilla SSL Configuration Generator 같은 공신력 있는 자료로 현재 권장 값을 다시 확인하세요.
- 설정을 바꾼 뒤에는 실제 브라우저와 `curl -I https://example.com`으로 접속을 시험하세요.

## 공식 문서

- [nginx ngx_http_ssl_module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
- [Apache mod_ssl](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html)
- [Cloudflare Minimum TLS version](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls/)
- [MDN Transport Layer Security](https://developer.mozilla.org/docs/Web/Security/Transport_Layer_Security)
