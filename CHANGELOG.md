# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.1] - 2026-12-16

### Changed
- Development and dummy git pins move to Recording Studio API `v1.31.0` (`~> 1.31`). Other pins stay put.
- The dummy API config names `Document` as `root_type`, types the Document `title` output as a string, and no longer sets `api_management_authorization_required`.

### Upgrade notes
- This gem still does not depend on `recording_studio_api`. `:export` and `:export_keys` keep `openapi:` on the capability actions. Do not put `openapi:` on an output field. `details_schema` stays the create and update input schema.
- Hosts on API 1.26 or later set `config.root_type` and delete `api_management_authorization_required`. API 1.31 raises in the test environment when an output field has no type.

## [0.8.0] - 2026-11-19

### Changed
- Development and dummy git pins move to Recording Studio `v7.8.0` (`~> 7.8`), FlatPack `v0.2.0` (`~> 0.2`), Accessible `v0.58.0` (`~> 0.58`), API `v1.20.0` (`~> 1.20`), Moveable `v6.1.0` (`~> 6.1`), Trashable `v1.3.0` (`~> 1.3`), Metrics `v0.10.0` (`~> 0.10`), Icons `v0.5.0` (`~> 0.5`), Logs `v0.9.0` (`~> 0.9`), Cache `v0.8.0` (`~> 0.8`), Admin `v2.19.1` (`~> 2.19`), and Root Switchable `v0.17.0` (`~> 0.17`).
- The `flat_pack` runtime requirement is widened to `>= 0.1.315`, `< 1.0`. `recording_studio` stays `>= 7.0`, `< 8.0`. `recording_studio_accessible` stays `>= 0.44.0`, `< 1.0`.
- The dummy importmap drops the manual `flat_pack/heroicons` pin. Icons render on the server.

### Upgrade notes
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not (`add_recording_studio_recordings_root_type_creation_index`, `enforce_recording_studio_recording_root_invariant`, and `replace_recording_studio_recordings_root_index`). This gem's dummy does not copy them.
- flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.
- Hosts that load Recording Studio API 1.12 or later need `config/recording_studio_api.yml`.

## [0.7.1] - 2026-11-18

### Changed
- Development and dummy git pins move to the latest plain semver tags: Recording Studio `v7.7.1`, FlatPack `v0.1.378`, Accessible `v0.54.1`, API `v1.16.0`, Moveable `v6.0.2`, Trashable `v1.2.1`, Metrics `v0.9.2`, Icons `v0.4.2`, Logs `v0.8.1`, Cache `v0.7.1`, Admin `v2.19.0`, and Root Switchable `v0.16.0`.
- Gemspec floors stay `recording_studio` `>= 7.0`, `< 8.0`, `recording_studio_accessible` `>= 0.44.0`, `< 1.0`, and `flat_pack` `>= 0.1.315`, `< 0.2`. Those bounds already accept the new tags.

### Upgrade notes
- Hosts MUST run the Recording Studio 7.4, 7.5, and 7.7 migrations (`add_recording_studio_recordings_root_type_creation_index`, `enforce_recording_studio_recording_root_invariant`, and `replace_recording_studio_recordings_root_index`). This gem's dummy does not copy them.
- Hosts that load Recording Studio API 1.12 or later need `config/recording_studio_api.yml`. API 1.16 writes `owner` on API clients, so hosts also need `20261117000024_add_owner_to_recording_studio_api_api_clients`.
- Stay on `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`.

## [0.7.0] - 2026-11-15

### Changed
- Require Recording Studio core 7. The gemspec floor is `recording_studio` `>= 7.0`, `< 8.0`.
- Accessible is an open bound: `>= 0.44.0`, `< 1.0`.
- Development and dummy lockfiles pin `recording_studio` `v7.0.0`. Dummy addons that rejected core 7 are pinned to Accessible `v0.44.0`, Trashable `v0.17.0`, Root Switchable `v0.15.1`, Admin `v2.16.0`, API `v0.23.4`, and Metrics `v0.9.0`.
- The dummy app authorizes writes with `config.authorize_write` when an actor is present. It does not set `allow_unauthorized_writes`.
- Seeds, tests, and dummy request paths that create roots call `RecordingStudio.create_root_recording!(recordable, actor:)`. `root_recording_for` stays find-only.
- Dummy seeds look up existing children with `Recording.kept`. Trashable 0.17 registers that filter and no longer defines `recording_studio_trashable_kept_sql`.

