pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Dockerfiles') {
            steps {
                sh '''
                    test -f src/frontend/Dockerfile
                    test -f src/productcatalogservice/Dockerfile
                    test -f src/cartservice/src/Dockerfile
                    test -f src/currencyservice/Dockerfile
                    test -f src/recommendationservice/Dockerfile

                    echo "All five Dockerfiles found"
                '''
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t online-boutique-frontend:v1 ./src/frontend'
            }
        }

        stage('Build Product Catalog') {
            steps {
                sh 'docker build -t online-boutique-productcatalog:v1 ./src/productcatalogservice'
            }
        }

        stage('Build Cart') {
            steps {
                sh 'docker build -t online-boutique-cart:v1 ./src/cartservice/src'
            }
        }

        stage('Build Currency') {
            steps {
                sh 'docker build -t online-boutique-currency:v1 ./src/currencyservice'
            }
        }

        stage('Build Recommendation') {
            steps {
                sh 'docker build -t online-boutique-recommendation:v1 ./src/recommendationservice'
            }
        }

        stage('Verify All Images') {
            steps {
                sh '''
                    docker image inspect online-boutique-frontend:v1
                    docker image inspect online-boutique-productcatalog:v1
                    docker image inspect online-boutique-cart:v1
                    docker image inspect online-boutique-currency:v1
                    docker image inspect online-boutique-recommendation:v1
                '''
            }
        }
    }

    post {
        success {
            echo 'All five microservice Docker images built successfully!'
        }

        failure {
            echo 'Docker build failed. Check the stage logs.'
        }
    }
}
