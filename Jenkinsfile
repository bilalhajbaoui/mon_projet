
pipeline {
    agent any

    environment {
        VENV_DIR = "/tmp/mon-projet-venv-${BUILD_NUMBER}"
        APP_IMAGE = "mon_app:latest"
        APP_CONTAINER = "mon-app-test"
        TRIVY_CACHE = "/dev/shm/trivy-cache-${BUILD_NUMBER}"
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
                    python3 -m venv "$VENV_DIR"
                    "$VENV_DIR/bin/pip" install -r requirements.txt
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    PYTHONPATH=. "$VENV_DIR/bin/pytest" -v tests/
                '''
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh '''
                    "$VENV_DIR/bin/bandit" -r src/ -ll
                '''
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh '''
                    gitleaks detect --source . --verbose
                '''
            }
        }

        stage('Docker Build + Trivy') {
            steps {
                sh '''
                    docker build -t "$APP_IMAGE" .

                    mkdir -p "$TRIVY_CACHE"

                    trivy --cache-dir "$TRIVY_CACHE" image \
                        --severity HIGH,CRITICAL \
                        "$APP_IMAGE"
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    docker rm -f "$APP_CONTAINER" 2>/dev/null || true

                    docker run -d --name "$APP_CONTAINER" \
                        -p 5002:5001 "$APP_IMAGE"

                    for i in $(seq 1 30); do
                        if curl -fsS http://127.0.0.1:5002 >/dev/null; then
                            break
                        fi
                        sleep 2
                    done

                    curl -fsS http://127.0.0.1:5002

                    docker run --rm --network host \
                        ghcr.io/zaproxy/zaproxy:stable \
                        zap-baseline.py \
                        -t http://127.0.0.1:5002 \
                        -I
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline DevSecOps completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            sh '''
                docker rm -f "$APP_CONTAINER" 2>/dev/null || true
                rm -rf "$VENV_DIR"
                rm -rf "$TRIVY_CACHE"
            '''
        }
    }
}

