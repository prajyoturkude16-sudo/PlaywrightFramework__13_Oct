
pipeline {
    agent any

    parameters {
        choice(
            name: 'Browser',
            choices: ['All', 'chromium', 'Firefox', 'webKit'],
            description: 'Select the browser project to run'
        )

        choice(
            name: 'Suite',
            choices: ['All', 'Smoke', 'Regression'],
            description: 'Select the test suite to run'
        )

        choice(
            name: 'Branch',
            choices: ['master', 'Test'],
            description: 'Select the Git branch to test'
        )

        choice(
            name: 'Headless',
            choices: ['True', 'False'],
            description: 'Run the browser in headless mode'
        )
    }

    environment {
        CI = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: params.Branch,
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

                    // Select Test Suite
                    if (params.Suite == 'Smoke') {
                        testArgs.add('--grep @smoke')
                    }
                    else if (params.Suite == 'Regression') {
                        testArgs.add('--grep @regression')
                    }

                    // Select Browser
                    if (params.Browser != 'All') {
                        testArgs.add("--project=${params.Browser.toLowerCase()}")
                    }

                    // Headless / Headed Mode
                    def headlessValue = params.Headless.toLowerCase()

                    withEnv(["HEADLESS=${headlessValue}"]) {

                        // Clean previous reports
                        bat 'npm run clean'

                        // Execute Playwright tests
                        bat "npx playwright test ${testArgs.join(' ')}"
                    }
                }
            }
        }
    }

    post {

        always {

            // Generate a portable Allure HTML report for the email attachment.
            bat '''
                powershell -NoProfile -Command "if (Test-Path 'reports/allure-report.zip') { Remove-Item 'reports/allure-report.zip' -Force }; $results = Get-ChildItem 'reports/allure-results' -Filter '*-result.json' -ErrorAction SilentlyContinue; if (-not $results) { Write-Output 'No Allure results found; skipping email report generation.'; exit 0 }; npm run allure:generate; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; Compress-Archive -Path 'reports/allure-report/*' -DestinationPath 'reports/allure-report.zip' -Force"
            '''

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
                attachmentsPattern: 'reports/allure-report.zip',
                body: """
                    <h2>Playwright Build Successful!</h2>

                    <p><b>Job:</b> ${env.JOB_NAME}</p>
                    <p><b>Build Number:</b> ${env.BUILD_NUMBER}</p>
                    <p><b>Browser:</b> ${params.Browser}</p>
                    <p><b>Suite:</b> ${params.Suite}</p>
                    <p><b>Branch:</b> ${params.Branch}</p>
                    <p><b>Headless:</b> ${params.Headless}</p>

                    <p>The interactive Allure HTML report is attached as a ZIP file. Download and extract it, then open <code>index.html</code>.</p>

                    <p>
                        <a href="${env.BUILD_URL}">
                            View Jenkins Build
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
                attachmentsPattern: 'reports/allure-report.zip',
                body: """
                    <h2>Playwright Build Failed!</h2>

                    <p><b>Job:</b> ${env.JOB_NAME}</p>
                    <p><b>Build Number:</b> ${env.BUILD_NUMBER}</p>
                    <p>If Allure results were generated, the interactive report is attached as a ZIP file. Extract it and open <code>index.html</code>.</p>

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
