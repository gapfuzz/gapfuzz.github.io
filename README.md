# GapFuzz 프로젝트 사이트

https://gapfuzz.github.io/

메인 홈은 핵심 소개와 빠른 시작으로 구성합니다. 상단 Overview · How It Works · Results · Resources 탭에서 배경, 아키텍처·검증 루프, A·B·C 실험 결과, 프로젝트 자료를 각각 확인할 수 있습니다.

원본 소스와 빌드 절차는 [gapfuzz/Gapfuzz의 site/](https://github.com/gapfuzz/Gapfuzz/tree/main/site)에 있습니다. 이 저장소의 HTML은 생성물이므로 원본을 수정한 뒤 `python3 site/build_site.py`로 다시 만들고 배포 파일을 동기화하세요.

- `index.html`: 홈과 상단 탭별 상세 화면
- `styles.css`, `app.js`: 16px 본문, 민트 강조, 반응형 도식·자동 스캔·차단/도달 상태 전환, 일시정지와 동작 줄이기 지원
- `assets/`: 메인 스캔·사각지대 도달 벡터 도식, 1200×630 공유 미리보기, 글꼴·라이선스
- `.nojekyll`: 생성된 파일을 그대로 제공

실험 그래프는 원본 기록으로 생성하며, 1시간 반복 실험과 24시간 단일 실험을 구분합니다. 이미지·도식 제작 기록과 출처는 [ASSETS.md](https://github.com/gapfuzz/Gapfuzz/blob/main/site/ASSETS.md)에 있습니다.

GitHub Pages는 `main` 브랜치 루트에서 배포합니다. 진단 예시 페이지는 삭제했습니다.

상단 탭은 박스 없는 텍스트 내비게이션이며, Results의 수치·표는 본문과 같은 글꼴을 사용합니다.

Results는 요약 수치 다음에 그래프를 표시하고, 실험 설계는 접힌 영역으로 제공합니다. 빠른 시작의 호스트·컨테이너 명령은 각각 복사할 수 있습니다. 애니메이션 일시정지 상태는 홈과 Overview에 함께 적용되며 브라우저에 저장됩니다. 링크 공유용 제목·설명·이미지는 정적 Open Graph·Twitter 메타데이터로 제공합니다.
