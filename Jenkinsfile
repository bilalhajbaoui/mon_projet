
pipeline {
    agent any

    environment {
        VENV_DIR = "/tmp/mon-projet-venv-${BUILD_NUMBER}"
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                sh '''
                    python3 --version
                    python3 -m venv "$VENV_DIR"
                    . "$VENV_DIR/bin/activate"
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    . "$VENV_DIR/bin/activate"
                    PYTHONPATH=. pytest -v
                '''
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh '''
                    . "$VENV_DIR/bin/activate"
                    bandit -r src/
                '''
            }
        }

        stage('Secret Scanning - Gitleaks') {
            steps {
                sh '''
                    gitleaks detect \
                        --source . \
                        --no-git \
                        --config .gitleaks.toml \
                        --verbose
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }

        always {
            sh 'rm -rf "$VENV_DIR"'
        }
    }
}
