# LiteCron Changelog

[English](./UPDATE_EN.md) | [中文](./UPDATE.md)

This file covers releases from `v1.6.0` onward; for earlier changes, refer to the git history and GitHub Releases.

## v1.9.1

### Changed

- Added Apple and Android home screen icons to the WebUI: adding the site to a phone's home screen now shows the transparent-background green clock icon named `LiteCron`

### Fixed

- Fixed log files being pinned to the date the process started, which kept writing to the startup-day file after midnight; WebUI and entrypoint logs now land in the file named for each record's write date, switching to the new day's file without restarting the container or WebUI

## v1.9.0

### Added

- The header version number is now clickable and opens the in-app changelog in the same tab, without leaving the WebUI or going to GitHub
- The changelog page shows `UPDATE.md` or `UPDATE_EN.md` according to the current interface language, and highlights the running version when it opens
- The changelog ships with the image for offline reading and renders correctly in Simplified Chinese and English, in both light and dark themes

## v1.8.2

### Fixed

- SMZDM: user info is now read from the JSON endpoint used by the user center, so nickname, level, gold and silver show up again and the old redirect-looped user page is no longer requested
- SMZDM: when the user info endpoint reports an unauthenticated session or incomplete data, the task now says user info is unavailable instead of showing an unknown user and a fake `0 -> 0` asset change; user info failures do not affect sign-in or the exit code
- SMZDM: fixed the check-in `error_code` being returned as a string and misread as a failure; successful check-ins are logged at INFO again, and rewards such as experience and consecutive-day counts are shown again

## v1.8.1

### Changed

- The "Display" group in the settings modal now uses a grid layout: the title shares a row with its control and the description takes a full row, so switches and the theme/language selectors share one left edge
- The footer is now a single separated row, "LiteCron WebUI / GitHub", with the link relabelled to GitHub
- SMZDM: task logs now include the `error_code` returned by the check-in API, dump the raw response when no reward is found, and re-check gold and silver after signing in, so "signed in with 0 points" can be told apart from "already signed in today"

## v1.8.0

### Added

- New interface language switch in the WebUI (follow system / Simplified Chinese / English); it defaults to follow system and negotiates from the browser language (Chinese-family browsers get Simplified Chinese, everything else gets English)
- Schedule descriptions in the task list and edit dialog now follow the interface language (e.g. `0 2 * * *` reads「0分 2时」in Chinese and `at 02:00` in English)
- Result messages for saving settings, enabling/disabling tasks, cleaning logs and reloading the configuration, as well as the login error message, now follow the interface language

### Changed

- The language preference lives in a browser cookie (`litecron_lang`); it is not written to `config.yml`, survives signing out, and does not affect other devices
- Switching the language reloads the page once, so the page shell, task list and log viewer all switch together with no half-translated screen
- The home and login pages are rendered in the chosen language on first paint, with no flash of Chinese that is replaced afterwards; `<html lang>` follows the language as well
- Entries missing a translation fall back to Simplified Chinese instead of exposing raw copy keys in the UI
- Task log bodies, task names and descriptions, environment variable values, `config.yml` comments and notification bodies are left untouched
- Theme switching now cross-fades the whole page: old and new colors blend at the same progress, so no area changes before another

### Fixed

- Fixed tasks aborting on Windows (outside Docker) as soon as a log line contained an emoji: output is now exchanged as UTF-8 end to end, and console printing degrades gracefully instead of raising (this used to break `NodeSeek`, `FnClub` and others right after their first emoji log line)
- Fixed frame drops when switching themes: the transition no longer recalculates styles or repaints the whole page per frame, and no longer recomputes the modal backdrop blur

## v1.7.0

### Added

- New "Settings" modal in the WebUI for editing the shared proxy and notification (Webhook / NTFY) configuration in the browser
- New `GET` / `POST /api/settings` endpoints that read and save the proxy anchor and notify section of `config.yml`
- Webhook now supports `GET` / `POST` / `PUT` / `PATCH` methods, with JSON, form, plain text and Markdown content types
- New three-state theme switch (light / follow system / dark) in the WebUI; defaults to follow system, stored in browser local storage and never written to `config.yml`
- New automatic check-in task for the CarPT site (`tasks/carpt.py`)
- Supports `CARPT_COOKIE` / `CARPT_BASE_URL` / `CARPT_SIGN_QUERY` / `CARPT_PROXY` environment variables, so the site address can be customized

### Changed

- Settings are saved with `ruamel.yaml`, preserving comments, quotes and anchors so hand-maintained config files keep their formatting
- Editing the shared proxy now rewrites every `*proxy` reference, so aliases no longer keep pointing at the old value
- Notification `headers` stay as a YAML block scalar (`|`), so multi-line headers are not escaped into a single line
- Theme colors now live in CSS variables and task log colors are derived from the active theme, so switching themes needs no page re-render
- Declared `color-scheme` so scrollbars and native selects follow the active theme

### Fixed

- Notification header parsing now skips `#` comment and example lines, so sample headers are no longer sent as real ones
- Fixed light-mode contrast for task logs, selected log file, log row hover background and modal overlay

## v1.6.9

### Changed

