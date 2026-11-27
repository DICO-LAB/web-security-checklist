# 메일 DNS: SPF, DKIM, DMARC

내 도메인 이름으로 메일을 보내는 서버를 DNS에 알려 두면 발신자 사칭을 줄일 수 있습니다. 세 가지는 함께 씁니다.

| 항목 | 하는 일 |
|---|---|
| SPF | 이 도메인으로 메일을 보낼 수 있는 서버를 선언합니다. |
| DKIM | 메일에 전자 서명을 붙이고 공개키를 DNS에 둡니다. |
| DMARC | SPF, DKIM 결과가 맞지 않을 때 어떻게 처리할지 정하고, 보고서를 받습니다. |

아래 값은 모두 예시입니다. 실제 값은 쓰는 메일 서비스(예: 호스팅 업체, 업무용 메일, 발송 서비스)의 안내를 따르세요.

## SPF

도메인 루트에 TXT 레코드를 하나만 둡니다.

```text
호스트: @
유형:   TXT
값:     v=spf1 include:_spf.mail-provider.example ip4:203.0.113.10 ~all
```

- `include:`는 메일 서비스가 안내한 값을 넣습니다.
- `ip4:`는 직접 운영하는 메일 서버 주소입니다.
- 끝의 `~all`은 목록 밖 서버를 의심 처리(softfail), `-all`은 거부(fail)입니다. 처음에는 `~all`로 시작하세요.
- SPF 레코드는 도메인당 하나만 둡니다. 두 개면 둘 다 무효가 될 수 있습니다.
- DNS 조회가 10번을 넘으면 오류가 납니다. `include`를 너무 많이 쓰지 마세요.

## DKIM

메일 서비스가 키를 발급해 줍니다. 안내받은 이름과 값을 TXT(또는 CNAME)로 등록합니다.

```text
호스트: selector1._domainkey
유형:   TXT
값:     v=DKIM1; k=rsa; p=MIIBIjANBgkqh...(공개키)
```

- `selector1`은 서비스마다 다릅니다. 안내에 나온 이름을 그대로 쓰세요.
- 값이 길어 DNS 화면에서 잘리거나 따옴표 처리가 다를 수 있습니다. 붙여 넣은 뒤 다시 조회해 확인하세요.
- 서비스가 CNAME으로 안내하면 CNAME으로 등록합니다.

## DMARC

`_dmarc` 이름에 TXT 레코드를 둡니다.

```text
호스트: _dmarc
유형:   TXT
값:     v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r
```

- `p`: 처리 방식. `none`, `quarantine`, `reject`
- `rua`: 집계 보고서를 받을 주소. 이 주소로 보고서 메일이 계속 들어옵니다. 따로 받을 주소를 만드세요.
- `adkim`, `aspf`: `r`은 완화(relaxed), `s`는 엄격(strict)입니다.

### 단계별 적용

처음부터 `reject`로 두면 정상 메일이 차단될 수 있습니다. 보고서를 보면서 올리세요.

1. `p=none`: 처리하지 않고 보고서만 받습니다. 2~4주 동안 어떤 서버가 내 도메인으로 보내는지 파악합니다.
2. 정상 발송 서버(홈페이지 폼 메일, 뉴스레터, 업무 메일 등)가 모두 SPF 또는 DKIM을 통과하는지 확인하고 빠진 것을 등록합니다.
3. `p=quarantine`: 실패한 메일을 스팸함으로 보냅니다. 필요하면 `pct=25`처럼 일부 비율만 먼저 적용합니다.
4. 문제가 없으면 `pct=100`으로 올립니다.
5. `p=reject`: 실패한 메일을 거부합니다.

```text
v=DMARC1; p=quarantine; pct=25; rua=mailto:dmarc-reports@example.com
v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com
```

## 확인 방법

```bash
dig +short TXT example.com
dig +short TXT selector1._domainkey.example.com
dig +short TXT _dmarc.example.com
```

실제로 메일을 보내 보고, 받은 메일의 원문 헤더에서 `spf=pass`, `dkim=pass`, `dmarc=pass`를 확인하세요.

## 적용 전 주의

- 한 도메인으로 여러 서비스가 메일을 보내는 경우가 많습니다(쇼핑몰 알림, 뉴스레터, 업무 메일). 하나라도 빠지면 그 메일이 스팸 처리될 수 있습니다.
- DNS 변경은 반영에 시간이 걸립니다. TTL이 지난 뒤 확인하세요.
- 메일을 보내지 않는 도메인은 `v=spf1 -all`과 `p=reject`로 막아 두는 방법이 있습니다.

## 공식 문서

- [RFC 7208 (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 6376 (DKIM)](https://www.rfc-editor.org/rfc/rfc6376)
- [RFC 7489 (DMARC)](https://www.rfc-editor.org/rfc/rfc7489)
