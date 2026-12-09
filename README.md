# jenkins-plugin-testing

A test repository for the Jenkins webhook notifier plugin, used as a GitHub multibranch source.

- `Jenkinsfile`: a declarative pipeline with a few stages, parallel stages, and a `FailBuild` parameter that makes the integration tests fail.
- `jenkins/webhook-notifier.yaml`: the Configuration as Code settings that turn on webhook reporting in Jenkins.

## What to try

| Action | Expected `trigger_type` |
|---|---|
| Scan the repository in Jenkins | `branch_indexing` |
| Push a commit (with a GitHub webhook set up) | `webhook` |
| Open a pull request | `webhook`, with `pr_*` fields |
| Click Build Now | `manual` |
| Enable the `cron` trigger in the Jenkinsfile | `timer` |

## Test change

This line is added on the feature/test branch, to open a pull request that Jenkins builds as a pull request build.
