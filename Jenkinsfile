pipelinne {
    agent any
    stages{
        stage('checkout'){
            steps {
                checkout SCM
            }
        }
        stage('Build'){
            steps {
                sh 'docker build -t mywebsite:v2 .'
            }
        }
        stage('docker stop container'){
            steps {
                sh 'docker stop mywebsite || true'
                sh 'docker rm  mywebsite || true'
            }
        }
        stage('docker run container'){
            steps {
                sh 'docker run -d \
                --name myesbite \
                -p 8084:80 \
                --restart unless-stopped'
            }
        }
        stage('verify container'){
            steps {
                sh 'docker ps'
                
            }
        }
    }

}