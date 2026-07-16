# Building `blocklist-cli`: a guided Go project

This project is a Linux command-line application that blocks domains permanently or according to time-based rules. You will write the code one stage at a time. After each stage, stop and ask for a code review before moving on.

The project has two equally important goals:

1. Learn Go and Linux by building something real.
2. End with software that is tested, predictable, and safe enough to modify a system file as root.

This is a roadmap, not a copy-and-paste implementation. Each stage describes behavior and acceptance criteria while leaving the design and code to you.

## Scope and vocabulary

The first release blocks **hostnames**, such as `example.com`. It does not block an HTTPS path such as `example.com/videos`.

- A **domain rule** in this guide actually operates on a hostname.
- Blocking `example.com` does not automatically block `www.example.com` or other subdomains when using `/etc/hosts`.
- A **permanent rule** is always blocked.
- A **schedule rule** is blocked outside configured weekly access windows.
- A **quota rule** provides a limited amount of wall-clock access per week. It will come later.

The first backend manages a clearly marked section of `/etc/hosts`. A later backend can use a local DNS resolver for wildcard subdomain support.

### Security boundary

This tool can discourage ordinary browsing, but it cannot prevent a user with root access from disabling it. A browser using DNS-over-HTTPS may also bypass system DNS configuration. We will document and address these limitations rather than pretending the tool is tamper-proof.

## Target architecture

```text
human
  |
  v
blocklist CLI ---> validated configuration
  |                         |
  |                         v
  +---- apply command ---> rule evaluator ---> hosts renderer ---> /etc/hosts
                                  ^
                                  |
                           systemd timer (later)
```

Keep business logic independent from the operating system:

- Domain validation should not read files.
- Schedule evaluation should accept a `time.Time` instead of asking the clock directly.
- Hosts rendering should accept and return bytes or strings without writing a real file.
- Only a small application layer should perform privileged filesystem operations.

This separation makes the dangerous parts small and the important behavior easy to test.

## How our review cycle works

For every stage:

1. Read only the current assignment and its referenced concepts.
2. Implement it in a small, understandable change.
3. Run the required checks.
4. Tell me which stage is ready and ask me to review it.
5. Address the review findings before starting the next stage.

For a review, include any choices you were uncertain about. I will inspect the actual files, run the checks, and classify feedback as:

- **Blocking:** correctness, data-loss, security, or required behavior problems.
- **Suggestion:** a maintainability or clarity improvement that need not block progress.
- **Question:** a design choice worth explaining before we continue.

Do not hide failing tests. A failing test is useful evidence, especially while learning.

## Quality gate used throughout the project

These commands become the basic local quality gate:

```bash
gofmt -w .
go test ./...
go vet ./...
```

Later stages add integration tests and the race detector:

```bash
go test -race ./...
```

Avoid adding a dependency merely to save a few lines. Dependencies are allowed when they provide a substantial, well-tested capability.

## Roadmap

| Stage | Deliverable | Main lesson |
| --- | --- | --- |
| 1 | Testable CLI skeleton | Go modules, packages, arguments, exit codes |
| 2 | Hostname value type | Validation, normalization, table-driven tests |
| 3 | Versioned JSON configuration | Serialization, validation, filesystem paths |
| 4 | `ban`, `unban`, and `list` | Application services and CLI flags |
| 5 | Pure `/etc/hosts` renderer | Idempotence and preserving user data |
| 6 | Safe `apply` command | Privileges, locks, atomic writes, metadata |
| 7 | Weekly schedules | Time zones, boundaries, deterministic clocks |
| 8 | systemd automation | Services, timers, logs, failure recovery |
| 9 | Weekly access sessions | Persistent state and explicit quota semantics |
| 10 | DNS backend | Subdomains, caches, DNS-over-HTTPS limitations |
| 11 | Release hardening | Packaging, documentation, CI, security review |

---

# Stage 1 — Testable CLI skeleton

## Goal

Create a small Go command that has useful help and version behavior without using a CLI framework. The main lesson is how to keep command-line behavior testable without launching subprocesses.

## Before coding

Check the environment:

```bash
go version
git status
```

