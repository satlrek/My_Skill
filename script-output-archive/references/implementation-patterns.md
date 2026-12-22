# Implementation Patterns

Use these patterns as implementation guidance, not as a required code shape.
Keep the user's requested behavior and project conventions when they are
stricter than the defaults below.

## Canonical Python Pattern

This pattern keeps a generated script self-contained. Put the archive setup near
the top and call `run_with_archive(main)` once at the bottom.

```python
from __future__ import annotations

import io
import json
import os
import shlex
import subprocess
import sys
import time
import traceback
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from pathlib import Path

# Intentionally editable settings.
CONFIG = {
    "INPUT_PATH": "data/input.csv",
    "BATCH_SIZE": 100,
}

SENSITIVE_KEYS = {
    "password",
    "passwd",
    "secret",
    "token",
    "api_key",
    "apikey",
    "access_key",
    "private_key",
}


def safe_script_folder(script_path: Path) -> str:
    stem = script_path.stem
    safe = "".join(ch if ch.isalnum() or ch in "._-" else "-" for ch in stem)
    return safe.strip(" .-_") or "script"


def jsonable(value):
    if value is None or isinstance(value, (str, int, float, bool)):
        return value
    if isinstance(value, Path):
        return str(value)
    if isinstance(value, dict):
        return {str(k): jsonable(v) for k, v in value.items()}
    if isinstance(value, (list, tuple, set)):
        return [jsonable(v) for v in value]
    return repr(value)


def recordable_config(config: dict) -> dict:
    result = {}
    for key, value in config.items():
        lowered = str(key).lower()
        if lowered in SENSITIVE_KEYS or lowered.endswith(
            ("_password", "_secret", "_token", "_api_key", "_private_key")
        ):
            result[str(key)] = "[REDACTED]"
        else:
            result[str(key)] = jsonable(value)
    return result


def command_line(script_path: Path) -> str:
    parts = [sys.executable, str(script_path), *sys.argv[1:]]
    if os.name == "nt":
        return subprocess.list2cmdline(parts)
    return shlex.join(parts)


class Tee(io.TextIOBase):
    def __init__(self, console, buffer):
        self.console = console
        self.buffer = buffer

    def write(self, text):
        self.console.write(text)
        self.console.flush()
        self.buffer.write(text)
        return len(text)

    def flush(self):
        self.console.flush()
        self.buffer.flush()


def run_subprocess(args, **kwargs):
    """Run a child process and route both streams through the current capture."""
    result = subprocess.run(args, capture_output=True, text=True, **kwargs)
    if result.stdout:
        sys.stdout.write(result.stdout)
    if result.stderr:
        sys.stderr.write(result.stderr)
    return result


def run_with_archive(main):
    script_path = Path(__file__).resolve()
    output_root = script_path.parent / "outputs"
    script_folder = safe_script_folder(script_path)

    started_at = datetime.now().astimezone()
    run_id = started_at.strftime("%Y-%m-%d_%H-%M-%S")
    run_dir = output_root / script_folder / run_id
    suffix = 1
    while True:
        try:
            run_dir.mkdir(parents=True, exist_ok=False)
            break
        except FileExistsError:
            run_dir = output_root / script_folder / f"{run_id}-{suffix:02d}"
            suffix += 1

    stdout_buffer = io.StringIO()
    stderr_buffer = io.StringIO()
    exit_code = 0
    status = "success"
    finished_at = started_at
    started_clock = time.perf_counter()

    with redirect_stdout(Tee(sys.__stdout__, stdout_buffer)), redirect_stderr(
        Tee(sys.__stderr__, stderr_buffer)
    ):
        try:
            main(run_dir)
        except SystemExit as exc:
            raw_code = exc.code
            exit_code = raw_code if isinstance(raw_code, int) else (0 if raw_code is None else 1)
            if exit_code:
                status = "failure"
        except BaseException:
            traceback.print_exc()
            exit_code = 1
            status = "failure"
        finally:
            finished_at = datetime.now().astimezone()

    elapsed = time.perf_counter() - started_clock
    record = f"""Run status: {status}
Run start: {started_at.isoformat()}
Run end: {finished_at.isoformat()}
Elapsed seconds: {elapsed:.3f}
Working directory: {Path.cwd()}
Script path: {script_path}
Command: {command_line(script_path)}
Exit code: {exit_code}

Configurable values:
{json.dumps(recordable_config(CONFIG), ensure_ascii=False, indent=2, sort_keys=True)}

--- STDOUT ---
{stdout_buffer.getvalue()}
--- STDERR ---
{stderr_buffer.getvalue()}
"""
    (run_dir / "run_record.txt").write_text(record, encoding="utf-8")

    if exit_code:
        raise SystemExit(exit_code)


def main(run_dir: Path):
    print(f"Working from {Path.cwd()}")
    (run_dir / "result.txt").write_text("example result\n", encoding="utf-8")


if __name__ == "__main__":
    run_with_archive(main)
```

