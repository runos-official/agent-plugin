# Changelog

All notable changes to the RunOS agent plugin are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the plugin uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.5] - 2026-12-31

### Fixed

- The check at the start of a session recognises a current `runos login` sign-in.
  Before, it said that no RunOS credential was found.
- A sign-in that an older CLI version stored no longer counts as a credential,
  because the RunOS identity service replaces it. The check tells the user to run
  `runos login`.

## [0.1.4] - 2026-09-02

### Changed

- **All four MCP servers are now declared, so the other three can be switched on
  from the interface.** Only `read` was declared, which meant reaching
  `sensitive-read`, `write` or `sensitive-write` required hand-editing JSON.
  Cursor offers no way to ship a server switched off: a plugin manifest has no
  `disabled` field, and an undeclared server cannot be enabled from the UI at
  all. So the choice was a switch the user can find, or a JSON file they have to
  be told about. The switch wins.

  Server names are `runos`, `runos-sensitive-read`, `runos-write` and
  `runos-sensitive-write`. Those exact spellings matter: the
  `beforeMCPExecution` guard keys on the server name, so a renamed server is a
  server the guard cannot describe.

  **What keeps this safe is not the declaration.** Every call to the three
  non-read servers is gated by the guard, which returns `ask` and runs
  `failClosed`. And since RunOS CLI 1.19.1 every tool carries an MCP annotation,
  so setting **Writes** to `Don't allow` leaves the reads working and switches
  the writes off. Before that release no tool was annotated, Cursor had to treat
  all of them as writes, and that same setting disabled everything. Declaring
  four servers would have been a poor trade without it.

  All four together publish about 693 distinct tools. Switch off what you are
  not using.

## [0.1.3] - 2026-09-02

The MCP server now starts in Cursor. Every earlier version shipped a server
Cursor could never launch.

### Fixed

- **Cursor now gets RunOS tools. It never did before.** Measured in Cursor
  3.18.9: `plugin-runos-runos` failed with `spawn ./bin/runos-mcp ENOENT` on
  every attempt since the plugin existed, so a Cursor install contributed
  skills, rules, commands and hooks and **zero tools**. Three launch forms were
  probed side by side in one window:

      command                          result
      ./bin/runos-mcp (cwd PLUGIN_ROOT) ENOENT, 0 tools
      ${PLUGIN_ROOT}/bin/runos-mcp      ENOENT, 0 tools, variable not expanded
      runos                             connected, 315 tools

  So Cursor expands `${PLUGIN_ROOT}` in neither `cwd` nor `command`, resolves a
  `./` command against the workspace rather than the plugin root, and DOES see
  the user's PATH. The last of those contradicts the assumption the launcher was
  built on.

  `.cursor-plugin/plugin.json` now declares its own `mcpServers` with the bare
  command `runos`, which Cursor's manifest supports and which overrides
  `mcp.json` discovery. The root `mcp.json` is unchanged and keeps the launcher
  form the Agent Plugins specification requires, so the portable bundle is not
  degraded to suit one host. This is the same layering already used for rules,
  commands and hooks.

### Changed

- **The session-start hook no longer offers `RUNOS_BIN` as the fix on Cursor.**
  Cursor launches the bare command, so `RUNOS_BIN` is never consulted and the
  old advice was a dead end. It now says to put the binary on the PATH the
  editor sees, and how. `RUNOS_BIN` still works for hosts that use the launcher.

## [0.1.2] - 2026-09-02

Marketplace submission preparation. No behaviour change: no skill, rule, hook or
MCP server was touched.

### Changed

- **Relicensed to Apache License 2.0.** Cursor requires marketplace plugins to be
  open source, and Elastic License 2.0 is source-available rather than
  OSI-approved. This repository carries skills, rules, manifests and launcher
  scripts, not the RunOS product, so it is licensed separately from and more
  permissively than what it talks to.

### Added

- **A logo, so the marketplace listing has a mark.** Cursor's submission
  checklist asks for a logo committed to the repo and referenced by a relative
  path. `assets/logo.svg` is the RunOS glyph, lifted from the console's own
  `RunOSLogo.svelte` and cropped to a square viewBox with the wordmark paths
  removed, so it is the same mark the product ships rather than a redrawing. It
  is vector, so the listing stays crisp at any tile size, and it carries a
  transparent background so it sits on a light or a dark card.

  `.cursor-plugin/plugin.json` gains `"logo": "assets/logo.svg"`. The root
  `plugin.json` does NOT, and must not: the published Agent Plugins 1.0.0 schema
  sets `additionalProperties: false` and permits no `logo` key, so adding one
  there would fail `make validate` and the Manifests workflow.

## [0.1.1] - 2026-09-01

