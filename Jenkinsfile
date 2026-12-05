pipeline {
    agent any

    stages {
        stage('Build & Inspect') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t demo-pipeline-app:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f sports-store || true
                    docker run -d --name sports-store -p 8081:80 demo-pipeline-app:${BUILD_NUMBER}
                '''
            }
        }
    }
}
