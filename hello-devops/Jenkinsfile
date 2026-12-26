pipeline {
    agent any

    triggers { pollSCM('H/2 * * * *') }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Test') {
            steps { sh 'grep -q "Hello DevOps" index.html' }
        }
        stage('Build') {
            steps { sh 'docker build -t hello-devops:${BUILD_NUMBER} .' }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f hello-devops || true
                    docker run -d --name hello-devops -p 8090:80 hello-devops:${BUILD_NUMBER}
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    sleep 3
                    docker exec hello-devops wget -qO- http://127.0.0.1 | grep "Hello DevOps"
                '''
            }
        }
    }
}
