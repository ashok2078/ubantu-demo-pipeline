pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Inspect') {
            steps {
                sh '''
                    pwd
                    ls -la
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t demo-pipeline-app:${BUILD_NUMBER} .'
            }
        }
    }
}
