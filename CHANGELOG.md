# Changelog

All notable changes to SalaryAxis are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Note:** this repository holds the configuration, entry points, documentation and
> pitch materials for SalaryAxis. The application source is not included. The
> [original design](#original-design) section below records what the full platform
> was built to do.

## [Unreleased]

## [0.1.0] - 2026-12-03

First tagged release. A pre-release of the configuration, documentation and pitch
materials; the application source is not included.

### Added

- GitHub Actions CI on Python 3.12: installs requirements, compiles all Python files,
  lints with ruff, loads `config.py`, and validates the Docker Compose files and demo CSV.
- CI status badge and README banner.
- Executive summary PDF and pitch deck.

### Changed

- README now matches what is in the repo, with a clear repository status note.
- Repository links now point to `Moghaddam-Labs/salaryaxis`.
- Licence copyright line includes the author signature.

### Security

- Updated requests, Flask, Flask-CORS, python-dotenv and pytest to resolve Dependabot
  alerts.

## Original design

What the full SalaryAxis platform was built to do, in seven phases. This code is not
part of this repository.

### Phase 7: GDPR compliance and paid source integration

- GDPR middleware: IPv4/IPv6 anonymisation, structured JSON audit logging, PII scrubbing
  and security response headers.
- Consent endpoints (`/consent/status`, `/consent/record`, `/privacy`), a consent banner
  and a live privacy page.
- Paid data source interface for LinkedIn, Glassdoor and Indeed, blended 70/30 with ONS
  data.

### Phase 6: Cloud deployment

- Multi-stage Dockerfile (React build, then Python 3.12 slim with Gunicorn), Docker
  Compose for development and production with nginx.
- Deploy configs for AWS ECS Fargate and Google Cloud Run, with setup scripts and a
  deployment guide.
- Environment-driven config, configurable CORS and Redis rate limiting.

### Phase 5: Frontend integration

- Global app state, error boundary, loading states, toasts and CSV export.
- Shareable benchmark URLs, box-plot occupation view and gender gap chart.

### Phase 4: Frontend UI

- React 18 and Vite dashboard with a dark editorial design system.
- Pages: Dashboard, Benchmark, Trends, Occupations, Regions and Gender Gap.

### Phase 3: Backend REST API

- Flask app factory with CORS, rate limiting and blueprints.
- Nine API endpoints across five route groups, plus validation and error handling.

### Phase 2: Data processing and analysis

- CPIH inflation adjustment.
- Salary distributions, normality testing, outlier detection, real-terms trends and CAGR.
- Benchmarking by occupation, region and experience, with a fair pay verdict.
- ONS-standard gender pay gap analysis with year-on-year trends.

### Phase 1: Data foundation and ONS integration

- ONS NOMIS and ASHE data fetching by occupation, region and time series, with caching.
- A processing pipeline to validate, normalise, enrich, aggregate and export.
- A command-line interface with Rich output.

[Unreleased]: https://github.com/Moghaddam-Labs/salaryaxis/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Moghaddam-Labs/salaryaxis/releases/tag/v0.1.0
