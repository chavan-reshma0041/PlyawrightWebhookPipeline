// Jenkins setup: Git, GitHub, Pipeline (Declarative), Allure Jenkins, and Email Extension plugins.
// Configure a Pipeline job with a Windows agent labeled "windows"; set REPOSITORY_URL and
// REPOSITORY_BRANCH below, configure SMTP in Jenkins, and add a GitHub push webhook to
// https://<jenkins-url>/github-webhook/ (application/json, Push events).
pipeline {
    agent {
        label 'windows'
    }

    triggers {
        githubPush()
    }

    parameters {
        choice(
            name: 'Browser',
            choices: ['All', 'Chromium', 'Firefox', 'WebKit'],
            description: 'Select the browser project to run'
        )
        choice(
            name: 'Suite',
            choices: ['Smoke', 'All', 'Regression'],
            description: 'Select the test suite to run'
        )
        choice(
            name: 'Headless',
            choices: ['True (Headless)', 'False (Headed)'],
            description: 'Select headed or headless browser mode'
        )
    }

    environment {
        REPOSITORY_URL = 'https://github.com/chavan-reshma0041/PlyawrightWebhookPipeline.git'
        REPOSITORY_BRANCH = 'main'
        NOTIFICATION_EMAIL = 'chavan.reshma0041@gmail.com'
        CI = 'true'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {
        stage('Select Execution Settings') {
            steps {
                script {
                    def isGitHubPush = !currentBuild.getBuildCauses(
                        'com.cloudbees.jenkins.GitHubPushCause'
                    ).isEmpty()

                    env.EXECUTION_MODE = isGitHubPush ? 'GitHub push' : 'Manual'
                    env.SELECTED_BROWSER = isGitHubPush ? 'Chromium' : params.Browser
                    env.SELECTED_SUITE = isGitHubPush ? 'Smoke' : params.Suite
                    env.HEADLESS = (isGitHubPush || params.Headless == 'True (Headless)') ? 'true' : 'false'
                    env.SELECTED_HEADLESS = env.HEADLESS == 'true' ? 'True (Headless)' : 'False (Headed)'

                    currentBuild.description =
                        "${env.EXECUTION_MODE} | Browser: ${env.SELECTED_BROWSER} | " +
                        "Suite: ${env.SELECTED_SUITE} | ${env.SELECTED_HEADLESS}"

                    echo "Execution mode: ${env.EXECUTION_MODE}"
                    echo "Browser: ${env.SELECTED_BROWSER}"
                    echo "Suite: ${env.SELECTED_SUITE}"
                    echo "Headless: ${env.SELECTED_HEADLESS} (HEADLESS=${env.HEADLESS})"
                    echo "Repository: ${env.REPOSITORY_URL}"
                    echo "Branch: ${env.REPOSITORY_BRANCH}"
                }
            }
        }

        stage('Checkout') {
            steps {
                deleteDir()
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: "*/${env.REPOSITORY_BRANCH}"]],
                    userRemoteConfigs: [[url: env.REPOSITORY_URL]]
                ])
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
                bat 'npx playwright install'
            }
        }

        stage('Clean Prior Results') {
            steps {
                bat '''
                    if exist reports rmdir /s /q reports
                    if exist test-results rmdir /s /q test-results
                    if exist logs rmdir /s /q logs
                '''
            }
        }

        stage('Run Playwright Tests') {
            steps {
                script {
                    def testArgs = []

                    if (env.SELECTED_SUITE == 'Smoke') {
                        testArgs.add('--grep @smoke')
                    } else if (env.SELECTED_SUITE == 'Regression') {
                        testArgs.add('--grep @regression')
                    }

                    if (env.SELECTED_BROWSER != 'All') {
                        testArgs.add("--project=${env.SELECTED_BROWSER.toLowerCase()}")
                    }

                    withEnv(["HEADLESS=${env.HEADLESS}"]) {
                        bat "npx playwright test ${testArgs.join(' ')}"
                    }
                }
            }
        }
    }

    post {
        always {
            catchError(buildResult: 'FAILURE', stageResult: 'FAILURE', message: 'Allure publishing failed') {
                allure(
                    includeProperties: false,
                    jdk: '',
                    results: [[path: 'reports/allure-results']]
                )
            }
            archiveArtifacts(
                artifacts: 'reports/**,test-results/**,logs/**',
                allowEmptyArchive: true
            )
        }
        success {
            emailext(
                to: env.NOTIFICATION_EMAIL,
                subject: "Playwright SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <p>Playwright build completed successfully.</p>
                    <p><b>Job:</b> ${env.JOB_NAME}<br>
                    <b>Build:</b> #${env.BUILD_NUMBER}<br>
                    <b>Mode:</b> ${env.EXECUTION_MODE}<br>
                    <b>Branch:</b> ${env.REPOSITORY_BRANCH}<br>
                    <b>Browser:</b> ${env.SELECTED_BROWSER}<br>
                    <b>Suite:</b> ${env.SELECTED_SUITE}<br>
                    <b>Headless:</b> ${env.SELECTED_HEADLESS}</p>
                    <p><a href="${env.BUILD_URL}">Open Jenkins build</a></p>
                    <p><a href="${env.BUILD_URL}allure/">Open Allure report</a></p>
                """
            )
        }
        failure {
            emailext(
                to: env.NOTIFICATION_EMAIL,
                subject: "Playwright FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <p>Playwright build failed.</p>
                    <p><b>Job:</b> ${env.JOB_NAME}<br>
                    <b>Build:</b> #${env.BUILD_NUMBER}<br>
                    <b>Mode:</b> ${env.EXECUTION_MODE ?: 'Unknown'}<br>
                    <b>Branch:</b> ${env.REPOSITORY_BRANCH}<br>
                    <b>Browser:</b> ${env.SELECTED_BROWSER ?: 'Unknown'}<br>
                    <b>Suite:</b> ${env.SELECTED_SUITE ?: 'Unknown'}<br>
                    <b>Headless:</b> ${env.SELECTED_HEADLESS ?: 'Unknown'}</p>
                    <p><a href="${env.BUILD_URL}">Open Jenkins build</a></p>
                    <p><a href="${env.BUILD_URL}allure/">Open Allure report</a></p>
                    <p><a href="${env.BUILD_URL}console">Open build console</a></p>
                """
            )
        }
    }
}
