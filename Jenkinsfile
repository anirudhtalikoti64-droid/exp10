pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'YOUR_DOCKERHUB_USERNAME'   // change this
        IMAGE_NAME     = 'gym'
        IMAGE_TAG      = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                sh '''
                    echo "Repository contents:"
                    ls -la
                    test -f Dockerfile  || { echo "Dockerfile missing"; exit 1; }
                    test -f index.html  || { echo "index.html missing"; exit 1; }
                    echo "Basic checks passed"
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG .
                    docker tag $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG $DOCKERHUB_USER/$IMAGE_NAME:latest
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG
                        docker push $DOCKERHUB_USER/$IMAGE_NAME:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo "Pushed $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG"
        }
        failure {
            echo 'Pipeline failed, check the console output above.'
        }
    }
}
