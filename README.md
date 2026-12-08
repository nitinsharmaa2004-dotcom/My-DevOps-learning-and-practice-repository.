
# AWS Elastic Beanstalk Node.js Sample App

This repository contains a sample Node.js web application built using [Express](https://expressjs.com/), meant to be used as part of the AWS DevOps Learning Path.

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.
Testing github webhook - first practical 
### GitHub to Slack Notifications (`#github-alerts`)

Real-time notifications for `push` and `pull_request` events targeting the `main` branch are sent to the `#github-alerts` Slack channel via GitHub Actions (`.github/workflows/slack-notify.yml`) using the `SLACK_WEBHOOK_URL` repository secret.
## GitHub to Slack Alerts (`#github-alerts`)

This repository sends real-time notifications to the `#github-alerts` Slack channel whenever `push` or `pull_request` activity happens on the `main` branch.

### How It Works
- **Slack Webhook:** Configured via an Incoming Webhook for `#github-alerts` and stored securely in GitHub Actions secrets as `SLACK_WEBHOOK_URL`.
- **Workflow File:** `.github/workflows/slack-notify.yml` runs on `ubuntu-latest` and posts event details (`event_name`, `repository`, `actor`, and `ref_name`) to Slack.

### Supported Events
- `push` on `main`
- `pull_request` targeting `main`
hyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy 