Go is already installed in the current environment. This workspace is not currently recognized as a Git repository. You may initialize one if this is your real project directory and Git permits it:

```bash
git init
```

Choose a module path. If the project will live on GitHub, use its future repository path:

```bash
go mod init github.com/YOUR-NAME/blocklist-cli
```

Replace `YOUR-NAME`; do not keep the placeholder. A local-only module path such as `blocklist-cli` also works while learning, but a repository path is better before publishing.

Read these standard-library topics as you encounter them:

- `os.Args`
- `os.Exit`
- `io.Writer`
- `bytes.Buffer`
- table-driven tests with `testing.T.Run`

## Required files

Use this initial layout:

```text
go.mod
cmd/
  blocklist/
    main.go
    run.go
    run_test.go
```

You may organize the two non-test Go files differently if the same separation remains clear.

## Required behavior

Build a command named `blocklist` with the following interface:

| Arguments | Standard output | Standard error | Exit code |
| --- | --- | --- | --- |
| no arguments | usage text | empty | `0` |
| `help` or `--help` | usage text | empty | `0` |
| `version` or `--version` | `blocklist dev` | empty | `0` |
| unknown command | empty | an error naming the command | `2` |

Every textual output must end with a newline. The usage text must mention the `help` and `version` commands.

Use this testable shape conceptually:

```text
run(arguments, standardOutput, standardError) -> exitCode
```

The real `main` function should only pass process arguments and streams to `run`, then terminate with its returned status. Do not call `os.Exit` from the testable command logic because it would terminate the test process.

You decide the exact Go signatures and usage wording.

## Tests

Write table-driven unit tests covering all rows in the behavior table. Tests should call the command logic directly with in-memory output buffers.

Check all of the following:

- exit code;
- standard output;
- standard error;
- final newline;
- the unknown command appears in its error message.

Do not test this stage by executing the compiled binary from the unit test. Direct tests will be faster and will teach the separation we need later.

## Manual verification

Run:

```bash
go test ./...
go vet ./...
go run ./cmd/blocklist
go run ./cmd/blocklist version
go run ./cmd/blocklist something-unknown
go build -o ./bin/blocklist ./cmd/blocklist
./bin/blocklist --help
```

The unknown-command invocation should cause `go run` to report the program's non-zero exit status. That is expected.

`bin/` contains a build artifact and should not be committed. Add it to `.gitignore` if you use it.

## Acceptance criteria

- `go test ./...` passes.
- `go vet ./...` passes.
- All Go files are formatted with `gofmt`.
- Command behavior matches the table exactly.
- Command logic can be tested without starting another process.
- No third-party dependencies have been added.
- There is no domain-blocking implementation yet.

## Stop point

Stop after Stage 1. Ask me to review it before proceeding to Stage 2.

---

# Stage 2 — Validated hostname type

## Deliverable

Create an internal domain model representing one hostname. Raw user strings must not travel through the rest of the program after validation.

Requirements:

- Trim surrounding whitespace.
- Normalize ASCII letters to lowercase.
- Remove one optional final dot: `Example.COM.` becomes `example.com`.
- Reject schemes, ports, paths, query strings, IP addresses, empty labels, labels longer than 63 characters, and total names longer than 253 characters after normalization.
- Accept only ASCII hostnames for the first release. Internationalized names are postponed until we deliberately add IDNA conversion.
- Each label may contain letters, digits, and internal hyphens, but cannot start or end with a hyphen.
- Decide whether a single-label hostname such as `localhost` is allowed, explain the choice in a package comment, and test it.

Use table-driven tests with valid and invalid cases. Expose behavior, not internal representation. Do not use a regular expression so complicated that a new Go programmer cannot audit it.

Production lesson: validation is part of the security boundary because a hostname will eventually be written to a root-owned system file.

---

# Stage 3 — Versioned configuration

## Deliverable

Define and load a versioned JSON configuration. JSON keeps this stage in the standard library; another format can be added later if it proves valuable.

Initial shape:

```json
{
  "version": 1,
  "rules": [
    {
      "hostname": "example.com",
      "mode": "permanent"
    }
  ]
}
```

Requirements:

