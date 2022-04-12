The script is `scripts/analyse_releases_from_historical_github_actions.rb`.

Currently only able to analyse deployments for projects that use GitHub Actions for deploying.

It assumes the deploy workflow is named "deploy.yml", but this can be configured if needed.

It uses the same release analyser as the script that [analyses single releases](https://github.com/dxw/measuring-development-practice/wiki/).