### Upgrade notes
- Hosts need `recording_studio` `>= 7.0`, `< 8.0` and `recording_studio_accessible` `>= 0.44.0`, `< 1.0`.
- Set `config.authorize_write`. Creating a root with `root_recording_for` no longer inserts a recording. Call `RecordingStudio.create_root_recording!(recordable, actor:)` and pass an actor.
- Do not set `allow_unauthorized_writes` to keep the dummy's old fail-open writes.
- Install Recording Studio 7's events `root_recording_id` migration, and Trashable 0.17's retention settings, `trash_root`, and `purge_at` migrations, then migrate. Look up kept rows with `Recording.kept`.

## [0.6.1] - 2026-11-15

### Changed
- Allow recording_studio < 8.0 (core 7 phase 1).

### Upgrade notes
- The gemspec accepts `recording_studio` `>= 6.1.0`, `< 8.0`. The lower bound is unchanged. Development and dummy Gemfiles stay on core 6.x.

## [0.6.0] - 2026-11-12

### Added
- Registers Recording Studio API member actions `:export` (POST) and
  `:export_keys` (GET) on `:exportable` when `recording_studio_api` is
  loaded. Handlers live in this gem. They look the recording up through
  `access_grant.accessible_recordings`, call
  `access_grant.authorize!` at `:view` (as the actions register), then wrap
  `RecordingStudioExportable.export` / `Configuration#export_keys_for`.
  Export still enforces the definition role through Accessible.
  `NotAuthorized` maps to API 403.
  MCP does not need a dedicated tool. `capability_action` picks the
  actions up. Registration is a no-op when the API gem is absent.

### Upgrade notes
- Hosts that already register the type API with `auto_capability_actions`
  (API 0.19 default) get `:export` and `:export_keys` on exportable
  types. Set `auto_capability_actions: false` and omit those names to
  keep them off a type. Pin this gem at `0.6.0`. Do not tag from this
  PR.

## [0.5.13] - 2026-11-05

### Security
- Rails is `8.1.4.1` in the root and dummy lockfiles. Rack stays `3.2.8`.
  Nokogiri stays `1.19.7`. Loofah stays `2.25.3`. rails-html-sanitizer stays
  `1.7.2`. Dummy net-ssh stays `7.3.8`.

## [0.5.12] - 2026-11-04

### Changed
- Development and dummy FlatPack pin is `v0.1.341`. Metrics pin is `v0.7.2`.
  Dummy Root Switchable pin is `v0.11.4`. Recording Studio stays `v6.3.0`.
  Accessible stays `v0.24.0`.
- `config.layout` assignments go through `RecordingStudio::Layout.accept`.
  The default stays `nil`, so engine pages use core's default layout.
- Removed GitHub Copilot instructions, specialist agent files, and the leftover
  GitHub skill pack.

### Security
- Rack is `>= 3.2.8` (lockfile `3.2.8`). Crass stays `1.0.8`. Nokogiri is
  `1.19.7`. rails-html-sanitizer is `1.7.2`. Development Devise is `>= 5.0.4`
  and bcrypt is `>= 3.1.22`.

### Upgrade notes
- Pin development FlatPack `v0.1.341` and Metrics `v0.7.2`. Dummy Root
  Switchable `v0.11.4`.
- Set `config.layout` only to `nil`, `false`, a layout name, or a
  `->(controller:) { ... }` callable.

## [0.5.11] - 2026-11-02

This release also includes 0.5.1 through 0.5.10 below (first tagged release since v0.5.0).

