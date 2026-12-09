// Test pipeline for the Jenkins webhook notifier plugin, run as a GitHub multibranch job.
// Webhook reporting needs nothing here: it is switched on for every job in the Jenkins configuration
// (jenkins/webhook-notifier.yaml). Every stage and the final build result are sent to the webhook.

pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
    }

    // Uncomment to test trigger_type "timer": the build then starts every few minutes by itself.
    // triggers { cron('H/5 * * * *') }

    parameters {
        booleanParam(name: 'FailBuild', defaultValue: false, description: 'Fail the Test stage, to see error and failedStages in the webhook data')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Branch: ${env.BRANCH_NAME}, change: ${env.CHANGE_ID ?: '(none)'}"
                sh 'git log -1 --pretty="%H %an %s" || true'
            }
        }
        stage('Build') {
            steps {
                echo 'Building...'
                sleep time: 2, unit: 'SECONDS'
            }
        }
        stage('Test') {
            parallel {
                stage('Unit') {
                    steps {
                        echo 'Unit tests'
                        sleep time: 2, unit: 'SECONDS'
                    }
                }
                stage('Integration') {
                    steps {
                        echo 'Integration tests'
                        script {
                            if (params.FailBuild) {
                                error 'Integration tests failed on purpose'
                            }
                        }
                    }
                }
            }
        }
        stage('Package') {
            steps {
                echo 'Packaging...'
                sleep time: 1, unit: 'SECONDS'
            }
        }
    }
}
