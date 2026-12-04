pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Project Files') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    if (-not (Test-Path "index.html")) {
                        throw "index.html is missing."
                    }

                    if (-not (Test-Path "README.md")) {
                        throw "README.md is missing."
                    }

                    $html = Get-Content -Raw -Path "index.html"
                    $requiredElements = @(
                        "<form",
                        'name="name"',
                        'name="email"',
                        'name="phone"',
                        'name="department"',
                        'type="submit"'
                    )

                    foreach ($element in $requiredElements) {
                        if ($html -notmatch [regex]::Escape($element)) {
                            throw "Required registration form element not found: $element"
                        }
                    }

                    Write-Host "Project files and registration form validation passed."
                '''
            }
        }

        stage('Archive Project') {
            steps {
                archiveArtifacts artifacts: 'index.html, README.md', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Student Portal CI pipeline completed successfully.'
        }
        failure {
            echo 'Student Portal CI pipeline failed. Check the stage logs.'
        }
    }
}
