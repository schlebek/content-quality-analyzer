# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.3] - 2026-12-02

### Fixed
- TL;DR Generator intermittently failing with "Invalid JSON response from API": its output
  limit was raised from 1024 to 2048 tokens, so longer summaries are no longer cut mid-JSON.
- Pro models (e.g. `gemini-2.5-pro`) no longer receive `thinkingBudget: 0`, which they reject;
  they get extra output room instead, so thinking tokens do not truncate the answer.

### Changed
- All requests now set `responseMimeType: application/json`, so Gemini returns well-formed JSON
  without markdown fences.
- Clearer error messages: truncated responses (`MAX_TOKENS`), blocked prompts and other early
  stops are reported explicitly instead of the generic "Invalid JSON response from API".
- Cost tracking now includes thinking tokens (`thoughtsTokenCount`).

## [1.5.2] - 2026-05-27

### Fixed
- All global functions (`cqa_autoload`, `cqa_activate`, `cqa_uninstall`, `cqa_init`,
  `cqa_load_textdomain`, `cqa_invalidate_cache`) are now guarded with `function_exists()`.
  This prevents a fatal `Cannot redeclare` error when WordPress loads both the active plugin
  and a freshly uploaded ZIP with a different folder name (e.g. `content-quality-analyzer-master`).

## [1.5.1] - 2026-05-26

### Fixed
- Gemini 2.5+ / 3.x compatibility: added `thinkingConfig: {thinkingBudget: 0}` to all API
  requests to disable thinking tokens, which caused "Invalid JSON response from API" on newer models.
- Response parsing now filters out `thought: true` parts before extracting JSON — fallback for
  models that ignore `thinkingConfig`.

### Changed
- Default model updated to `gemini-3.5-flash`.

## [1.5.0] - 2026-05-12

### Added
- Manual override checkboxes for AI-Friendly criteria — allows marking warn/fail items as
  "Verified / Added" to reflect content that was manually corrected or added after the AI scan.
- New AJAX endpoint `cqa_save_aifriendly_override` persisting per-post override state in
  `_cqa_aifriendly_overrides` post meta.
- Green "manual" badge displayed on overridden criteria; AI-Friendly score recalculated live
  when overrides change.

### Fixed
- Unicode encoding bug: replaced `wp_localize_script()` with `wp_add_inline_script()` +
  `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` for both `cqaPanel` and `cqaAdmin` —
  Polish and other non-ASCII characters are no longer stored as `\uXXXX` escape sequences.
- All cached AJAX responses now use `JSON_UNESCAPED_UNICODE` flag in `wp_json_encode()` and
  `wp_send_json_success()`.
- Stale cache entries containing escaped Unicode sequences are auto-invalidated on next metabox load.

## [1.4.0] - 2026-04-20

### Added
- "Copy all fixes" button in Spelling Corrector results.
- SVG sparkline chart in Analysis History showing readability and AI-Friendly score trends.
- Client-side pagination (25 items/page) in Posts Overview admin page.
- Full JS i18n via `wp_localize_script()` — ~100 translated strings in `panel.i18n` / `admin.i18n`.
- New translation keys added to all 9 locales (de_DE, fr_FR, es_ES, it_IT, pt_BR, ru_RU, uk, nl_NL, cs_CZ).

### Changed
- Rewrote all 5 Gemini API prompts from Polish to language-neutral English; AI now responds in
  the same language as the input text.
- Replaced all inline `style=` attributes in JS render functions with proper CSS classes.
- Gutenberg sidebar rewritten from ES5 prototype-based class to functional component using
  `wp.element.useState` hooks.

### Fixed
- Removed `alert()` and `confirm()` dialogs — replaced with inline UI messages and two-click
  inline confirmation.

## [1.2.0] - 2026-04-20

### Changed
- WP.org compliance: replaced anonymous closures in hooks with named functions (`cqa_init`,
  `cqa_invalidate_cache`, `cqa_autoload`).
- WP.org compliance: removed `sslverify => false` from all `wp_remote_post()` and
  `wp_remote_get()` calls.
- WP.org compliance: added `sanitize_callback` to all `register_setting()` calls.
- WP.org compliance: replaced `@set_time_limit()` with conditional `function_exists()` check.
- Added `register_uninstall_hook()` pointing to `cqa_uninstall()` for clean option removal on delete.
- Added `register_activation_hook()` setting default options on first activation.
- Added full i18n support: `load_plugin_textdomain()` with 3-level locale fallback.
- All user-facing PHP strings wrapped in i18n functions (`__()`, `esc_html_e()`, `esc_attr_e()`).
- Added plugin header fields: Text Domain, Domain Path, Requires at least, Requires PHP, License,
  Plugin URI, Author URI.
- Fixed version constant mismatch (header vs `CQA_VERSION` constant now both `1.2.0`).
- Removed emoji from Plugin Name in header (kept in admin UI labels).

## [1.1.0] - 2025-12-01

### Added
- Analysis History section tracking readability and AI-friendly scores over time.
- TL;DR Generator producing a summary, key points, and one-liner.
- Rewrite Fragment tool with 3 AI-generated alternatives.
- Heading Structure analyzer (client-side, no API cost).
- Progress bar with per-step labels for "Analyze All".
- Cumulative API cost tracking displayed on the settings page.

## [1.0.0] - 2025-10-15

### Added
- Initial release.
- Spelling Corrector with inline fix/dismiss UI.
- Text Readability analysis (score, grade, reading time, 20+ metrics).
- AI-Friendly Check against 20 GEO/LLM criteria.
- Google Gemini API integration.
- Result caching via post meta with timestamp display.
- Works with Classic Editor and Block Editor (Gutenberg).

[Unreleased]: https://github.com/schlebek/content-quality-analyzer/compare/v1.5.1...HEAD
[1.5.1]: https://github.com/schlebek/content-quality-analyzer/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/schlebek/content-quality-analyzer/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/schlebek/content-quality-analyzer/compare/v1.2.0...v1.4.0
[1.2.0]: https://github.com/schlebek/content-quality-analyzer/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/schlebek/content-quality-analyzer/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/schlebek/content-quality-analyzer/releases/tag/v1.0.0
