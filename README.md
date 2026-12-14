# GapFuzz 프로젝트 사이트

https://gapfuzz.github.io/

메인 홈은 핵심 소개와 빠른 시작으로 구성합니다. 메뉴에서 프로젝트 배경, A·B·C 실험 결과, 전체 아키텍처·검증 루프, 프로젝트 자료를 각각 확인할 수 있습니다.

원본 소스와 빌드 절차는 [gapfuzz/Gapfuzz의 site/](https://github.com/gapfuzz/Gapfuzz/tree/main/site)에 있습니다. 이 저장소의 HTML은 생성물이므로 원본을 수정한 뒤 `python3 site/build_site.py`로 다시 만들고 배포 파일을 동기화하세요.

- `index.html`: 홈과 메뉴별 상세 화면
- `styles.css`, `app.js`: 반응형 도식, 비교 조건 전환, 마우스 반응과 동작 줄이기 지원
- `assets/`: 사각지대 재디자인 이미지, 메인 벡터 장식, 글꼴·라이선스
- `.nojekyll`: 생성된 파일을 그대로 제공

실험 그래프는 원본 기록으로 생성하며, 1시간 반복 실험과 24시간 단일 실험을 구분합니다. 이미지·도식 제작 기록과 출처는 [ASSETS.md](https://github.com/gapfuzz/Gapfuzz/blob/main/site/ASSETS.md)에 있습니다.

GitHub Pages는 `main` 브랜치 루트에서 배포합니다. 진단 예시 페이지는 삭제했습니다.
