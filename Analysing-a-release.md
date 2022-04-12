A release is delimited by the `head_sha` (the commit at the HEAD of the branch at the time of deploy), and the "starting" SHA, which is the previous release's HEAD commit.

We need at least these two delimiting commits in order to analyse a release.

Analysing the release means identifying which pull requests contributed to it, and then collecting all the stats we want to store in InfluxDB for each PR.