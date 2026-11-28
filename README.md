# 오주중1 2학기 기말고사 공부카드

2026학년도 오주중학교 1학년 2학기 기말고사(11/30 과학·도덕·수학, 12/1 국어·영어·사회) 대비용 단일 HTML 학습 앱입니다.

- 공부카드 66개 (만능 질문 10 + 공지 점검 3 + 과목별 + 사진/D-day)
- 질문 속 `【...】` 빈칸을 카드 안에서 단원 칩·입력으로 채우면 질문 본문·복사 텍스트·ChatGPT 링크가 함께 바뀝니다.
- 핵심 문제풀이 36문항 (과학 8 · 도덕 7 · 수학 6 · 국어 5 · 영어 5 · 사회 5, 서답형 2문항 포함)
- 공부 완료·복습 횟수·최근 본 카드·퀴즈 기록은 브라우저 localStorage에 저장되며, 「기록 복사/불러오기」로 백업·복원할 수 있습니다.

파일 하나로 동작합니다(`index.html`). 외부 라이브러리·폰트·이미지 의존 없음.

## 배포 메모

- 공개 주소: https://vovo0330.github.io/oju-mid1-final/
- GitHub Pages는 이 저장소의 **`gh-pages` 브랜치(/(root))** 에서 배포됩니다. `main`에도 같은 파일이 있으니, 내용을 고칠 때는 두 브랜치에 모두 반영하세요.
  ```
  git add -A && git commit -m "수정 내용"
  git push origin main
  git push origin main:gh-pages
  ```
- 빌드 원본은 `handoffs/📱-오주중1-기말고사-클릭형-웹앱-제작/build/`(build.py, app.js, app.css, cards_*.py, fill_spec.py, quiz_data.py)이고, `python3 build.py`가 `downloads/오주중1-기말고사-공부앱.html`을 만듭니다. 이 파일을 `index.html`로 복사해 배포합니다.
- 다른 호스팅(inplain.app 등)은 HTML을 샌드박스 iframe으로 띄워 localStorage가 막히므로, 기록 저장이 필요하면 이 Pages 주소를 사용하세요.
