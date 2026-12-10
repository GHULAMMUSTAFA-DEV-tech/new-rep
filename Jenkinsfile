pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mywebsite:v2 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop mywebsite || true'
                sh 'docker rm mywebsite || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh '''
                    docker run -d \
                    --name mywebsite \
                    -p 8084:80 \
                    --restart unless-stopped \
                    mywebsite:v2
                '''
            }
        }

        stage('Verify Container') {
            steps {
                sh 'docker ps'
            }
        }
    }
}