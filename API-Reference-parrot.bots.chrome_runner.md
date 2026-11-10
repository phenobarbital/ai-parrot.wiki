# parrot.bots.chrome_runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/chrome_runner.py)

CLI runner for WebAgent QA tests.

Provides a zero-code entry point for running `WebAgent` QA test suites
from CI/CD pipelines (CircleCI, GitHub Actions, GitLab CI).

## Alias `ChromeConfig`

Re-exported from [`parrot.bots.chrome.ChromeConfig`](API-Reference-parrot.bots.chrome).

## Alias `QATestCase`

Re-exported from [`parrot.bots.chrome.QATestCase`](API-Reference-parrot.bots.chrome).

## Alias `WebAgent`

Re-exported from [`parrot.bots.chrome.WebAgent`](API-Reference-parrot.bots.chrome).

## Function `build_parser`

Build the `argparse.ArgumentParser` for the CLI runner.

`build_parser() -> argparse.ArgumentParser`

Returns: `argparse.ArgumentParser` — argparse.ArgumentParser: Configured parser with all CLI flags.

## Function `load_test_cases`

Load `QATestCase` definitions from a JSON or YAML file.

`load_test_cases(test_file: str) -> list[QATestCase]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `test_file` | `str` |  | Path to a `.json`, `.yaml`, or `.yml` file containing either a single test case object or a list of test case objects. |

Returns: `list[QATestCase]` — list[QATestCase]: The parsed and validated test cases.

Raises:

- `SystemExit` — With code 2 if the file cannot be read, is not valid
JSON/YAML, does not validate as `QATestCase`(s), or (for
YAML) PyYAML is not installed.

## Attribute `logger`

## Function `main`

CLI entry point: `python -m parrot.bots.chrome_runner`.

`main() -> None`

## Function `run_qa`

Execute QA tests from a file and return an exit code.

`run_qa(test_file: str, url: str | None = None, headless: bool = True, tags: list[str] | None = None, junit_output: str | None = None, screenshot_dir: str | None = None, default_timeout_ms: int = 60000, port: int = 9222, viewport: str | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `test_file` | `str` |  | Path to the JSON/YAML file with `QATestCase` definitions. |
| `url` | `str \| None` | `None` | Base URL override (defaults to the first test case's URL). |
| `headless` | `bool` | `True` | Whether to launch Chrome headless. |
| `tags` | `list[str] \| None` | `None` | Optional tag filter — only cases whose `tags` intersect this list are executed. |
| `junit_output` | `str \| None` | `None` | If set, path to write the JUnit XML report to. |
| `screenshot_dir` | `str \| None` | `None` | If set, directory for failure screenshots (created if missing). |
| `default_timeout_ms` | `int` | `60000` | Default per-test timeout in milliseconds. |
| `port` | `int` | `9222` | Chrome debugging port. |
| `viewport` | `str \| None` | `None` | Initial viewport size (e.g. `"1920x1080"`). |

Returns: `int` — `0` if all tests passed, `1` if any failed/errored.
