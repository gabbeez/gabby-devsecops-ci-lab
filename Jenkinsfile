pipeline {
    agent any
    stages {
        stage('1. Gitleaks Secret Scan') {
            steps {
                sh 'gitleaks detect --source . --no-git'
            }
        }
        stage('2. Checkov IaC Scan') {
            steps {
                sh 'checkov -d . --framework terraform,kubernetes --soft-fail'
            }
        }
        stage('3. Trivy Image Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL --ignore-unfixed traefik/whoami:v1.10.3'
            }
        }
    }
}
