# desktop_widget：自动接口快照

由全局更新生成；仅记录当前源码结构，不承诺业务语义或运行验收。默认参数值以源码/人工工具卡为准。列出的文件级函数也可能是内部实现，不自动成为公共 API。

权威目录：`desktop_widget`

## 相对已审查基线的变化

无源码变化。

## Python 声明

- `log_tail(path)` — [app_windows.py:29](desktop_widget/app_windows.py#L29)
- `observed_tabs(events, launched, now)` — [app_windows.py:56](desktop_widget/app_windows.py#L56)
- `app_windows()` — [app_windows.py:154](desktop_widget/app_windows.py#L154)
- `pause(path)` — [control.py:12](desktop_widget/control.py#L12)
- `load_description(page)` — [formula_window.py:12](desktop_widget/formula_window.py#L12)
- `effort_description(page)` — [formula_window.py:27](desktop_widget/formula_window.py#L27)
- `page_state(page, receipt_state)` — [formula_window.py:36](desktop_widget/formula_window.py#L36)
- `window_cells(data, output, status, running, now=…)` — [formula_window.py:62](desktop_widget/formula_window.py#L62)
- `page_grid(root, *, at=…, owner_live=…)` — [page_grid.py:148](desktop_widget/page_grid.py#L148)
- `panel_config(root)` — [panel_config.py:6](desktop_widget/panel_config.py#L6)
- `read(path)` — [snapshot.py:19](desktop_widget/snapshot.py#L19)
- `alive(pid)` — [snapshot.py:24](desktop_widget/snapshot.py#L24)
- `projects(root)` — [snapshot.py:31](desktop_widget/snapshot.py#L31)
- `command_files(root)` — [snapshot.py:40](desktop_widget/snapshot.py#L40)
- `upload_issue(error)` — [snapshot.py:52](desktop_widget/snapshot.py#L52)
- `row(id, group, label, title, state, detail=…, **kw)` — [snapshot.py:59](desktop_widget/snapshot.py#L59)
- `db_rows(path, sql)` — [snapshot.py:64](desktop_widget/snapshot.py#L64)
- `app_formula_row(data, control, output)` — [snapshot.py:72](desktop_widget/snapshot.py#L72)
- `formula_pilot_row(data)` — [snapshot.py:116](desktop_widget/snapshot.py#L116)
- `paper_rows(root, rows, ended, warnings)` — [snapshot.py:214](desktop_widget/snapshot.py#L214)
- `question_rows(root, rows, ended, warnings)` — [snapshot.py:383](desktop_widget/snapshot.py#L383)
- `snapshot(root=…, question_root=…)` — [snapshot.py:399](desktop_widget/snapshot.py#L399)
- `event(name, stamp, tab=…, trace=…, **detail)` — [tests/test_app_windows.py:10](desktop_widget/tests/test_app_windows.py#L10)
- `runtime(stamp, line)` — [tests/test_app_windows.py:18](desktop_widget/tests/test_app_windows.py#L18)
- `AppWindows.test_interleaved_stages_reuse_and_expired_evidence(self)` — [tests/test_app_windows.py:23](desktop_widget/tests/test_app_windows.py#L23)
- `AppWindows.test_sustained_heartbeat_does_not_refresh_generation_or_authorization_evidence(self)` — [tests/test_app_windows.py:40](desktop_widget/tests/test_app_windows.py#L40)
- `AppWindows.test_completion_reclamation_and_partial_rotated_log(self)` — [tests/test_app_windows.py:51](desktop_widget/tests/test_app_windows.py#L51)
- `PageGridUploadCooldownTests.setUp(self)` — [tests/test_page_grid_upload_cooldown.py:16](desktop_widget/tests/test_page_grid_upload_cooldown.py#L16)
- `PageGridUploadCooldownTests.write(self, path, value)` — [tests/test_page_grid_upload_cooldown.py:60](desktop_widget/tests/test_page_grid_upload_cooldown.py#L60)
- `PageGridUploadCooldownTests.db(self)` — [tests/test_page_grid_upload_cooldown.py:64](desktop_widget/tests/test_page_grid_upload_cooldown.py#L64)
- `PageGridUploadCooldownTests.freeze_packet(self, job_id)` — [tests/test_page_grid_upload_cooldown.py:70](desktop_widget/tests/test_page_grid_upload_cooldown.py#L70)
- `PageGridUploadCooldownTests.cool(self, job_id, *, next_eligible=…)` — [tests/test_page_grid_upload_cooldown.py:80](desktop_widget/tests/test_page_grid_upload_cooldown.py#L80)
- `PageGridUploadCooldownTests.cells(self)` — [tests/test_page_grid_upload_cooldown.py:87](desktop_widget/tests/test_page_grid_upload_cooldown.py#L87)
- `PageGridUploadCooldownTests.grid(self)` — [tests/test_page_grid_upload_cooldown.py:90](desktop_widget/tests/test_page_grid_upload_cooldown.py#L90)
- `PageGridUploadCooldownTests.test_cooling_slot_stays_and_only_the_due_label_changes(self)` — [tests/test_page_grid_upload_cooldown.py:93](desktop_widget/tests/test_page_grid_upload_cooldown.py#L93)
- `PageGridUploadCooldownTests.test_expired_wait_returns_to_the_original_cell_without_reordering(self)` — [tests/test_page_grid_upload_cooldown.py:103](desktop_widget/tests/test_page_grid_upload_cooldown.py#L103)
- `PageGridUploadCooldownTests.test_unreadable_evidence_still_shows_the_slot_but_refuses_new_work(self)` — [tests/test_page_grid_upload_cooldown.py:110](desktop_widget/tests/test_page_grid_upload_cooldown.py#L110)
- `PageGridUploadCooldownTests.test_disabled_policy_marks_every_slot_due_again(self)` — [tests/test_page_grid_upload_cooldown.py:118](desktop_widget/tests/test_page_grid_upload_cooldown.py#L118)
- `PageGridUploadCooldownTests.test_fresh_login_ui_is_named_even_when_pool_health_is_stale(self)` — [tests/test_page_grid_upload_cooldown.py:124](desktop_widget/tests/test_page_grid_upload_cooldown.py#L124)
- `PanelBoundaries.test_formula_window_separates_visual_warning_from_activity_and_expires(self)` — [tests/test_panel_boundaries.py:12](desktop_widget/tests/test_panel_boundaries.py#L12)
- `PanelBoundaries.test_reserved_slots_without_observation_never_become_generating(self)` — [tests/test_panel_boundaries.py:30](desktop_widget/tests/test_panel_boundaries.py#L30)
- `PanelBoundaries.test_pause_rejects_outside_group_and_mismatched_catalog_without_control_write(self)` — [tests/test_panel_boundaries.py:54](desktop_widget/tests/test_panel_boundaries.py#L54)
- `PanelBoundaries.test_status_database_query_never_creates_missing_catalog(self)` — [tests/test_panel_boundaries.py:69](desktop_widget/tests/test_panel_boundaries.py#L69)

## 文件 SHA-256

```json
{
  "README.md": "fe798d42f03cecea84f1881ca8a442bb1f290b3fa0a19798dfc2f79bd70e9e32",
  "TaskPanel.swift": "017b43fa1b6df826457404bcfadffc3a918d8a97511cb8aaebc273e8c2b7672a",
  "__init__.py": "078975e13a62652e925d3c196677526ca623e526ba3ee1985870ae67e0e2ca8f",
  "api.py": "eec65b732bc369c5216bb8eecc31191b7950850b19f47f8158353ea537d5bd3e",
  "app_windows.py": "dd6efb009526285db2b3a5637488e53c827ea0b1c6ecac8bc0cbd2a35904253a",
  "control.py": "433b72a079bebe48557da0cc857ecb5fb2eb2e52a54972ec2db3f386c2426f29",
  "formula_window.py": "01a5f83848660fa9c903018461d6e28d8421bf40b2ff2e8e0d4077efd8d9bea4",
  "interface.json": "39ff09baf482104803f4b0b6975b60807eeb0253d962e8d53534771d28419e91",
  "page_grid.py": "4e13b4e2298e8e53ade57d6e0c9d705eb724ce5029188a17001d7ff5b64f8aaa",
  "panel_config.py": "19f58a24ab4b2fcb19112b6b079de2b67548f78b2ce0878ebfb5bd969dd7b71a",
  "pyproject.toml": "705405e3a4127c4a9d866d020a9c31bf8748dbdeae825152e5fd3367cdfedb7b",
  "render_card_template.mjs": "b05b6ab463e44ee25df136f17791a8f42b1d8465606545bf933d307447b50f70",
  "snapshot.py": "697a829a67c0701c2631fb566427b5e1f736ecf9250a7a70c1f41f55431c0c36",
  "tests/__init__.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "tests/test_app_windows.py": "5c6dd26ba86aff1f1cf8b517223e41216df1a5680269c471143292cdd02a6492",
  "tests/test_page_grid_upload_cooldown.py": "b92de7d07e112ab30054ad288208d30ae8514cc54a4419c861ee95b8cafb8eda",
  "tests/test_panel_boundaries.py": "8aceabea17dc280efa83c4f717798006d989a30b1ab5017552c21639f82c585d",
  "启动任务面板.command": "839c888467c0842f01bb9baff51e2b5d679dd990b6265d0843e906784fb3a469"
}
```