### Added
- Exports return 429 after `export_rate_limit` hits in `export_rate_period`
  seconds (defaults: 5 hits, 60 seconds) for one actor. The bucket is
  `exportable:<actor class>:<actor id>`, or the remote IP when no actor is
  signed in. The caller’s export key is not part of the bucket. The limit
  runs when `RecordingStudioCache::RateLimiter` is loaded and is skipped
  when Cache is not installed.
- Boot warns only when RecordingStudioCache is loaded and the cache store
  is missing, a null store, or a per-process memory store.
  `RecordingStudioExportable.warn_unless_shared_rate_limit_store` is that
  check.
- The dummy app registers a Metrics `exports.total` count on `ExportLog`.
  The gem does not depend on Metrics and does not register that metric.

### Changed
- Dummy Topics filters on `/` use FlatPack `TextInput` for topic and article,
  and a ghost `Button` for Reset, with the same query param names.

### Upgrade notes
- Set `config.export_rate_limit` and `config.export_rate_period` when 5
  exports a minute per actor is the wrong ceiling. Install Recording Studio
  Cache with a shared store for the limit to hold across processes.
- Copy the dummy metrics initializer if the host wants an exports count.
## 0.5.10 - 2026-11-02

### Changed
- Gemspec bounds are FlatPack `>= 0.1.315`, `< 0.2`, Accessible `~> 0.24`,
  and `csv` `< 4`. The dummy pins Root Switchable `v0.11.3`.
- Development and dummy FlatPack pin is `v0.1.332`.
- Patch tags that shipped without a changelog section (v0.2.2 through v0.2.8,
  v0.3.1, and v0.4.1 through v0.4.3) stay unlogged. There are no notes to
  reconstruct for those tags.

### Upgrade notes
- Hosts need FlatPack `>= 0.1.315` and `< 0.2`, Accessible `~> 0.24`, and
  `csv` `< 4`. `view_component` stays `4.20.0`.
- Pin FlatPack `v0.1.332` for development. `FlatPack::Text` ships in that release.
## 0.5.9 - 2026-11-02

### Changed
- The dummy home page uses FlatPack inputs, pagination, cards, links,
  badges, and short timestamps. A lost view grant while issuing the demo
  token is no longer rescued. A trusted-token error still hides the demo
  button.
- Token failure pages share one sentence-case title, one line of copy, and
  a Back to exports button. The sign-in flash is cleared. `nav_title` is
  gone.
- Docs code samples are named, and step headings use a colon.
- README and dummy README describe this gem, not a template.

### Upgrade notes
- Override `recording_studio.exportable.tokens.not_found` and `tokens.expired`
  if a host still wants the old title case or nav labels. The rendered keys
  are `title`, `subtitle`, and `tokens.back`. The missing-link title is
  "That export link is missing".

## 0.5.8 - 2026-11-02

### Changed
- **Breaking.** A corrupt `config/recording_studio_exportable.yml` fails boot.
  A missing file is skipped.
- **Breaking.** Export buttons and filter sanitizing no longer hide unexpected
  errors. A gem `Error` still hides the button.
- **Breaking.** The default actor resolver is `Current.actor`. It no longer
  falls back to `controller.current_user`. Set `config.current_actor` when
  the host resolves the actor another way. `resolve_actor` is the one lookup.
- Capability export keys are read in one place.
- A database error while marking the export log failed is logged. The
  original export error is still raised. Any other error from that status
  write is raised too.

### Upgrade notes
- Fix invalid exportable YAML instead of relying on a silent skip.
- Hosts that relied on the default `controller.current_user` fallback must
  set `config.current_actor`. Call `current_user` in that lambda when it is
  public. Do not use `send`.

## 0.5.7 - 2026-11-02

### Changed
- **Breaking.** `issue_trusted_token` requires
  `RecordingStudioAccessible.authorized?` with role `:view`.
- **Breaking.** `export_from_token` requires `actor:`. The actor must be the
  token's actor and still be allowed to view the context recording. That
  check happens before the token is consumed, so a rejected redeem leaves
  the token in place. A custom token store must implement `read` as well as
  `write` and atomic `consume`.
- The dummy trusted export source is `RecordingStudioExportable`.
- The dummy root switcher uses Root Switchable's access check.

