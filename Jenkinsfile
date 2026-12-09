pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
    }

    triggers {
        githubPush()
    }

    environment {
        DEPLOY_ENV = '/var/lib/jenkins/parallelvision-assignment3.env'
        COMPOSE_FILE = 'docker-compose.assignment3.yml'
        TEST_REPOSITORY = 'https://github.com/ramishrana52843/parallelvision-selenium.git'
        TEST_IMAGE = 'parallelvision-selenium:assignment3'
        TEST_NETWORK = 'parallelvision-a3_default'
        APP_BASE_URL = 'http://web:8000'
        PUBLIC_APP_URL = 'http://13.51.64.106:8081/'
    }

    stages {
        stage('Checkout application') {
            steps {
                deleteDir()
                checkout scm
                script {
                    env.APP_COMMIT = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    env.COMMIT_EMAIL = sh(script: 'git log -1 --format=%ae HEAD', returnStdout: true).trim()
                }
            }
        }

        stage('Build and deploy') {
            steps {
                sh '''
                    docker compose --env-file "$DEPLOY_ENV" up -d --build --wait --wait-timeout 180
                    docker compose --env-file "$DEPLOY_ENV" ps
                '''
            }
        }

        stage('Selenium tests') {
            steps {
                dir('selenium-suite') {
                    git branch: 'main', url: env.TEST_REPOSITORY
                }
                script {
                    env.TEST_COMMIT = sh(
                        script: 'git -C selenium-suite rev-parse HEAD',
                        returnStdout: true
                    ).trim()
                    int exitCode = sh(
                        returnStatus: true,
                        script: '''
                            set -eu
                            mkdir -p reports
                            docker build -t "$TEST_IMAGE" selenium-suite
                            docker run --rm --network "$TEST_NETWORK" \\
                                --user "$(id -u):$(id -g)" \\
                                --shm-size=128m \\
                                -e BASE_URL="$APP_BASE_URL" \\
                                -v "$WORKSPACE/reports:/reports" "$TEST_IMAGE"
                        '''
                    )
                    if (!fileExists('reports/selenium.xml')) {
                        error("Selenium produced no JUnit report (runner exit code ${exitCode}).")
                    }
                    def results = junit testResults: 'reports/selenium.xml', skipMarkingBuildUnstable: true
                    env.TEST_SUMMARY = "${results.passCount} passed, ${results.failCount} failed, " +
                        "${results.skipCount} skipped (${results.totalCount} total)."
                    echo "Selenium results: ${env.TEST_SUMMARY}"
                    if (exitCode != 0 || results.failCount > 0 || results.passCount < 15) {
                        error("Selenium did not pass the test gate (runner exit code ${exitCode}).")
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/selenium.xml,reports/*.png', allowEmptyArchive: true
                }
            }
        }
    }

    post {
        always {
            script {
                def recipient = env.COMMIT_EMAIL ?: ''
                if (recipient ==~ /[A-Za-z0-9._%+!#$&'-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/) {
                    mail to: recipient,
                        subject: "ParallelVision ${env.JOB_NAME} #${env.BUILD_NUMBER}: ${currentBuild.currentResult}",
                        body: """\
Build result: ${currentBuild.currentResult}
Selenium results: ${env.TEST_SUMMARY ?: 'No JUnit results were published. See the build log.'}

Application commit: ${env.APP_COMMIT}
Test commit: ${env.TEST_COMMIT ?: 'Test repository checkout was not reached.'}
Application: ${env.PUBLIC_APP_URL}
Build and test results: ${env.BUILD_URL}
"""
                    echo 'Test notification handed to the configured Jenkins SMTP server.'
                } else {
                    echo 'Test notification skipped because the commit author email is missing or invalid.'
                }
            }
        }
    }
}
