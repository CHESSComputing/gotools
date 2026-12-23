# foxden-benchmark

A small load generator and latency benchmark for the `foxden` command-line tool.

It takes a base JSON record, makes many copies with unique `did` values, sends each one to `foxden` over stdin with configurable concurrency, and reports success counts and latency percentiles.

> **Warning:** with `-foxden-cmd add` (the default), a run creates real records in the target service. Use a test instance, and plan how you will clean up.

## Requirements

- Go 1.20 or newer
- A `foxden` binary, and a configuration for it if your setup needs one

The tool uses only the Go standard library.

## Build

```bash
go build -o foxden-benchmark foxden_injector.go
```

The `-version` output contains the placeholders `{{VERSION}}` and `{{COMMIT}}`. To fill them in without changing your source file:

```bash
sed -e "s/{{VERSION}}/$(git describe --tags --always)/" \
    -e "s/{{COMMIT}}/$(git rev-parse --short HEAD)/" \
    foxden_injector.go > foxden_build.go
go build -o foxden-benchmark foxden_build.go
rm foxden_build.go
```

## Quick start

Create a base record, `meta.json`. It must be a JSON object with a string `did` at the top level. Add whatever other fields your FOXDEN schema requires.

```json
{
  "did": "/beamline=test/btr=demo/cycle=2026-3/sample_name=bench",
  "date": 0
}
```

Try a dry run first, then run a small real test:

```bash
./foxden-benchmark -file meta.json -foxden ./foxden -n 5 -dry-run
./foxden-benchmark -file meta.json -foxden ./foxden -n 100 -c 10
```

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-file` | (required) | Base JSON file |
| `-foxden` | `""` | Path to the `foxden` binary. Required for real runs |
| `-n` | `100` | Total number of invocations (0 or more) |
| `-c` | `10` | Maximum concurrent invocations. Must be at least 1 |
| `-foxden-srv` | `meta` | FOXDEN service (`meta`, `prov`, `sync`, etc.) |
| `-foxden-cmd` | `add` | Command for the service (`add`, `amend`, `ls`, etc.) |
| `-foxden-cfg` | `""` | FOXDEN configuration file, passed as `--config` |
| `-timeout` | `60` | Timeout per invocation in seconds (`0` disables it) |
| `-dry-run` | `false` | Prepare payloads without running `foxden` |
| `-quiet` | `false` | Suppress the run header and per-invocation lines |
| `-version` | `false` | Print version information and exit |

## Examples

Higher load with a custom configuration:

```bash
./foxden-benchmark -file meta.json -foxden /usr/local/bin/foxden \
    -foxden-cfg ./foxden.yaml -n 1000 -c 50 -quiet
```

Benchmark another service:

```bash
./foxden-benchmark -file prov.json -foxden ./foxden -foxden-srv prov -n 200 -c 20
```

## How it works

For each invocation the tool:

1. Copies the base record.
2. Sets `did` to `<base did>-<unix nanoseconds>-<counter>-<random 4 digits>`.
3. If the record has a `date` field, sets it to the current Unix time in seconds.
4. Runs the command below, with the JSON on stdin:

```
foxden <service> <command> [--config <file>] [-]
```

The trailing `-` is added only for `add` and `amend`. For other commands, the generated `did` is not passed as an argument, so they measure the plain command (for example `foxden meta ls`).

## Output

The first command is printed as `execute: ...`, even with `-quiet`. Each invocation then prints an `OK` or `FAIL` line, followed by a summary. The values below are illustrative:

```
Total attempted: 100
Successes:       98
Failures:        2

Durations (ms):
  count: 98
  avg:   142.37
  min:   88.12
  p50:   135.40
  p90:   201.77
  p99:   310.05
  max:   342.91
```

- Durations cover **successful** invocations only.
- Each duration is the wall-clock time of the whole `foxden` process, including startup, not just the server request.
- Percentiles use linear interpolation between neighboring values.

## Errors and limitations

- **Failures** show the exit code and the `stderr` output of `foxden` (the last 500 bytes). `stdout` is discarded. `-quiet` hides these lines.
- **Timeouts** are reported as `code=124`.
- **Dry runs** list the generated `did` values and print no statistics.
- **Invalid values** (`-c` below 1 or `-n` below 0) stop the program with exit status `2`.
- **Exit status.** The benchmark exits with `0` even if invocations fail, so scripts should check the `Failures` line.
- **No throughput figure.** Requests per second is not reported.
