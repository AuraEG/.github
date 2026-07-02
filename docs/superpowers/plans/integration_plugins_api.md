# AuraScope Integration Plugins API Reference

This document details the complete Lua API exposed to AuraScope plugins, including manifest structures, lifecycle hooks, state queries, action dispatching, modal overlays, keybindings, and async shell execution.

## 1. Plugin Manifest (`plugin.toml`)

Each plugin must contain a `plugin.toml` manifest file in its root directory.

```toml
name = "my-plugin"
version = "0.1.0"
author = "Developer Name"
main = "init.lua"

[[keybindings]]
key = "ctrl-t"
event = "open_tmux"

[config]
my_api_key = "some_api_value"
```

### Manifest Fields:
- `name` (string, required): The unique name of the plugin.
- `version` (string, required): Semantic version of the plugin.
- `author` (string, required): The author's name.
- `main` (string, required): Relative path to the entry script (usually `init.lua`).
- `keybindings` (list, optional): Static keyboard shortcuts that route directly to custom Lua events.
  - `key` (string): Key representation (e.g. `"ctrl-t"`, `"alt-z"`, `"g z"`).
  - `event` (string): The custom event triggered when matching key combination is pressed.
- `config` (table, optional): Custom configuration values injected into `ascope.config["plugin-name"]`.

---

## 2. Global `ascope` API

### 2.1 State Queries
- **`ascope.get_cwd() -> string`**
  Returns the current active directory.
- **`ascope.get_selection() -> string | nil`**
  Returns the absolute path of the currently highlighted item in the directory list.
- **`ascope.get_tab_list() -> table`**
  Returns a list of open tab paths.
- **`ascope.get_active_tab() -> number`**
  Returns the active tab index (1-indexed).

### 2.2 Action Dispatching
- **`ascope.navigate(path: string)`**
  Jumps to the specified directory.
- **`ascope.open_tab(path: string)`**
  Opens a new tab at the specified path.
- **`ascope.close_tab(index: number | nil)`**
  Closes the tab at the specified 1-indexed location. If index is omitted or `nil`, closes the current tab.
- **`ascope.notify(message: string, level: string | nil)`**
  Displays a status bar notification. Level can be `"info"`, `"warn"`, or `"error"`.

### 2.3 Modal / Overlay API
- **`ascope.open_modal(options: table)`**
  Opens a gorgeous, cyan-themed interactive generic list picker.
  `options` fields:
  - `title` (string): Header title of the modal.
  - `items` (table): List of items to select from. Each item must be a table with `{ label = "...", value = "..." }`.
  - `on_select` (function): Callback triggered when an item is selected. Callback signature is `function(item, mode)`.

### 2.4 Async Shell Execution
- **`ascope.exec_shell(cmd: string, args: table, callback: function)`**
  Runs a command in the background without locking the main thread.
  - `cmd` (string): Executable name (e.g. `"tmux"`).
  - `args` (table): List of argument strings.
  - `callback` (function): Triggered when execution completes. Signature: `function(stdout, stderr, exit_code)`.

### 2.5 Dynamic Keybindings & Config Injection
- **`ascope.register_key(binding: string, callback: function)`**
  Dynamically registers a hotkey sequence (e.g. `"ctrl-t"`, `"g z"`) that fires the callback on match.
- **`ascope.config`**
  Read-only global configuration table populated from manifests. Config for "my-plugin" is accessed via `ascope.config["my-plugin"]`.

---

## 3. Lifecycle Events

Register listeners using `ascope.on(event_name, callback)`.

- **`on_startup`**
  Fires once after all plugins are loaded on application start.
- **`on_enter`**
  Fires whenever active directory path changes. Payload: the new directory path string.
- **`on_file_select`**
  Fires when the cursor moves to highlight a new item. Payload: the highlighted file path string.
- **`on_tab_change`**
  Fires when the user switches tabs. Payload: the 1-indexed tab number.
- **`on_shutdown`**
  Fires when the application exits.