Implementation notes:

- The example obtains `run_dir` inside `run_with_archive`. Pass it to `main` as
  an argument if the script needs to write files there.
- `print()` and Python tracebacks are captured by the redirects. Child-process
  output must go through `run_subprocess()` or an equivalent tee, because child
  processes do not inherit Python's redirected text streams.
- Do not call `sys.exit()` before the record-writing block. Raise or return to
  let the wrapper finish.
- For scripts that already use `logging`, attach a stream handler to the tee
  stream instead of replacing the whole logging configuration.

## PowerShell Pattern

Create the run directory and config before work begins, use a transcript to
capture the host's output, and finalize the record in `finally`.

```powershell
$ErrorActionPreference = 'Stop'

$Config = [ordered]@{
    InputPath = 'data/input.csv'
    BatchSize = 100
}

$ScriptPath = $PSCommandPath
$ScriptName = [IO.Path]::GetFileNameWithoutExtension($ScriptPath)
$SafeName = ($ScriptName -replace '[^A-Za-z0-9._-]', '-').Trim(' ', '.', '-', '_')
if (-not $SafeName) { $SafeName = 'script' }

$StartedAt = Get-Date
$RunId = $StartedAt.ToString('yyyy-MM-dd_HH-mm-ss')
$OutputRoot = Join-Path (Split-Path -Parent $ScriptPath) 'outputs'
$RunDir = Join-Path (Join-Path $OutputRoot $SafeName) $RunId
$Suffix = 1
while (Test-Path -LiteralPath $RunDir) {
    $RunDir = Join-Path (Join-Path $OutputRoot $SafeName) ('{0}-{1:D2}' -f $RunId, $Suffix)
    $Suffix++
}
New-Item -ItemType Directory -Path $RunDir -Force | Out-Null

$TranscriptPath = Join-Path $RunDir 'terminal.transcript.txt'
$ExitCode = 0
$Status = 'success'
$TranscriptStarted = $false

try {
    Start-Transcript -Path $TranscriptPath -Force | Out-Null
    $TranscriptStarted = $true

    # Work goes here. Write generated files under $RunDir.
    $RunDir | Write-Output
}
catch {
    $Status = 'failure'
    $ExitCode = 1
    $_ | Out-String | Write-Error
}
finally {
    if ($TranscriptStarted) {
        Stop-Transcript | Out-Null
    }
    $FinishedAt = Get-Date
    $Command = if ($MyInvocation.Line) {
        $MyInvocation.Line
    } else {
        $Interpreter = if ($PSVersionTable.PSEdition -eq 'Desktop') { 'powershell.exe' } else { 'pwsh' }
        $QuotedArgs = $args | ForEach-Object {
            if ($_ -match '\s') { '"{0}"' -f ($_ -replace '"', '\"') } else { $_ }
        }
        ('{0} -File "{1}" {2}' -f $Interpreter, $ScriptPath, ($QuotedArgs -join ' ')).TrimEnd()
    }
    $TerminalOutput = if (Test-Path -LiteralPath $TranscriptPath) {
        Get-Content -LiteralPath $TranscriptPath -Raw
    } else {
        'Transcript unavailable in this host.'
    }
    $Record = @"
Run status: $Status
Run start: $($StartedAt.ToString('o'))
Run end: $($FinishedAt.ToString('o'))
Working directory: $((Get-Location).Path)
Script path: $ScriptPath
Command: $Command
Exit code: $ExitCode

Configurable values:
$($Config | ConvertTo-Json -Depth 10)

--- TERMINAL OUTPUT ---
$TerminalOutput
"@
    Set-Content -LiteralPath (Join-Path $RunDir 'run_record.txt') -Value $Record -Encoding utf8
    if (Test-Path -LiteralPath $TranscriptPath) {
        Remove-Item -LiteralPath $TranscriptPath -Force
    }
}

if ($ExitCode -ne 0) { exit $ExitCode }
```

