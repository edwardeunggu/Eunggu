# K-한글 3D 굿즈 스튜디오 (K-Hangul 3D Goods Studio)

고객이 한글 이름 열쇠고리 · 냉장고 자석 · 가방택 · 탁상 명패를 직접 디자인하고, 실시간 미리보기로 확인한 뒤, 주문 내용을 복사해 카카오톡으로 보내는 공개 주문 페이지입니다. 한국어 / English 전환을 지원합니다.

- **실제 주소 (GitHub Pages)**: https://edwardeunggu.github.io/Eunggu/
- **저장소**: https://github.com/edwardeunggu/Eunggu
- **게시(Pages) 소스**: `gh-pages` 브랜치 `/` (GitHub Pages가 `gh-pages` 브랜치 푸시로 자동 활성화됨. `main`에도 같은 내용이 있음)
- **구성**: `index.html` (자체 완결형 HTML/CSS/JS, 외부 CDN 없음) + `fonts/` (Google Fonts OFL 4종: Gaegu, Jua, DoHyeon, Black Han Sans) + `.nojekyll`
- **미리보기 예시 값**: `김하늘` / `714-000-0000` (더미 값. 실제 개인정보 아님)

## 제품 탭 3종 (공통 미리보기 · 글씨체 · 색상 · 주문 목록 공유)

1. **🔑 이름 열쇠고리 (Name Keyring)** — 2색 윤곽형 / 단색 글자일체형, 윗줄 이름 + ♥ 하트, 아랫줄 문구(선택), 고리 구멍 `2.8mm / 3.0mm`
2. **🧲 자석 · 가방택 (Magnet · Bag Tag)** — 냉장고 자석(자석 매립 · 구멍 없음) / 가방택(4.0mm 스트랩 홀) 전환, 문구 + ♥ 하트, 인기 문구 칩
3. **✨ 탁상 명패 (Desk Plaque)** — 빠른 문구 4종(`💖 고린도전서 13장 하트 명패` · `📖 "하나님은 사랑이시라!"` · `🌟 "올해도 정말 잘 해냈어요!"` · `🙏 "감사합니다. 따뜻했습니다."`) + 직접 문구 입력, 하트 모양 워드아트 / 받침대가 있는 탁상 명패 미리보기

공통: 글씨체 4종, 색상 프리셋 6종, `+ 주문 목록에 담기`(localStorage 저장·수정·삭제, 이전 v1 열쇠고리 목록 자동 이전), `📋 주문 내용 복사하기`(클립보드 실패 시 텍스트 상자 대체 제공), 한국어 / EN 전환.

## 수정 방법

```bash
cd web-keyring-shop
# index.html 등을 고친 뒤
git add -A && git commit -m "..."
git push origin main
git push -f origin main:gh-pages   # 실제 서비스되는 gh-pages 브랜치도 갱신
```

푸시 후 GitHub Pages 빌드가 1분 안팎 걸립니다.