- Reject unknown top-level and rule fields.
- Reject unsupported configuration versions.
- Reject duplicate normalized hostnames.
- Validate all hostnames through Stage 2's type.
- Produce errors with enough context to locate the bad rule.
- Treat a missing file differently from malformed data.
- Accept an explicit path so tests can use `t.TempDir()`.
- Never read `/etc` in unit tests.

The production default will eventually be `/etc/blocklist-cli/config.json`. It must be root-owned once a root service trusts it. A privileged service must not blindly trust a configuration file writable by an unprivileged account.

---

# Stage 4 — Rule management commands

## Deliverable

Implement:

```text
blocklist ban HOSTNAME
blocklist unban HOSTNAME
blocklist list
```

Add a global `--config PATH` option so development and tests never need to touch `/etc`. Commands should operate through an application layer rather than combining parsing, validation, storage, and presentation in one function.

Requirements:

- `ban` is idempotent: banning an already banned hostname succeeds without creating a duplicate.
- Decide whether `unban` of a missing hostname is an error, document the choice, and test it.
- `list` is stable and alphabetically sorted.
- Writes do not leave a partially written configuration if the process fails midway.
- Errors preserve their underlying causes where useful and are shown once by the CLI boundary.

At this stage, commands change only the selected configuration file. They do not edit `/etc/hosts`.

---

# Stage 5 — Pure hosts-file renderer

## Deliverable

Write a pure transformation that receives existing hosts-file content and the currently blocked hostnames, then returns new content.

The managed section should be recognizable:

```text
# BEGIN blocklist-cli — DO NOT EDIT
0.0.0.0 example.com
:: example.com
# END blocklist-cli
```

Requirements:

- Preserve every byte outside the managed section whenever practical.
- Sort and deduplicate generated entries.
- Emit both IPv4 and IPv6 blocking entries.
- Reapplying the same rules produces byte-for-byte identical output.
- Replacing rules removes stale generated entries.
- An empty block set cleanly removes the managed section.
- Missing markers mean a section may be appended.
- Mismatched, nested, or duplicate markers are errors; do not guess and risk destroying user data.
- Handle an input file whose final line lacks a newline.

Use focused unit tests and readable golden test files if they help. Do not open `/etc/hosts` from this package.

Production lesson: idempotence and strict marker handling protect a file the user may also edit manually.

---

# Stage 6 — Safe apply and disable operations

## Deliverable

Connect configuration evaluation to the renderer with:

```text
blocklist apply
blocklist disable
```

`disable` removes only the managed section; it never clears or restores the entire hosts file.

Requirements for filesystem safety:

- Support `--hosts-file PATH` for integration tests; production defaults to `/etc/hosts`.
- Refuse non-regular target files and unexpected symbolic links.
- Serialize concurrent writers with a lock.
- Write a temporary file in the target directory, sync it, preserve appropriate mode and ownership, rename it over the target, then sync the directory.
- Clean up temporary files on failure.
- Do not change the target when rendering or validation fails.
- Report permission failures with an actionable message.
- Require root only for the real system path, not for tests using temporary files.
- Repeated `apply` and `disable` calls remain safe.

Research the difference between `os.WriteFile` and an atomic replace before implementing this stage. Also investigate how `/etc/hosts` may behave inside containers; do not silently fall back to an in-place truncate when atomic replacement fails.

Run integration tests only against files created under `t.TempDir()`.

---

# Stage 7 — Fixed weekly schedules

## Deliverable

Add schedule rules that allow a hostname only during defined weekly windows. Keep permanent rules working.

Example concept:

```json
{
  "hostname": "example.com",
  "mode": "schedule",
  "timezone": "Asia/Yekaterinburg",
  "allow": [
    {"day": "saturday", "start": "18:00", "end": "20:00"}
  ]
}
```

Requirements:

- Use IANA time-zone names, not a fixed numeric UTC offset.
- Define intervals as half-open: start is allowed, end is blocked.
- Validate invalid times, empty schedules, duplicates, and overlaps.
- Explicitly handle or reject windows that cross midnight.
- Evaluation receives a caller-provided `time.Time` for deterministic tests.
- Test exact start/end boundaries, different weekdays, time zones, and a daylight-saving zone even if your local zone does not currently change clocks.
- `blocklist status` explains why each hostname is blocked or allowed and shows the next transition when known.

