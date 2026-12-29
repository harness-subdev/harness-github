---
name: github-release
description: Use when configuring GitHub Actions release versioning or publication, preparing a version PR or release candidate, checking version/tag consistency, publishing an authorized release, or recovering a partial draft.
---

# GitHub Release

Own GitHub Actions release policy/configuration, version preparation, publication and recovery. A single release task may enter here directly. Return one operation's result and remaining work; `github-workflow` owns sequences spanning push, review, build and release.

## Establish scope and policy

Read repository instructions, status/remotes, default branch, release runner, version declarations, manifests and existing tool configuration. Discover what users actually install/download. Resolve host/repository, version, intended commit/ref and operation: setup, inspect, prepare, publish or recover.

Honor existing authorization. A status check stays read-only; setup, a skill-change push or candidate preparation alone does not authorize publication, deployment or protected-branch merge. Do not repeat authorization questions for the same approved scope. Prepare reviewable local changes before requesting any missing permission.

Reuse Changesets, Release Please, semantic-release, ecosystem-native commands or the existing maintained publisher. Do not add a second release controller. Read only the relevant setup, preparation or recovery sections of [GitHub Actions release details](references/github-actions.md).

## Configure or prepare

릴리스를 준비하거나 갱신할 때 별도 요청 없이 작업 기록과 실제 배포 범위를 대조한다. 직전 공개 태그 이후의 커밋·PR·파일 차이를 확인한다. 첫 릴리스는 전체 배포 범위를 확인한다. 저장소의 릴리스 노트 규칙과 기존 생성 경로를 따른다. 사용자에게 중요한 변화부터 배경, 결정 이유와 바뀐 동작을 작업별로 요약한다. 관련 PR이나 커밋을 연결하고 호환성 영향, 전환 방법, 검증 결과와 확인하지 못한 효과를 구분한다. 기록이 없으면 확인한 사실만 쓴다. 비공개 대화, 로컬 경로, 비밀값과 미배포 변경은 제외한다. 같은 버전은 중복 없이 보완하고 게시 권한과 기존 배포물 보호 규칙을 유지한다.

### 작업 배경 누락 방지

- 최종 실험 보고서에서 멈추지 않고 최초 조사와 도입 제안까지 거슬러 올라간다. 검토한 기능별로 기존 동작, 채택·보류 이유, 실제 구현과 검증 결과를 연결한다. 구현 커밋, PR과 열린·닫힌 이슈를 조회한다. 연결이 없으면 확인 범위를 밝힌다. 조회 실패를 기록 부재로 처리하지 않는다.

- 작성 전에 프로젝트 색인과 계획서, 설계·분석 문서, 이식 기록, 실험 보고서, 검증 결과를 찾는다. 직전 공개 이후 미게시 준비 버전도 포함한다. 작업별로 기록 위치와 대상 커밋, 실제 배포 파일을 연결한다.
- 시작한 문제와 버전 번호를 바꾼 이유를 구분한다. 참고한 프로젝트와 분석한 버전 또는 링크, 채택·제외한 기능과 이유, 기존 구조에 적용한 순서, 전후 검증과 한계를 본문에 남긴다. 비공개 자료는 공개 가능한 결론과 공개 PR·커밋으로 설명한다. 기록이 없으면 조사 범위만 밝히고 추정하지 않는다.
- 게시 전에 각 작업 기록의 핵심 결정과 최종 문장을 하나씩 대조한다. 제외한 항목의 이유를 남긴다. 확인한 출처·선별 과정·검증 한계가 빠지면 보완한 뒤 게시한다. 파일 일치 검사만으로 완료하지 않는다.
- 기존 본문을 보완할 때 원본을 보관하고 작성 중 바뀌었는지 다시 확인한다. 원래 커밋·빌드 정보와 배포 파일은 보존한다. 갱신 후 본문과 변경 이력, 태그와 첨부 파일을 대조한다. 최초 배포 파일의 노트와 차이가 있으면 알린다.

- Identify the authoritative version and derived fields that must agree, distinct from historical evidence. Preserve existing monorepo/prerelease/tag policy and meaningful requested tag conventions. Never use run/attempt numbers as release versions.
- Inspect current remote version, existing version PRs/branches, matching runs, tags and all accessible drafts before another candidate. Resolve a bump from explicit user/repository policy; do not invent one. Reuse an existing matching operation and reconcile uncertain dispatches before retrying.
- Use the existing command/inputs. Validate the expected version diff, lockstep fields, candidate base/head SHA, required checks and build-artifact provenance. Version-only follow-up commits must not recursively trigger a new skill-publication handoff.
- Validate custom bump logic on isolated copies, preserving historical versions. Require version-specific shipped contents/change notes from the actual diff or maintained changelog. Keep real version, exact SHA and run/attempt in artifact names, summaries and release body.

## Publish or recover

Release titles must be exactly the version tag, such as `v0.1.1` (`vMAJOR.MINOR.PATCH`). Use `--title "$TAG"` with `gh release create` or `gh release edit`; repository names, product names and descriptive text belong in the release body, never the title. Apply this contract when configuring publishers, preparing release commands, publishing or repairing release metadata. After publication, fetch the release and require its title to equal the expected version tag before reporting success.

Use the maintained publisher only within authorization and required approvals. Establish tag/version/tested-commit agreement, including peeled annotated tags. Treat tags and published asset bytes as immutable: never force-move tags, overwrite assets, or delete/recreate releases to make a retry pass.

Resume a partial draft only for the same version/commit with verified existing asset bytes and an idempotent publisher that adds only missing assets and refuses conflicts. Query uncertain remote state before retrying. Verify actual published bytes/checksums, tag, title, notes and publication state; command success alone is insufficient.

## Return evidence

Use `verification-before-completion`. Return repository, version source/policy, operation, intended and candidate/published SHA, run/attempt/status URLs, version PR/tag/release links, shipped contents, verification and remaining action. Preparation stops at its requested deliverable. Report missing build or permission evidence to the caller without starting cross-domain loops or silently scheduling monitoring.
