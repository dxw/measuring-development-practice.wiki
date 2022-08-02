The code is currently in `lib/release_analyser.rb`

A release is delimited by the `head_sha` (the commit at the HEAD of the branch at the time of deploy), and the "starting" SHA, which is the previous release's HEAD commit.

We need at least these two delimiting commits in order to analyse a release.

Analysing the release means identifying which pull requests contributed to it, and then collecting all the stats we want to store in InfluxDB for each PR, such as `seconds_since_first_commit`, `total_line_changes_in_pr`, etc.

Each data point is tagged with the project, the environment, the pull request number, and the deploy SHA, to facilitate grouping and filtering the data.

# The timeline

Each data point needs a timestamp, otherwise Influx will use the time of importing the data, which is not what we want.

For the timestamp `_time` we are using the time the deployment has finished (as tracked by GitHub Actions workflows for the historical script, and as reported by the health check endpoint for the latest release script).

**Note**: the timestamp is input as `time` when we're storing the data, but referred to as `_time` within InfluxDB / Flux queries.