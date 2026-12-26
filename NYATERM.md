# NyaTerm GPUI Kit fork

## Test window pointer lock

Pin all six GPUI dependencies to
`nyakang/gpui@b8b2fd24e92c18b5cb552444a21e4c3d3b91ee2d` so Kit and
NyaTerm share the restored pointer lock behavior in GPUI test windows.
Verified on Linux x86_64 with `cargo tree --locked -p gpui-kit --depth 1`.

## macOS modal file panels (NyaTerm #1609)

Pin all six GPUI dependencies to
`nyakang/gpui@f187847712226148acfad0e88278f9374738d5eb` so Kit and NyaTerm
use the same implementation of open and save sheets in modal dialogs.
On Linux x86_64, `cargo check --locked -p gpui-kit` passed with existing
deprecation warnings. Native panel behavior still needs macOS validation.

## Linux GPU resume recovery

Pin all six standalone GPUI dependencies to
`nyakang/gpui@bee55145e350af5c40be8c31529db219a717a09b` so Kit uses the
surface and device recovery fixes for Linux X11 resume. Linux x86_64
`cargo check -p gpui-kit` passed with the new revision. Windows and macOS
runtime validation remain outstanding.

## Windows modal cursor ownership

Pin all six GPUI dependencies to nyakang/gpui@ab8c47c1b14a9fd56fb1b8add297ac75a43b7276
to share the disabled-owner cursor fix with NyaTerm. Linux locked Cargo metadata
resolves a single GPUI revision.

## Windows initial placement and shutdown queries

Pin all six GPUI dependencies to nyakang/gpui@72cbffae52bd63077024424dab50bc87ff33f78e
for restored first-show placement and typed Windows shutdown queries.
Windows x64 cargo check --locked -p gpui-kit passed with existing deprecation warnings.

## Windows shutdown (2026-12-20)

Pin all six dependencies to nyakang/gpui@9fa37ce31c50be6b2aee25beb8b157f5a048c3e8
to share the Windows shutdown APIs with NyaTerm. Verified on Linux x64 with
cargo check --locked -p gpui-kit.

## Non-Windows builds (2026-12-20)

Pin GPUI to nyakang/gpui@aea6a4e4725f787d448a5696ad78973d774b0c9e so ordinary
Linux builds can compile without test window support. Verified with
cargo check --locked -p gpui-kit on Linux x64.

## Upstream synchronization (2026-12-20)

Pin all six standalone GPUI dependencies to nyakang/gpui@a44f906eb77d42f80200953f44ea97026aa7076c
based on zed-industries/gpui@b3503fcd910f715554969a4750b737d0d81e1654.
The Apple text system no longer owns Metal shader features. Keep runtime_shaders
on gpui_platform and request only font-kit for the macOS text fixture.
The previous Kit tip 12870fd6d8860173f957947a88a1f610af2f2f11 remains at
backup/nyaterm-20261220. Validated cargo check --locked -p gpui-kit on
Windows x64 with Rust 1.100.1. Native macOS tests remain outstanding.

## X11 file drops (NyaTerm #1088)

Pin all six GPUI dependencies to `nyakang/gpui@479d46bf8272153646a8c8aad76990e31e9567a6`
so Kit and the application use the same X11 file URI preference fix.
Verified published dependency resolution on Linux x86_64 with
`cargo +stable tree --locked -p gpui-kit --depth 1`.

## Upstream synchronization (2026-12-14)

Rebased onto `longbridge/gpui-kit@e267c2d3d6c14a878d3c1bca6c24c7d174aef004`. Backup at `backup/nyaterm-20261214`. Pin all GPUI family dependencies to `nyakang/gpui@04a6604ec047c012a1d54239b7e79c8b10f969ae` for Windows maximized startup. Linux x64 Kit library test target built against the published revision.

## Upstream synchronization (2026-12-13)

Branch: `nyaterm`. Base: `longbridge/gpui-kit@b8bcec57301690c8aebc0f38eb7a8d15dc1cae4c`.
Previous tip `8f5d3757e83595f9784355122cd2646eee4b5bd6` retained at `backup/nyaterm-20261213`.

Rebase the Kit patches from the now merged #4576 onto main. Keep
presentation overrides, dialog tracking, source geometry and official macros.
Use the typed OpenType tag constructor for tabular figures. Pin all six
GPUI family entries to nyakang/gpui@84b6f88d240ad9ef46054997987b5b4129baf30b.

Linux x86_64, Rust 1.100.1: cargo test -p gpui-kit --test ui --features
test-support passed with the local GPUI tree. Verified published resolution
with cargo tree -p gpui-kit --depth 1.

Opt in to retaining editor undo and redo during temporary read-only
save locks. Ordinary input and textarea defaults are unchanged; disabling
an editor or replacing its value still clears history. Linux x86_64,
Rust 1.100.1: gpui-base temporary_readonly test passed.

## Previous notes

Branch: `nyaterm`. This 0.13.0 series is based on PR
<https://github.com/longbridge/gpui-kit/pull/4576> at the frozen head
`ab4aa8c50092e916ad58b55089f4f0a432456869` (not an upstream release or merged PR).
It replaces the 0.12.0 fork at
`919d2467152b7a753873b3f480b50ead1d3f7ea8`, whose original upstream base was
`10e7ceaf17ae2c9d93ae1e7b4f9ff7b869380c84`.
The old published branch is retained at `backup/nyaterm-before-standalone-20261210`.

## Runtime pin

