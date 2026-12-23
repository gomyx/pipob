# pipob

Small JavaScript command that flattens JSON into one line per value so you can grep it.

pipob - flatten json for line-based searching, in JavaScript

## Motivation

It is easy to assume this is solved. Searching JSON with ordinary line tools is frustrating. A match on a value shows one line with no clue which object or array element it belongs to, and minified JSON puts everything on a single line. Path query languages solve this but require knowing the structure before you can search it, which is the thing you are trying to discover. Flattening writes each value beside its complete path, so grep, sort and diff work directly. People otherwise scroll through pretty-printed output, counting braces to work out where a setting lives.

## Running it

```sh
node flatjson.mjs sample.json
```

It reads JSON and prints each value with its full path, or rebuilds JSON from those lines.

## What it catches

- Prints one assignment per line showing the full path from the root to each value.
- Keys that are not plain identifiers are quoted in brackets, keeping every path unambiguous.
- Unflatten mode rebuilds JSON from a grep subset, recreating any missing parent objects and arrays.
- Reads a file or standard input, and can sort object keys to make comparisons stable.

## Getting it

```sh
git clone https://github.com/gomyx/pipob
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-u, --unflatten` | turn lines back into JSON |
| `-s, --sort` | sort object keys |

## Known gaps

- The whole input is held in memory, and newline-delimited JSON is unsupported.
- Very large integers lose precision.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Sample output

```
json.env = [];
json.env[0] = {};
json.env[0].name = "REGION";
json.env[0].value = "eu-west";
json.env[1] = {};
json.env[1].name = "LOG_LEVEL";
```

## Tests

The sample input is the fixture, with an expected report under tests/; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the output.

## History

- v0.1.0: initial release.

## Scope

pipob only handles this one job. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

Small and finished on purpose. Changes are made when an input shows a real problem.
