# Pricing Service API

Your task is to build a production-style pricing service: a .NET API that exposes the Option Pricing Library and the ZAR Yield Curve library over HTTP. It must be containerised, deployed to AWS, observable, and load-tested with published latency figures. Any client must be able to use the API without knowing how the pricing is implemented.

The purpose of this project is to show that you can put quantitative models into production. Risk technology teams spend most of their time on this kind of work: fast, reliable, well-documented services that traders, risk systems and other applications depend on.

The project is scoped to be completed alongside normal work commitments. We are not looking for a full trading platform. We are looking for a clean, well-tested, measurable service built on the libraries you already have.

## Key Features

### 1. Option Pricing Endpoints

- Price a European or American option, choosing the method (Black-Scholes, binomial or Monte Carlo) or using a sensible default.
- Return the Greeks for an option.
- Calculate implied volatility from a market price.
- Responses include the method used, the inputs echoed back, and the standard error for Monte Carlo.

### 2. Curve and Rates Endpoints

- Build a curve from submitted quotes, or load a stored curve by valuation date.
- Return discount factors and zero and forward rates for requested dates.
- Price a bond or swap off a named curve and return its risk measures (DV01, duration).

### 3. Batch Pricing

- Price up to a configured maximum number of instruments in one request.
- One bad item must not fail the whole batch. Return a result or an error for each item, in request order.
- Use parallel processing where it helps, and measure whether it does.

### 4. API Design

- Version the API in the path (`/api/v1/...`).
- Use correct HTTP verbs and status codes:

| Situation | Status |
|---|---|
| Price calculated | 200 OK |
| Curve created | 201 Created, with a `Location` header |
| Validation failure | 400 Bad Request, with field errors |
| Unknown curve or resource | 404 Not Found |
| Batch too large | 413 Content Too Large, or 400 with a clear message |
| Rate limit exceeded | 429 Too Many Requests |
| Unexpected failure | 500, with a correlation ID and no stack trace |

- Return every error as RFC 9457 `ProblemDetails`.
- Request and response models are DTOs, separate from the library's domain types.

### 5. Performance and Caching

- Cache built curves by valuation date and quote set, so the same curve isn't rebuilt for every request.
- Cache invalidation must be explicit and tested.
- Set and publish a latency target, for example p95 under 50 ms for a single Black-Scholes price on the deployed service.

### 6. Observability

- Structured logging (Serilog or the built-in logger) with a correlation ID on every request.
- OpenTelemetry traces and metrics: request rate, latency percentiles, error rate, and pricing time by method.
- Health endpoints: `/health/live` (the process is up) and `/health/ready` (dependencies such as stored curves are available).

### 7. Security and Resilience

- Simple API key authentication is enough. Keep keys in configuration or a secret store, never in code.
- Rate limiting with the built-in ASP.NET Core rate limiter.
- Request size limits, and timeouts for long-running calculations (for example Monte Carlo with very many paths).
- Monte Carlo path counts and binomial step counts have configured maximums, so one request can't exhaust the server.

### 8. Containerisation and Deployment

- A multi-stage Dockerfile producing a small runtime image that runs as a non-root user.
- Docker Compose for local runs.
- Deploy to AWS on ECS Fargate, or on Lambda with the Lambda Web Adapter. Explain the choice.
- Infrastructure as code with AWS SAM, CDK or Terraform.
- A CI/CD pipeline that builds, tests, builds the image and deploys from `main`.

### 9. Load Testing

- Write load tests with k6 (or NBomber) for single pricing, batch pricing and curve queries.
- Publish the results in the README: requests per second and p50, p95 and p99 latency for each endpoint, with the test setup (instance size, path counts).
- Note any bottleneck you found and what you changed.

### 10. Input Validation

At a minimum:

