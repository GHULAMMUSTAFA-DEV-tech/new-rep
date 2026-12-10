pipeline {
    agent any
    stages{
        stage('checkout'){
            steps {
                checkout scm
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
        ```groovy
    stage('docker run container') {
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
```
        stage('verify container'){
            steps {
                sh 'docker ps'
                
            }
        }
    }

}