This is the first of the three GitHub actions and is based off this work:

https://github.com/dxw/measure-pr-stats

We have:

- brought in the code and slightly modified the names
- created a GitHub action that wraps the function
- it is currently hardwired to the Playbook as we need PRs
- added the action to this repo so we can see it working

- Visit: https://github.com/dxw/measuring-development-practice/actions and tirgger the action
- open the actions and look for the `Get pull request statistics` step
- inside there you should see:

```
Cloning into 'tmp/repos/dxw/playbook'...
0,0,0
0,0,0
3,3,1
4,4,1
0,0,0
0,0,0
0,0,0
11,5,2
0,0,0
```

These are the stats for the playbook repo, at this time 9 PRs. We think the numbers are:

files changed, insertions, deletions