### Upgrade notes
- Pass `actor:` to `export_from_token`. The exports controller passes
  `export_actor`.
- Issue tokens only for actors who can view the context recording.
- Allow `RecordingStudioExportable` in `trusted_export_sources` when using the
  dummy issuer, or set your own source string.
- Remove a host `access_check` that always returns true if it was copied from
  the dummy. The default checks view access.
## 0.5.6 - 2026-11-02

### Changed
- **Breaking.** A finished export records history with
  `@context_recording.log_event!` and idempotency key `export:#{export_log.id}`.
  The `Event.create!` fallbacks are gone.
- **Breaking.** If the export log cannot be created, the export fails.
  `ExportLog.create!` raises on a database error. The exported event is
  written before the log is marked completed, so a history failure marks
  the log failed.

### Upgrade notes
- Read the exported event from the context recording. Do not insert
  `RecordingStudio::Event` rows for exports.
- An export now needs a successful `ExportLog` insert. A database error
  during that insert fails the export and writes no exported event.
- Rescue a failed `log_event!` if a host must keep the CSV after history
  fails. The export log stays failed in that case.

## 0.5.5 - 2026-11-02

### Changed
- **Breaking.** Export logs store the chosen columns in `selected_columns`.
  A new migration renames `recording_studio_exportable_export_logs.attributes`
  to `selected_columns`. The request parameter is still `attributes`.

### Upgrade notes
- Copy `db/migrate/20261102120000_rename_export_log_attributes_to_selected_columns.rb`
  into the host and run `bin/rails db:migrate`.
- Read `selected_columns` instead of `attributes` on `ExportLog`.
## 0.5.4 - 2026-11-02

### Removed
- **Breaking.** Template services `ExampleService` and `BaseService`, the
  `Hooks` API (`extend_model`, `extend_controller`, and the engine
  class_eval loops), `RecordingStudio::Capabilities::Exportable.enabled`,
  the `RecordingStudio::Exportable::Capabilities::Exportable` alias, and
  the error aliases `UnknownExportDefinition`, `AuthorizationError`, and
  `RowLimitExceeded`.
- **Breaking.** Configuration aliases `default_row_limit`, `export`, and
  `export_definition`.

### Upgrade notes
- Call `register_export` and `export_definition_for`. Set `max_rows` instead
  of `default_row_limit`, including in `config/recording_studio_exportable.yml`
  and `config.x.recording_studio_exportable`. `merge!` raises `ArgumentError`
  when those removed keys are still present, including at boot.
- Enable a recordable with `include RecordingStudio::Capabilities::Exportable.to(...)`.
- Rescue `UnknownExportKey`, `NotAuthorized`, and `ExportTooLarge`.
- Delete host calls to `RecordingStudioExportable::Hooks`,
  `configuration.hooks`, and `RecordingStudioExportable::Services`.
## 0.5.3 - 2026-11-02

### Changed
- Development and test dependencies include `minitest-mock`. Root tests use
  that `Object#stub` instead of a local compatibility patch.
- Root tests save and restore exportable configuration through `configure`
  instead of replacing the configuration object.
## 0.5.2 - 2026-11-02

### Changed
- CI, the dummy test rake default, and the dummy database names use
  `recording_studio_exportable_test` (development
  `recording_studio_exportable_development`, production primary
  `recording_studio_exportable_production`).
- Removed the unused `test/dummy/.github` workflow and Dependabot config.
  They never ran from the gem repository.
## 0.5.1 - 2026-11-02

### Removed
- Template leftovers: `UPDATE_SUMMARY.md`, `MIGRATION_NOTES.md`, the
  `docs/recording_studio_exportable/` reference set, `bin/rename_gem`, the
  rename verification suite and its rake tasks, `test_codespaces_setup.sh`,
  and unused dummy scaffold (`install_page.html`, `hello_controller.js`, and
  the makeup artist keep file).
- Tracked SimpleCov output under `coverage/` and `test/dummy/coverage/`.
  Both paths are gitignored. `docs/TOKEN_EXPORTS.md` and the API cheatsheet
  stay.

