# TREK Fork and Upstream Strategy

이 문서는 `tomtomjskim/TREK`을 실제 배포 가능한 포크로 유지하면서 공식
`liketrek/TREK`의 release를 반복해서 받아들이고, 일반화 가능한 변경은 공식
프로젝트에 기여하기 위한 운영 계약이다.

현재 runtime 진입점과 fork hotspot은 [`docs/project-source-map.md`](../project-source-map.md)를
먼저 확인한다.

현재 로컬·개인 포크 검증과 공식 기여 보류 경계는
[`fork-first-validation-policy.md`](fork-first-validation-policy.md)가 우선한다.

## Repository roles

| 이름                                                       | 저장소/기준             | 역할                                          |
| ---------------------------------------------------------- | ----------------------- | --------------------------------------------- |
| `origin`                                                   | `tomtomjskim/TREK`      | TOM이 사용하는 배포 포크                      |
| `upstream/main`                                            | `liketrek/TREK`         | 공식 release와 tag 기준                       |
| `upstream/dev`                                             | `liketrek/TREK`         | 공식 pull request 대상                        |
| `main`                                                     | `origin/main`           | 검증·배포 가능한 포크 이력                    |
| `sync/upstream-vX.Y` 또는 `feat/upstream-vX.Y-integration` | 로컬/포크               | 공식 tag를 통합하고 회귀 검증하는 임시 브랜치 |
| `upstream-contrib/<topic>`                                 | `upstream/dev`에서 분기 | 공식 PR 한 건만 담는 깨끗한 기여 브랜치       |

`origin`과 `upstream`의 역할을 바꾸지 않는다. 공식 tag는 배포 `main`에 바로
fast-forward하지 않고 격리 브랜치에서 merge한다. 이미 공개된 포크 `main`은
rebase하지 않는다.

## Current publication mode

2026-07-28부터 TOM이 해제한다고 명시할 때까지 고도화는 로컬 worktree와
`origin` 개인 포크에서 먼저 검증한다. `upstream` fetch·diff는 읽기 전용으로
허용하지만 Discord 게시, 공식 issue/discussion, 공식 branch push와 PR 생성은
보류한다.

이 방식은 change lane을 바꾸지 않는다. 일반 기능은 계속
`upstream-contrib` 후보로 분류할 수 있지만 현재 구현 branch는 `origin/main`
기반의 포크 검증 branch다. 향후 공식 기여를 재개하면 해당 branch를 직접 PR로
보내지 않고 최신 `upstream/dev`에서 일반화된 최소 변경을 새로 추출한다.

## v4.2.0 landing status

2026-09-05 기준 공식 latest release는 exact `v4.2.0` peeled commit
`09ce5cb733bb681c992dfd4f029706718aae58cc`다. 격리
`sync/upstream-v4.2.0` 후보는 이 commit을 merge parent로 보존하며, 공식 numeric
schema 205와 별도 `fork_schema_migrations` ledger를 유지한다. 운영 반영 여부는
[`v4.2.0 landing evidence`](../plans/2026-09-04-upstream-v4.2.0-integration-evidence.md)의
deployment section을 source of truth로 삼는다. 현재 운영 이미지는
`trek:4.2.0-jsnetworkcorp-13c4a137`이고, 현재 runtime은 같은 source commit
`13c4a137751c53382a58521434657923e34c5080`에서 나온다.

포크 기능은 [`fork extension manifest`](fork-extension-manifest.md)에 addon,
provider/config, always-on invariant, instance-only로 분류한다. instance-only에는
Android/Cloudflare/Compose 같은 배포 자산과 Sonar 같은 CI provider adapter가 포함된다.
addon off는 REST/MCP와 desktop/mobile/admin UI를 함께 닫되 데이터를 지우지 않는다.
보안·개인정보·데이터 정합성 수정은 비활성화 스위치로 되돌리지 않고, 공식 release가 같은
negative regression을 통과할 때 patch와 test를 함께 제거한다. 설계와 실행 순서는
[`main landing design`](../plans/2026-09-05-v4.2.0-main-landing-design.md)과
[`implementation plan`](../plans/2026-09-05-v4.2.0-main-landing.md)을 따른다.

## v4.1.1 integration audit

