# superset 소프트웨어 설계

Apache Superset is a Data Visualization and Data Exploration Platform


### 실행과 구성

`Makefile`, `superset/app.py`, `superset-embedded-sdk/src/index.ts`, `superset-frontend/.storybook/main.mjs`, `superset-websocket/src/index.ts`, `superset/cli/main.py`, `superset/db_engine_specs/lib.py`, `superset/mcp_service/__main__.py`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `superset/app.py` | `superset/extensions/cache_middleware.py`, `superset/extensions/local_extensions_watcher.py`, `superset/marshmallow_compatibility.py`, `superset/middleware/legacy_prefix_redirect.py` |
| `superset-embedded-sdk/src/index.ts` | `superset-embedded-sdk/src/withTimeout.ts` |
| `superset-frontend/.storybook/main.mjs` | `superset-frontend/webpack.config.js` |
| `superset/cli/main.py` | `superset/utils/decorators.py` |
| `superset/db_engine_specs/lib.py` | `superset/constants.py`, `superset/db_engine_specs/base.py` |
| `superset/mcp_service/__main__.py` | `superset/mcp_service/app.py`, `superset/mcp_service/middleware.py`, `superset/mcp_service/server.py` |
| `superset/mcp_service/app.py` | `superset/core/mcp/core_mcp_injection.py` |
| `superset/mcp_service/index.js` | `superset/mcp_service/bin/superset-mcp.js` |
| `superset/mcp_service/server.py` | `superset/mcp_service/app.py`, `superset/mcp_service/jwt_verifier.py`, `superset/mcp_service/mcp_config.py`, `superset/mcp_service/middleware.py`, `superset/mcp_service/storage.py` |
| `docs/src/pages/index.tsx` | `docs/src/utils.js`, `docs/src/components/SectionHeader.tsx`, `docs/src/data/databases.json`, `docs/src/components/BlurredSection.tsx`, `RESOURCES/INTHEWILD.yaml`, `docs/src/components/databases/types.ts`, `docs/src/components/GetStartedSplitButton.tsx`, `docs/src/styles/main.css` |
| `superset-frontend/.storybook/shared/index.ts` | `superset-frontend/.storybook/shared/ErrorMessage.tsx`, `superset-frontend/.storybook/shared/Expandable.tsx`, `superset-frontend/.storybook/shared/ResizablePanel.tsx`, `superset-frontend/.storybook/shared/createQueryStory.tsx`, `superset-frontend/.storybook/shared/dummyDatasource.ts` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `superset/app.py` | `create_app`, `SupersetApp`, `send_static_file`, `_is_database_up_to_date`, `sync_config_to_db` |
| `superset-embedded-sdk/src/index.ts` | `embedDashboard`, `log`, `fetchGuestTokenWithTimeout`, `calculateConfig`, `mountIframe` |
| `superset-frontend/.storybook/main.mjs` | `getAbsolutePath` |
| `superset-websocket/src/index.ts` | `cb` |
| `superset/cli/main.py` | `normalize_token`, `create_app`, `superset`, `init`, `version` |
| `superset/db_engine_specs/lib.py` | `has_custom_method`, `diagnose`, `get_name`, `format_markdown_table`, `generate_focused_table` |
| `superset/mcp_service/__main__.py` | `redirect_to_stderr`, `echo_to_stderr`, `secho_to_stderr`, `_add_default_middlewares`, `main` |

### 변경 검증

관련 검사는 `.github/workflows/scripts/check-docs-deploy-freshness.test.sh`, `RELEASING/test_run_tarball.sh`, `helm/superset/tests/checksum_test.yaml`, `helm/superset/tests/config_test.yaml`, `helm/superset/tests/deprecation_test.yaml`, `helm/superset/tests/httproute_test.yaml`, `helm/superset/tests/init_containers_test.yaml`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`AGENTS.md`, `CONTRIBUTING.md`, `superset-embedded-sdk/CONTRIBUTING.md`, `docs/developer_docs/extensions/architecture.md`, `docs/developer_docs/guidelines/design-guidelines.md`, `superset/mcp_service/ARCHITECTURE.md`

### 요청과 상태 변경

- `superset-embedded-sdk/src/index.ts` — 처리하는 이벤트는 `load`입니다.

### 적용 문서

- `AGENTS.md` (314행)
- `CONTRIBUTING.md` (38행)
- `docs/developer_docs/guidelines/design-guidelines.md` (236행)
- `superset-embedded-sdk/CONTRIBUTING.md` (78행)

### 구성요소 간 처리 흐름

- `superset/extensions/local_extensions_watcher.py:239` · `setup_local_extensions_watcher` → {`_get_file_handler_class`}
- `superset/marshmallow_compatibility.py:38` · `patch_marshmallow_for_flask_appbuilder` → {`_looks_like_fab_field`}
- `superset/middleware/legacy_prefix_redirect.py:178` · `__call__` → {`_match`, `_response_with_location`}
- `superset/utils/decorators.py:49` · `statsd_gauge` → {`record_statsd_gauge_failure`}

검토 기준 커밋은 `05842a6350f41bfcd57982b45b34bc8e29d81680`입니다.
