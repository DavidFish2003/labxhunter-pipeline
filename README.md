# labxhunter-pipeline

Scheduled runner for the LabXHunter PI catalog. It is public only so GitHub Actions
minutes are free and unlimited.

- **The code is private.** The workflow checks out FindLabX with a read-only deploy key.
- **The data is private.** The full catalog is a database dump in the owner's Google
  Drive; the sheets and the status report are there too, shared with no one by default.
- **Credentials are repository secrets.** GitHub masks them in logs and never gives them
  to workflows started from forks.
- **The run logs are public.** They show progress, such as university and researcher
  names from public sources, but no credentials or contact details.

Runs twice a day and grows the global catalog (every country). Publishing to the app is suspended for now. Start a run by hand from the Actions tab ("Run workflow").
