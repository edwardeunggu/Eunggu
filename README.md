# K-한글 3D 키링 주문 스튜디오

고객이 한글 이름 키링을 직접 디자인하고, 실시간 미리보기로 확인한 뒤, 주문 내용을 복사해 카카오톡으로 보내는 공개 주문 페이지입니다.

- **실제 주소 (GitHub Pages)**: https://edwardeunggu.github.io/Eunggu/
- **저장소**: https://github.com/edwardeunggu/Eunggu
- **게시(Pages) 소스**: `gh-pages` 브랜치 `/` (GitHub Pages가 `gh-pages` 브랜치 푸시로 자동 활성화됨. `main`에도 같은 내용이 있음)
- **구성**: `index.html` (자체 완결형 HTML/CSS/JS, 외부 CDN 없음) + `fonts/` (Google Fonts OFL 4종: Gaegu, Jua, DoHyeon, Black Han Sans)
- **기능**: 실시간 3D 키링 미리보기(고리 구멍 2.8/3.0mm, 윗줄 이름 + ♥ 하트, 아랫줄 선택 문구, 2색 윤곽형/단색 글자일체형, 폰트 4종, 색상 프리셋 6종), `+ 주문 목록에 담기`(localStorage 저장·수정·삭제), `📋 주문 내용 복사하기`(클립보드 실패 시 텍스트 상자 대체 제공)

## 수정 방법

```bash
cd web-keyring-shop
# index.html 등을 고친 뒤
git add -A && git commit -m "..."
git push origin main
git push -f origin main:gh-pages   # 실제 서비스되는 gh-pages 브랜치도 갱신
```

푸시 후 GitHub Pages 빌드가 1분 안팎 걸립니다.