Everything here was found by installing the plugin in a real Cursor window and by
four adversarial reviews of the skills. None of it was visible to the headless
checks, which were green throughout.

### Fixed

- **The install instruction could never work.** The README told users to symlink
  the checkout into `~/.cursor/plugins/local`. Cursor refuses a symlink whose
  target is outside that directory, and reports the refusal only in its own log,
  so the plugin looked installed and contributed nothing. The README now says to
  copy, and says why.
- **The plugin told users they had skipped a call they were never shown.** Cursor
  can block a tool call before the user sees anything, and still report
  `User chose to skip`. The skills knew the CLI refusal strings and none of the
  host's, so the agent read a host block as a human decision. All four skills now
  carry the host envelopes beside the CLI ones, with two rules: never say the user
  skipped, declined or rejected anything, and never report a host failure as a
  sign-in problem. The Cursor-only approval retry lives in `runos-safety.mdc`, not
  in the portable skills.
- **A public document called a credential tool safe.** `VERIFICATION.md` listed
  `services_netbird-server_credentials` among the commands that correctly stay on
  the read tier, "because their output is only host, port and URL fields". That
  reader returns `adminEmail` and `adminPassword` from a Kubernetes secret. Its
  DECLARED output named only two URLs, which is why an audit read from the manifest
  could not see it. Eight commands return real secrets, not five, and the guard
  script carried the correct count while the documents did not.
- **Three of four skills ended in a tool the plugin cannot provide.** The bundle
  declares one read-only server, but `deploy` is on `sensitive-write` and the sync
  and add tools are on `write`. Each skill now names the missing server, and says
  it is a missing server rather than a missing sign-in.
- The two-document gate is per server, not per session.
- `cli_version-check` was missing from every tool order.
- `apps_diff` requires a pulled `yaml_file`, and no skill produced one.
- The absolute-path trap quoted an error string that does not exist, and two
  parameters the named tool cannot take.
- An empty `RUNOS_ACCOUNT_ID` presents exactly like being signed out, and only
  `RUNOS_API_KEY` was covered.
- Corrected the published check counts, which were falsifiable in one command.
- Removed an internal service name and internal workflow narration from
  `VERIFICATION.md`, and matched both manifest descriptions to what actually ships.
- The documented install command copied a local virtualenv into the plugin folder.

### Known issue

Cursor does not launch the plugin's MCP server. `mcp.json` uses the only form the
Agent Plugins specification permits for a bundled executable: a `./` command with
`cwd` set to `${PLUGIN_ROOT}`. Cursor does not expand `${PLUGIN_ROOT}` in `cwd`
(specification 9.2), and resolves the `./` command against the open workspace
rather than the plugin root (specification 7.2.1), so the launch fails with
`ENOENT`. Skills, rules, commands and hooks are unaffected.

Until Cursor conforms, add a user-level MCP entry naming the `runos` binary by
absolute path. The plugin is not changed to match a non-conformant host.

## [0.1.0] - 2026-09-01

### Added

- Agent Plugins 1.0.0 manifest at `plugin.json`, and a Cursor manifest at
  `.cursor-plugin/plugin.json` that points at `com.cursor/` for rules, commands
  and hooks. Skills and `mcp.json` are shared by both formats.
- `mcp.json` declaring the RunOS read MCP server, `runos`.
- `bin/runos-mcp`, which resolves the RunOS CLI in the order `$RUNOS_BIN`,
  `PATH`, `~/.local/bin`, then the system location, and `exec`s that one binary
  with the environment passed through untouched.
- Four skills, three Cursor rules, three Cursor commands and two Cursor hooks.
- `com.cursor/hooks/guard_test.sh` and `com.cursor/hooks/binary_check_test.sh`,
  run by `make guard-test`, `make hook-test`, `make check` and CI. 84 and 36
  checks respectively.
- The leak gate, lifted from the RunOS CLI repo: `scripts/leakcheck.py`,
  `scripts/leakcheck.config`, `scripts/leakcheck_test.py`, an empty
  `scripts/leakcheck.baseline`, `.githooks/pre-commit` and
  `.github/workflows/leakcheck.yml`.
- `scripts/unscannable_check.py`, which fails on any tracked file the leak
  checker cannot read. See the note below.
- `scripts/validate_manifests.py` and `.github/workflows/schema.yml`, which
  validate both manifests against the published Agent Plugins 1.0.0 schemas,
  apply the specification rules a schema cannot express, and then apply this
  plugin's own rules.
- Elastic License 2.0, matching the other public RunOS repositories.

### Fixed after review

An adversarial review of the first version found these. Each is recorded with
what was measured, because several of them contradicted what the first version
asserted.