2026-09-01 기준 공식 `v4.1.1`은 통합·배포된 runtime이 아니라 격리 통합
대상이다. unsigned annotated tag의 peeled target
`33a33e7b1d113f0742ac609305cc549a4806d31b`를 고정했다.

- fork `6048db13`과의 dry merge는 159개 conflict record(content 128,
  modify/delete 28, add/add 2, file-location 1)를 만든다.
- upstream 796 commits/3,440 files와 fork 64 commits가 v3.4.1 이후 갈라졌으며,
  patch-id가 완전히 같은 fork patch는 없다.
- exact source의 official migration 배열은 v3.4.1 175, v4.0.0 198,
  v4.1.1 200이다. release 설명의 schema 수치보다 tag source와 DB rehearsal을
  우선한다.
- v4의 Nest ownership과 auth/privacy 강화를 baseline으로 삼고, 삭제된 legacy
  service를 부활시키지 않은 채 fork contract를 새 module에 재구성한다.
- 따라서 격리 `sync/upstream-v4.1.1` 작업은 조건부 GO지만, fork `main` 직접
  merge/push와 운영 배포는 NO-GO다.

설계·실행·증거는
[integration design](../plans/2026-09-01-upstream-v4.1.1-integration-design.md),
[preservation matrix](../plans/2026-09-01-upstream-v4.1.1-preservation-matrix.md),
[implementation plan](../plans/2026-09-01-upstream-v4.1.1-integration.md),
[evidence ledger](../plans/2026-09-01-upstream-v4.1.1-integration-evidence.md)를 따른다.
이 절은 당시 v4.1.1 중간 checkpoint의 판단 기록이다. 해당 NO-GO 조건은 후속 v4.2.0
landing evidence에서 충족됐으며, 현재 runtime/version 판단에는 그 원장을 우선한다.

## Official contribution gate

공식 `CONTRIBUTING.md`, PR template, target-branch workflow를 2026-08-03
`upstream/dev` `c42aea41`에서 다시 확인했다. 현재 계약은 다음과 같다.

1. 구현 전에 Discord `#github-pr`에서 아이디어와 범위를 승인받는다.
2. PR 하나에는 관련된 변경 한 가지만 포함한다.
3. breaking change와 무관한 reformat/refactor를 포함하지 않는다.
4. wiki-only 변경을 제외한 PR base는 반드시 `dev`다.
5. 테스트를 추가하고 전체 coverage 80% 이상을 유지한다.
6. branch를 최신 `upstream/dev`에 맞추고 issue/discussion을 연결한다.
7. conventional commit을 사용한다.

따라서 포크의 배포 통합 브랜치를 그대로 공식 PR로 보내지 않는다. 공식 기여는
승인 후 아래처럼 별도 worktree에서 재구성한다.

```bash
git fetch upstream main dev --tags
git worktree add ../TREK-upstream-topic -b upstream-contrib/<topic> upstream/dev
```

공식 PR 브랜치에는 JSNetworkCorp 도메인, Cloudflare/nginx 설정, Android application
ID/signing, 운영 Compose override, secret 위치, 포크 전용 migration 이력을 포함하지
않는다.

## Modularity decision

포크 변경은 네 lane으로 관리한다.

| lane                  | 선택 기준                                                    | 배포/제거 기준                                |
| --------------------- | ------------------------------------------------------------ | --------------------------------------------- |
| upstream contribution | 모든 설치에 유효하고 기존 contract를 깨지 않음               | 공식 release에 포함되면 포크 patch 제거       |
| plugin                | SDK capability와 plugin-owned DB/UI로 격리 가능              | core 수정 없이 설치/비활성화 가능해야 함      |
| fork core             | 현재 SDK가 부족하거나 운영 중인 보안 경계를 즉시 유지해야 함 | patch inventory, 테스트, retirement 조건 필수 |
| instance-only         | 특정 도메인·브랜드·서명·인프라에만 유효                      | 공식 PR 금지, 배포 runbook에서 관리           |

Plugin은 자체 DB migration을 소유할 수 있지만 TREK core schema를 직접 변경하지
않는다. core table, auth/permission, WebSocket privacy 또는 공통 지도 레이아웃을
바꿔야 하는 변경은 plugin으로 위장하지 않고 upstream contribution 또는 최소
fork-core patch로 분류한다.

