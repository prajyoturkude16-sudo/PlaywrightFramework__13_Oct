
pipeline {
    agent any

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
            description: 'Select headless or headed browser execution'
        )
    }

    environment {
        CI = 'true'
    }

    stages {

        stage('Select Execution Settings') {
            steps {
                script {
                    def causes = currentBuild.getBuildCauses()
                    def isGitHubPush = causes.any {
                        it._class == 'com.cloudbees.jenkins.GitHubPushCause'
                    }
                    def isManualBuild = causes.any {
                        it._class == 'hudson.model.Cause$UserIdCause'
                    }

                    if (isGitHubPush) {
                        env.EXECUTION_MODE = 'Automatic'
                        env.SELECTED_BROWSER = 'Chromium'
                        env.SELECTED_SUITE = 'Smoke'
                        env.SELECTED_HEADLESS = 'true'
                    } else if (isManualBuild) {
                        env.EXECUTION_MODE = 'Manual'
                        env.SELECTED_BROWSER = params.Browser
                        env.SELECTED_SUITE = params.Suite
                        env.SELECTED_HEADLESS =
                            params.Headless == 'True (Headless)' ? 'true' : 'false'
                    } else {
                        error('Unsupported build cause; use Build with Parameters or a GitHub push.')
                    }

                    def headlessDisplay =
                        env.SELECTED_HEADLESS == 'true' ? 'True' : 'False'
                    def executionSummary =
                        "Execution Mode: ${env.EXECUTION_MODE} | Test Suite: ${env.SELECTED_SUITE} | Browser: ${env.SELECTED_BROWSER} | Headless: ${headlessDisplay} | Branch: master"

                    currentBuild.description = executionSummary

                    echo '----- Execution Summary -----'
                    echo "Execution Mode: ${env.EXECUTION_MODE}"
                    echo "Test Suite: ${env.SELECTED_SUITE}"
                    echo "Browser: ${env.SELECTED_BROWSER}"
                    echo "Headless: ${headlessDisplay}"
                    echo 'Branch: master'
                    echo '-----------------------------'
                }
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/prajyoturkude16-sudo/PlaywrightFramework__13_Oct.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
                bat 'npx playwright install'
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

                    withEnv(["HEADLESS=${env.SELECTED_HEADLESS}"]) {
                        bat 'npm run clean'
                        bat "npx playwright test ${testArgs.join(' ')}"
                    }
                }
            }
        }
    }

    post {

        always {

            // Publish Allure Report
            script {
                allure([
                    includeProperties: false,
                    jdk: '',
                    results: [[path: 'reports/allure-results']]
                ])
            }

            // Archive Reports
            archiveArtifacts(
                artifacts: 'reports/**, test-results/**, logs/**',
                allowEmptyArchive: true
            )
        }

        success {
            emailext(
                to: 'prajyoturkude16@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2>Playwright Build Successful!</h2>

                    <p><b>Job:</b> ${env.JOB_NAME}</p>
                    <p><b>Build Number:</b> ${env.BUILD_NUMBER}</p>
                    <p><b>Execution Mode:</b> ${env.EXECUTION_MODE}</p>
                    <p><b>Browser:</b> ${env.SELECTED_BROWSER}</p>
                    <p><b>Suite:</b> ${env.SELECTED_SUITE}</p>
                    <p><b>Branch:</b> master</p>
                    <p><b>Headless:</b> ${env.SELECTED_HEADLESS}</p>

                    <p>
                        <a href="${env.BUILD_URL}allure/">
                            View Allure Report in Browser
                        </a>
                    </p>
                """
            )
        }

        failure {
            emailext(
                to: 'prajyoturkude16@gmail.com',
                subject: "FAILED: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2>Playwright Build Failed!</h2>

                    <p><b>Job:</b> ${env.JOB_NAME}</p>
                    <p><b>Build Number:</b> ${env.BUILD_NUMBER}</p>

                    <p>
                        <a href="${env.BUILD_URL}allure/">
                            View Allure Report in Browser
                        </a>
                    </p>
                    <p>
                        <a href="${env.BUILD_URL}">
                            View Build Console
                        </a>
                    </p>
                """
            )
        }
    }
}

