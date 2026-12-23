This article is the reference for **writing a ZackSSH plugin** and **getting it into
the in-app Plugin Store**. It documents the manifest, the WebAssembly ABI, the
capability catalog, the resource limits, and the review-and-merge process for the
store index.

- Audience: plugin authors.
- Applies to: the desktop app (`zack-app`). The TUI (`zack`) does not load plugins.
- Source of truth: `src/plugins/` (pure, testable logic) and
  `zack-app/src/plugins/` (the wasmtime runtime, the store UI and the manager).

---

## Table of contents

1. [What a plugin is](#1-what-a-plugin-is)
2. [The trust model](#2-the-trust-model)
3. [Anatomy of a plugin](#3-anatomy-of-a-plugin)
4. [The capability catalog](#4-the-capability-catalog)
5. [The WebAssembly ABI](#5-the-webassembly-abi)
6. [Lifecycle hooks](#6-lifecycle-hooks)
7. [Host functions (imports)](#7-host-functions-imports)
8. [UI model: the display list](#8-ui-model-the-display-list)
9. [HTTP, storage and notifications](#9-http-storage-and-notifications)
10. [Resource limits](#10-resource-limits)
11. [Writing a plugin (worked example)](#11-writing-a-plugin-worked-example)
12. [Testing locally](#12-testing-locally)
13. [Publishing a release](#13-publishing-a-release)
14. [Submitting to the Plugin Store](#14-submitting-to-the-plugin-store)
15. [Review checklist](#15-review-checklist)
16. [Troubleshooting](#16-troubleshooting)

---

## 1. What a plugin is

A ZackSSH plugin is a **core WebAssembly module** (no WASI, no `_start`) that the
desktop app runs in-process inside a `wasmtime` sandbox. Each plugin can:

- draw a small **sidebar panel** (labels, buttons, text fields, checkboxes,
  separators),
- add one **toolbar button** in a session,
- react to **connect / disconnect** events,
- read the saved **host list**, write the **clipboard**, make **HTTP requests**,
  keep its own **isolated key-value store**, and show **desktop notifications** —
  each only if the user granted the matching capability.

Everything a plugin can do is gated by a **fixed, compiled-in capability catalog**
and by the **user's explicit grant**. A plugin cannot read files, spawn processes,
open sockets directly, or reach the app's own data directory.

> The plugin API is young: the ABI is a hand-rolled contract (there is no guest
> SDK crate yet), and a few catalog capabilities are reserved for future host
> functions (see §4). Everything documented here is what the current build
> actually implements.

---

## 2. The trust model

Four rules shape the whole system:

1. **The manifest is data, not a grant.** Declaring `secrets:read` in
   `plugin.toml` only means the plugin *may ask* for it. Access is decided by the
   user's grant.
2. **Every host function re-checks the grant at call time.** A denied call traps
   immediately; nothing is executed. Granting is enforced at a single chokepoint
   (`GrantedCapabilities::require`), not just at parse time.
3. **The store index is human-reviewed.** What exists in the Store, and the exact
   checksum of each version, comes from a reviewed JSON index in a separate
   repository. New plugins and updates reach it only through a pull request a
   maintainer merges by hand.
4. **The bytes are pinned by SHA-256.** The app streams the release asset, hashes
   it as it arrives, and only writes it to disk if the hash matches the index. The
   module is re-hashed on load, so a plugin modified on disk refuses to run.

The practical consequence for authors: **you do not get to grant yourself
anything.** You ask for the smallest set of capabilities you need, and the user
approves each one.

---

## 3. Anatomy of a plugin

A plugin lives in its own Git repository. A typical layout:

```text
zackssh-plugin-hello/
├── Cargo.toml
├── plugin.toml            # the manifest (canonical, for you and for review)
├── src/
│   └── lib.rs             # the wasm module
└── .github/workflows/
    └── release.yml        # builds plugin.wasm and attaches it to a release
```

At runtime the app stores each installed plugin under the config directory:

```text
<config>/plugins/
├── registry.toml          # installed plugins + the user's grants (single source of truth)
├── <plugin-id>/
│   └── plugin.wasm        # the module (the store always installs it as plugin.wasm)
└── data/<plugin-id>/
    └── store.toml         # the isolated storage:plugin store
```

`<config>` is the platform config directory (`%APPDATA%\zackssh` on Windows,
`~/.config/zackssh` on Linux, `~/Library/Application Support/zackssh` on macOS).

> For **store installs** the app reconstructs the manifest from the reviewed index
> entry and stores it inline in `registry.toml`; it does not read `plugin.toml`
> from disk. Keep `plugin.toml` in your repo as the canonical manifest, but treat
> the index entry as what the app actually uses (see §14).

### `plugin.toml`

```toml
id = "com.example.hello"
name = "Hello"
version = "1.0.0"
author = "Your Name"
description = "Greets you and copies a snippet to the clipboard."
min_host_version = "0.16.0"
wasm_entry = "plugin.wasm"
icon = "icon.png"                       # optional
capabilities = ["clipboard:write"]      # the permissions you request
pricing = "free"                        # reserved; "free" is the only accepted value
```

| Field | Required | Rules |
|---|---|---|
| `id` | yes | Lowercase reverse-DNS id, at least two dot-separated labels, each `[a-z0-9-]` (no leading/trailing `-`), ≤63 chars per label, ≤128 total. |
| `name` | yes | Non-empty, ≤64 chars, no control characters. |
| `version` | yes | Semantic version (`1.2.0`). |
| `author` | yes | Non-empty. |
| `description` | yes | Non-empty, no control characters. |
| `min_host_version` | yes | Semantic version; the plugin refuses to load on an older host. |
| `wasm_entry` | yes | Relative path ending in `.wasm`, `/` separators, no `..`, no drive prefix. For store installs this is always `plugin.wasm`. |
| `icon` | no | Relative path to an image inside the plugin directory. |
| `capabilities` | no | Any subset of the catalog in §4. Duplicates are collapsed; catalog order is restored. |
| `pricing` | no | Reserved. Defaults to `"free"`; any other value is rejected. |

Parsing is **strict** (`deny_unknown_fields`): a typo like `capabilites` fails
with a clear error rather than being silently ignored. This is deliberate — a
misspelled capability must never look "granted".

---

## 4. The capability catalog

The catalog is compiled into the host. A plugin can only request these ten, spelled
exactly as shown.

| Wire string | Risk | Consent text shown to the user | Host function today |
|---|---|---|---|
| `hosts:read` | low | See your saved hosts (names, addresses and users). | `host_hosts_list` |
| `hosts:write` | medium | Create, edit and delete saved hosts. | — reserved |
| `terminal:read` | low | Read the terminal output of your sessions. | — reserved |
| `terminal:write` | medium | Send input to your terminal sessions. | — reserved |
| `clipboard:read` | low | Read the contents of the system clipboard. | — reserved |
| `clipboard:write` | low | Copy text to the system clipboard. | `host_clipboard_write` |
| `network:http` | high | Send data to servers on the internet. | `host_http_fetch` |
| `storage:plugin` | low | Keep its own private notes (isolated per plugin). | `host_storage_get`, `host_storage_set` |
| `notifications:show` | low | Show desktop notifications. | `host_notify` |
| `secrets:read` | critical | Read your decrypted passwords and private keys. | — reserved |

Notes:

- **"Reserved"** capabilities are part of the catalog (so the consent UI and the
  index format are stable) but have **no host function in the current build**.
  Requesting one shows up in the consent dialog yet cannot be exercised. Do not
  request a reserved capability.
- `secrets:read` **plus** `network:http` is the classic exfiltration path. The
  Store and the consent dialog flag that combination prominently. If your plugin
  needs both, expect close review and a strong justification.
- A plugin that declares **no** capabilities is always runnable.

---

## 5. The WebAssembly ABI

The module is a **core wasm module**. It must not import anything outside the
`host` module (no WASI). Build it for the `wasm32-unknown-unknown` target.

### Required exports

| Export | Signature | Purpose |
|---|---|---|
| `memory` | linear memory | The host reads/writes plugin strings here. |
| `host_alloc` | `(len: i32) -> i32` | The host calls this to reserve `len` bytes in the plugin's memory for a string *result*. Required if you use any host function that returns a string. |

### String convention

- **Into the host** (e.g. `host_label`): the plugin passes `(ptr, len)` pointing at
  UTF-8 bytes inside its exported `memory`.
- **Out of the host** (e.g. the value of `host_text_input`): the host calls your
  `host_alloc(len + 4)`, writes a **4-byte little-endian length** followed by the
  UTF-8 bytes at the returned pointer, and returns that pointer to you.
- **A pointer of `0` means "absent"** (no value).

A minimal Rust helper to read a returned string:

```rust
/// # Safety: `ptr` must come from a host function this frame.
unsafe fn read_string(ptr: i32) -> &'static str {
    if ptr == 0 {
        return "";
    }
    let p = ptr as *const u8;
    let len = u32::from_le_bytes([*p, *p.add(1), *p.add(2), *p.add(3)]) as usize;
    core::str::from_utf8_unchecked(core::slice::from_raw_parts(p.add(4), len))
}
```

---

## 6. Lifecycle hooks

All hooks are **optional**: if you do not export one, the host simply skips it.

| Hook | Signature | When it is called |
|---|---|---|
| `on_load` | `() -> ()` | Once, when the plugin instance is first created. |
| `render_sidebar_panel` | `() -> ()` | Every frame, to draw the sidebar panel. Emit UI via the display list (§8). |
| `render_toolbar_button` | `() -> i32` | Every frame, to supply a session-toolbar button caption. Return a pointer to a length-prefixed string, or `0` for no button. |
| `on_toolbar_click` | `(ptr, len) -> ()` | The user clicked your toolbar button. The argument is your **plugin id**. |
| `on_connect` | `(ptr, len) -> ()` | A session connected. The argument is the **host name**. |
| `on_disconnect` | `(ptr, len) -> ()` | A session disconnected. The argument is the **host name**. |
| `on_unload` | `() -> ()` | The instance is being dropped (disable, update, uninstall, quit). |

A plugin with no `render_sidebar_panel` and no `render_toolbar_button` still
receives the lifecycle events; that is a valid "headless" plugin.

---

## 7. Host functions (imports)

All imports live in the module **`host`**.

### UI primitives (no capability needed)

| Import | Signature | Returns |
|---|---|---|
| `host_label` | `(ptr, len)` | — emits a text label. |
| `host_button` | `(ptr, len)` | `1` if the button was clicked since the previous frame, else `0`. |
| `host_text_input` | `(id_ptr, id_len, hint_ptr, hint_len)` | pointer to the current value (a hint is used until the user edits it). |
| `host_checkbox` | `(ptr, len, checked)` | `1`/`0` for the current checked state. |
| `host_separator` | `()` | — a horizontal rule. |
| `host_horizontal_begin` | `()` | — start a horizontal row. |
| `host_horizontal_end` | `()` | — end the current horizontal row. |

### Data and actions (capability-gated)

| Import | Signature | Capability | Returns |
|---|---|---|---|
| `host_hosts_list` | `() -> i32` | `hosts:read` | pointer to a JSON array of host summaries. |
| `host_clipboard_write` | `(ptr, len)` | `clipboard:write` | — copies the text. |
| `host_http_fetch` | `(ptr, len) -> i32` | `network:http` | pointer to the result string (see §9). |
| `host_storage_get` | `(ptr, len) -> i32` | `storage:plugin` | pointer to the value, or `0` if unset. |
| `host_storage_set` | `(k_ptr, k_len, v_ptr, v_len) -> i32` | `storage:plugin` | `0` on success, `1` if the quota was exceeded. |
| `host_notify` | `(t_ptr, t_len, b_ptr, b_len)` | `notifications:show` | — shows a desktop notification. |

`host_hosts_list` returns JSON shaped like:

```json
[
  { "name": "prod-web-1", "address": "203.0.113.10", "port": 22,
    "user": "deploy", "auth": "key" }
]
```

`auth` is one of `"agent"`, `"key"` or `"password"`. No passwords or key paths are
ever included — `hosts:read` is deliberately secret-free.

---

## 8. UI model: the display list

egui is immediate-mode, and the host cannot re-enter the UI from inside a wasm
call. So each `render_*` call **appends** to a display list (labels, buttons,
inputs, …) and the host draws that list after the call returns. Interaction comes
back on the **next** frame:

- **Buttons** report the click that landed since the previous frame.
- **Text fields** keep their state on the host, keyed by the field id; you re-read
  the value each frame via the returned pointer.
- **Checkboxes** keep their state on the host, keyed by the label.

So a plugin is a pure function of "current state → draw list", with input arriving
one frame late. That is why `host_text_input` returns the *current* value rather
than an edit event: you always render the latest value.

`host_horizontal_begin` / `host_horizontal_end` nest, so you can lay out a row of
controls.

---

## 9. HTTP, storage and notifications

### HTTP (`network:http`)

`host_http_fetch(url)` is **asynchronous**:

1. The first call for a URL returns the sentinel string `"pending"` and enqueues a
   background fetch on the host.
2. A later frame returns the cached result, which is either
   `"ok:<status>\n<body>"` or `"err:<message>"`.

The host caches by URL, so a plugin should treat `"pending"` as "try again next
frame" and parse the result once it stops being `"pending"`. There is no streaming
or header API.

### Storage (`storage:plugin`)

A per-plugin key-value store, isolated by plugin id (plugin A cannot read plugin
B's data). Keys are ≤128 bytes. The store is a byte quota (default 1 MiB) counted
as the sum of key and value lengths. `host_storage_set` returns `1` when a write
would exceed the quota (the write is rolled back), so handle that instead of
assuming success.

### Notifications (`notifications:show`)

`host_notify(title, body)` requests a desktop notification. On platforms without a
notification backend it is a no-op.

---

## 10. Resource limits

Every call runs under hard limits so a plugin can never freeze the UI:

| Limit | Default | Behaviour on breach |
|---|---|---|
| **Fuel** (instructions per call) | 50,000,000 | The call is skipped for that frame. |
| **Memory** (linear memory per instance) | 32 MiB | The call traps. |
| **Timeout** (wall clock per call) | 16 ms | The call is interrupted (epoch-based). |
| **Storage** (per plugin) | 1 MiB | `host_storage_set` returns `1`. |
| **Consecutive overruns** | 5 | The plugin is **disabled** and the user is notified. |

A *successful* call resets the consecutive-overrun counter, so a plugin that
occasionally spikes is not killed. Five consecutive fuel/timeout breaches disable
it.

Practical guidance: keep `render_*` cheap (it runs every frame at up to 60 FPS).
Do expensive work in `on_load` or across frames, never in a spin loop.

---

## 11. Writing a plugin (worked example)

This is the smallest useful shape: a `no_std` Rust `cdylib` targeting
`wasm32-unknown-unknown`. It declares `clipboard:write` and copies a line when its
button is pressed.

> Edition 2024 syntax: extern blocks are `unsafe extern "C"` and export attributes
> are `#[unsafe(no_mangle)]`. On an older edition, write `extern "C"` and
> `#[no_mangle]` instead.

### `Cargo.toml`

```toml
[package]
name = "zackssh-plugin-hello"
version = "1.0.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[profile.release]
opt-level = "s"
lto = true
strip = true
panic = "abort"
```

### `.cargo/config.toml`

```toml
[build]
target = "wasm32-unknown-unknown"

[target.wasm32-unknown-unknown]
rustflags = ["-C", "link-arg=--no-entry"]
```

### `src/lib.rs`

```rust
//! A minimal ZackSSH plugin: one label and one button.
#![no_std]

use core::panic::PanicInfo;

#[panic_handler]
fn panic(_: &PanicInfo) -> ! {
    loop {}
}

// Host imports. On edition 2024 the block must be `unsafe extern`.
#[link(wasm_import_module = "host")]
unsafe extern "C" {
    fn host_label(ptr: *const u8, len: usize);
    fn host_button(ptr: *const u8, len: usize) -> i32;
    fn host_clipboard_write(ptr: *const u8, len: usize);
}

// A tiny bump allocator. Strings are byte-aligned, so this is enough for the
// host_alloc contract. Real plugins should size the arena from the limits in §10.
static mut NEXT: usize = 1024;

#[unsafe(no_mangle)]
pub extern "C" fn host_alloc(len: i32) -> i32 {
    // SAFETY: single-threaded wasm; the host owns the lifetime.
    unsafe {
        let ptr = core::ptr::addr_of_mut!(NEXT);
        let start = *ptr;
        *ptr = start + len.max(0) as usize;
        start as i32
    }
}

#[unsafe(no_mangle)]
pub extern "C" fn render_sidebar_panel() {
    emit(host_label, "Hello from a plugin");
    if unsafe { host_button("Copy snippet".as_ptr(), 12) } == 1 {
        let text = "echo hello";
        unsafe { host_clipboard_write(text.as_ptr(), text.len()) };
    }
}

fn emit(f: unsafe extern "C" fn(*const u8, usize), text: &str) {
    unsafe { f(text.as_ptr(), text.len()) }
}
```

Build it:

```sh
cargo build --release
# -> target/wasm32-unknown-unknown/release/zackssh_plugin_hello.wasm
```

Rename the artefact to **`plugin.wasm`** for the release (see §13). Verify the
module exports what the host expects:

```sh
wasm-objdump -x plugin.wasm | grep -E 'Export|Import'
# exports: memory, host_alloc, render_sidebar_panel
# imports: host.host_label, host.host_button, host.host_clipboard_write
```

### The equivalent hand-written WAT

Useful to sanity-check the ABI without a toolchain. This module does nothing but
is structurally valid:

```wat
(module
  (import "host" "host_label" (func $label (param i32 i32)))
  (memory (export "memory") 1)
  (global $next (mut i32) (i32.const 1024))
  (func (export "host_alloc") (param $len i32) (result i32)
    (local $p i32)
    (local.set $p (global.get $next))
    (global.set $next (i32.add (global.get $next) (local.get $len)))
    (local.get $p))
  (func (export "render_sidebar_panel"))
)
```

> The ABI is currently hand-rolled — there is no guest SDK crate. If you publish a
> reusable helper crate, keep the wire format identical to §5–§9.

---

## 12. Testing locally

The app installs from the reviewed Store, so to iterate on a plugin before it is
listed, **sideload** it by hand. The app's registry is a plain TOML file.

1. Create the plugin directory and drop in the module:

   ```text
   <config>/plugins/com.example.hello/plugin.wasm
   ```

2. Add an entry to `<config>/plugins/registry.toml` (create the file if it does not
   exist). The manifest is stored **inline**, and `granted` lists the capabilities
   the user has approved:

   ```toml
   [[plugin]]
   enabled = true
   granted = ["clipboard:write"]

   [plugin.manifest]
   id = "com.example.hello"
   name = "Hello"
   version = "1.0.0"
   author = "Your Name"
   description = "Greets you and copies a snippet to the clipboard."
   min_host_version = "0.16.0"
   wasm_entry = "plugin.wasm"
   capabilities = ["clipboard:write"]
   ```

3. Restart the app. Open **Settings → Plugins → Installed**. Your plugin appears
   with an enable toggle and an **Uninstall** button; its panel shows in the
   sidebar while enabled and fully granted.

Notes:

- **Granting is per capability.** Every capability in `capabilities` must also be
  in `granted`, or the plugin is not runnable. A plugin with no capabilities needs
  no `granted` line.
- **Tamper check.** The app re-hashes the module on load and refuses to run it if
  it does not match `installed_sha256`. Omit `installed_sha256` while iterating
  (or update it after every rebuild, e.g.
  `sha256sum <config>/plugins/com.example.hello/plugin.wasm`).
- **Storage** lives in `<config>/plugins/data/<id>/store.toml`; delete it to reset.
- **Failures are logged** to `<config>/logs/zackssh.log` and surfaced as a notice in
  the Plugins tab (compile errors, missing exports, tamper mismatches, quota).

Run the host-side unit tests for the runtime as a reference for expected behaviour:

```sh
cargo test -p zack-app plugins
cargo test -p zackssh plugins
```

---

## 13. Publishing a release

The Store derives the download URL from your repository and version:

```text
<repo_url>/releases/download/v<latest_version>/plugin.wasm
```

So a release must satisfy three things **exactly**:

1. **Tag** = `v<version>`, matching the manifest `version` (e.g. `v1.0.0`).
2. **Asset name** = `plugin.wasm` (fixed — the index does not carry an asset name).
3. **Asset contents** = the exact bytes whose SHA-256 you will pin in the index.

A GitHub Actions release job that builds and attaches it:

```yaml
name: release
on:
  push:
    tags: ["v*"]
permissions:
  contents: write
jobs:
  wasm:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: wasm32-unknown-unknown
      - run: cargo build --release
      - run: cp target/wasm32-unknown-unknown/release/zackssh_plugin_hello.wasm plugin.wasm
      - uses: softprops/action-gh-release@v2
        with:
          files: plugin.wasm
```

Compute the checksum you will submit:

```sh
sha256sum plugin.wasm
# -> 64 lowercase hex characters
```

Reproducibility matters: the reviewer recomputes this hash from the release asset,
so build deterministically where you can and never edit the asset after publishing.

---

## 14. Submitting to the Plugin Store

The Store reads a single JSON index from the reviewed repository
**`definitelynotmaxx/zackssh-plugins-index`**
(`https://raw.githubusercontent.com/definitelynotmaxx/zackssh-plugins-index/main/plugins.json`).

### 14.1 Add or update your entry

Open a **pull request** that adds (or updates) your plugin in `plugins.json`:

```json
{
  "plugins": [
    {
      "id": "com.example.hello",
      "name": "Hello",
      "repo_url": "https://github.com/example/zackssh-plugin-hello",
      "latest_version": "1.0.0",
      "capabilities": ["clipboard:write"],
      "sha256": "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
      "author": "Your Name"
    }
  ]
}
```

| Field | Rules |
|---|---|
| `id` | Must match the manifest id, and follow the reverse-DNS rules in §3. |
| `name` | Display name (non-empty). |
| `repo_url` | `https://…` (or `http://…`); the release is downloaded from here. |
| `latest_version` | Semver; the release tag must be `v<latest_version>`. |
| `capabilities` | The **exact** set the version declares. Mirrors the manifest; drives the badges and the consent dialog. |
| `sha256` | 64 hex characters; the SHA-256 of the `plugin.wasm` asset. |
| `author` | Non-empty. |

Constraints the parser enforces: `deny_unknown_fields` (no extra keys),
**no duplicate ids**, and every field validated as above.

> The index has **no** `description`, `icon` or `min_host_version` field. For store
> installs the app reconstructs the manifest from the index: the description falls
> back to `name`, the icon is unset, and `min_host_version` becomes `0.0.0`. Keep
> the prose description in your repo's README and in `plugin.toml`.

### 14.2 Review and merge

A maintainer reviews the diff and, crucially, **recomputes the `sha256` from the
published release asset** and confirms it matches the source they reviewed. Nothing
is merged until that passes. This is the only thing binding a version to the exact
bytes users will install, so an entry with a wrong or stale hash is rejected.

### 14.3 What users see

Once merged and the index is refreshed, your plugin appears in
**Settings → Plugins → Store**. Installing it opens a **consent dialog** that lists
each requested capability with its one-line reason; the user must tick each one
explicitly before **Install** becomes available. On success the app downloads the
asset, verifies the SHA-256, and writes it atomically.

### 14.4 Updates

Publish a new release (`v1.1.0`) and update `latest_version` + `sha256` (and
`capabilities`, if they changed) in `plugins.json` via a new PR. The app compares
semver and offers an **Update**. If the update declares **new** capabilities, they
are **not** auto-granted: the update is staged and the user must re-approve the new
permissions. Removing a capability prunes the stale grant automatically.

---

## 15. Review checklist

Before you open the index PR, confirm:

- [ ] `plugin.toml` is valid, with a reverse-DNS `id` and a semver `version`.
- [ ] The release is tagged `v<version>` and the asset is named exactly `plugin.wasm`.
- [ ] The `sha256` in the index is the SHA-256 of that exact asset.
- [ ] `capabilities` in the index matches the manifest exactly.
- [ ] Every capability is **used** and **justified**; the set is as small as possible.
- [ ] You did **not** request a reserved capability (no host function exists for it).
- [ ] If you use `secrets:read` **and** `network:http`, the exfiltration warning is
      expected and the reason is documented in your README.
- [ ] `render_*` is cheap and does no unbounded work (see §10).
- [ ] The module exports `memory` and (if it returns strings) `host_alloc`.
- [ ] You tested a sideloaded build locally (§12).

---

## 16. Troubleshooting

| Symptom | Likely cause |
|---|---|
| Plugin does not appear in **Installed** | The `registry.toml` entry is missing, the id is invalid, or the module is missing. |
| Plugin appears but has no panel and no toolbar button | It is not **runnable** (disabled, or a declared capability is not granted), or it exports no `render_*` hook. |
| "was modified on disk and will not be loaded" | `installed_sha256` does not match the file; recompute it or clear the field while developing. |
| "could not instantiate plugin" | The module imports something the host does not provide (e.g. a WASI import) — build for `wasm32-unknown-unknown` with no WASI. |
| "plugin does not export `memory`/`host_alloc`" | A required export is missing, or `host_alloc` returns an out-of-bounds pointer. |
| Panel disappears after a moment | The plugin hit its fuel/timeout budget five times in a row and was disabled. Check the log. |
| `host_storage_set` returns `1` | The storage quota was exceeded; the write was rolled back. |
| A host function traps | The capability was not granted. This is by design — grant it (or stop calling it). |

Logs: `<config>/logs/zackssh.log`. Runtime notices also appear as messages in the
**Plugins** tab.

---

## See also

- `src/plugins/mod.rs` — module map and the trust model.
- `src/plugins/capability.rs` — the catalog, risk tiers and the exfiltration check.
- `src/plugins/manifest.rs` — `plugin.toml` parsing and validation.
- `src/plugins/index.rs` — the store index format and review notes.
- `src/plugins/install.rs` — SHA-256-verified download and atomic install.
- `src/plugins/limits.rs` — fuel / memory / timeout / storage limits.
- `zack-app/src/plugins/runtime.rs` — the wasmtime runtime and the ABI implementation.
- `zack-app/src/plugins/manager.rs` — install, lifecycle and the async HTTP cache.
- `zack-app/src/plugins/ui.rs` — the Plugins tab and the consent dialog.