- **The `beforeMCPExecution` guard was fully bypassable.** It resolved the
  server name by splitting the payload on commas and braces and taking the first
  line-anchored match, so a nested key named `mcp_server_name` inside
  `tool_input` won on byte order and turned every `ask` into an `allow` for all
  three non-read servers. On the write server the model itself chooses the key
  names, so one extra map key defeated the guard. The guard now runs a scanner
  that tracks string state, escape state and brace depth and reads the field
  only at top level, with an awk-free most-restrictive-wins fallback for a host
  whose `awk` fails or misbehaves. Both serialisations of `tool_input` are
  covered, the documented string form and the object form the review used.
- **The guard blanket-allowed the read server, on a false premise.** The guard's
  comment, `runos-safety.mdc` and the README all stated that the `runos` server
  returns no credential. Measured against manifest 44.5.0: the plain `read` tier
  returns the Grafana admin password, the LiteLLM master key, the Langfuse
  initial user password and project secret key, the Vector ClickHouse password,
  the ClickHouse admin and readonly passwords, the LiteLLM provider API keys and
  arbitrary MinIO object content. The first five move to `sensitive_read` in
  CLI tool manifest 45.0.0, so a CLI older than that still has them on
  `read`. The guard now also asks on a credential-shaped tool name when the
  server is `runos`, and all three documents state what is true rather than what
  was assumed. That tool-name check is additive only, so it cannot go stale in
  the dangerous direction the "never key on a tool list" rule warns about.
- **The auth recovery string could never fire.** Every skill, rule, command and
  the sessionStart hook keyed recovery on the CLI's internal
  `auth.ErrNotAuthenticated` wording. That error is produced only where no
  credential path exists at all, and in that state the MCP server exits before
  it speaks MCP, so no tool returns it. The real states were measured by driving
  the live server: an invalid credential returns
  `{"error": "Invalid token", "statusCode": 401}`; an expired or absent
  interactive session returns `authentication required: run 'runos login'
  first`; with no credential on the machine `runos mcp serve read` exits 1 in
  about 33 ms with one stderr line and never speaks MCP. All eleven occurrences
  were corrected, and `make validate` now fails the build if the old wording
  reappears in shipped guidance.
- **Published measurements did not reproduce.** A timing table claimed 1788 ms
  with `authenticated: false` online and 50022 ms offline. Re-measured: 2131,
  2275 and 2338 ms online with `authenticated: true`, and 10042 ms offline,
  which is the single 10-second HTTP client timeout in the CLI's token refresh.
  The conclusion the table supported still holds and is now cited from the
  source instead. `VERIFICATION.md` records the correction rather than deleting
  it.
- **Both hook commands were written relative to the hooks directory.**
  `hooks.json` named `./sensitive-guard.sh`, which resolves to
  `<plugin-root>/sensitive-guard.sh` and does not exist. Cursor resolves a hook
  command against the plugin root: its documented tree puts `hooks/hooks.json`
  alongside a command of `./scripts/format-code.sh` with `scripts/` at the root.
  Both hooks would have been silently dead. They now name
  `./com.cursor/hooks/...` and `make validate` fails if a hook command does not
  resolve from the plugin root and is not executable.
- **The sessionStart hook reported all-clear in a state where nothing works.**
  With `RUNOS_API_KEY` set to an empty string and a valid session on disk it
  printed nothing. The CLI refuses a set-but-empty credential variable outright
  rather than falling back, so every MCP server was dead. It now checks both
  `RUNOS_API_KEY` and `RUNOS_ACCOUNT_ID` for that shape before anything else,
  and quotes the CLI's own error text.
- **The missing-binary message withheld the install command.** It told the agent
  to point the user at the install instructions without naming them, and an
  agent reading a hook does not have the README in context. Both install
  commands are now in the message, matching `bin/runos-mcp` and the README.
- **`runos-safety.mdc` understated `runos-sensitive-write`.** The README called
  it "secret writes and credential rotation". It is the only server carrying
  `deploy`, `apps_build`, `run`, `nodes_join-command`,
  `services_postgresql_exec-sql`, `services_postgresql_drop-database` and
  `storage-groups_wipe-device`. Both documents now say so.
- **`runos-bootstrap.mdc` told the agent to read a field that is often absent.**
  It said to read the error's `code` field and never the prose, but the 401 auth
  envelope carries `error` and `statusCode` only. The rule now says to branch on
  `code` when present and on `statusCode` otherwise, and names 401 explicitly.
- **`runos-yaml.mdc` did not cover the environment sidecars.** Its globs matched
  only `runos*.yaml`, so the committed plain sidecar and the gitignored secret
  sidecar named by the `apps-env` topic got no rule at all, and those are the
  files most likely to carry a secret into git. Globs added for both, and the
  rule now describes the pair and the one-key-in-one-file constraint.