Production lesson: time rules fail at boundaries unless their semantics are written down and directly tested.

---

# Stage 8 — systemd automation on Arch Linux

## Deliverable

Package an apply service and timer so schedule changes take effect without manually running the CLI.

The first automated design can run `blocklist apply` once at boot and at a short fixed interval. Later it may sleep until the exact next transition.

Requirements:

- Provide a oneshot service unit and timer unit in the repository.
- Use absolute executable and configuration paths.
- Ensure failures appear clearly in `journalctl`.
- Avoid overlapping runs; retain the application-level lock from Stage 6.
- Apply once soon after boot.
- Document installation, enablement, inspection, and removal.
- Add reasonable systemd hardening without preventing the service from updating `/etc/hosts`.
- Verify behavior after reboot and after a missed timer event.

Useful operational commands will include:

```bash
systemctl status blocklist-apply.timer
journalctl -u blocklist-apply.service
systemctl list-timers
```

Do not install files or enable services as part of automated unit tests.

---

# Stage 9 — Weekly access sessions

## Semantics first

`/etc/hosts` cannot tell whether you are actively viewing a site. Therefore, the first quota implementation will measure an explicit wall-clock access session:

```text
blocklist start youtube.com
blocklist stop youtube.com
blocklist remaining youtube.com
```

While a session runs, its domains are unblocked and wall-clock quota is consumed whether or not the browser is focused. Measuring active-tab usage requires a browser extension and is a separate project.

## Deliverable

Add weekly allowances and persistent session state.

Requirements:

- Define the start of a week and its time zone.
- Persist allowance, consumed duration, and active-session state.
- Survive process restarts and machine reboots without granting unlimited extra time.
- Prevent two simultaneous sessions from corrupting state.
- Refuse to start when no allowance remains.
- Automatically block at quota exhaustion.
- Make clock rollback behavior explicit and conservative.
- Provide recovery behavior for corrupt state.
- Test using fake clocks; do not make unit tests wait in real time.

SQLite may become worthwhile here because state transitions and concurrent access need transactions. Choose it based on those requirements, not because it is fashionable.

---

# Stage 10 — Local DNS backend

## Deliverable

Add a backend for a supported local resolver such as `dnsmasq` or `unbound`.

This stage exists because `/etc/hosts` has no wildcard semantics. A DNS rule can cover an entire zone, including subdomains, more naturally.

Requirements:

- Keep the backend behind a small interface; scheduling and domain models should not depend on it.
- Generate resolver configuration deterministically.
- Validate generated configuration before reloading the resolver when supported.
- Reload, do not unnecessarily restart, the service.
- Document DNS cache behavior.
- Document browser DNS-over-HTTPS and how it may bypass local resolution.
- Never mix IP-address firewall rules with hostname truth; CDN addresses change and may be shared by unrelated sites.

Choose one resolver and support it well before adding another.

---

# Stage 11 — Release and production hardening

## Deliverable

Prepare the project for repeatable installation and maintenance.

Checklist:

- A concise `README.md` with scope, limitations, examples, and recovery steps.
- `LICENSE` selected intentionally.
- Reproducible version injection at build time, while `dev` remains the default.
- Arch packaging metadata or a documented installation procedure.
- Shell completions and a man page if useful.
- Continuous integration running format checks, tests, vet, and the race detector.
- Tests for interrupted writes, corrupt configuration, concurrent apply, and permission errors.
- Logs that help diagnose problems without exposing unrelated hosts-file content.
- A threat-model review covering file ownership, symlinks, config trust, PATH usage, environment variables, and root execution.
- A tested uninstall path that removes only files owned by this project and cleans the managed hosts section first.

Before calling the project production-ready, test it in a disposable virtual machine. Always keep a root shell available when first experimenting with DNS or network configuration.

## Deferred ideas

These are explicitly outside the first release:

- Blocking full HTTPS URLs or paths.
- Measuring browser focus without an extension.
- A web interface.
- Remote administration.
- Cross-platform support.
- Claims of resistance against a user with root access.

Deferring them keeps the security-critical core small enough to understand and audit.
