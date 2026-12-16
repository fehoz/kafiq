# kafiq

kafiq grew out of a script I kept copying between projects to handle auth scheme in HTTP exchanges.

kafiq: compact http utility for auth scheme (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about auth scheme
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kafiq/releases) and [wiki](https://github.com/fehoz/kafiq/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/kafiq
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kafiq input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Access-Control-Allow-Origin cannot be '*' when credentials are included, and Vary: Origin is needed when the allowed origin depends on the request.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code.

## Example report

```
kafiq: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
kafiq: request 2: ok - Vary: Origin is needed when the allowed origin depends on th
kafiq: request 3: ok - a CORS preflight is only sent for non-simple methods or head
kafiq: request 4: fix - a 304 response carries no body, so validators matter
kafiq: request 5: ok - header names are case-insensitive but some proxies still man
kafiq: request 6: warn - redirects drop or keep the method depending on the status co
kafiq: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
kafiq: request 8: fix - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.