All six direct standalone GPUI dependencies (core, platform, Apple, web, macros
and sum tree) pin `nyakang/gpui` revision
`5a6716f0292612565c41d8bb8e47f0eb9b18d23e` on branch `nyaterm`.
The default standalone dependency graph resolves the complete family from that
revision without local patches. The full upstream workspace lock also retains
optional Fast/development dependencies; those are not NyaTerm's runtime graph. The public `gpui-pre` feature name remains for
compatibility; it now selects standalone GPUI. Official macros require a
`gpui` crate name: Kit-only consumers use `extern crate gpui_kit as gpui;`.
NyaTerm already directly depends on that same GPUI revision.

## Retained patch contracts

Concern-separated commits preserve viewport-hover scrollbars, current-window
popup sizing/appearance, opt-in right-click capture, disabled controls, tab
presentation, native overlays, notification stacking, tracked dialog lifetimes,
number-input accessibility focus, selectable code blocks, atomic input edits,
viewport observations and Markdown source navigation.

Upstream `open_dialog` continues returning `DialogId`. NyaTerm's separate
`open_tracked_dialog` returns a lifetime handle, invalidated through the shared
close-by-ID, top-close and close-all paths. The new regression closes a buried
tracked dialog by ID without deactivating the top dialog, then closes the top.
The inline text geometry adapter uses upstream caret layout and validates the
source offset. Upstream RTL chevrons and flex-shrink behavior are retained.

Sheet native-input policy now follows `overlay(false)`: nonmodal sheets claim
only regional input; modal sheets still block the backdrop. The existing
upstream pointer regression catches a stale unconditional modal wrapper.

The old notification-position/overflow patches (`2d31a15d`, `b8d7b5d6`) are
superseded by upstream's in-flow first-line-height icon alignment. It preserves
unclipped presentation without an absolute child. Historical notes live in
[the 0.12 fork history](docs/nyaterm-012-history.md); their validation applies
only to the historical baseline.

## Validation

Linux x86_64, Rust 1.100.1:

- Base, Component and Kit default-backend `cargo check`: passed.
- Base library tests: 2,072 passed. Component library tests: 1,016 passed; Kit library target has no unit tests. Includes the nonmodal sheet and tracked-dialog regressions.
- `bun script/check-gpui-pin.ts`: passed (official-family stage and final fork pin).
- `cargo clippy -p gpui-base -p gpui-component -p gpui-kit --all-targets --features gpui-kit/test-support --locked`: passed against the published GPUI revision. Remove one redundant clone in an upstream virtual-list test for Rust 1.100 Clippy; the existing unused `enum-iterator` manifest warning remains.
- `cargo test -p gpui-kit --test ui --features test-support --locked`: passed (profile edit/save interaction).
- `cargo check --tests --manifest-path tests/fixtures/kit-only/Cargo.toml`: passed with the official macro alias and no direct GPUI dependency.
- Scoped rustfmt covers every fork-modified Rust file.

The default standalone backend is the supported NyaTerm configuration. GPUI Fast
remains optional upstream functionality; it does not provide NyaTerm native
overlay extensions and is not claimed to pass this fork's native acceptance.
Windows/macOS runtime behavior still requires native OS validation; the GPUI
fork records platform cross checks and the fixtures to execute before release.

## Privacy-lock runtime alignment

Pin the entire GPUI family to nyakang/gpui 4f12366606412589846dcecd0927ff91c034a0bb for first-frame protection and Wayland restoration. Verified one runtime with cargo tree --locked -p gpui-kit -i gpui on Linux.

Weston follow-up pinned to cd2f5ae30985490feb8184768745a9269cb00da6. Verified the locked GPUI tree on Linux.

## macOS modal concealment

Pin GPUI to e6ae148fc2ba4afce7212a03b5aa45751678cf8d for dialog suspension during lock.
Linux cargo tree --locked -i gpui confirmed a single shared revision.

## Windows locked standby (#1530)

Align the nyaterm branch with GPUI 0df2323066fcc14497aee1dd7843d77c90011ed6
to keep interactive sessions refreshing after a console-off event. Verified
manifest and lockfile pins and GPUI Windows GNU all-targets compilation.
## Windows dead-key state (2026-12-25)

Pin all six GPUI dependencies to `nyakang/gpui@9b3c361c3c28b6d49021dfdac686fc231db9f374` so the kit shares the Windows dead-key state fix with NyaTerm.

## Secret-field IME composition (#1640, 2026-12-26)

Pin all six standalone GPUI dependencies to `nyakang/gpui@fcdc0b51f58fcc5cb3c5d0d04532291314ae723a`, which provides `accepts_ime_composition` for masked inputs. This keeps `gpui-base` and the application on one GPUI revision. The previous `03674dc2` pin cannot compile the new `InputBaseState` implementation because that trait method does not exist there.

Validated on Linux x86_64 with `CARGO_NET_GIT_FETCH_WITH_CLI=true cargo check -p gpui-base --no-default-features --features gpui-pre`. Existing deprecation warnings remain.

## Upstream synchronization (2026-12-26)

Merged `longbridge/gpui-kit@8f42b98e` into the `nyaterm` series. Retained NyaTerm's appearance, input-history, scrollbar, Markdown source-tracking, dialog and tab-bar behavior while incorporating the upstream test-context and rendering changes. The original tip is retained at `backup/nyaterm-sync-20261226-34bf6fb6913b`.

Linux x86_64, Rust stable: `cargo test -p gpui-base -p gpui-component -p gpui-kit --lib --no-fail-fast` passed. The standalone GPUI pair remains pinned to `nyakang/gpui@61e7a860` for this synchronization.

## X11 keyboard recovery dependency pin (#1644, 2026-12-26)

Pin the standalone GPUI family to the revision containing X11 keyboard
recovery after input-device re-enumeration. The kit must share the exact GPUI
revision with NyaTerm to avoid duplicate `links = "gpui"` packages.

Validated with the NyaTerm GPUI platform tests and application `cargo check`
after updating the lockfile.
