# Raylee Studio — raylee123456.github.io

Raylee Studio의 루트 사이트(사용자 사이트 저장소)입니다. 무료 마진 계산기 두 개로 연결되는 랜딩 페이지와
개인정보처리방침을 제공합니다. 정적 HTML/CSS만 사용하며 빌드 단계가 없습니다.

- 라이브: https://raylee123456.github.io/
- 연결된 도구
  - 셀러 마진 계산기: https://raylee123456.github.io/seller-margin-calc/
  - Amazon FBA Margin Calculator: https://raylee123456.github.io/amazon-margin-calc/
- 호스팅: GitHub Pages (`main` 브랜치 / 루트)

## 구조

```
index.html            랜딩 페이지 (두 계산기 카드, Raylee Studio 소개, 문의)
privacy.html          개인정보처리방침 (Google AdSense 쿠키 고지 포함)
404.html              오류 페이지
robots.txt            검색 로봇 정책 + 루트 사이트맵
sitemap.xml           색인 대상 URL
assets/style.css      공통 스타일 (라이트/다크 모드, 반응형)
assets/favicon.svg    Raylee Studio 파비콘
.nojekyll             GitHub Pages Jekyll 처리 생략
```

## Google AdSense 승인 후 할 일

1. 루트에 `ads.txt`를 추가합니다.
   ```
   google.com, pub-발급받은퍼블리셔ID, DIRECT, f08c47fec0942fa0
   ```
2. `index.html`·`privacy.html` `<head>`의 AdSense 주석을 풀고 `ca-pub-XXXXXXXXXXXXXXXX`를 발급받은
   퍼블리셔 ID로 바꿉니다.
3. 각 계산기 저장소(`seller-margin-calc`, `amazon-margin-calc`)의 안내에 따라 같은 퍼블리셔 ID를
   적용합니다.
4. `privacy.html`의 "현재 이 사이트에는 광고가 게재되지 않습니다" 안내 문구와 시행일을 갱신합니다.

광고는 승인 전까지 어떤 코드도 넣지 않습니다.

## 로컬 미리보기

```sh
python3 -m http.server 8000
# http://localhost:8000/
```