- Required fields are present, and numbers are finite and in range (positive spot, strike and volatility; expiry zero or more).
- Method and option style are compatible (for example, Black-Scholes can't price an American option), with a clear message.
- Monte Carlo paths and binomial steps are within the configured maximums.
- Curve quotes pass the yield curve library's validation, and its errors are passed through clearly.
- Batch size is within the limit.

## Scope Assumptions

- The Option Pricing Library and ZAR Yield Curve library are referenced as projects or NuGet packages. Don't copy their code into this repo.
- No user accounts. An API key is enough.
- No live market data. Curves come from submitted or stored quotes.
- No frontend is required. Swagger UI is the interactive client.

## Review Criteria

### GitHub Submission

- One repository with the API, tests, Dockerfile, infrastructure code and load tests.
- `.gitignore` is present.
- Commits follow the Git standards at the end of this file.
- `main` builds, passes CI and deploys.
- Bonus: tags per release, and a CHANGELOG.

### Documentation

- The README covers the architecture, an endpoint overview, how to run locally and with Docker, how to deploy, and the load-test results.
- OpenAPI documentation with examples for every endpoint.
- Architecture decisions are recorded briefly in `docs/adr/` (for example, why Fargate or Lambda, and the caching strategy).

### Solution Structure

    pricing-service/
    ├── src/
    │   ├── PricingService.Api/              endpoints, DTOs, validation, ProblemDetails, OpenAPI
    │   ├── PricingService.Application/      use cases, orchestration, caching abstractions
    │   └── PricingService.Infrastructure/   curve storage, cache, telemetry setup
    ├── tests/
    │   ├── PricingService.UnitTests/
    │   └── PricingService.IntegrationTests/ WebApplicationFactory tests
    ├── load-tests/                          k6 scripts and results
    ├── infra/                               SAM, CDK or Terraform
    ├── docs/adr/                            architecture decision records
    └── Dockerfile, docker-compose.yml

Pricing logic stays in the libraries. The service orchestrates, validates and exposes.

### SOLID and Design

- Endpoints depend on application-layer interfaces, not on concrete pricers or caches.
- A new pricing method or instrument can be added by registering a new implementation, without changing the endpoints.
- Mapping between DTOs and library types lives in one place.

### Tests

At a minimum:

- **Unit:** validation rules, DTO mapping, cache hit, miss and invalidation, and the batch item-error behaviour
- **Integration:** every endpoint through `WebApplicationFactory`, including status codes and the `ProblemDetails` shape
- **Contract:** the OpenAPI document is generated in CI and checked for breaking changes against the committed version
- **Known values:** the Hull textbook prices come back correctly through the API
- **Limits:** oversized batches, excessive path counts and invalid API keys are rejected

### Error Handling

- Global exception handling returns `ProblemDetails` with a correlation ID and logs the full exception server-side.
- Errors from the libraries (for example `NotSupportedException` for an American option on Black-Scholes) become clear 400 responses, not 500s.
- Timeouts return a clear error and cancel the calculation.

## Technical Expectations

- .NET 10 ASP.NET Core API with OpenAPI/Swagger
- xUnit unit and integration tests
- Docker and Docker Compose
- AWS deployment with infrastructure as code
- GitHub Actions CI/CD
- k6 or NBomber load tests with published results

## Optional Enhancements

- A gRPC endpoint alongside REST, with latency compared
- Redis for a cache shared across instances
- A Grafana or CloudWatch dashboard for the metrics
- Autoscaling on CPU or request count, tested under load
- Benchmarks (BenchmarkDotNet) of the hot paths, with before and after results for each optimisation
- A small client SDK generated from the OpenAPI document

## README Must Cover

- Architecture overview and how it uses the two libraries
- Endpoint summary
- How to run locally, with Docker, and how to deploy
- How to run the unit, integration and load tests
- Load-test results and the latency target
- Assumptions, limitations and trade-offs

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/solution-setup`: solution, library references, CI, README skeleton
2. `feat/option-pricing-endpoints`: price, Greeks, implied volatility
3. `feat/problem-details-validation`: validation and global error handling
4. `feat/curve-endpoints`: curve build, query and caching
5. `feat/bond-swap-endpoints`: instrument pricing and risk measures
6. `feat/batch-pricing`: batch endpoint with per-item results
7. `feat/observability`: logging, correlation IDs, OpenTelemetry, health checks
8. `feat/security-limits`: API keys, rate limiting, request limits
9. `chore/docker`: Dockerfile and Compose
10. `chore/aws-deploy`: infrastructure as code and the deploy pipeline
11. `test/load-tests`: k6 scripts and published results
12. `chore/readme-docs`: final docs and ADRs

## Summary

A successful project is a service another team could depend on: correct results, predictable errors, measured performance and a repeatable deployment. Clear contracts, honest load-test numbers and clean separation from the pricing libraries matter more than the number of endpoints.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/batch-pricing`, `fix/curve-cache-key`, `chore/aws-deploy`.
- Infrastructure work is prefixed `infra-` (`chore/infra-fargate-autoscaling`). Application work has no prefix.
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `chore`, `test`, `docs`, `perf`.
- **Scope** is optional. The only scope in use is `infra`, for infrastructure and deployment-only changes: `chore(infra): run the container as a non-root user`. Leave it off for application changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: price a batch of options with a result for every item`
  - Good: `perf: cache built curves by valuation date and quote set`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** usually omitted. `perf:` commits include before and after latency figures. Breaking API changes say `BREAKING CHANGE:` in the body and describe the migration.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count.
  - **API impact:** new or changed endpoints and status codes, and whether the OpenAPI contract changed.
  - **Performance:** latency before and after, where relevant.
  - **How to verify:** runnable steps, for example curl commands or Swagger calls with expected responses.
  - **Notes:** caveats, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say what was not tested, for example behaviour under autoscaling or a cold start on Lambda.

## Tags

- Tag each release with semantic versioning on `main`, and keep a CHANGELOG: `v0.1.0` (option endpoints), `v0.2.0` (curves and instruments), `v1.0.0` (deployed, observable and load-tested).
- A breaking API change bumps the major version and the path version (`/api/v2`).

## History hygiene

- Don't commit secrets, API keys, `.env` files, AWS credentials, Terraform state or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build, pass CI and deploy. CI (`.github/workflows/ci.yml`) builds and tests the whole solution on every push and PR. The deploy workflow runs only from `main`.
