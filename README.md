# Private home air quality

The Mac dashboard has a cloud companion at https://home-air-quality.jmwright-045.chatgpt.site. It is owner-private and requires ChatGPT sign-in. A Sites-hosted D1 database stores the measurements, collection log, and sanitized Amazon source values. The Mac logger continues independently.

GitHub Actions polls Amazon every five minutes at minutes 2, 7, 12, …, 57 of each hour (UTC). The runner needs no connection to the Mac. The air quality monitor must remain powered, connected to Wi-Fi, and registered to the Amazon account. GitHub can delay or drop scheduled jobs; collection cannot be guaranteed and gaps are visible in history. The UI marks collection overdue after 25 minutes. This is an unofficial Amazon integration and may require sign-in again if Amazon revokes its session.

## Security

The GitHub repository is public; the dashboard and sensor database remain owner-private. Only this sanitized source project belongs in the repository. Never commit the local `.state` folder, Amazon cookies, a database snapshot, environment files, or secrets. GitHub encrypted Actions secrets hold `SITE_BEARER` (private Site access), `COLLECTOR_TOKEN` (writer authorization), and `SESSION_KEY` (a 256-bit AES-GCM encryption key). Amazon registration/session data is stored as an authenticated encrypted envelope in cloud storage. It is decrypted only in the collector process; it is never sent to dashboard visitors or logged. The collector refreshes the saved Amazon session after five days and persists a newly encrypted copy. Browser users cannot call the session or import endpoints without the writer secret, even after signing into the private Site.

The session grants account access beyond individual monitor readings because Amazon offers no documented monitor-only token. The collector code makes read-only requests to the endpoint list and sensor state. Delete the GitHub secrets or disable the Collect air quality workflow to stop cloud collection. To revoke account access completely, revoke the registered Alexa app/session in Amazon as well.

## Collection and CI

`collect.yml` installs only the small collector dependency set and runs for one collection per job. At 5-minute intervals there are about 8,640–8,928 jobs per 30–31-day month. The workflows use standard GitHub-hosted Ubuntu runners, which are free in public repositories under [GitHub’s current billing rules](https://docs.github.com/en/billing/concepts/product-billing/github-actions). Paid larger runners, artifact/cache storage and other services have separate billing rules. Public repositories can have scheduled workflows disabled after 60 days without repository activity; see [GitHub’s schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). CI tests and builds source on push/PR; it does not redeploy the Site. Deployments follow the Sites versioning workflow and use the matching source commit.

Readings are deduplicated by monitor, metric and Amazon measurement timestamp, preserving original precision. Stale or unreliable measurement times are kept in the table and excluded from the graph. Existing local data is imported in bounded, retry-safe batches and remains on the Mac. No historical Amazon API series has been imported.

Each monitor request has up to three attempts with short delays. A rejected account session triggers one refresh and saves the updated encrypted session. If a monitor still returns no readings, its previous readings are preserved and the attempt is logged. When Amazon reports the monitor itself as unavailable (for example unplugged or off Wi-Fi), the GitHub job passes with a warning annotation, so no failure notification is sent. Any other failure, such as a rejected session, an Amazon HTTP or network error, unrecognised data, or a dashboard storage error, fails the job so its normal failure notification settings apply. Diagnostic output contains only fixed reason codes and response-shape counts, never Amazon response bodies or identifiers. An unpatched upstream glob-parser issue remains in build/proxy tooling; see [SECURITY.md](SECURITY.md) for its scoped assessment.

## Commands

- `node --test tests/*.test.mjs collector/*.test.mjs`
- `npx tsc --noEmit`
- `npm run build`
- `node collector/run.mjs` with the three secret variables and `SITE_URL` configured

`collector/bootstrap.mjs` takes JSON on stdin with site access, writer and encryption keys, repository name, and paths to the existing local session and history database. It sets GitHub secrets and imports existing history without writing or printing credentials. Only run on a trusted Mac, against this owner-private Site. Do not pass secrets as shell arguments.

## Multiple monitors

Each cloud run rediscovers every supported Amazon monitor on the same account and collects it independently. The live page shows a section per monitor; history charts keep separate series and the table/export includes monitor names. Deduplication uses device identity, metric and source time, preserving the original monitor’s history when additional devices are paired. VOC remains a unitless index. The existing public audience and authenticated collector endpoints are unchanged.

## Room labels and particles

The three verified device identities are pinned in `monitor-labels.json` using SHA-256 digests, ordered Living room, Bedroom, Hall. These names were read from Alexa groups on 10 November 2026; Hall is the app’s name for the third monitor. Discovery response order and generic device names cannot swap rooms. Existing samples keep their original device identities and recorded names; historical charts, rows and CSV exports resolve the current room label without rewriting samples.

PM2.5 and PM10 are displayed first in prominent cards. Live capability inspection on all three devices reports PM2.5 in `Alexa.Unit.Density.MicroGramsPerCubicMeter` and labels instance 7 PM10 but leaves its unit blank. The sensor-module UART documentation does not establish the finished device’s cloud-channel units. No PM10 unit is inferred. Per the explicit user choice, the menu bar takes the maximum of the two raw reported numbers as-is, assuming equivalent units. This raw maximum is not a verified concentration. VOC remains an index.

The Mac menu-bar title uses the requested `42 (12) · 35 (9) · 48 (15)` layout in fixed room order, using real fresh values. Parentheses contain **max(raw PM2.5, raw PM10)**, without conversion, under the user’s explicitly chosen assumption of equivalent units. The raw maximum is labelled without a concentration unit in room details; original PM2.5 and PM10 readings retain their actual unit labels. Both introductory explanatory dropdown lines are removed. Both particle readings must be fresh, finite and nonnegative; missing, stale or invalid inputs show a dash.