## Feature decision checklist

새 기능이나 기존 포크 patch를 수정하기 전에 다음 항목을 patch inventory 또는 별도
설계 문서에 고정한다.

1. **lane**: `upstream-contrib`, `plugin`, `fork-core`, `instance-only` 중 하나를 선택한다.
2. **사용자와 contract**: 모든 TREK 설치에 필요한지, 이 인스턴스 정책인지, public API나
   권한 의미가 바뀌는지 적는다.
3. **데이터 소유권**: 공식 core DB, `fork_schema_migrations`, plugin-owned SQLite,
   instance config 중 어디에 저장하는지 정한다.
4. **integration seam**: core 변경이 필요하면 import/controller/UI hook 수를 최소화하고
   포크 adapter 위치를 명시한다.
5. **검증과 rollback**: negative auth/privacy, migration 재실행, provider 비용, responsive
   UI, backup/restore 중 해당하는 증거를 지정한다.
6. **retirement signal**: 공식 release tag, SDK capability 추가, 운영 설정 이전처럼 로컬
   patch를 제거할 객관적 조건을 적는다.

서로 다른 lane은 커밋과 PR을 분리한다. 배포를 위한 통합 merge commit은 여러 lane을
포함할 수 있지만, 공식 기여 브랜치의 source로 재사용하지 않는다.

## v3.4 plugin extraction feasibility

v3.4의 실제 SDK/host 계약을 기준으로 한 판단이다. 다음 release에서는 capability가
변할 수 있으므로 재검증한다.

| 기능 surface                       | v3.4에서 plugin으로 가능한 부분                                                                                                                                    | 현재 SDK gap / 결론                                                                                                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Google place enrichment            | `http:outbound:<host>`, `db:own` usage ledger/migration, user/instance settings, settings action, authenticated route, `ctx.places.update`, `ctx.meta` external ID | native import modal과 admin usage panel에 provider UI를 주입하는 전용 hook이 없다. provider/ledger를 먼저 plugin service로 추출하고 native UI adapter는 얇은 fork-core로 남기는 hybrid가 현실적이다. |
| Google hard cap                    | plugin-owned DB의 선예약과 외부 호출 wrapper                                                                                                                       | 앱 core의 다른 Google 호출까지 한 plugin이 강제할 수 없다. 모든 provider call이 plugin을 통과하기 전에는 core guard를 유지한다.                                                                      |
| packing personal templates/privacy | 별도 plugin DB와 독립 page는 가능                                                                                                                                  | core packing table, native list/template UI, REST/MCP/plugin write 권한을 일관되게 바꾸는 hook이 없다. 보안 contract를 포함한 단독 upstream PR 또는 최소 fork-core가 맞다.                           |
| Vacay employment/period/balance    | 별도 plugin page와 plugin-owned journal prototype은 가능                                                                                                           | core Vacay entry·공유·MCP와 이중 source가 되고 별도 SQLite라 원자적 transaction이 불가능하다. generic core는 upstream contribution, 한국 규칙은 core contract 뒤 policy provider가 맞다.             |
| 지도 label locale                  | plugin frame 안의 별도 지도만 가능                                                                                                                                 | 공통 MapLibre/Mapbox style expression과 Settings를 바꾸므로 단독 upstream PR 후보다.                                                                                                                 |
| Fold adaptive controls             | table contributor로 대체 불가                                                                                                                                      | planner의 공통 responsive layout이므로 단독 upstream PR 후보다.                                                                                                                                      |
| Android/Cloudflare/Compose         | 해당 없음                                                                                                                                                          | package identity, signing, domain, reverse proxy는 instance-only로 유지한다.                                                                                                                         |

Google plugin 추출은 한 번에 UI까지 옮기지 않는다. 권장 순서는 provider client와 usage
ledger를 interface 뒤로 격리하고, plugin-owned DB/route로 옮길 수 있는지 contract test를
만든 뒤, SDK에 native place-enrichment/admin metric hook을 공식 제안하고, 마지막으로 core
adapter를 제거하는 방식이다.

## Upstream PR extraction lifecycle

