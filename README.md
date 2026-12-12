# Greenlit Goods

[![CI](https://github.com/flintglade-tools/greenlit-goods/actions/workflows/ci.yml/badge.svg)](https://github.com/flintglade-tools/greenlit-goods/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/flintglade-tools/greenlit-goods)](https://github.com/flintglade-tools/greenlit-goods/releases/latest)

Check a Google Merchant Center feed before you submit it. Greenlit Goods reads RSS/XML, CSV and TSV files locally. It flags problems by product and can write a corrected copy with a log of every edit.

The [v0.2.0 release](https://github.com/flintglade-tools/greenlit-goods/releases/tag/v0.2.0) includes a command-line tool, a Rust library and a [GitHub Action](#github-action). Greenlit Goods is independent of Google. An offline check cannot predict Google's review of a product or account.

## Try the sample feeds

From the repository root, build with Rust 1.96 or later. CI uses 1.96.1.

```sh
cargo build --release --locked
target/release/greenlit audit samples/clean.xml
```

The clean feed has three green products. Try the broken sample next. The strict audit exits with code 1. Run the fix command separately and choose an unused output path.

```sh
target/release/greenlit audit samples/broken.xml --strict
target/release/greenlit fix samples/broken.xml --output feed.fixed.xml
target/release/greenlit audit feed.fixed.xml --json
```

The sample has five safe edits. Some findings remain because the missing information has to come from you.

On Windows, use `target\release\greenlit.exe`. [Prebuilt archives](https://github.com/flintglade-tools/greenlit-goods/releases) cover Linux x86_64, macOS arm64 and x86_64, and Windows x86_64. Download the matching `.sha256` file and check it before running the binary. For Linux, run this command beside the archive.

```console
sha256sum -c greenlit-v0.2.0-linux-x86_64.tar.gz.sha256
```

## Audit your feed

```sh
target/release/greenlit audit feed.csv --json
target/release/greenlit audit feed.xml --strict
target/release/greenlit fix feed.xml --output feed.fixed.xml
```

| Exit | Meaning |
| --- | --- |
| `0` | The command completed. A non-strict audit can still report problems. |
| `1` | A strict audit found red products or incomplete input. |
| `2` | The command failed. Check arguments, file access and rewrite safety. |

Use `--country US` and `--destination shopping-ads` or `--destination free-listings` to select conditional rules. Override format detection with `--format xml` or `--format csv`. Use `--no-color` for plain output or `--json` for the report or fix log. Incompatible JSON changes require a new `schema_version`. The current value is `1`.

### Read the report

Rules cover required fields, length and allowed values, price and currency syntax, GTIN checksums, identifier combinations, duplicate IDs, availability dates and selected apparel requirements.

Each finding identifies its basis. See the [coverage matrix](docs/SPEC_SUPPORT.md) for the dated specification and exclusions.

- `google_specification` links to the rule and records when it was checked.
- `greenlit_heuristic` flags possible quality problems, including apparel keywords and placeholder images.
- `feed_structure` describes the file itself.

URL checks cover syntax only. The auditor never contacts Google or checks live pages, images, ownership, inventory, account status, policy enforcement or crawl results.

**Greenlight Score** is Greenlit Goods' way to prioritise products. Incomplete feeds show `null` in JSON or `N/A` in text.

**Revenue at risk** uses the product price times `--assumed-monthly-sales N`. Red products count at 100% and yellow at 30%. The report counts and excludes invalid or missing prices and keeps currencies separate. This estimate depends on the sales assumption.

## What a fix can change

`greenlit fix` trims known scalar fields, normalises recognised enum values and formats unambiguous amounts with a three-letter currency to two decimal places. It leaves prose, HTML and capitalisation alone and never fills in missing identifiers, brands, currencies, categories or apparel details.

- **CSV and TSV** keep their delimiter, original header labels, column order and all represented columns. Duplicate headings stay separate.
- **XML** rewrites require flat RSS with the Google namespace. The command refuses nested structures such as shipping and tax, unsupported channel metadata, comments, processing instructions, custom namespaces, Atom entries, element attributes and ambiguous repeated values. It also refuses malformed or truncated XML and uncertain encodings.

Output goes through a temporary file in the destination directory. Existing files stay untouched.

## GitHub Action

On a Linux runner, set `feed` to a path in your checkout. This example pins the action to the v0.2.0 release commit. The Docker build fetches pinned base images and locked Rust dependencies. The audit itself runs offline with no secrets or write permissions.

```yaml
name: Product feed

on:
  pull_request:

permissions:
  contents: read

jobs:
  audit-feed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: flintglade-tools/greenlit-goods@3fd037c2df54b5ca8de352f1eec11bbf45e1f03b # v0.2.0
        with:
          feed: path/to/products.xml
          country: US
          destination: shopping-ads
```

| Input | Required | Default | Purpose |
| --- | --- | --- | --- |
| `feed` | yes | — | Repository-relative path to an RSS/XML, CSV, or TSV feed |
| `format` | no | auto-detect | Optional `xml` or `csv` override |
| `country` | no | `US` | Two-letter target country for conditional rules |
| `destination` | no | `shopping-ads` | `shopping-ads` or `free-listings` |
| `assumed-monthly-sales` | no | `1` | Explicit revenue-at-risk assumption |
| `strict` | no | `true` | Fail on red products or incomplete input |
| `json` | no | `false` | Emit the schema-versioned JSON report |

Set `strict: "false"` to report findings without failing on red products or incomplete input. The action writes its report to the log and defines no outputs. It requires no environment variables.

## Resource limits

| Input or output | Limit |
| --- | --- |
| Feed | 64 MiB and 250,000 products |
| Field, including combined repeated XML values | 1,000,000 bytes |
| XML | 64 levels and 256 attributes per element |
| CSV input | 4,096 columns, 256 bytes per source header and 2,000,000 populated cells |
| Corrected CSV | 16,000,000 rectangular cells and 128 MiB |

Exceeding a limit stops the command before it publishes a corrected file.

## Development

[The engine](engine/) handles audits and fixes without I/O. [The CLI](cli/) handles files, reports and exit codes. [Sample feeds](samples/) exercise both paths.

```console
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --release --locked
```

CI runs these checks on Linux, macOS and Windows, audits dependencies with RustSec and tests the Docker action on Linux. Recheck the specification before a release.

[Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release process](docs/RELEASING.md)
