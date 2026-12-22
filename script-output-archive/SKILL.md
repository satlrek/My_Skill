---
name: script-output-archive
description: "Create or revise scripts so every run archives all outputs in a per-script, timestamped folder and writes a complete run_record.txt. Use for scripts that produce files, not one-off commands that only print to the terminal."
---

# Script Output Archive

When creating or changing a script that writes files, make run isolation and a
complete run record part of the script itself. The user should not need to
remember to redirect output or maintain a separate logging wrapper.

## Required Layout

Resolve the script identity and output root when the script starts, then create
exactly one run directory before producing any results:

```text
<output-root>/<script-name>/<run-time>/
|-- run_record.txt
`-- <all files produced by this run>
```

- Derive `<script-name>` deterministically from the script filename without its
  final extension. Sanitize characters that are unsafe in paths, but do not add
  the timestamp to this folder.
- Use an explicit output root supplied by the user or existing project
  convention when available. Otherwise use `<script-directory>/outputs`.
- Use local wall-clock time in `YYYY-MM-DD_HH-mm-ss` form for `<run-time>`.
  If that directory already exists, add a short numeric suffix instead of
  reusing it.
- Keep every artifact from the run inside that run directory. Subdirectories are
  allowed, but do not scatter results into the working directory, home
  directory, or another run's folder.
- Create the run directory at startup so even a run that later fails has an
  archive location.

## `run_record.txt`

Name the record exactly `run_record.txt`. Write it on success and on normal
failure paths, including handled exceptions and non-zero exits. It must contain:

1. **Run time:** start time with UTC offset; adding end time and elapsed time is
   useful.
2. **Command:** a copy-ready invocation containing the absolute script path and
   all arguments. If the launcher supplies the original command, preserve it.
3. **Configurable values:** every intentionally user-editable setting and its
   effective value, serialized as readable JSON-like key/value data. Group
   mutable settings near the top of the script so they are easy to find.
4. **Terminal output:** all stdout and stderr captured by the run, preserving
   order within each stream. Include both even when the script succeeds.

Also include the working directory, script path, exit code, and a clear
success/failure marker. These make the record useful when reproducing a run.
Redact passwords, tokens, API keys, and other secrets; record that they were
redacted instead of exposing them.

Do not infer configurable values by dumping every global variable or the whole
environment. Maintain an explicit configuration dictionary, object, or clearly
marked settings block and record that. Convert paths and collection values to a
stable readable form.

## 脚本注释语言

- 创建或修改脚本时，注释和文档字符串优先使用简体中文，便于用户阅读和维护。
- 必要的技术术语、标识符、API 名称、命令和路径可保留英文；用户明确要求其他语言时，遵循用户要求。

## Implementation Rules

- Capture output around the script's entire main execution path, not only around
  selected `print` or logging statements.
- Ensure exceptions still result in `run_record.txt`. Use a `try/finally`,
  `trap`, `atexit`, or equivalent mechanism appropriate to the language.
- When the script launches subprocesses, capture and forward their stdout and
  stderr through the same archive path rather than letting their output bypass
  the record.
- Do not place the run record inside a logger that is being captured, or the
  record can recursively include itself.
- Keep the design self-contained. Prefer a compact local helper in the generated
  script over a dependency on this skill at runtime.
- Avoid overwriting an earlier run. A rerun always creates a new timestamped
  directory.

For concrete Python, PowerShell, and shell patterns, read
[references/implementation-patterns.md](references/implementation-patterns.md)
after choosing the implementation language. Adapt the pattern to the script
instead of copying irrelevant parts.

## Verification

Before finishing a script, run it or a minimal dry-run twice using different
settings. Confirm that:

- each run creates a distinct `<run-time>` directory under the same
  `<script-name>` folder;
- every generated file is inside its run directory;
- each `run_record.txt` contains the command, effective settings, stdout,
  stderr, and exit status;
- a deliberate failure still leaves a readable record and does not write into an
  older run directory.

If execution is not safe or possible, inspect the control flow and state
explicitly which runtime checks were not performed.
