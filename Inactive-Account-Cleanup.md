# Overview

The API server uses `node-cron` to schedule inactive account deletions automatically. [`node-cron`](https://www.npmjs.com/package/node-cron)(like `cron` from Unix) introduces internally-managed time-based scheduling, to alleviate any need of external triggers from Azure Functions or GitHub Actions. It is used to ensure the app's account list stays managed. 

Added through [#2847](https://github.com/hackforla/tdm-calculator/issues/2847) (PR [#3625](https://github.com/hackforla/tdm-calculator/pull/3625))

## Deletion Thresholds

Accounts get deleted upon satisfaction of any of the following conditions:

| Rule                                     | Age                 |
| ---------------------------------------- | ------------------- |
| Email never confirmed                    | older than 24 hours |
| No saved projects                        | older than 90 days  |
| Last name ends in `QQQQ` (test accounts) | older than 90 days  |

As privileged accounts, those with the **Admin**, **Security Admin**, or **DRO** roles are never included for deletion.

## Logical Process

This operation is housed inside `server/app/jobs/scheduler.js`, beginning by invoking the [node-cron](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L1) tool inside the API process. It calls the [`cleanupInactive`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L13-L20) endpoint (defined within [`account.service.js`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/client/src/services/account.service.js#L131-L134)), which utilizes the [`Login_SelectInactiveForCleanup`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/db/migration/V20261017.1136__adjust-sp-login_selectinactiveforcleanup_2847sql#L2-L35) stored procedure, which carries out the account deletions within the database.

## App Configuration Settings

| Setting | Required? | Definition |
|---|---|---|
| `CLEANUP_INACTIVE_CRON` | **Yes** | [`cron` expression](https://crontab.guru/) for when the job runs, e.g. `0 3 * * *` = daily at 03:00 Pacific. **There is no default. If this setting is missing, the job does not run.** |
| `CLEANUP_INACTIVE_ENABLED` | No | An **On**/**Off** setting. Set to `false` to halt the service without having to remove it from the code. No other value, or leaving this unset, changes the function. |

## Logging

At startup:
- [`Scheduler started.`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L12) - Indicates the scheduler function is **active**.
- [`Missing Environment variable `CLEANUP_INACTIVE_CRON. Batch job will not run.`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L6-L12) - The job is off.

After each run:
[`Scheduler: <time> Inactive account cleanup: deleted X, failed Y`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L17-L20)

[Failures are logged by account ID and error message](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L21-L25), and will not include emails.

## Technical Acknowledgements

A few details worth notice:
- Its schedule times are [interpreted in the **America/Los Angeles** time zone](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L36).
- [Runs do not overlap](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/jobs/scheduler.js#L37); if a run is still active while the next one is due, that next one is skipped.
- It does not run while testing (`TEST_ENV`)
- As shown above, account age thresholds are hard-coded within the `Login_SelectInactiveForCleanup` stored procedure. A new Flyway migration would be needed with `CREATE OR ALTER PROCEDURE` within [`server/db/migration`](https://github.com/hackforla/tdm-calculator/tree/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/db/migration) 
- A Security Admin can trigger the same cleanup via [`DELETE /api/accounts/cleanup-inactive`](https://github.com/hackforla/tdm-calculator/blob/252e74772d1312b6fb5cd2b4fd1536101cb02042/server/app/docs/openapi-paths.js#L198-L205)