Implementation notes:

- `Start-Transcript` may be unavailable in a restricted host. In that case,
  capture the output through a local `Tee-Object` stream or dispatch external
  commands with `2>&1 | Tee-Object`.
- Redact sensitive dictionary entries before `ConvertTo-Json`.
- If the launch command must be exact, accept an optional `OriginalCommand`
  parameter or environment variable and prefer it over reconstruction.

## Shell Pattern

Create the run directory before the first write and use `trap ... EXIT` to write
the record on success or failure.

```bash
#!/usr/bin/env bash
set -euo pipefail

CONFIG_INPUT_PATH="${CONFIG_INPUT_PATH:-data/input.csv}"
CONFIG_BATCH_SIZE="${CONFIG_BATCH_SIZE:-100}"

script_path="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/$(basename "${BASH_SOURCE[0]}")"
script_name="$(basename "${BASH_SOURCE[0]}" .sh)"
safe_name="$(printf '%s' "$script_name" | tr -cs 'A-Za-z0-9._-' '-')"
output_root="$(dirname "$script_path")/outputs"
run_id="$(date '+%Y-%m-%d_%H-%M-%S')"
run_dir="$output_root/$safe_name/$run_id"
command_line="$(printf '%q ' "$script_path" "$@")"
suffix=1
while [[ -e "$run_dir" ]]; do
    run_dir="$output_root/$safe_name/${run_id}-$(printf '%02d' "$suffix")"
    suffix=$((suffix + 1))
done
mkdir -p "$run_dir"

stdout_log="$run_dir/.stdout.log"
stderr_log="$run_dir/.stderr.log"
exit_code=0
status=success
started_at="$(date -Iseconds)"

# Preserve the original console descriptors while redirecting this process.
exec 3>&1 4>&2
exec >>"$stdout_log" 2>>"$stderr_log"

finalize() {
    exit_code=$?
    (( exit_code == 0 )) || status=failure
    exec 1>&3 2>&4
    {
        printf 'Run status: %s\n' "$status"
        printf 'Run start: %s\n' "$started_at"
        printf 'Run end: %s\n' "$(date -Iseconds)"
        printf 'Working directory: %s\n' "$PWD"
        printf 'Script path: %s\n' "$script_path"
        printf 'Command: %s\n' "$command_line"
        printf 'Exit code: %s\n' "$exit_code"
        printf '\nConfigurable values:\n'
        printf 'CONFIG_INPUT_PATH=%s\n' "$CONFIG_INPUT_PATH"
        printf 'CONFIG_BATCH_SIZE=%s\n' "$CONFIG_BATCH_SIZE"
        printf '\n--- STDOUT ---\n'
        cat "$stdout_log"
        printf '\n--- STDERR ---\n'
        cat "$stderr_log"
    } >"$run_dir/run_record.txt"
    if [[ -s "$stdout_log" ]]; then cat "$stdout_log" >&3; fi
    if [[ -s "$stderr_log" ]]; then cat "$stderr_log" >&4; fi
    rm -f "$stdout_log" "$stderr_log"
}
trap finalize EXIT

# Work goes here. Write produced files below "$run_dir".
printf 'Working from %s\n' "$PWD"
```

Implementation notes:

- The command reconstruction above needs adjustment if the script is launched
  through a wrapper. Prefer an explicitly supplied original command when exact
  shell history is required.
- Output is replayed after the run rather than streamed live. If live output is
  essential, use a language-native tee that shares buffers with the record
  writer and flush both streams before finalizing.
- Preserve subprocess exit codes and report them explicitly. Do not hide failures
  behind a pipeline without `pipefail`.
