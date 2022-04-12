# Measuring development practice

## Welcome
Thanks for stopping by!

We are trying to build a set of tooling to help understand our development practice.

We have done a bunch of work on this subject and there is work spread about and some decisions to be made to really get going.

This repo aims to be the one place (see [ADR 0002](https://github.com/dxw/measuring-development-practice/blob/main/doc/architecture/decisions/0002-use-github-collaboration-tools.md)) for us to collaborate on this work and pull all the great work we have already done into one place.

Below is everything I could find and having reviewed it, it feels like we are in a good place to make the following decisions:

- we will use GitHb actions 
- we will use Ruby as our scripting language

Also below is a very rough high level view of how this could come together as a set of actions that are really simple to add to a project.

Whilst this repo is a good way to keep async communications in one place, there is still room for more synchronous communication when needed:

### Slack
https://dxw.slack.com/archives/C02FF56AFFV

### In person
🧑‍🤝‍🧑 

Is you do work on this, let's commit to keep this repo up-to-date in some way to keep hold of the great good work!

## What to pick up?
Anything! Check the issues for things and have a look through the code.

## Aims
- Measure and monitor interval between production deploys
- Measure and monitor how long code takes between first local commit to being live on production
- Measure and monitor some metrics about pull requests
  - Total changes per PR
  - Number of commits per PR
  - Average changes per commit within a PR
  - Number of reviews for a PR
  - Number of comments for a PR

### Measure and monitor interval between production deploys
A simple focused task to work on:
- A recurring Github action that polls a project end point (RODA example: https://www.report-official-development-assistance.service.gov.uk/health_check)
- A way to have multiple repos and tokens to access then
- Checks the Git SHA and compares it to last recorded SHA
- If there has been a deployment i.e the SHA has changed record the time
- recording is done into Influx: https://eu-central-1-1.aws.cloud2.influxdata.com/orgs/77d62f8bea229a02

## Dependencies
- Projects we want to measure need to expose an endpoint with the current SHA on production

## Some of the repos
https://github.com/dxw/deployment-frequency

https://github.com/dxw/detect-a-deployment-hackday

https://github.com/dxw/production-lead-time

https://github.com/dxw/detect-a-deployment-hackday

https://github.com/dxw/measure-pr-stats

## Tooling we can use

- Octokit Ruby or JS (it has a Gundam Octocat :heart:)
  - https://github.com/octokit/octokit.rb
  - https://github.com/octokit/octokit.js

## Questions
- if we build a GitHub action are we limiting where we can use this, CAEW for example does not use GA?
- if we use a GA javascript runs natively so is fast, but a large number of devs gravitate to Ruby which would have to run in a container - there is a decision here about the language
- can we still use GA as Github knows when we pushed to the branch that triggers a deploy and then when that build completes?
- How far did we get?
- Based on the existing spiky work, are there ways we want to proceed and maybe ways we don’t want to choose?
- One repo or several?
- Which path do we choose for gathering information about projects and deployments?
- Poll a healthcheck to find out information about the current live version
- Write a GitHub Action that deployments are supposed to call to send info about the current live version
- Which of the aims do we take on as a project first?


## Thoughts

It feels like a good shape for this would be a custom action that we can just use, perhaps before and after actions that run around the deploy? It might look a little like this pseudo code in use:

```yaml
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: PR stats
        uses: dxw-actions/pr-stats@v1
        
      - name: Before deploy
        uses: dxw-actions/before-deploy@v1
        
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Deploy
        id: deploy
        run: |
          echo "faking a deploy"
          sleep 5
          echo "fake deploy finished"
          
      - name: After deploy
        uses: dxw-actions/after-deploy@v1 
```

Our three goals here are then loosely contained in actions:

### pr stats
- collects stats on the PR, see https://github.com/dxw/measure-pr-stats/blob/main/get-pr-commits.rb

### before deploy
- collects the start time and passes it on for later, see https://github.com/dxw/deployment-frequency

### after deploy
- collects the stop time and writes everything to Influx, see https://github.com/dxw/deployment-frequency




