# 디코가드 점검 항목

[디코가드](https://guard.dicolab.co.kr)가 확인하는 항목의 이름만 영역별로 정리했습니다. 항목은 서비스 개선에 따라 바뀔 수 있습니다.

## 전송 보안

- HTTPS 연결
- HTTP에서 HTTPS로 이동, 리다이렉트 거치는 횟수
- 인증서 신뢰, 도메인 일치, 유효 기간, 만료 임박
- 인증서 키·서명
- TLS 버전, 구형 TLS 1.0·1.1 허용
- 약한 암호군, SHA-1 암호군, PFS 없는 암호군
- HTTP 버전(HTTP/2·HTTP/3)

## 보안 헤더

- HSTS, 하위 도메인·preload
- Content-Security-Policy(script-src, style-src, object-src)
- X-Frame-Options 또는 frame-ancestors
- X-Content-Type-Options(nosniff)
- Referrer-Policy
- Permissions-Policy
- Cross-Origin-Opener-Policy
- CORS 허용 범위
- X-XSS-Protection
- 로그인 화면 캐시 통제
- 서버·버전 정보 헤더
- 요청 제한 헤더

## 쿠키

- 세션 쿠키 Secure, HttpOnly, SameSite
- 세션 쿠키 도메인 범위, 만료 기간
- 쿠키를 남기는 외부 서비스

## 콘텐츠 무결성

- 혼합 콘텐츠(능동·수동)
- 폼 전송 암호화
- CSRF 토큰 없는 POST 폼
- 비밀번호 칸 자동완성, 비밀번호 전송 방식
- 로그인 폼, 파일 업로드 폼

## 정보 노출

- 이메일 주소, 내부 IP, 서버 경로
- API 키, 개인키, 신용카드 번호
- URL 속 비밀번호·토큰, URL 속 SQL 문
- 오류·디버그 문구, 404 화면
- HTML 주석
- 자바스크립트의 쿠키 참조

## 외부 자원

- 외부 스크립트 출처
- 외부 스크립트 SRI(Subresource Integrity)
- 알려진 악성 스크립트
- 외부 iframe
- 새 창 링크 noopener
- 등록이 끝났거나 DNS에 없는 외부 도메인

## 알려진 취약점·기술 스택

- 화면에 드러난 라이브러리·CMS·서버 버전의 알려진 취약점
- 지원이 끝난 버전
- 사용 중인 기술(CMS, generator 메타 등)

## DNS·메일

- SPF, SPF 정책 강도
- DMARC, DMARC 정책
- MX
- MTA-STS
- CAA
- DNSSEC

## 공개 파일

- robots.txt, sitemap.xml, security.txt

소유 확인을 마친 사이트에서만 보는 항목:

- .git·.svn 저장소 노출
- .env 환경 파일 노출
- DB 백업·덤프 파일 노출
- 폴더 목록 노출
- 남은 설치 폴더
- phpinfo, phpMyAdmin 공개
- 허용 요청 방식(OPTIONS)
- CMS 기본 관리자 주소 공개

## 한국형 법정 표시

- 개인정보처리방침 링크, 처리방침 필수 항목
- 개인정보 보호책임자 표시
- 이용약관 링크
- 사업자 정보
- 쿠키·마케팅 동의 표시
- 주민등록번호 입력란

## 웹 표준 (참고)

- W3C 검사기 결과

## 참고

각 항목의 설정 방법은 이 저장소의 다른 문서를 보세요.

- 보안 헤더: [headers/](headers/)
- 쿠키: [cookies.md](cookies.md)
- 전송 보안: [tls.md](tls.md)
- DNS·메일: [email-dns.md](email-dns.md)
