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
                bat '''
                    if not exist index.html exit /b 1
                    if not exist README.md exit /b 1

                    powershell -NoProfile -ExecutionPolicy Bypass -Command "$ErrorActionPreference = 'Stop'; $html = Get-Content -Raw index.html; $required = @('<form', 'name="name"', 'name="email"', 'name="phone"', 'name="department"', 'type="submit"'); foreach ($item in $required) { if ($html -notmatch [regex]::Escape($item)) { Write-Error ('Missing required form element: ' + $item); exit 1 } }; Write-Host 'Registration form validation passed.'"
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
