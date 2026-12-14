# tader

This repository holds tader, a dependency-free TypeScript helper that makes req keys on environment files predictable.

tader: compact env utility for req keys (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/tader
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tader input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
tader: variable 1: warn - export prefixes are accepted by some loaders and not others
tader: variable 2: fix - variable expansion like ${VAR} is loader-specific
tader: variable 3: warn - multi-line values need quotes and are often mishandled
tader: variable 4: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- unreleased: initial version.
