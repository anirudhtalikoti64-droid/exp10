pipeline {
    agent any

    environment {
        REGISTRY   = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '''
                    python --version
                    python -m venv venv
                    call venv\\Scripts\\activate
                    python -m pip install --upgrade pip
                    if exist requirements.txt pip install -r requirements.txt
                    python -m compileall -q .
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% ."
                bat "docker tag %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% %REGISTRY%/%IMAGE_NAME%:latest"
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%"
                bat "docker push %REGISTRY%/%IMAGE_NAME%:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} pushed."
        }
    }
}
