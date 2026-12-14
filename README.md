[![Gem Version](https://img.shields.io/gem/v/piggly-nsd)](https://rubygems.org/gems/piggly-nsd)
[![Gem Downloads](https://img.shields.io/gem/dt/piggly-nsd)](https://rubygems.org/gems/piggly-nsd)
[![License: BSD-2-Clause](https://img.shields.io/badge/license-BSD--2--Clause-blue)](LICENSE)

# Piggly-NSD

Code coverage for PostgreSQL PL/pgSQL stored procedures and functions - with HTML, SonarQube and CSV reports.

This is a maintained fork of [piggly](https://github.com/kputnam/piggly) by Kyle Putnam. The original
has not had a release since 2.3.1 (April 2018) and does not run on current Ruby or parse a number of
modern PL/pgSQL constructs. This fork brings it up to date and adds the integrations needed to use
PL/pgSQL coverage as a regular quality gate in CI.

Released on RubyGems as [`piggly-nsd`](https://rubygems.org/gems/piggly-nsd). Development happens in
this repository; releases are mirrored to [NSDDeveloper/piggly](https://github.com/NSDDeveloper/piggly).
Maintained by [Sergei Boikov](https://github.com/sergeiboikov).

![Piggly coverage report](https://raw.githubusercontent.com/sergeiboikov/postgres-pgtap-test-framework/main/images/Piggly_coverage.png)

## What's different in this fork

| Area | Original piggly 2.3.1 | Piggly-NSD |
|---|---|---|
| Runtime | Older Ruby and dependency versions | Ruby 3.4, Treetop 1.6, pg 1.6; dependency tree updated |
| Routines | Functions | Functions and procedures (`CREATE PROCEDURE`, `CALL`) |
| Parser | Fails on several modern constructs | `MERGE`, cursor declarations, `CASE` inside conditions, `IN (...)`, `COMMIT` inside procedures, `ANALYZE`, `pg_catalog`-qualified types |
| Encoding | Breaks on non-ASCII source | UTF-8 source code supported |
| HTML report | Original design | Redesigned reports; LINES and LINE COVERAGE columns; language and line numbers per procedure |
| SonarQube | - | Generic coverage XML (`--sonar-report-path`), so PL/pgSQL coverage appears next to application coverage |
| CSV report | - | Coverage by schema (`--schema-csv-path`) for tracking progress across large databases |
| CI | - | GitHub Actions test suite against PostgreSQL 15, Docker build of the gem |

Every parser fix comes with a regression spec in `spec/`.

## Why it exists

PL/pgSQL doesn't have much in the way of developer tools, and writing automated tests for
stored procedures is much easier when you know what you haven't tested. In databases where the
business logic lives in thousands of procedures, "all tests are green" says little: whole branches
may never run.

Piggly-NSD is the coverage engine of [postgres-pgtap-test-framework](https://github.com/sergeiboikov/postgres-pgtap-test-framework),
a pgTAP-based unit-testing setup for PostgreSQL. It is used there on a production-scale database of
about 10,000 objects, where the coverage report also decides which procedures to test next.

Piggly is written in Ruby, but your tests can be written in anything: pgTAP, SQL scripts, Python, Java, Ruby.

## How it works

Piggly recompiles each stored procedure with instrumentation code: `RAISE WARNING` statements notify
the client of an execution event (for example, a branch condition evaluating to true or false).
Piggly reads these events from the test run log and produces source code annotated with coverage details.

Features:

* Line, block, branch and loop coverage
* Readable, easily navigable HTML reports
* SonarQube generic coverage XML and schema-level CSV reports
* Language-agnostic: works with any test runner that talks to PostgreSQL
* Low test execution overhead
* Disk caching of compiled procedures
* Coverage can be accumulated across multiple runs

## Limitations

* Not all PL/pgSQL grammar is supported yet, but the grammar is easy to extend (`lib/piggly/parser/grammar.tt`)
* Nested dollar-quoted strings are not parsed, e.g. `$A$ ... $B$ ... $B$ ... $A$`
* SQL statements are not instrumented, so their branches (`COALESCE`, `WHERE` clauses, etc.) aren't tracked

If a procedure fails to compile, please open an issue with a minimal snippet - most fixes in this fork started that way.

## Requirements

* Ruby 3.4
* PostgreSQL (CI runs against 15.6)
* Runtime gems are installed automatically: [treetop](https://github.com/cjheath/treetop), [pg](https://github.com/ged/ruby-pg), csv
* The examples additionally need ActiveRecord: `gem install activerecord`

## Installation

Latest release:

    $ gem install piggly-nsd

From source:

    $ git clone https://github.com/sergeiboikov/piggly.git
    $ cd piggly
    $ bundle install
    $ bundle exec rake spec

    $ gem uninstall piggly-nsd  # if installed earlier
    $ gem build piggly.gemspec
    $ gem install piggly-nsd-*.gem

To run the development version without installing: `ruby bin/piggly <command>`.

## Usage

Your stored procedures must already be loaded in the database. Configure the connection in
`config/database.yml` relative to where you run piggly, or pass `-d PATH` to an existing file.
The file follows ActiveRecord conventions:

    piggly:
      adapter: postgresql
      database: cookbook
      username: piggly
      password: secret
      host: localhost

The connection is expected to be named `piggly`; use `-k NAME` for a different one (e.g. `-k development`).
See also `example/config/database.yml`.

### 1. Instrument the procedures

    $ piggly trace
    compiling 5 procedures
    Compiling scramble
    Compiling numberedargs
    Compiling snippets
    Compiling iterate
    tracing 5 procedures

Use `-s PATTERN` / `-r PATTERN` to select or reject procedures, e.g. `-s '/^billing\./'`.

The original (non-instrumented) versions are cached in `piggly/cache` so they can be restored later.
Piggly only recompiles procedures that changed in the database since the last copy.

**Warning:** piggly replaces your code in the database with the instrumented version. Running
`piggly trace` twice in a row fails because the code is already instrumented. Run `piggly untrace`
(or restore the procedures yourself) before tracing again. Use a dedicated test database.

### 2. Run your tests

Make sure the `RAISE WARNING` messages end up in a file, or on `STDERR` redirected to a file:

    $ pg_prove -d cookbook tests/ 2> messages.txt
    $ make test 2> messages.txt

### 3. Build the reports

At least one report type is required: `-o` (HTML), `-x` (SonarQube) or `--schema-csv-path` (CSV).
They can be combined in one run.

    $ piggly report -f messages.txt -o piggly/reports

You can skip the intermediate file and pipe the test output directly:

    $ make test 2>&1 | piggly report -o piggly/reports

Open `piggly/reports/index.html` when the report is built.

### 4. Restore the procedures

    $ piggly untrace

### SonarQube integration

    $ piggly report -f messages.txt -x piggly/sonar/coverage.xml

This writes an XML file in SonarQube's [generic test coverage format](https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/test-coverage/generic-test-data/).
The coverage refers to the procedure sources that piggly caches in `piggly/cache/Dumper`, so SonarQube
should analyze those files as SQL with [sonar-sql-plugin](https://github.com/gretard/sonar-sql-plugin).
The [`sonar-project.properties`](sonar-project.properties) in this repository is a working configuration:

    sonar.sources=piggly/cache/Dumper
    sonar.inclusions=**/*.plpgsql
    sonar.sql.file.suffixes=.plpgsql
    sonar.sql.dialect=pssqlv2
    sonar.coverageReportPaths=piggly/sonar/coverage.xml
    sonar.scm.exclusions.disabled=true

### Schema CSV report

    $ piggly report -f messages.txt --schema-csv-path piggly/reports/coverage_by_schema.csv

Procedures are grouped by schema, with the columns `No`, `Schema Name`, `Objects Count`,
`Covered Objects` and `Line Coverage Percent`. Useful for tracking coverage over time across
a large database.

## Running the examples

    $ cd piggly
    $ bundle install
    $ cat example/README
    $ ./example/run-tests

The script runs the full cycle: `piggly trace`, the example tests with warnings written to
`example/trace.txt`, `piggly report -o example/piggly/reports` and `piggly untrace`.
Open `example/piggly/reports/index.html` afterwards.

## Versions

Version numbers continue from the original project.

| Version | Date | Changes |
|---|---|---|
| 2.3.1 | 2018-04 | Last release of the original piggly by Kyle Putnam |
| 2.3.2 | 2025-12 | Ruby 3.4 support, Treetop 1.6, UTF-8 source code, support for procedures, CI |
| 2.3.3 | 2025-12 | Redesigned HTML reports, fixes |
| 2.3.4 | 2026-02 | SonarQube coverage XML (`-x`), LINES and LINE COVERAGE in HTML reports |
| 2.3.5 | 2026-05 | Schema CSV report; parser: `MERGE`, `CASE` in conditions, `IN (...)`, `COMMIT`; correct line numbers in SonarQube XML |
| 2.3.6 | 2026-06 | Parser: cursor declarations, `pg_catalog`-qualified types, `ANALYZE` |

## Bugs and issues

Please report issues and feature requests in the [issue tracker](https://github.com/sergeiboikov/piggly/issues).
Snippets of PL/pgSQL that fail to compile are especially welcome.

## Credits and license

Piggly was created by [Kyle Putnam](https://github.com/kputnam). This fork keeps the original
[BSD-2-Clause license](LICENSE).
