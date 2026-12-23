# Greystone uptime check

A GitHub Actions job that checks the Greystone Estates West sites every 5 minutes:

- https://vote.greystoneestateswest.com/
- https://api.greystoneestateswest.com/health/ready
- https://api.greystoneestateswest.com/health/worker (503 when the background worker's heartbeat is over 5 minutes old)
- https://greystoneestateswest.com/

When one goes down it sends a text through Twilio and fails the run (GitHub emails the repo owner), reminds every
60 minutes while it stays down, and texts once when everything is back up.

Secrets (Settings > Secrets and variables > Actions): `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM`,
`ALERT_PHONE`. To test the text, run the workflow by hand with "Send a test text" checked.

GitHub pauses scheduled workflows in a public repo after 60 days with no commits; it emails a warning first, and
re-enabling it on the Actions tab (or any commit) restarts it.