1. 포크 patch의 재현 테스트와 일반적인 사용자 문제를 분리한다.
2. 공식 최신 정책과 `upstream/dev` 상태를 다시 확인하고 Discord에서 범위를 승인받는다.
3. `upstream/dev` 기반 `upstream-contrib/<topic>` worktree에서 한 기능만 최소 구현한다.
4. JSNetworkCorp 설정과 포크 migration 없이 공식 전체 테스트/coverage를 통과시킨다.
5. TOM이 명시 승인한 경우에만 공식 PR을 생성한다.
6. merge 후에도 포크 patch는 유지한다. 변경이 포함된 공식 release tag를 격리 통합하고
   동등성 회귀가 통과할 때 patch와 adapter를 제거한다.

이 lifecycle을 따르면 공식 PR과 실제 배포 포크의 upgrade 주기가 분리되어, PR 검토가
늦어지거나 거절돼도 운영 배포를 막지 않고 수용 후에는 자연스럽게 divergence를 줄일 수
있다.

## Migration namespace contract

공식 migration 숫자와 포크 숫자를 같은 `schema_version` 배열에 넣는 방식은
v3.4.0에서 실제로 충돌했다. 포크 v3.3은 `172=google_api_usage`,
`173=packing template scope`를 배포했지만 공식 v3.4.0은 같은 번호를 plugin update
metadata와 `trek_range`에 사용한다.

v3.4 통합부터 다음 계약을 사용한다.

- 공식 `server/src/db/migrations.ts`와 `schema_version`은 upstream이 단독 소유한다.
- 포크 migration은 별도 `fork_schema_migrations` 테이블과
  `jsnetworkcorp.<feature>.vN` ID를 사용한다.
- `migrationRunner`는 legacy collision을 정확한 schema signature로만 식별한 뒤
  공식 migration을 먼저 실행하고 포크 migration을 실행한다.
- 이미 적용된 포크 v3.3 DB는 공식 version marker를 `171`로 정상화해 공식
  `172..175`가 실행되도록 한다. 이 작업은 exact signature가 아니면 중단한다.
- 포크 migration은 재실행 가능해야 하고, 이미 배포한 ID의 구현을 고치지 않는다.

세부 state matrix와 rollback/evidence는
`docs/plans/2026-07-19-upstream-v3.4-integration-design.md`를 따른다.

## Patch inventory

