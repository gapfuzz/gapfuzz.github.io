# GapFuzz 프로젝트 사이트

https://gapfuzz.github.io/

프로젝트 소개, 최종 실험 결과, 아키텍처와 재현 방법을 제공합니다. 개발 단계의 진단 예시는 `analyzer.html`에서 볼 수 있습니다.

원본 소스와 빌드 절차는 [gapfuzz/Gapfuzz의 site/](https://github.com/gapfuzz/Gapfuzz/tree/main/site)에 있습니다. 이 저장소의 HTML은 생성물이므로, 원본을 수정한 뒤 `python3 site/build_site.py`로 다시 만들고 배포 파일을 동기화하세요.

- `index.html`: 최종 결과와 프로젝트 안내
- `styles.css`, `app.js`: 반응형 화면과 비교 조건 전환
- `analyzer.html`: 개발 단계 진단 예시와 로컬 결과 뷰어
- `.nojekyll`: 생성된 파일을 그대로 제공

GitHub Pages는 `main` 브랜치 루트에서 배포합니다.
