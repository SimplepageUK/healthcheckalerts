# CLAUDE.md

Guidance for Claude Code in this repo.

## What this is

`Simplepage.Umbraco.HealthCheckAlerts`: Simplepage Ltd's open-source (MIT) Umbraco package, published to nuget.org and the Umbraco Marketplace. It adds a `problemsEmail` health check notification method that sends only warnings and errors (email plus optional JSON webhook), with repeat/reminder, "all resolved" and snooze logic, and an admin-only dashboard at Settings > Health Check Alerts. Behaviour and config are in [README.md](README.md); contributor workflow in [CONTRIBUTING.md](CONTRIBUTING.md). Vault notes: `simplepage-ltd/products/healthcheckalerts/`.

- Targets net10.0, Umbraco 17.x only: `Umbraco.Cms.Core` and `Umbraco.Cms.Api.Management` at `[17.0.0, 18.0.0)`. The 17.0.0 floor is what it compiles against, so don't use APIs added later in 17.x (e.g. use the three-argument `IEmailSender.SendAsync`).
- The TestSite runs `Umbraco.Cms` 17.8.1 - the only 17.x actually tested.
- `TreatWarningsAsErrors` is on; `NuGetAuditMode` is `direct` on purpose (see CONTRIBUTING packaging notes).

## Commands

```bash
dotnet build -c Release
dotnet run --project tests/Simplepage.Umbraco.HealthCheckAlerts.Tests -c Release --no-build   # custom console runner, ends "N passed, 0 failed"
bash tests/smoke/run.sh                                                                        # real Umbraco on temp SQLite, scenarios A-D; needs python3, curl, lsof
dotnet pack src/Simplepage.Umbraco.HealthCheckAlerts -c Release --no-build -o artifacts
dotnet run --project tests/Simplepage.Umbraco.HealthCheckAlerts.TestSite                      # https://localhost:44357/umbraco
```

- The test project is a console app (`Program.cs`), not xUnit/NUnit - `dotnet test` does nothing useful.
- TestSite: installs itself with the test-only login in its `appsettings.Development.json`; mail goes to `./mail` as `.eml`; `POST /dev/run-health-notifications` (Development only) runs checks and notification methods as the scheduled job does. Discard any `Global:Id` or `Imaging:HMACSecretKey` the installer writes into `appsettings.json` - CI fails on a committed HMAC key or password.
- The smoke test does not cover the dashboard or Management API (needs a browser login). Check those by hand after changing `Api/` or `wwwroot/`.
- No frontend build: `dashboard.js` is a hand-written Lit ES module importing from `@umbraco-cms/backoffice/*`. No npm, no TypeScript.

## Architecture

All under `src/Simplepage.Umbraco.HealthCheckAlerts/`:

- `Core/` - pure rules: `AlertEngine` (repeat/snooze/resolved), `HealthAlertPlanner` (email), `AlertSettings`, `AlertState`, `WebhookPayload`, `Snooze`, `RecipientList`. Must not reference Umbraco, ASP.NET Core or `Microsoft.Extensions` - CI and a unit test both fail the build if it does.
- `Notifications/ProblemsEmailNotificationMethod.cs` - `[HealthCheckNotificationMethod("problemsEmail")]`, derives `NotificationMethodBase`; `ProblemCollector.cs` reads Umbraco's results.
- `Services/KeyValueAlertStore.cs` - settings and state as JSON in Umbraco's key/value table (keys `Simplepage.HealthCheckAlerts.Settings` and `.State`). No migrations. `AlertRuntime` merges dashboard > appsettings > defaults; `AlertDispatcher` and `WebhookSender` send.
- `Api/HealthCheckAlertsApiController.cs` - Management API at `/umbraco/management/api/v1/healthcheckalerts`, `RequireAdminAccess`.
- `Composing/` - DI registration and Swagger document. Auto-discovered; consumers add nothing to `Program.cs`.
- `wwwroot/App_Plugins/Simplepage.HealthCheckAlerts/` - `dashboard.js` and `umbraco-package.json`, shipped as static web assets (`StaticWebAssetBasePath` `/`).

Never log, return or put in a message the webhook key or URL.

## Release

1. Add `## X.Y.Z - YYYY-MM-DD` to `CHANGELOG.md` - `release.yml` extracts that section as the GitHub release notes and fails if it's missing.
2. Bump `<Version>` in the csproj, and in `umbraco-package.json` both `"version"` and the `dashboard.js?v=` query. A unit test checks all three match.
3. Merge to `main`, wait for CI (ubuntu + windows; smoke on ubuntu) to go green, then push tag `vX.Y.Z`.

`release.yml` runs on `v*` tags: checks the tag equals the csproj version, builds, tests, smoke-tests, packs, pushes to nuget.org via Trusted Publishing (`nuget` environment, `NUGET_USER` secret - no API key), creates the GitHub release, then waits for NuGet search to show the version and asks the Marketplace to sync (best effort). The `nuget` environment has no required reviewer, so a pushed tag publishes immediately. A NuGet version is permanent.

`umbraco-marketplace.json` at the repo root is the Marketplace listing metadata, read by the Marketplace from the repo, not by the workflow.

`publish-healthcheckalerts.sh` (in the parent `company-Sites` folder, outside this repo) was the one-off bootstrap: it created the GitHub repo, pushed `main`, created the `nuget` environment and set `NUGET_USER`. It does not tag or publish and is not part of a normal release - releases are tag-driven via `release.yml`.

## Consumers

Simplepage Umbraco sites install it from nuget.org (works on Umbraco Cloud Starter - no private feed). Config lives under `Umbraco:CMS:HealthChecks:Notification:NotificationMethods:problemsEmail`; its `Settings` are only defaults, the dashboard's saved values win, and `Enabled` there is the on/off switch. When a site disables the built-in `email` method it must keep `Settings.RecipientEmail` on it (see gotchas).

To try an unpublished build in a site, pack to a folder outside any repo and restore with `RestoreAdditionalProjectSources` set in the environment rather than editing the site's `NuGet.config`.

## Gotchas

- **2026-11-10 - Built-in `email` method breaks all notification methods.** Symptom: no notification methods load. Cause: Umbraco's `EmailNotificationMethod` constructor throws `KeyNotFoundException` when `Settings.RecipientEmail` is missing, even with `Enabled: false`, and the collection caches the failure until restart. Fix: keep `RecipientEmail` on the disabled `email` entry.
- **2026-11-10 - Snoozed problem announced as "cleared".** Cause: a snoozed check drops out of the reported set. Fix: `AlertEngine` excludes snoozed checks from `Resolved`; test covers it.
- **2026-11-11 - Dashboard inputs empty and unclickable.** Cause: CSS forced `uui-input` to `display: block`, and `<label>` wrappers swallowed clicks. Fix: use `<uui-label>`, never `<label>`; don't set `display: block` on `uui-input`. Unit tests guard both.
- **2026-11-11 - Browser kept running the old `dashboard.js` after a hard refresh.** Cause: served without cache headers, so never revalidated. Fix: `?v=<version>` on the script URL, bumped every release. While editing, tick "Disable cache" in dev tools.
- **2026-11-11 - "Send test alert" failed in the TestSite.** Cause: Umbraco's pickup-directory delivery doesn't create `./mail` (`DirectoryNotFoundException`). Fix: TestSite `Program.cs` creates it at start-up; failed sends now name the exception type in the dashboard.
- **2026-11-11 - A repeat run sends nothing.** Cause: the "already reported" state is in the database, so restarts, reruns and other environments on the same DB see the problems as unchanged. Fix when testing: `RepeatMode=EveryRun` or clear the state.