| 변경                                           | 현재 lane                                    | 공식 기여 가능성                  | 분리/retirement 조건                                                                                                                                                                                                                                    |
| ---------------------------------------------- | -------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MCP SDK 보안 업데이트 (`1.32.0`, #830)           | fork core maintenance                        | 높음                              | 공식 release가 SDK `1.32.0` 이상을 잠그고 MCP transport 회귀 검증을 통과하면 포크 패치를 제거한다. |
| Multer 보안 업데이트 (`2.5.0`, #831)            | fork core maintenance                        | 높음                              | 공식 release가 Multer `2.5.0` 이상을 잠그고 multipart 업로드 회귀 검증을 통과하면 포크 패치를 제거한다. |
| Vite 보안 업데이트 (`8.1.7`, plugin-sdk `8.3.7`) | fork core maintenance | 높음 | 공식 release의 모든 Vite 잠금 항목이 GHSA-p4f5-76q4-ffq7 영향 범위를 벗어나고 클라이언트 빌드가 통과하면 override를 제거한다. 권고에 적힌 `8.2.5`는 npm에 없어 plugin-sdk는 `8.3.7`을 쓴다. |
| Terser 보안 업데이트 (`5.51.3`, #892) | fork core maintenance | 높음 | 공식 release의 모든 Terser 잠금 항목이 GHSA-6jpm-p5cq-9q44 영향 범위를 벗어나고 PWA 빌드가 통과하면 루트 override를 제거한다. |
| `serialize-javascript` 보안 업데이트 (`7.1.3`, #894) | fork core maintenance | 높음 | 공식 release의 모든 `serialize-javascript` 잠금 항목이 GHSA-m5mm-p8h7-m29v 영향 범위를 벗어나고 클라이언트 빌드가 통과하면 루트 override를 제거한다. |
| plugin-sdk `@vitest/mocker` 보안 업데이트 (`4.1.12`, #881) | fork core maintenance | 높음 | 공식 release의 `plugin-sdk` 잠금 파일이 GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp 영향 범위를 벗어나고 SDK 테스트가 통과하면 override를 제거한다. |
| React Router 보안 업데이트 (`7.18.5`, #833)     | fork core maintenance                        | 높음                              | 공식 release의 잠금 버전이 #833의 여섯 권고 영향 범위를 모두 벗어나고 클라이언트 라우팅 검증을 통과하면 포크 패치를 제거한다. |
| Zod 보안 업데이트 (`4.6.6`, #858)                 | fork core maintenance                        | 높음                              | 공식 release의 모든 Zod 잠금 항목이 GHSA-mrhx-c7xc-m3w5 영향 범위를 벗어나고 Jimp 이미지 처리와 스키마 검증이 통과하면 override를 제거한다. |
| Hono 보안 업데이트 (`4.13.26`, #868·#1054)       | fork core maintenance                        | 높음                              | 공식 release의 모든 Hono 잠금 항목이 #868의 일곱 권고와 GHSA-fchq-xxfc-3c5m의 영향 범위를 벗어나고 MCP 통합 테스트를 통과하면 루트 override를 제거한다. |
| DOMPurify 보안 업데이트 (`3.5.0`, #869·#904)       | fork core maintenance                        | 높음                              | 공식 release의 모든 DOMPurify 잠금 항목이 #869의 다섯 권고와 GHSA-hrxw-jjj6-2g2j, GHSA-qm7q-q8h9-jg8q의 영향 범위를 벗어나고 공용 HTML 정화 테스트를 통과하면 루트 override를 제거한다. |
| qs 보안 업데이트 (`6.16.1`, #873)               | fork core maintenance                        | 높음                              | 공식 release의 모든 qs 잠금 항목이 #873의 세 권고 영향 범위를 벗어나고 서버 부트스트랩 테스트를 통과하면 포크 override를 제거한다. |
| `@hono/node-server` 보안 업데이트 (`2.1.6`, #876) | fork core maintenance                        | 높음                              | 공식 release의 모든 `@hono/node-server` 잠금 항목이 GHSA-jpvv-r467-5p4w와 GHSA-rmxm-3fg6-px4f의 영향 범위를 벗어나고 MCP 통합 테스트를 통과하면 루트 override를 제거한다. |
| Vitest 보안 업데이트 (`4.1.12`, #877) | fork core maintenance | 높음 | 공식 release의 루트 잠금 파일에서 Vitest와 `@vitest/mocker`가 GHSA-82fw-gwwq-j7x9, GHSA-qxg6-89mg-rqv8의 영향 범위를 벗어나고 전체 테스트가 통과하면 포크 잠금을 제거한다. 별도 override는 없다. |
| `fast-xml-parser` 보안 업데이트 (`5.12.1`) | fork core maintenance | 높음 | 공식 release가 GHSA-474x-hrwr-fgx4, GHSA-7cfw-w2rf-f3jc 수정 버전(`5.12.1` 이상)을 잠그고 GPX·KML 가져오기와 GPX 내보내기 테스트를 통과하면 포크 잠금을 제거한다. |
| `minimatch` 9·10·11 → `11.0.10`, `glob` 11 → `14.0.6` 보안 업데이트 | fork core maintenance | 높음 | 빌드·검사 도구만 쓴다. 공식 release의 잠금 파일이 GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4, GHSA-3924-r96c-gp9w, GHSA-3g3m-2fjr-6pw4, GHSA-qxr8-q827-836c의 영향 범위를 벗어나고 lint와 PWA 빌드가 통과하면 루트 override를 제거한다. 서버가 쓰는 `minimatch` 5와 `glob` 8은 해당 권고의 대상이 아니라 바꾸지 않는다. |
| `unzipper` 보안 업데이트 (`0.12.5`, #976) | fork core maintenance | 높음 | 공식 release가 GHSA-2756-j7rr-9464 수정 버전(`0.12.5` 이상)을 잠그고 백업 복원·KMZ 검증을 통과하면 포크 패치를 제거한다. `fs-extra` override는 기존 `11.3.5`를 유지하려는 것이며 `unzipper` 하위에만 적용된다. |
| `@simplewebauthn/server` 보안 업데이트 (`13.3.2`, #893) | fork core maintenance | 높음 | 공식 release가 `13.3.2` 이상을 잠그고 패스키 회귀 검증을 통과하면 포크 패치를 제거한다. |
| Swagger `js-yaml` 보안 업데이트 (`5.4.1`, #884) | fork core maintenance | 높음 | 공식 release에서 `@nestjs/swagger` 하위 `js-yaml`이 GHSA-r3ph-w7gj-g6xm 영향 범위를 벗어나고 API 문서 테스트를 통과하면 override를 제거한다. |
| 지도 label locale 선택                         | upstream contribution 후보                   | 높음                              | 기본값·fallback을 일반화하고 `upstream/dev` 승인 후 단독 PR                                                                                                                                                                                             |
| Fold/태블릿 adaptive map controls              | upstream contribution 후보                   | 높음                              | JSNetworkCorp 표현 없이 responsive regression만 단독 PR                                                                                                                                                                                                 |
| 전역 calendar week-start 선택                  | upstream contribution 후보                   | 중간, 제품 방향 승인 필요         | [scope diagnostic](../plans/2026-08-03-calendar-week-start-scope-diagnostic.md)의 사용자 설정·공용 picker·Journey·Vacay fallback만 단독 PR; 공식 #1078의 Monday-first 결정과 구분                                                                       |
| PlaceInspector nullable selection Hook 순서    | fork core                                    | 높음                              | 공식 release가 같은 mount의 null↔place 회귀를 통과하고 Hook 규칙 위반을 제거하면 구현 방식과 무관하게 local patch 제거                                                                                                                                  |
| Bulk place delete nullable assignment guard    | fork core                                    | 높음                              | 공식 release가 선택된 assignment만 제거하고 unrelated/orphan assignment를 보존하며 unsafe optional-chain lint 위반을 없애면 local patch 제거                                                                                                            |
| Client zero-debt correctness lint guardrails   | fork core maintenance                        | 높음                              | 공식 release가 Admin scope·day expansion·mobile route-distance 왕복 동작을 보존하고 `no-unused-expressions` 위반을 없애면 local syntax patch 제거                                                                                                       |
| Client redundant-assignment lint guardrail     | fork core maintenance                        | 높음                              | 공식 release가 Costs desktop/mobile currency fallback과 Tooltip 네 placement를 보존하고 `no-useless-assignment` 위반을 없애면 local syntax patch 제거                                                                                                   |
| Client observer test-mock alias lint guardrail | fork core maintenance                        | 높음                              | 공식 release가 PlaceAvatar intersection callback의 photo fetch·disconnect 계약을 보존하고 `no-this-alias` 위반을 없애면 local test patch 제거                                                                                                           |
| Custom `APP_VERSION` SemVer comparison         | fork core                                    | 높음                              | 공식 release가 build metadata를 update precedence에서 제외하고 same-release API·notification 회귀를 통과하면 local patch 제거                                                                                                                           |
| Packing template admin submission/race guard   | fork core                                    | 높음                              | 공식 release가 create exact-request-count, IME/repeat, Enter+blur rename, 역순 상세 응답, CRUD count와 390px nested editor 회귀를 통과하면 local patch 제거                                                                                             |
| Vacay stats read purity                        | upstream contribution 후보                   | 높음, read correctness            | fresh carry projection의 무상태 read contract만 최신 Nest 경로에 단독 추출                                                                                                                                                                              |
| Vacay holiday entry 보존                       | upstream contribution 후보                   | 높음, data safety                 | 회사/public holiday overlay와 개인 entry 보존만 단독 추출                                                                                                                                                                                               |
| Vacay fusion 해산 user-year 보존               | upstream contribution 후보                   | 높음, data safety                 | [extraction dossier](vacay-correctness-extraction.md)의 dissolution 항목만 최신 Nest 경로에 재구성하고 수용 release의 동등성 회귀 뒤 제거                                                                                                               |
| 출처 없는 trip/Vacay 자동 이동 중단            | fork core / upstream product discussion      | 낮음, 공식 contract 충돌          | 공식 #983이 반대 동작을 의도적으로 도입했으므로 직접 PR 금지; provenance 또는 확인 UX에 maintainer 합의 후 별도 설계                                                                                                                                    |
| Vacay fused company-holiday mutation guard     | fork core pilot / upstream contribution 후보 | 높음, legacy ownership safety     | 공식 구현이 fused 수동 회사 휴일 write를 모든 surface에서 거부하고 solo 동작·기존 row를 보존하면 local guard 제거; employment v2 활성화 시 guard를 self-owned 권한으로 대체                                                                             |
| Vacay actor-aware whole-year deletion guard    | fork core pilot / upstream contribution 후보 | 높음, destructive data safety     | 공식 구현이 fused/pending·ambiguous membership을 fail-closed하고 solo 삭제·연쇄 carry를 한 transaction으로 처리하며 REST/MCP/UI negative contract를 통과하면 local guard 제거; invite-accept year union은 별도 추출                                     |
| Vacay invite migration year reconciliation     | fork core pilot / upstream contribution 후보 | 높음, historical data safety      | 공식 구현이 entry·user-year의 연도 합집합을 대상 plan과 원자적으로 대조하고 누락 시 pending/data를 보존하며 owner 보완 후 재시도를 허용하면 local guard 제거                                                                                            |
| Vacay invite membership topology guard         | fork core pilot / upstream contribution 후보 | 높음, auth/data isolation         | 공식 구현이 send/accept에서 owner orphan·self/dangling/unknown·다중 accepted topology를 실패-폐쇄하고 canonical ID·no-op event silence 계약을 REST/MCP에서 보장하면 local guard 제거; DB partial unique index는 legacy audit 뒤 별도 migration으로 검토 |
| Vacay employment/period/balance v2             | upstream contribution 후보                   | 중간, 제품 방향 승인 필요         | [generic design](../plans/2026-07-28-vacay-employment-balance-design.md)과 [correctness proposal](../plans/2026-07-28-vacay-upstream-correctness-proposal.md)을 기준으로 core와 한국 policy provider를 분리                                             |
| packing Personal/Shared privacy                | upstream contribution 후보                   | 높음, security fix                | 공식 privacy contract와 negative tests가 수용된 release 후 local patch 제거                                                                                                                                                                             |
| packing template scope R1                      | fork core / upstream discussion              | 중간                              | 개인 템플릿 제품 방향 승인 전 writer는 비활성, migration은 fork namespace 유지                                                                                                                                                                          |
| Google place enrichment와 app hard cap         | fork core, plugin 추출 검토                  | 중간                              | provider 호출·usage ledger를 plugin-owned DB/action으로 옮길 SDK gap 분석 필요                                                                                                                                                                          |
| Google 사용량 admin UI                         | plugin 또는 upstream generic 후보            | 중간                              | Google 전용 표현과 instance 정책을 분리해야 함                                                                                                                                                                                                          |
| Optional Sonar Scan provider                   | instance-only CI provider adapter            | 없음                              | fork identity는 repository settings에서만 주입한다. `SONAR_ENABLED`가 없거나 `true`가 아니면 scan만 skip한다. 활성화할 때는 project key/organization vars와 token secret을 preflight하고 같은 run의 coverage를 재사용한다. `SONAR_ENABLED=false`로 즉시 분리할 수 있으며 app runtime, DB, deploy에는 영향이 없다. |
| Android TWA/APK                                | instance-only                                | 없음                              | package identity, assetlinks, signing을 포크에서만 관리                                                                                                                                                                                                 |
| 공개 지도·계획의 공유 장소 메모                | upstream contribution 후보 / 현재 fork-first | 높음, 일반 public projection 결함 | v4.2.0 기준 `places.notes`의 top-level/nested 동등성, 모든 anonymous section의 exact allowlist·disabled-flag no-query, Popup·계획 표시, `share_map=false` sentinel 비노출과 개인 메모 오표기 수정이 공식 release에서 모두 통과하면 local patch 제거  |
| Cloudflare/nginx/Compose 운영 설정             | instance-only                                | 없음                              | repository secret 금지, 외부 deployment runbook에서 관리                                                                                                                                                                                                |

## Release synchronization procedure

```bash
git fetch --prune upstream main dev --tags
git merge-tree --write-tree --messages HEAD <verified-upstream-tag>
git merge --no-ff --no-commit <verified-upstream-tag>
```

1. release notes, tag commit, required env, Docker image architecture를 확인한다.
2. 충돌을 DB/auth/privacy/provider/UI/docs로 분류한다.
3. migration collision은 숫자 재배치로 덮지 않고 migration namespace contract로 해결한다.
4. 로컬 보안·비용 경계와 upstream 기능을 모두 보존하는 regression test를 먼저 둔다.
5. shared/server/client test와 typecheck/build, SQLite 사본 migration dry run을 통과한다.
6. 운영 전에는 immutable local image를 만들고 기존 image와 DB backup으로 rollback을 연습한다.
7. TOM의 배포 승인 전에는 `main` merge, remote push, Compose 교체를 하지 않는다.

v4.x처럼 server ownership이 바뀐 major release에서는 conflict 파일을 과거
implementation으로 복원하지 않는다. official Nest module을 baseline으로 두고
[`2026-09-01 preservation matrix`](../plans/2026-09-01-upstream-v4.1.1-preservation-matrix.md)의
behavior test를 새 public entry point로 이식한다. DB/auth/privacy/provider/UI 순서를
지키며, 모든 HIGH 행과 target schema backup/restore rehearsal 전에는 release candidate로
분류하지 않는다.

v3.4.0에서 확인된 conflict hotspot은 `server/src/db/migrations.ts`, maps/settings,
packing row/service/tests, Google maps/admin services, locale settings 파일이다. 공식 root
Compose image 이름은 실제 Docker reference가 소문자여야 하므로 배포 override에서
검증한다.

### v3.4.1 synchronization note

- 공식 `v3.4.1`은 exact target `a0994658890eae96624fb9cbe7f55867f047fea2`로
  고정한다. tag target이 unsigned이므로 signed tag라고 표현하지 않는다.
- v3.4.0 통합 branch에서 `merge-tree`와 실제 merge 모두 충돌이 없었고 DB migration,
  packing, Google hard cap 및 Fold/map hotspot을 건드리지 않았다.
- per-user ntfy가 admin topic으로 fallback하지 않는 negative privacy test를 필수 gate로
  둔다. transit arrive-by, AirTrail closed-to-open, accommodation morning leg, Synology
  streaming/log redaction, Atlas bundle과 plugin registry 테스트도 함께 실행한다.
- v3.4.1 통합 당시 schema가 175로 유지돼 rollback은 v3.4.0 R2 image로의 code-only
  교체였다. 현재 custom-version patch의 즉시 rollback은 아래 v3.4.1 image이며,
  운영 교체 전 owner-only SQLite online backup과 public app version을 확인한다.
- 포크 merge commit `e1be01e`와 ARM64 image
  `trek:3.4.1-upstream-integration-e1be01e`는 전체 test/typecheck/i18n/build, 격리
  smoke와 운영 backup/public browser gate를 통과해 2026-07-20 배포했다.
- 최종 integration head `1c59f44f`는 GitHub Actions server/client/shared/i18n/lint를
  통과했고 PR #1을 merge commit `86d3e9a0`로 포크 `main`에 병합했다. 병합 뒤 임시
  branch와 block-volume worktree는 삭제했으며 공식 upstream에는 branch나 PR을 만들지
  않았다. 다음 공식 release도 이 v3.4.1 기준점에서 exact tag를 병합한다.
- 2026-07-23 포크 PR #9의 custom-version SemVer patch를 `e0c4ee55`로 병합하고
  `trek:3.4.1-jsnetworkcorp-e0c4ee55`를 운영에 배포했다. 공식 `v3.4.1`과 같은 base의
  build metadata는 update precedence가 같고, 즉시 rollback은 위
  `trek:3.4.1-upstream-integration-e1be01e`다. 공식 upstream에는 PR을 만들지 않았다.
- 2026-07-28 packing-template 관리자 exact-once/race guard commit `1747b8a6`을 포크
  `main`에 fast-forward하고 `trek:3.4.1-jsnetworkcorp-1747b8a6`로 배포했다. DB/API/
  permission 변경은 없으며 즉시 rollback은 `trek:3.4.1-jsnetworkcorp-e0c4ee55`다.
  공식 upstream에는 branch나 PR을 만들지 않았다.