- NodeSeek now uses `curl_cffi.Session`, with browser fingerprint candidates from newest to oldest (chrome146 / 145 / 142 / 131 / 124 / 120) filtered by `curl_cffi` version
- Adds `Accept`, `Sec-Fetch` and other headers, sends an empty JSON body on POST, and warms up the index page before check-in to obtain `__cf_bm` session cookies
- New optional `NODESEEK_UA` and `NODESEEK_IMPERSONATE` settings

### Fixed

- Fixed NodeSeek receiving a Cloudflare managed challenge (HTTP 403) because the TLS/HTTP2 fingerprint did not match `cf_clearance`
- Upgraded the `curl_cffi` dependency to `>=0.15.0`

## v1.6.8

### Fixed

- PTTime now handles the redesigned check-in page: parses the "7-day" and "previous 30-day" check-in records, and accepts both full-width and half-width colons before the total magic value
- PTTime already-signed detection now recognizes "今天已签到", "今日已签到", "已经签到" and "请勿重复刷新", so it is no longer reported as a failure
- PTTime records the raw page response when parsing fails, making later structure changes easier to diagnose

## v1.6.7

### Added

- New `log_response_detail`: on request or parse failures the raw site response is written to `logs/responses/<date>/`, while the main log only keeps the status code, URL, length and a summary
- All task scripts (iKuuu, Baidu Tieba, NodeSeek, PTTime, SMZDM, Bilibili, FnClub, V2EX, AliyunPan, ZhuTiX) now use the raw-response dump

### Changed

- Task colors are now generated dynamically from a task-name hash plus the golden angle (137.508°), keeping tasks distinguishable well beyond seven tasks
- `manage.py clean` and the WebUI cleanup endpoint now also purge expired `logs/responses` files (older than 7 days) and remove empty directories

## v1.6.6

### Added

- Log lines carry a `[TASK:<name>]` tag, so every line of multi-line output is attributed to the right task
- WebUI log viewer rewritten: logs are grouped and colored by task, with task filtering and collapsing, plus a new system log group

### Changed

- `manage.py`, `task_wrapper.py` and `webapp.py` now inject `LITECRON_TASK_NAME` consistently, so cron, in-container manual runs and local runs all produce the same task attribution
- The log viewer drops the download button in favor of in-page filtering and collapsing

### Fixed

- FnClub now returns a non-zero exit code when check-in fails, so failure notifications are no longer missed

## v1.6.5

### Added

- iKuuu supports a custom site domain via `IKUUU_DOMAIN`, defaulting to `ikuuu.win` when unset

### Fixed

- Fixed the mobile header layout where text overflowed

## v1.6.4

### Added

- New login page and token authentication for the WebUI; unauthorized requests are redirected to `/login`
- The access token can be set with the `WEBUI_TOKEN` environment variable or `webui.token` in `config.yml`
- A successful login stores a session cookie valid for 7 days by default, adjustable via `WEBUI_SESSION_DAYS` or `webui.session_days`
- Scripts can call the API with `Authorization: Bearer <token>`, which is not limited by the session lifetime

### Changed

- The WebUI binds to `127.0.0.1` only by default; setting `WEBUI_HOST=0.0.0.0` without a token refuses to start, preventing unauthorized public access

## v1.6.3

### Added

- Task list headers can be sorted by status, task name, schedule, description and next run time, in ascending, descending or unsorted order
- The sort state is persisted to `localStorage` and survives page reloads

### Changed

- The top toolbar (view logs / reload config / enable all / disable all) moved into the task card header with compact buttons
- Top-level stats became card header badges: enabled count (green pulsing dot) and total tasks
- Simplified the page header styling, made the logo circular and tuned its hover effect

## v1.6.2

### Added

- New "Enable all" / "Disable all" buttons and a `/api/tasks/batch/toggle` endpoint to toggle every scheduled task at once

### Changed

- Batch toggling uses `ruamel.yaml` to edit the `enabled` field in place, preserving anchors, aliases and comments
- WebUI operation logs now carry a `[WebUI]` prefix and cover `.env` generation, reloads after edits and log cleanup
- Centered the confirm icon; the cleanup button turns red on hover and uses a trash icon

### Fixed

- Fixed the refresh button behaving incorrectly because of a stray quote in its `index.html` attributes

## v1.6.1

### Changed

- WebUI toast notifications now use a left border for coloring instead of a pseudo-element, so they no longer overlap the text

### Fixed

- Bilibili: forwards the full cookie (including the `buvid3` / `buvid4` / `b_nutss` device fingerprints) to pass share-endpoint risk control
- V2EX: only "daily login reward already claimed" counts as already signed in, avoiding a false skip
- SMZDM: reworked the check-in return value and reward parsing to handle the already-signed case
- ZhuTiX: handles `dict`-shaped responses (`credit` / `mission`)

## v1.6.0

### Added

- The WebUI can now edit tasks: change the name, schedule, description and task-specific environment variables, and save back to `config.yml`
- New task detail, cron expression validation and script path validation endpoints, so configuration errors surface while editing
- New mobile-friendly layout, modal confirmation dialogs and maximized log viewing

### Changed

- Hardcoded absolute paths were replaced with dynamically resolved current directory, and the log directory falls back gracefully when it is not writable
- The hardcoded `python3` was replaced with `sys.executable` to fit different environments

### Fixed

- Bilibili following-feed videos are now fetched in a single dynamic feed request with better sampling, cutting request count and missed videos
