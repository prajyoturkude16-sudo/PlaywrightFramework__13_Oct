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

        stage('Install dependencies') {
            steps {
                sh 'npm ci'
                sh 'npx playwright install --with-deps'
            }
        }

        stage('Run Playwright tests') {
            steps {
                script {
                    def testArgs = []

                    if (params.Suite == 'Smoke') {
                        testArgs.add('--grep @smoke')
                    } else if (params.Suite == 'Regression') {
                        testArgs.add('--grep @regression')
                    }

                    if (params.Browser != 'All') {
                        testArgs.add("--project=${params.Browser.toLowerCase()}")
                    }

                    withEnv(["HEADLESS=${params.Headless.toLowerCase()}"]) {
                        sh 'npm run clean'
                        sh "npx playwright test ${testArgs.join(' ')}".trim()
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**, test-results/**, logs/**', allowEmptyArchive: true
        }
    }
}
