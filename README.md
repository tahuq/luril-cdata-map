# luril-cdata-map

luril-cdata-map exists because cdata map on XML documents kept going wrong in our scripts.

Cdata map checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cdata map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/luril-cdata-map/releases) and [wiki](https://github.com/tahuq/luril-cdata-map/wiki)

## The problem

External entities can read local files if the parser resolves them (XXE). That alone justifies a check. Add the fact that whitespace between elements may or may not be significant.

## Quick start

```sh
npx luril-cdata-map sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- An XML declaration's encoding must match the actual bytes.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/luril-cdata-map
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] luril-cdata-map element=1 external entities can read local files if the parser resolve
[FIXABLE] luril-cdata-map element=2 whitespace between elements may or may not be significant
[WARN] luril-cdata-map element=3 CDATA sections and escaped text are equivalent after parsing
[WARN] luril-cdata-map element=4 an XML declaration's encoding must match the actual bytes
[FIXABLE] luril-cdata-map element=5 namespace prefixes are arbitrary; only the URI identifies th
[OK] luril-cdata-map element=6 attribute order is not significant, so canonical form needs 
[WARN] luril-cdata-map element=7 external entities can read local files if the parser resolve
[WARN] luril-cdata-map element=8 whitespace between elements may or may not be significant
[OK] luril-cdata-map element=9 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