## [0.5.0] - 2026-10-29

### Changed
- Allow Recording Studio `>= 6.1.0, < 7`. Development and dummy pins are core
  `v6.3.0` and FlatPack `v0.1.329`. Dummy companion pins are Accessible
  `v0.24.0`, Trashable `v0.12.0`, Metrics `v0.7.0`, Cache `v0.6.0`, and
  Root Switchable `v0.11.0`.
- Engine controllers use `recording_studio_layout`. Token error views set
  `content_for :title`, `:subtitle`, and `:page_nav_right` instead of
  `recording_studio_page_nav`.

### Upgrade notes
- Pin Recording Studio `>= 6.1` (dummy uses `v6.3.0`) and FlatPack
  `>= 0.1.315` (dummy uses `v0.1.329`). No schema change.

## [0.4.0] - 2026-10-13

### Added
- English Rails I18n keys for non-view interface copy under
  `recording_studio.exportable.errors` (`not_available`, `request_invalid`,
  `format_blank`) in `config/locales/en.yml`
- Dummy always-loaded host override fixture for the rarely shown
  `errors.not_available` key (`test/dummy/config/locales/recording_studio_exportable_host.en.yml`)
  as a real boot-order guard
- Render-level tests for the default Export CSV button label, helper
  `text:` / `unauthorized_text:` variants, controller plain responses, and
  ExportLog format validation (English `errors.details`, French
  `full_messages`, and host override)

### Changed
- Export controller plain-text responses (`Export is not available`,
  `Export request is invalid`) resolve through `t(..., default: ...)`
- ExportLog blank-format validation keeps a String error type and passes the
  translated string as that type (English output unchanged). In non-English
  locales, `errors.details` carries the translated string
- Every existing `t(...)` call for exportable interface copy now passes an
  English `default:` so a host locale with no fallback never shows
  "translation missing"

### Upgrade notes
- No migration or host code change is required for English.
- To translate or override the new error strings, add keys under
  `recording_studio.exportable.errors` in the host's `config/locales`.
- English output remains byte-identical to 0.3.0. Non-English locales that
  override `errors.format_blank` will see the translated string in
  `errors.details` (String type, same as main).

## [0.3.0] - 2026-10-09

### Added
- English Rails I18n keys for static interface copy in the gem's own export token
  error views and default export button label (`config/locales/en.yml` under
  `recording_studio.exportable`)
- Dummy integration test proves a test-only host English override fixture
  (appended last to `I18n.load_path` for that test) wins over the gem

### Changed
- Pin RecordingStudio to git tag `v4.2.2` in the gem and dummy Gemfiles.
- Pin RecordingStudio Accessible to git tag `v0.11.1` in the gem and dummy Gemfiles.
- Dummy app applies Accessible 0.8–0.11 migrations (`depends_on_recording_id`, access invitations, string `role`) and seeds grants through `RecordingStudioAccessible.grant_access` and revoke services. `RecordingStudio::Access` is readonly in 0.11.
- Token expired / not found PageNav titles, page titles, and subtitles resolve
  through `t(...)` (English output unchanged)
- Default `recording_studio_export_button` / `recording_studio_export_access_button`
  label resolves through `t("recording_studio.exportable.buttons.export_csv")`
  when callers omit `text:` (English output unchanged)

### Upgrade notes
- No migration or host code change is required for English.
- To translate or override the defaults, add keys under
  `recording_studio.exportable` in the host's `config/locales`.
- The engine relies on Rails' automatic `config/locales` loading. Do not add an
  explicit `i18n.load_path` initializer for this gem.
- Callers that pass `text:` (or `unauthorized_text:`) keep their own labels.

## [0.2.1] - 2026-09-03

Cloud Agent Builds fetch Cursor skills at Build. Warm rebuilds skip provision.

### Added
- Track `.cursor/environment.json`, `.cursor/install.sh`, `.cursor/start.sh`, and `.cursor/fetch-skills.sh`. Cloud Agent Builds fetch RecordingStudio_cursor_plugin through `fetch-skills.sh`. Skills and plugin rules stay gitignored Build output.

