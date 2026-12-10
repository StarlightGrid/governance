## 4. Pre-Implementation Research and Curated Stack

### 4.1 Baseline Approved Stack

The baseline lives in `approved-packages.json` inside `Starlight.Core`.

| Concern | Approved Packages |
| :--- | :--- |
| Resilience and retries | `Polly`, `Microsoft.Extensions.Http.Resilience` |
| Data and migrations | `Dapper`, `Microsoft.Data.Sqlite`, embedded `.sql` templates (`{{...}}`) |
| Validation and proxy | `FluentValidation`, `Yarp.ReverseProxy` |
| CLI, OpenAPI and MCP | `System.CommandLine`, `Microsoft.AspNetCore.OpenApi`, `Scalar.AspNetCore`, `ModelContextProtocol` |
| Security and testing | `Konscious.Security.Cryptography.Argon2`, `xUnit`, `AwesomeAssertions`, `NetArchTest.Rules`, `Microsoft.Playwright` |

### 4.2 Mandatory Discovery Spike

Whenever a card introduces a new technical requirement, external protocol, or domain library not yet in `approved-packages.json`, the assigned agent:

4.2.1 Performs a focused best-practice and package research check first.
4.2.2 Verifies single-file binary compatibility and permissive licensing (MIT/Apache-2.0/BSD).
4.2.3 Documents the choice on the card.
4.2.4 Appends vetted libraries to `approved-packages.json`.
4.2.5 Re-verifies the license on every major-version upgrade and rejects any package that has moved to a commercial or source-available license. (This is why `FluentAssertions` 8+ is excluded in favor of `AwesomeAssertions`, an Apache-2.0 drop-in fork.)

---

