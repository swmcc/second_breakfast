# Deployment

Second Breakfast runs on [Hatchbox](https://hatchbox.io), which deploys `main`
automatically. GitHub Actions doesn't deploy anything; it only runs the checks.

| | |
| --- | --- |
| Trigger | Every push to `main`, including merged pull requests |
| Approval | None. Merging to `main` is what releases to production |
| Status and logs | The app's activity in the Hatchbox dashboard |

## Checks

`.github/workflows/ci.yml` runs the tests (with coverage), RuboCop, Brakeman and
the importmap audit on every pull request and every push to `main`.

Hatchbox starts deploying as soon as `main` moves and doesn't wait for CI on
that commit, so **wait for a green pull request before merging**.

## What a deploy does

Hatchbox checks out the commit, installs the Ruby version named in
`.ruby-version` and the bundle, precompiles assets, runs `bin/rails db:migrate`,
then switches to the new release and restarts the web server and Solid Queue.

Environment variables and secrets are set in Hatchbox, not in this repository or
in GitHub.

## Rolling back

Revert the bad commit on `main` through a pull request. Merging the revert
deploys it like any other change.

### Database caveat

Reverting code does not undo migrations: the older code will run against the
newer schema. If the bad deploy included a destructive migration, plan the
schema change back as its own migration.

Prefer writing migrations that are safe to run against both the old and the new
application version (add columns before using them, drop them a deploy later)
so rollbacks stay a one-step operation.

## Kamal

The repository also carries a [Kamal 2](https://kamal-deploy.org) configuration:
`config/deploy.yml`, its `staging` and `production` overrides, `.kamal/` and the
`make deploy*` targets. Nothing runs it automatically and it isn't how the app is
deployed. The config still has the scaffold placeholders (`192.168.0.1`,
`your-user`, `app.example.com`), so it needs real values before it could be used.