### Changed
- `.cursor/install.sh` skips apt, ruby-build, db:prepare, and tailwind when Ruby, bundle, and Postgres are already usable. A skippable provision failure does not fail the Build. Fetch-skills always runs last.

### Upgrade notes
- No host or schema changes. Rebuild the Cloud Agent environment with Draft off so Build loads the pack.

## [0.2.0] - 2026-08-21

### Added
- Hosts enable exports with `include RecordingStudio::Capabilities::Exportable.to(**options)`, a thin wrapper around RecordingStudio 4.2.0 `include_for(:exportable, **options)`.
- Option validation for `export_keys:`, `exports:`, `required_role:`, `max_rows:`, and `formats:` stays in this gem. `install_recordable_methods!` still runs from the mixin include hook.

### Changed
- Require RecordingStudio `~> 4.2` and pin the gem and dummy app to tag `v4.2.0`.
- Dummy recordables now opt in with `include .to`. Installing the gem still does not enable `:exportable`.
- Engine screens use RecordingStudio's shared default layout when the host has not set `config.layout`.
- Dummy Tailwind scans a `vendor/flat_pack` symlink so table padding and other Flatpack utilities load.

### Deprecated
- `RecordingStudio::Capabilities::Exportable.enabled` remains available and calls through to `.to`, but it is no longer the documented host verb.

### Upgrade notes
- Upgrade RecordingStudio to `4.2.0` or newer before installing this release.
- Replace class-method enablement with the include factory on each recordable that should export:

```ruby
class Workspace < ApplicationRecord
  recording_studio_recordable label: "Workspace", root: true

  include RecordingStudio::Capabilities::Exportable.to(
    export_keys: ["reports.example"],
    required_role: :view,
    max_rows: 1_000,
    formats: [:csv]
  )
end
```

- Parent rules stay on `recording_studio_recordable`. `register_capability(:exportable)` still happens at engine boot; do not call it from `.to`.
- `enabled(...)` still works during the transition and prints a deprecation warning. Switch hosts to `include .to`.
- Run `bin/rails generate recording_studio:migrations` and `bin/rails db:migrate` if you are moving a host from RecordingStudio 3.x to 4.2.

## [0.1.2] - 2026-06-30

### Added
- Added trusted export token issuance, storage, consumption, and controller support for trusted export flows.
- Added dummy app documentation and integration coverage for trusted exports and token-based exports.

### Fixed
- Fixed dummy app CI execution so Rails discovers dummy tests without passing an extra test path argument.
- Fixed CI PostgreSQL health checks to use the configured database user and database.
- Fixed CI eager loading for manually registered dummy export definitions by excluding them from the Rails autoloader.

## [0.1.1] - 2026-04-28

### Changed
- Bumped the dummy app FlatPack dependency from `0.1.2` to `0.1.33` and pinned it by tag in `test/dummy/Gemfile`

## 0.1.0 - 2025-12-04

### Added
- Initial release
- Rails mountable engine structure
- PostgreSQL with UUID primary keys support
- TailwindCSS v4 integration
- GitHub Codespaces devcontainer configuration
- Docker Compose setup with PostgreSQL and Redis
- Install generator for host applications
- Comprehensive README and documentation
- Basic test suite with Minitest

[Unreleased]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.8.1...HEAD
[0.8.1]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.5.13...v0.6.0
[0.5.13]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.5.12...v0.5.13
[0.5.12]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.5.11...v0.5.12
[0.5.11]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.5.0...v0.5.11
[0.5.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/releases/tag/v0.4.0
[0.3.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/releases/tag/v0.3.0
[0.2.1]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/0.2.0...v0.2.1
[0.2.0]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/0.1.2...0.2.0
[0.1.2]: https://github.com/bowerbird-app/RecordingStudio_exportable/compare/v0.1.1...0.1.2
[0.1.1]: https://github.com/bowerbird-app/RecordingStudio_exportable/releases/tag/v0.1.1
