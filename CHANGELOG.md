# 변경 이력

## 0.1.2

### 작업 배경과 결정

공용 스킬 이름이 바뀌어 PR, 빌드, 릴리스 지침이 이전 경로를 가리켰습니다. 기존 GitHub 스킬 7개의 호출법은 유지하고 참조 경로를 수정했습니다.

### 참고한 설계와 선택 기준

[공용 분류표](https://github.com/harness-subdev/harness-global/blob/main/README.md)에 따라 공용 작업과 분야별 게시 위치를 구분합니다. 웹은 `web-*`, 서버는 `backend-*`를 사용합니다. 이전 `front-*`는 이관용으로 인식합니다. `grill-me`는 유지하고 로컬 전용 `skill-write`는 게시에서 제외합니다.

### 구현 이력

- [#2](https://github.com/harness-subdev/harness-github/pull/2)와 [59468a1](https://github.com/harness-subdev/harness-github/commit/59468a1)에서 제목을 버전 태그로 통일했습니다. [#3](https://github.com/harness-subdev/harness-github/pull/3)과 [ac6f7ac](https://github.com/harness-subdev/harness-github/commit/ac6f7ac)에서 최초 조사와 선택 근거를 확인하도록 정했습니다.
- [PR #4](https://github.com/harness-subdev/harness-github/pull/4)와 [920112b](https://github.com/harness-subdev/harness-github/commit/920112b)에서 공용 호출과 분류표를 바꾸고 이 저장소의 게시 명령에도 제목 규칙을 적용했습니다.

### 확인한 범위

빌드 검사 3건이 통과했습니다. 새 공용 호출은 `workflow-plan`, `code-implement`, `workflow-verify` 등입니다. 함께 사용하는 공용 스킬을 8.0.0으로 갱신하세요. 다른 저장소의 게시 설정은 이 패키지에 포함하지 않습니다.

직전 공개 이후 열린 이슈와 닫힌 이슈에서 별도 연결 이슈를 찾지 못했습니다.

## 0.1.1

- README에 조율자와 6개 하위 스킬의 책임 및 인계 구조를 Mermaid로 추가했습니다.
- PR 피드백·수정 반복과 harness 게시 후 빌드·버전 준비 흐름 및 승인 경계를 문서화했습니다.
- 문서 보완에 따른 patch 버전이며 스킬 호출 이름, 입력과 실행 동작은 바뀌지 않습니다.

## 0.1.0

- GitHub workflow, issues, contributing, PR, remote push, build, release 스킬 7개를 제공합니다.
- 기존 게시·DevOps 스킬을 역할에 따라 통합하고 공통 리뷰는 harness-global의 code-review를 재사용합니다.
- GitHub Actions 테스트·소스 패키징·체크섬·버전 및 커밋 출처 검증을 추가했습니다.
- PR과 main push는 빌드만 수행하고, 버전과 커밋이 일치하는 v* 태그에서 릴리스를 게시합니다.