- **Nothing told the agent that paths must be absolute.** The MCP server's
  working directory is the plugin folder. The specification requires it: a
  client MUST use the plugin root when `cwd` is omitted, and `${PLUGIN_ROOT}` is
  the same thing, so no `mcp.json` can point a stdio server at the workspace.
  Reproduced from this directory: `runos apps diff` answers "no runos*.yaml
  found in current directory". The safety rule, both path-passing skills, the
  deploy command and the README now say to pass absolute paths.
- **The README did not say that neither hook runs in a Cursor cloud agent.**
  Cursor's documentation lists `sessionStart` and `beforeMCPExecution` under
  hooks not available there, and that is precisely the headless environment the
  README recommends `RUNOS_API_KEY` for. Now stated in the README and in the
  safety rule.
- **The README pointed at a Cursor marketplace listing that does not exist.**
  Removed.

### Changed

- **`mcp.json` declares only the `runos` read server.** The requirement was that
  only the read server is enabled after install. The published 1.0.0 stdio
  object is closed over `type`, `command`, `args`, `env` and `cwd` and has no
  `enabled` field, so a manifest cannot declare a server and switch it off. The
  first version declared all four, stated the constraint, and never said that
  the requirement was therefore UNMET. The two real options were to declare all
  four and say plainly that an install may bring `runos-sensitive-write` up
  live, or to declare one and document the others as user-added. This ships the
  second, which is the only one that actually delivers the requirement. The
  README carries a copy-paste block for the other three, and all three were
  launched in both documented forms and returned their expected
  `serverInfo.name`. What is still unknown until a real Cursor window tests it:
  whether a client auto-enables a server it finds declared.
- **The `beforeMCPExecution` hook now sets `failClosed: true`.** Cursor's
  documentation recommends it for a security-critical hook of that kind, and the
  reason is the failure mode: a crashed fail-open guard waves a sensitive write
  through with no prompt and nothing reports it, while a crashed fail-closed
  guard denies calls loudly and can be seen and fixed. The first version argued
  for fail-open on availability grounds, which no longer holds now that the read
  server is known to return credentials. `sessionStart` keeps the default,
  because it carries no permission decision.
- **The sessionStart hook now always emits context.** It previously stayed
  silent when everything was present. It now says so in one short block and
  names the two refusal strings a tool really returns, which also makes it
  observable whether the hooks resolve at all.

### Removed

- **`bin/runos-mcp.cmd`.** Windows is not supported, and this is a limit of the
  standard. `mcp.json` names one `command`, the 1.0.0 stdio object has no
  per-platform variant, and the specification's only Windows clause is that a
  client MAY use a platform-specific interpreter to launch the resolved
  executable while keeping `command` as one token. So nothing in the package
  could ever select the `.cmd`, while the README called it "the Windows
  launcher". Shipping it implied support that did not exist. `make validate` now
  fails if `bin/` holds a file no `mcp.json` command names. Windows support
  returns when Agent Plugins gains per-platform commands.

### Notes

- `scripts/leakcheck.py`, `scripts/leakcheck_test.py` and
  `scripts/leakcheck.config` are byte-identical to the RunOS CLI copies. They
  are not forked. `.githooks/pre-commit` and the leak workflow ARE adapted,
  because this repository has two run points rather than three: it ships no
  binary, so it has no release script.
- **The leak gate has a hole, and it is not fixed here on purpose.**
  `leakcheck.py` reads a file as UTF-8 and returns `None` for content holding a
  NUL byte or non-UTF-8 bytes, then continues with no warning and no non-zero
  exit. Reproduced in this repository: a `.dat` file with a credential shape
  plus one NUL byte, a UTF-16 file, and a latin-1 file all passed with
  `leakcheck: clean` and exit 0, while the same content as plain UTF-8 failed
  with exit 1. Fixing it here would fork a file that is byte-identical across
  five public repos, which is a worse failure than the one being fixed, so the
  gap is filed against the CLI repository. `scripts/unscannable_check.py` closes
  it in this repository by failing on any tracked file leakcheck cannot read,
  and runs in the pre-commit hook, in CI and in `make check`.
- `scripts/leakcheck.baseline` starts empty. A line in it records a leak that
  already shipped, so an empty baseline is the goal state, not a starting
  inconvenience.
- `RUNOS_API_KEY` is deliberately absent from `mcp.json`. The specification
  expands only `${PLUGIN_ROOT}` and `${PLUGIN_DATA}`, so an entry naming any
  other variable would be passed through as literal text and would override the
  real value inherited from the environment. The validator fails the build if
  anyone adds one.
- `VERIFICATION.md` lists what has been measured and, at the end, what has NOT.
  The verification runs headless, with no Cursor installation present, so
  every claim about how Cursor itself behaves is documentation-grounded and
  unobserved. An earlier pass reported one of those as answered; it was not, and
  it has been demoted.
