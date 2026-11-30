
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'online-boutique-frontend'
        IMAGE_TAG  = 'v1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Dockerfile') {
            steps {
                sh '''
                    test -f src/frontend/Dockerfile
                    echo "Frontend Dockerfile found"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${IMAGE_TAG} \
                      ./src/frontend
                '''
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }
    }

    post {
        success {
            echo 'Frontend Docker image built successfully!'
        }
        failure {
            echo 'Frontend pipeline failed. Check the stage logs.'
        }
    }
}

